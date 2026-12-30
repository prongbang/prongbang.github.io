---
layout: post
title: "[Golang] ออกแบบ Distributed Observability ด้วย OpenTelemetry (Go v1.48 + OTel Collector): W3C Trace Context, otelslog, Tail Sampling และ Cardinality Guard"
short_description: "เจาะลึกการวางระบบ Observability เชิงระบบด้วย OpenTelemetry Go SDK v1.48.0 และ OTel Collector: เชื่อม Traces-Logs-Metrics ด้วย W3C traceparent และ otelslog, การตั้งค่า memory_limiter → tail_sampling → batch สำหรับจับ Error 100%, โครงสร้าง 2-Tier Load Balancing Exporter และวิธีป้องกัน High-Cardinality Metrics OOM กับ Baggage PII Leak"
date: 2026-12-30 18:05:00 +0700
categories: [golang]
tags: [golang, opentelemetry, observability, architecture, distributed-systems, slog, docker]
cover_image: /assets/images/golang/36.webp
author: "Devไปวันๆ"
---

เวลาออกแบบระบบ Microservices หรือ Backend ที่ต้องเรียกข้าม Service หลายทอด (เช่น API Gateway → Order Service → Payment Service) ปัญหาที่ทีม Engineering มักเจอตอน Incident เกิดขึ้นไม่ได้อยู่ที่ "ไม่มี Log" หรือ "ไม่มี Metric" แต่อยู่ที่ **สัญญาณทั้ง 3 อย่างแยกขาดจากกัน**:

- Metric บอกว่า Error Rate พุ่งขึ้น 5% แต่ไม่รู้ว่า Request ไหนพังเพราะอะไร
- Log มีเป็นล้านบรรทัด แต่ค้นหาด้วย `request_id` เฉพาะ Service เดียว ไม่สามารถไล่ข้ามไปยัง Service ปลายทางได้
- พอเปิด Distributed Tracing แบบเก็บ 100% ค่า Storage พุ่งกระฉูด แต่พอปรับลดเหลือ Random Sampling 5% กลับกลายเป็นว่า **Request ที่พังดันไม่ถูกเก็บ (95% หายไป)**

**OpenTelemetry (`open-telemetry/opentelemetry-go`)** คือมาตรฐานเปิด (CNCF Graduated Project, Apache-2.0) ที่รวม **Traces, Metrics และ Logs** ให้แชร์ Context และ Semantic Conventions ชุดเดียวกัน ปัจจุบัน `go.opentelemetry.io/otel` อยู่ที่เวอร์ชัน **v1.48.0** (ส่วน `otelhttp` อยู่ที่ **v0.73.0** และ `otelslog` อยู่ที่ **v0.21.1**) ซึ่งทำงานร่วมกับ Go Standard Library (`net/http`, `log/slog`) ได้แนบเนียนมากขึ้น

บทความนี้จะพาเจาะลึกตั้งแต่ **สถาปัตยกรรม OTel Collector ระดับ Production (2-Tier Tail Sampling)**, **โค้ด Go ที่รันและเทสต์จริง** ไปจนถึง **4 Production Pitfalls** อย่าง High-Cardinality Metric Explosion และ Baggage Header Leak

Repository: [github.com/open-telemetry/opentelemetry-go](https://github.com/open-telemetry/opentelemetry-go) | Collector Contrib: [github.com/open-telemetry/opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib) | Docs: [opentelemetry.io/docs/languages/go](https://opentelemetry.io/docs/languages/go/)

---

## 1. สถาปัตยกรรม OpenTelemetry: ทำไม Head Sampling อย่างเดียวถึงไม่พอ

ความเข้าใจผิดที่พบบ่อยที่สุดคือการให้แอปพลิเคชันตัดสินใจ Sample Trace ตั้งแต่จุดเริ่มต้น (**Head-based Sampling**) เช่น สุ่มเก็บ 5% ของ Request ทั้งหมด ซึ่งมีข้อดีคือใช้ RAM น้อย แต่แลกมากับการทิ้ง Trace ของ Error หรือ Slow Query ที่มีค่าที่สุดไปถึง 95%

| มิติเปรียบเทียบ | Head-Based Sampling (ใน SDK) | Tail-Based Sampling (`otelcol` Collector) |
| --- | --- | --- |
| **จังหวะตัดสินใจเก็บ Trace** | ทันทีที่ Span แรกถูกสร้าง | หลังรอ Span ทั้งหมดจบในหน้าต่าง `decision_wait` |
| **การจับ Error 100%** | ทำไม่ได้ (ยังไม่รู้ว่า Request จะพังตอนท้ายหรือไม่) | **ทำได้** ด้วย `status_code: [ERROR]` และ `latency` policy |
| **ภาระหน่วยความจำ (RAM)** | ต่ำมาก (Stateless) | **สูงกว่า (Stateful)** ต้อง Buffer Spans ใน RAM ชั่วคราว |
| **การ Scale Collector** | Round-robin ธรรมดาได้เลย | ต้องมี **2-Tier + `load_balancing` (`routing_key: traceID`)** |
| **เหมาะกับ Workload แบบไหน** | High-throughput baseline ที่ยอมรับการสุ่มได้ | ระบบ Transaction/Payment/API ที่ต้องเก็บ Error & Tail Latency ครบ |

### รูปแบบที่แนะนำใน Production
ให้แอปพลิเคชัน Go ส่ง Trace 100% ผ่าน OTLP ไปยัง **OpenTelemetry Collector** แล้วให้ Collector ทำ **Tail-based Sampling**: เก็บ **100% ของ Trace ที่มี Error หรือช้าเกิน Threshold (เช่น > 1,000 ms)** และเก็บ **5% สำหรับ Traffic ปกติ** เพื่อลด Storage Cost โดยไม่เสีย Insight ตอนระบบมีปัญหา

---

## 2. ออกแบบ OpenTelemetry Collector Pipeline และโครงสร้าง 2-Tier

เมื่อใช้ `tail_sampling` ใน OpenTelemetry Collector มีกฎเหล็กด้านสถาปัตยกรรม 2 ข้อที่ห้ามมองข้าม:

1. **ลำดับ Processor ต้องเป็น `memory_limiter` → `tail_sampling` → `batch` เสมอ**:
   - `memory_limiter` ต้องอยู่ **ตัวแรก** เพื่อทำ Circuit Breaker ทิ้งข้อมูลก่อน Collector จะโดน OS ยิงทิ้งด้วย OOMKill
   - `tail_sampling` ต้องอยู่ **ก่อน `batch`** เพื่อรับ Span ดิบมาจัดกลุ่มตาม `trace_id` ได้ครบถ้วน
   - `batch` อยู่ **ตัวสุดท้าย** เพื่อรวมเฉพาะ Trace ที่ผ่านการคัดเลือกแล้วส่งออกไปยัง Backend (เช่น Tempo, Jaeger หรือ ClickHouse)
2. **ห้ามวาง Collector แบบ Stateful หลาย Replica หลัง Load Balancer ทั่วไป**:
   - เพราะ Span จาก Service A และ Service B ใน Trace เดียวกันอาจถูกส่งไปคนละ Pod ทำให้ `tail_sampling` เห็น Span ไม่ครบ
   - วิธีแก้ตามมาตรฐานคือ **2-Tier Architecture**: Tier 1 (Stateless) ใช้ **`load_balancing` exporter** ตั้ง `routing_key: traceID` เพื่อส่งทุก Span ที่มี `trace_id` เดียวกันไปยัง Tier 2 (Stateful Tail Sampling Pod) ตัวเดิมเสมอ

ตัวอย่างไฟล์ `otel-collector-config.yaml` สำหรับ Tier 2 Sampling Collector (ตรวจสอบ syntax YAML แล้ว):

{% highlight yaml %}
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 20

  tail_sampling:
    decision_wait: 10s
    num_traces: 50000
    expected_new_traces_per_sec: 1000
    policies:
      - name: errors-policy
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: slow-traces-policy
        type: latency
        latency:
          threshold_ms: 1000
      - name: baseline-probabilistic
        type: probabilistic
        probabilistic:
          sampling_percentage: 5.0

  batch:
    send_batch_size: 8192
    timeout: 1s
    send_batch_max_size: 10240

exporters:
  otlp:
    endpoint: "tempo-gateway.observability.svc.cluster.local:4317"
    tls:
      insecure: false

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, tail_sampling, batch]
      exporters: [otlp]
{% endhighlight %}

> **สำหรับ Tier 1 Routing Collector**: ให้เพิ่ม `load_balancing` exporter ที่ตั้ง `routing_key: traceID` ชี้ไปยัง Headless Service ของ Tier 2 เช่น `otelcol-sampling-headless.observability.svc.cluster.local` และถ้าต้องการตัด Noise อย่าง `/healthz` หรือ `/metrics` ออกก่อนเข้า `tail_sampling` สามารถใช้ `transform` / `filter` processor ดักไว้ก่อนถึง `tail_sampling`

---

## 3. ลงมือเขียนจริงด้วย Go (`otel v1.48.0`, `otelhttp v0.73.0`, `otelslog v0.21.1`)

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงด้วย **Go `1.26.4`** ร่วมกับแพ็กเกจล่าสุด:
- `go.opentelemetry.io/otel v1.48.0` (พร้อม `sdk`, `sdk/metric`, `sdk/log`)
- `go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.73.0`
- `go.opentelemetry.io/contrib/bridges/otelslog v0.21.1`

### 3.1 ตั้งค่า Telemetry Provider พร้อม Cardinality Guard View (`telemetry.go`)

จุดสำคัญในโค้ดส่วนนี้คือ:
1. เปิด **`propagation.TraceContext{}`** (W3C `traceparent`) โดย **ไม่เปิด `Baggage` แบบ Global** เพื่อป้องกันข้อมูลภายในหลุดออกไปยัง API ภายนอก
2. สร้าง **`sdkmetric.NewView`** คู่กับ **`attribute.NewAllowKeysFilter`** บน Metric `orders.requests.total` เพื่อทำ **Cardinality Guard** ตัด Attribute อันตรายอย่าง `user.id` ออกอัตโนมัติก่อนเข้า Memory
3. ผูก **`otelslog.NewLogger`** เข้ากับ `LoggerProvider` เพื่อให้ทุก `slog.InfoContext(ctx, ...)` และ `slog.ErrorContext(ctx, ...)` แนบ `TraceID` และ `SpanID` ลงใน Log Record โดยอัตโนมัติ

{% highlight go %}
package main

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"sync"

	"go.opentelemetry.io/contrib/bridges/otelslog"
	"go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	"go.opentelemetry.io/otel/metric"
	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/sdk/log"
	sdkmetric "go.opentelemetry.io/otel/sdk/metric"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.40.0"
	"go.opentelemetry.io/otel/trace"
)

// InMemoryLogExporter collects emitted OTel log records for deterministic verification.
type InMemoryLogExporter struct {
	mu      sync.Mutex
	records []log.Record
}

func (e *InMemoryLogExporter) Export(_ context.Context, records []log.Record) error {
	e.mu.Lock()
	defer e.mu.Unlock()
	for _, r := range records {
		e.records = append(e.records, r.Clone())
	}
	return nil
}

func (e *InMemoryLogExporter) Shutdown(context.Context) error   { return nil }
func (e *InMemoryLogExporter) ForceFlush(context.Context) error { return nil }

func (e *InMemoryLogExporter) Records() []log.Record {
	e.mu.Lock()
	defer e.mu.Unlock()
	out := make([]log.Record, len(e.records))
	copy(out, e.records)
	return out
}

type Telemetry struct {
	TracerProvider *sdktrace.TracerProvider
	MeterProvider  *sdkmetric.MeterProvider
	LoggerProvider *log.LoggerProvider
	Logger         *slog.Logger
	Shutdown       func(context.Context) error
}

// SetupTelemetry configures Traces, Metrics (with a View cardinality guard), and Logs.
func SetupTelemetry(
	ctx context.Context,
	serviceName string,
	spanExporter sdktrace.SpanExporter,
	metricReader sdkmetric.Reader,
	logExporter log.Exporter,
) (*Telemetry, error) {
	res, err := resource.New(ctx,
		resource.WithAttributes(
			semconv.ServiceName(serviceName),
			semconv.ServiceVersion("1.0.0"),
		),
	)
	if err != nil {
		return nil, err
	}

	// Head sampling at 100% here because Tail Sampling is delegated to the OTel Collector.
	tp := sdktrace.NewTracerProvider(
		sdktrace.WithResource(res),
		sdktrace.WithSampler(sdktrace.ParentBased(sdktrace.AlwaysSample())),
		sdktrace.WithSyncer(spanExporter),
	)

	// Cardinality Guard View: keep only bounded attributes on orders.requests.total,
	// dropping high-cardinality keys such as user.id or request.id if added accidentally.
	cardinalityGuard := sdkmetric.NewView(
		sdkmetric.Instrument{Name: "orders.requests.total"},
		sdkmetric.Stream{
			AttributeFilter: attribute.NewAllowKeysFilter(
				attribute.Key("route"),
				attribute.Key("status_class"),
			),
		},
	)

	mp := sdkmetric.NewMeterProvider(
		sdkmetric.WithResource(res),
		sdkmetric.WithReader(metricReader),
		sdkmetric.WithView(cardinalityGuard),
	)

	lp := log.NewLoggerProvider(
		log.WithResource(res),
		log.WithProcessor(log.NewSimpleProcessor(logExporter)),
	)

	// Propagate W3C TraceContext only (omit Baggage globally to avoid accidental PII leaks to 3rd parties).
	otel.SetTracerProvider(tp)
	otel.SetMeterProvider(mp)
	otel.SetTextMapPropagator(propagation.TraceContext{})

	logger := otelslog.NewLogger(serviceName, otelslog.WithLoggerProvider(lp))

	shutdown := func(ctx context.Context) error {
		return errors.Join(tp.Shutdown(ctx), mp.Shutdown(ctx), lp.Shutdown(ctx))
	}

	return &Telemetry{
		TracerProvider: tp,
		MeterProvider:  mp,
		LoggerProvider: lp,
		Logger:         logger,
		Shutdown:       shutdown,
	}, nil
}
{% endhighlight %}

> **หมายเหตุสำหรับ Production Exporter**: ในตัวอย่างทดสอบเราใช้ `tracetest.NewInMemoryExporter()`, `sdkmetric.NewManualReader()` และ `log.NewSimpleProcessor(...)` เพื่อให้เทสต์แบบ Deterministic ได้โดยไม่ต้องตั้ง Server ภายนอก แต่บน Production ให้เปลี่ยนเป็น `otlptracehttp.New(...)` คู่กับ `sdktrace.WithBatcher(...)` และ `log.NewBatchProcessor(...)` เพื่อไม่ให้ Block Request Thread หลัก

### 3.2 เชื่อม Gateway → Payment Service และบันทึก Error Span สำหรับ Tail Sampling

เมื่อ Gateway เรียก Payment Service ผ่าน `http.Client` ที่หุ้มด้วย `otelhttp.NewTransport(...)` ตัว Client จะฉีด Header `traceparent` อัตโนมัติ ส่วนฝั่งรับที่หุ้มด้วย `otelhttp.NewHandler(...)` จะแกะ `traceparent` กลับมาสร้าง Child Span ภายใต้ `TraceID` เดียวกันทันที และเมื่อเกิดข้อผิดพลาดต้องเรียกทั้ง `span.RecordError(err)` และ `span.SetStatus(codes.Error, ...)` เพื่อให้ Tail Sampling จับเจอ:

{% highlight go %}
func NewGatewayHandler(paymentBaseURL string, httpClient *http.Client, tel *Telemetry) (http.Handler, error) {
	tracer := tel.TracerProvider.Tracer("gateway-service")
	meter := tel.MeterProvider.Meter("gateway-service")

	orderCounter, err := meter.Int64Counter(
		"orders.requests.total",
		metric.WithDescription("Total checkout requests with bounded cardinality"),
	)
	if err != nil {
		return nil, err
	}

	mux := http.NewServeMux()
	mux.HandleFunc("POST /checkout", func(w http.ResponseWriter, r *http.Request) {
		ctx := r.Context()
		ctx, span := tracer.Start(ctx, "checkout.process",
			trace.WithAttributes(attribute.String("checkout.mode", "sync")),
		)
		defer span.End()

		// High-cardinality attribute belongs on Traces/Logs, NOT on Metrics.
		userID := r.Header.Get("X-User-ID")
		if userID == "" {
			userID = "anonymous"
		}
		span.SetAttributes(attribute.String("enduser.id", userID))

		req, err := http.NewRequestWithContext(ctx, http.MethodPost, paymentBaseURL+"/charge", nil)
		if err != nil {
			http.Error(w, "bad request", http.StatusInternalServerError)
			return
		}
		if r.URL.Query().Get("fail") == "1" {
			req.Header.Set("X-Simulate-Error", "1")
		}

		resp, err := httpClient.Do(req)
		if err != nil {
			span.RecordError(err)
			span.SetStatus(codes.Error, "payment call failed")
			orderCounter.Add(ctx, 1, metric.WithAttributes(
				attribute.String("route", "/checkout"),
				attribute.String("status_class", "5xx"),
				attribute.String("user.id", userID), // Filtered out by Cardinality Guard View
			))
			tel.Logger.ErrorContext(ctx, "payment request transport failure", "error", err.Error())
			http.Error(w, "upstream error", http.StatusBadGateway)
			return
		}
		defer resp.Body.Close()

		if resp.StatusCode >= 500 {
			upstreamErr := fmt.Errorf("payment returned status %d", resp.StatusCode)
			span.RecordError(upstreamErr)
			span.SetStatus(codes.Error, "payment declined or failed")
			orderCounter.Add(ctx, 1, metric.WithAttributes(
				attribute.String("route", "/checkout"),
				attribute.String("status_class", "5xx"),
				attribute.String("user.id", userID), // Filtered out by Cardinality Guard View
			))
			tel.Logger.ErrorContext(ctx, "checkout failed downstream",
				"http.status_code", resp.StatusCode,
			)
			http.Error(w, "payment failed", http.StatusBadGateway)
			return
		}

		orderCounter.Add(ctx, 1, metric.WithAttributes(
			attribute.String("route", "/checkout"),
			attribute.String("status_class", "2xx"),
			attribute.String("user.id", userID), // Filtered out by Cardinality Guard View
		))
		tel.Logger.InfoContext(ctx, "checkout succeeded", "order.status", "paid")
		w.WriteHeader(http.StatusOK)
		_, _ = w.Write([]byte(`{"status":"paid"}`))
	})

	return otelhttp.NewHandler(mux, "POST /checkout",
		otelhttp.WithTracerProvider(tel.TracerProvider),
		otelhttp.WithMeterProvider(tel.MeterProvider),
	), nil
}
{% endhighlight %}

### 3.3 เขียน Integration Test ยืนยัน Trace Propagation, Log Correlation, Cardinality Guard และ Baggage Security (`telemetry_test.go`)

เรายืนยันพฤติกรรมทั้ง 4 ข้อด้วย `go test -v -race ./...`:

{% highlight go %}
func TestDistributedTracePropagationAndLogCorrelation(t *testing.T) {
	ctx := context.Background()
	spanExp := tracetest.NewInMemoryExporter()
	metricReader := sdkmetric.NewManualReader()
	logExp := &InMemoryLogExporter{}

	tel, err := SetupTelemetry(ctx, "checkout-platform", spanExp, metricReader, logExp)
	if err != nil {
		t.Fatalf("SetupTelemetry failed: %v", err)
	}
	t.Cleanup(func() { _ = tel.Shutdown(ctx) })

	paymentSrv := httptest.NewServer(NewPaymentHandler(tel))
	defer paymentSrv.Close()

	client := &http.Client{
		Transport: otelhttp.NewTransport(
			http.DefaultTransport,
			otelhttp.WithTracerProvider(tel.TracerProvider),
			otelhttp.WithMeterProvider(tel.MeterProvider),
		),
	}

	gwHandler, err := NewGatewayHandler(paymentSrv.URL, client, tel)
	if err != nil {
		t.Fatalf("NewGatewayHandler failed: %v", err)
	}
	gatewaySrv := httptest.NewServer(gwHandler)
	defer gatewaySrv.Close()

	req, _ := http.NewRequest(http.MethodPost, gatewaySrv.URL+"/checkout", nil)
	req.Header.Set("X-User-ID", "user-42001")
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatalf("checkout request failed: %v", err)
	}
	_ = resp.Body.Close()

	spans := spanExp.GetSpans()
	traceID := spans[0].SpanContext.TraceID()
	for i, s := range spans {
		if s.SpanContext.TraceID() != traceID {
			t.Fatalf("span[%d] (%s) has mismatched TraceID", i, s.Name)
		}
	}

	logs := logExp.Records()
	for i, lr := range logs {
		if lr.TraceID() != traceID || !lr.SpanID().IsValid() {
			t.Fatalf("log[%d] missing trace/span correlation", i)
		}
	}

	// Non-context slog.Info loses TraceID correlation
	tel.Logger.Info("uncorrelated background log")
	if logExp.Records()[2].TraceID().IsValid() {
		t.Fatalf("expected non-context log to have invalid TraceID")
	}

	// Cardinality Guard View drops user.id while keeping route & status_class
	var rm metricdata.ResourceMetrics
	if err := metricReader.Collect(ctx, &rm); err != nil {
		t.Fatalf("metricReader.Collect failed: %v", err)
	}
	for _, sm := range rm.ScopeMetrics {
		for _, m := range sm.Metrics {
			if m.Name != "orders.requests.total" {
				continue
			}
			sum := m.Data.(metricdata.Sum[int64])
			for _, dp := range sum.DataPoints {
				if _, hasUserID := dp.Attributes.Value(attribute.Key("user.id")); hasUserID {
					t.Fatalf("cardinality guard failed: user.id leaked into metric attributes")
				}
			}
		}
	}
}
{% endhighlight %}

ผลลัพธ์จากการรัน `go vet ./... && go test -v -race ./... && go run .` จริง:

{% highlight text %}
=== RUN   TestDistributedTracePropagationAndLogCorrelation
--- PASS: TestDistributedTracePropagationAndLogCorrelation (0.00s)
=== RUN   TestErrorSpanStatusForTailSampling
--- PASS: TestErrorSpanStatusForTailSampling (0.00s)
=== RUN   TestExternalClientStripsBaggageHeader
--- PASS: TestExternalClientStripsBaggageHeader (0.00s)
PASS
ok  	example.com/otel-observability-demo	1.458s
checkout status=200 spans=5 logs=2
{% endhighlight %}

---

## 4. 4 Production Pitfalls ที่พบบ่อยที่สุด (และวิธีป้องกัน)

### 1) ลืมส่ง `ctx` เข้า `slog` ทำให้ Log ขาด `trace_id`
การเรียก `logger.Info("checkout succeeded")` (ไม่มี `Context`) จะทำให้ `otelslog` มองไม่เห็น Active Span ใน Context ส่งผลให้ `TraceID` เป็นค่าว่าง (`0000...`) ต้องใช้ **`InfoContext(ctx, ...)` / `ErrorContext(ctx, ...)`** เสมอ และแนะนำให้เปิด Linter ใน CI เพื่อเตือนเมื่อเรียก `slog.Info` ใน Handler ที่มี `ctx`

### 2) High-Cardinality Metric Explosion (Prometheus / OTel Collector OOM)
ความแตกต่างที่สำคัญระหว่างสัญญาณทั้ง 3 คือ:
- **Traces & Logs**: ใส่ `user.id`, `order.id`, `request.id` ได้อย่างปลอดภัย (เหมาะแก่การ Debug รายกรณี)
- **Metrics**: ทุกคู่ `(Key, Value)` ที่ไม่ซ้ำกันจะสร้าง **Time-Series ใหม่บน RAM** หากใส่ `user.id` 1 ล้านคนลงใน Metric Attribute จะทำให้ Time-Series ระเบิดทันที วิธีป้องกันที่ดีที่สุดใน Go SDK คือประกาศ **`sdkmetric.NewView`** พร้อม **`attribute.NewAllowKeysFilter(...)`** เป็นด่านป้องกันระดับ SDK

### 3) เผลอส่ง `Baggage` Header ออกไปยัง Third-Party API
OpenTelemetry มี Propagator ชื่อ `propagation.Baggage{}` สำหรับส่งต่อ Key-Value ข้าม Service ผ่าน HTTP Header `baggage:` แต่ถ้าตั้งเป็น Global Propagator แล้วใช้ `otelhttp.NewTransport` ยิงออกไปหา Webhook หรือ Partner API ภายนอก **ข้อมูล Tenant หรือ User Metadata อาจหลุดออกทาง HTTP Header โดยไม่รู้ตัว** สำหรับ Client ที่ยิงออกนอกองค์กร ให้กำหนด `otelhttp.WithPropagators(propagation.TraceContext{})` (หรือไม่หุ้ม Propagator บน External Client) เสมอ

### 4) ลืมตั้ง `span.SetStatus(codes.Error, ...)` เมื่อ Request พัง
การเรียก `span.RecordError(err)` เพียงอย่างเดียวจะบันทึกแค่ **Span Event** แต่ **ไม่เปลี่ยน Status Code ของ Span เป็น `ERROR`** ทำให้ `tail_sampling` ที่ตั้งเงื่อนไข `status_code: [ERROR]` มองข้าม Trace นั้นไป วิธีที่ถูกต้องคือเรียกทั้ง `span.RecordError(err)` และ `span.SetStatus(codes.Error, message)` ควบคู่กันทุกครั้งที่เกิด Failure

---

## 5. Production Checklist ก่อนขึ้นระบบจริง

- [ ] **Graceful Shutdown**: เรียก `tp.Shutdown(ctx)`, `mp.Shutdown(ctx)`, `lp.Shutdown(ctx)` พร้อม Timeout (เช่น `5s`) ใน `SIGTERM` handler เพื่อ Flush Batch ที่ค้างอยู่ก่อน Pod ดับ
- [ ] **Pipeline Order**: ตรวจ `otel-collector-config.yaml` ว่าเรียง `processors: [memory_limiter, tail_sampling, batch]` ถูกต้อง
- [ ] **2-Tier Trace Routing**: หากใช้ Tail Sampling กับ Collector มากกว่า 1 Replica ให้ตั้ง `load_balancing` exporter (`routing_key: traceID`) ที่ Tier 1
- [ ] **Metric Allow-List**: ใช้ `sdkmetric.NewView` จำกัด Attribute บน Metric สำคัญ ป้องกัน UUID / URL query string หลุดเข้า Time-Series DB
- [ ] **Security & PII Scrubbing**: แยก HTTP Client สำหรับ External Third-Party ไม่ให้ส่ง `Baggage` header และตรวจ Attribute Redaction (เช่น `Authorization`, Token, Email) ใน Collector ก่อนส่งออก
- [ ] **Context-Aware Logging**: บังคับใช้ `slog.InfoContext` / `ErrorContext` ผ่าน `otelslog` ทุกจุดที่อยู่ใน Request Lifecycle

---

## สรุป

OpenTelemetry ไม่ใช่แค่ Library สำหรับส่ง Trace แต่คือ **สถาปัตยกรรมกลางสำหรับเชื่อม Traces, Metrics และ Logs เข้าด้วยกัน** เมื่อวางคู่กับ Go SDK (`otel v1.48.0`, `otelhttp`, `otelslog`), Metric Cardinality Guard (`sdkmetric.NewView`), และ OpenTelemetry Collector แบบ `memory_limiter → tail_sampling → batch` ทีมสามารถลด Noise และค่า Storage ลงได้อย่างมหาศาล พร้อมเก็บ Error และ Tail Latency ได้ครบ 100% โดยไม่หลุดข้อมูลภายในออกนอกระบบ
