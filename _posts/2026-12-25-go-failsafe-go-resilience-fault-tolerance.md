---
layout: post
title: "[Golang] สร้างระบบ Fault Tolerance และ Resilience ใน Go ด้วย Failsafe-go"
short_description: "แนะนำ failsafe-go/failsafe-go v0.9.9 ไลบรารี Fault Tolerance และ Resilience สำหรับภาษา Go รวม Retry (Exponential Backoff + Jitter), Circuit Breaker, Fallback, Timeout, Bulkhead, Rate Limiter, Hedge Policy และ HTTP Middleware (failsafehttp) ด้วย API เดียวแบบ Composable"
date: 2026-12-25 22:15:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/33.png
author: "Devไปวันๆ"
---

เวลาพัฒนา Backend Service หรือ Microservices ด้วยภาษา Go เรามักต้องคุยกับระบบภายนอกที่ไว้ใจไม่ได้ 100% อยู่เสมอ ไม่ว่าจะเป็น Payment Gateway, Third-party API, Database หรือ RPC ภายใน หากเขียนแค่ `http.Get` หรือเรียกฟังก์ชันตรง ๆ เมื่อปลายทางหน่วง ช้า หรือเกิด Error ชั่วคราว ระบบเราก็จะพังตามไปด้วย (Cascading Failure) หรือถ้าเขียน Retry loop เองทุกจุด โค้ดก็จะซ้ำซ้อนและยากต่อการรวมกับ Circuit Breaker, Timeout หรือ Rate Limiter

**`Failsafe-go`** (`failsafe-go/failsafe-go`) เป็นไลบรารี **Fault Tolerance & Resilience** สำหรับภาษา Go (MIT License) ที่ได้แรงบันดาลใจจาก Failsafe ใน Java โดยออกแบบมาให้เขียนนโยบายรับมือความล้มเหลวแต่ละแบบแยกกัน แล้วนำมา **Compose (ประกอบร่าง)** เข้าด้วยกันได้ผ่าน Unified API อย่าง `failsafe.With(...)` พร้อมรองรับ Go Generics และ HTTP/gRPC middleware ในตัว

Repository: [github.com/failsafe-go/failsafe-go](https://github.com/failsafe-go/failsafe-go) | Docs: [failsafe-go.dev](https://failsafe-go.dev)

## Failsafe-go คืออะไร และมี Policy อะไรให้ใช้บ้าง

แทนที่จะต้องใช้หลายไลบรารีปนกัน (ตัวหนึ่งทำ Retry อีกตัวทำ Circuit Breaker อีกตัวทำ Rate Limit) `Failsafe-go` รวม Resilience Patterns สำคัญมาให้ครบภายใต้โมเดลการทำงานเดียวกัน:

- **Failure Handling**:
  - `retrypolicy` — Retry อัตโนมัติ รองรับ Fixed Delay, Exponential Backoff, Random Delay, Jitter, MaxDuration และ `AbortOnErrors` เพื่อหยุด Retry ทันทีเมื่อเจอ Error ถาวร
  - `fallback` — คืนค่าสำรอง (เช่น Stale Cache หรือ Default Value) หรือแปลง Error เมื่อ Policy ชั้นในล้มเหลวทั้งหมด
- **Load Limiting & Concurrency Control**:
  - `circuitbreaker` — วงจรตัดไฟ 3 สถานะ (`Closed`, `Open`, `Half-Open`) รองรับทั้งแบบ Count-based และ Time-based Sliding Window พร้อม Jitter ป้องกัน Thundering Herd ตอนสลับเข้า Half-Open
  - `bulkhead` — จำกัดจำนวน Goroutine ที่รันพร้อมกัน (`maxConcurrency`) พร้อม `WithMaxWaitTime`
  - `ratelimiter` — ควบคุมอัตราการเรียกงานทั้งแบบ `Bursty` และ `Smooth`
  - `adaptivelimiter` / `adaptivethrottler` — ปรับขีดจำกัด Concurrency และอัตรา Rejection อัตโนมัติตาม Latency/Failure จริง
- **Time Limiting & Latency Reduction**:
  - `timeout` — ตัดการทำงานเมื่อเกินเวลาที่กำหนดและยกเลิก `exec.Context()` ให้ทันที
  - `hedgepolicy` — ลดปัญหา Tail Latency (p99) โดยยิง Backup Request ออกไปแข่งหากคำขอหลักตอบช้ากว่าเวลาที่กำหนด แล้วรับผลจากตัวที่เสร็จก่อนพร้อม cancel ตัวที่เหลือ
- **HTTP & gRPC Integration**:
  - `failsafehttp` — มี `NewRoundTripper`, `NewHandler` และ `NewRetryPolicyBuilder` ที่จัดการ HTTP `429`, `5xx`, header `Retry-After` และการปิด Response Body ให้ปลอดภัยต่อ Connection Pool
  - `failsafegrpc` — ตัวช่วยสำหรับ gRPC Client/Server

## ทำความเข้าใจลำดับการ Compose ของ `failsafe.With(...)`

จุดสำคัญที่สุดในการใช้งาน `Failsafe-go` คือ **ลำดับการห่อหุ้ม (Composition Order)** เมื่อส่งหลาย Policy เข้าไปใน `failsafe.With(p1, p2, p3)`:

- **การห่อฟังก์ชัน**: เรียงจาก **ซ้ายไปขวา** (ซ้ายสุดอยู่ชั้นนอกสุด)
- **การจัดการผลลัพธ์และ Error**: ไหลย้อนจาก **ขวาไปซ้าย** (ชั้นในสุดทำงานก่อน แล้วส่งผลลัพธ์ออกมาให้ชั้นนอก)

ตัวอย่างเช่น:

{% highlight go %}
executor := failsafe.With(fallbackPolicy, retryPolicy, circuitBreaker, timeoutPolicy)
{% endhighlight %}

ลำดับการทำงานจริงจะเป็น:

```text
Fallback(RetryPolicy(CircuitBreaker(Timeout(fn))))
```

นั่นหมายความว่า `Timeout` จับเวลาการทำงานของ `fn` ในแต่ละครั้ง → ถ้า Timeout หรือ Error ตัว `CircuitBreaker` จะนับสถิติความล้มเหลว → `RetryPolicy` จะลองยิงใหม่ตาม Delay (และถ้า Circuit เปิดเป็น `Open` แล้ว Retry สามารถเลือก `AbortOnErrors(circuitbreaker.ErrOpen)` หรือให้รอจน Recovery ได้) → สุดท้ายถ้าทุกอย่างไม่รอด `Fallback` จะรับช่วงต่อเพื่อคืนค่าปลอดภัยกลับไปให้ Caller

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`** และ **`github.com/failsafe-go/failsafe-go v0.9.9`** โดยรันผ่าน `go vet`, `go test -v -race ./...` และ `go run .`

เริ่มต้นสร้าง Go module และติดตั้งไลบรารี:

{% highlight shell %}
mkdir failsafe_demo && cd failsafe_demo
go mod init failsafe_demo
go get github.com/failsafe-go/failsafe-go@latest
{% endhighlight %}

## 1. RetryPolicy: Exponential Backoff, Jitter และ AbortOnErrors

ในการ Retry จริง เราไม่ควร Retry ทุก Error แบบหลับหูหลับตา เช่น Error ประเภท `401 Unauthorized` หรือ Token ผิด ต่อให้ Retry อีก 10 รอบก็ไม่ผ่าน ดังนั้นเราควรแยก **Transient Error** (`HandleErrors`) ออกจาก **Permanent Error** (`AbortOnErrors`) และใส่ `WithBackoff` + `WithJitter` เพื่อไม่ให้ทุก Worker ยิงถล่มปลายทางพร้อมกัน:

{% highlight go %}
package main

import (
	"errors"
	"fmt"
	"sync/atomic"
	"time"

	"github.com/failsafe-go/failsafe-go"
	"github.com/failsafe-go/failsafe-go/retrypolicy"
)

var (
	ErrUpstreamBusy = errors.New("upstream busy")
	ErrInvalidToken = errors.New("invalid api token")
)

func demoRetry() error {
	var attempts atomic.Int32
	retryPolicy := retrypolicy.NewBuilder[string]().
		HandleErrors(ErrUpstreamBusy).
		AbortOnErrors(ErrInvalidToken).
		WithBackoff(20*time.Millisecond, 200*time.Millisecond).
		WithJitter(5 * time.Millisecond).
		WithMaxRetries(3).
		OnRetryScheduled(func(e failsafe.ExecutionScheduledEvent[string]) {
			fmt.Printf("retry #%d scheduled in %v (err=%v)\n", e.Attempts(), e.Delay, e.LastError())
		}).
		Build()

	res, err := failsafe.With(retryPolicy).Get(func() (string, error) {
		if attempts.Add(1) < 3 {
			return "", ErrUpstreamBusy
		}
		return "ok-after-retry", nil
	})
	if err != nil {
		return err
	}
	fmt.Println("demoRetry result:", res)
	return nil
}
{% endhighlight %}

จุดสังเกตคือ `WithBackoff(20ms, 200ms)` จะคูณ 2 ไปเรื่อย ๆ (`20ms -> 40ms -> 80ms` สูงสุด `200ms`) พร้อมสุ่มบวกลบ jitter `5ms` และหากฟังก์ชันคืน `ErrInvalidToken` ตัว `RetryPolicy` จะหยุดทันทีในความพยายามครั้งแรกโดยไม่รอ Delay

## 2. CircuitBreaker + Timeout + Fallback: ป้องกันระบบล่มลูกโซ่

เมื่อบริการปลายทางล่มต่อเนื่อง การฝืนยิงซ้ำจะทำให้ Goroutine ค้างและ Thread/Connection เต็ม เราจึงใช้ `CircuitBreaker` ตัดวงจรชั่วคราว คู่กับ `Timeout` เพื่อจำกัดเวลารอ และ `Fallback` เพื่อคืนค่าสำรอง (เช่น ข้อมูลราคาจาก Cache เก่า):

{% highlight go %}
type Quote struct {
	Symbol   string
	PriceTHB float64
	Source   string
}

func demoCircuitBreakerWithFallback() (Quote, error) {
	cb := circuitbreaker.NewBuilder[Quote]().
		WithFailureThreshold(2).
		WithDelay(60 * time.Millisecond).
		WithSuccessThreshold(1).
		OnStateChanged(func(e circuitbreaker.StateChangedEvent) {
			fmt.Printf("circuit state: %s -> %s\n", e.OldState, e.NewState)
		}).
		Build()

	fb := fallback.NewWithFunc(func(exec failsafe.Execution[Quote]) (Quote, error) {
		return Quote{
			Symbol:   "USD/THB",
			PriceTHB: 34.50,
			Source:   fmt.Sprintf("stale-cache (%v)", exec.LastError()),
		}, nil
	})

	to := timeout.New[Quote](50 * time.Millisecond)

	// Composition: Fallback(CircuitBreaker(Timeout(fn)))
	executor := failsafe.With(fb, cb, to)

	for i := 1; i <= 3; i++ {
		q, err := executor.GetWithExecution(func(exec failsafe.Execution[Quote]) (Quote, error) {
			select {
			case <-exec.Context().Done():
				return Quote{}, exec.Context().Err()
			default:
				return Quote{}, errors.New("connection refused")
			}
		})
		if err != nil {
			return Quote{}, err
		}
		fmt.Printf("call %d -> %+v (cb=%s)\n", i, q, cb.State())
	}

	// รอให้ครบ Open delay แล้ว Breaker จะเข้าสู่ Half-Open และปิดกลับเป็น Closed เมื่อสำเร็จ
	time.Sleep(70 * time.Millisecond)

	return executor.Get(func() (Quote, error) {
		return Quote{Symbol: "USD/THB", PriceTHB: 34.42, Source: "live-api"}, nil
	})
}
{% endhighlight %}

เมื่อรันจริงเราจะเห็นลำดับการทำงานชัดเจน:

- **Call 1 & 2**: ล้มเหลวครบ threshold `2` ครั้ง → `circuit state: closed -> open` พร้อมคืนค่า `stale-cache (connection refused)`
- **Call 3**: ไม่ยิงเข้าฟังก์ชันจริงด้วยซ้ำ แต่ตัดทันทีด้วย `circuit breaker open` และ `Fallback` คืนค่า `stale-cache (circuit breaker open)`
- **หลังครบ Delay**: Call ถัดไปเข้าสู่ `half-open` ลองยิงสำเร็จ 1 ครั้ง → `half-open -> closed` และกลับมาใช้ `live-api` อัตโนมัติ

> **Tip**: เวลาใช้ `Timeout` หรือ `HedgePolicy` ควรใช้ `GetWithExecution` / `RunWithExecution` และส่ง `exec.Context()` ต่อไปยัง DB/HTTP call เสมอ เพื่อให้เมื่อ Timeout ทำงานแล้วระบบสามารถยกเลิกงานเบื้องหลังได้จริง

## 3. Bulkhead & RateLimiter: คุมโหลดและจำนวนงานพร้อมกัน

หากต้องการป้องกันไม่ให้ Endpoint หนึ่งดูดทรัพยากรจนหมด หรือจำกัดอัตราการยิงออกไปหา External API สามารถประกอบ `ratelimiter` กับ `bulkhead` เข้าด้วยกันได้ทันที:

{% highlight go %}
func demoBulkheadAndRateLimiter() (accepted int, rejected int) {
	// ยอมให้รันพร้อมกันสูงสุด 2 งาน และรอคิวเพิ่มได้ไม่เกิน 10ms
	bh := bulkhead.NewBuilder[string](2).
		WithMaxWaitTime(10 * time.Millisecond).
		Build()

	// Bursty rate limiter: สูงสุด 4 executions ต่อ 1 วินาที
	rl := ratelimiter.NewBursty[string](4, time.Second)
	executor := failsafe.With(rl, bh)

	var wg sync.WaitGroup
	var okCount, errCount atomic.Int32
	for i := 0; i < 6; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			_, err := executor.Get(func() (string, error) {
				time.Sleep(40 * time.Millisecond)
				return fmt.Sprintf("worker-%d", id), nil
			})
			if err != nil {
				errCount.Add(1)
				return
			}
			okCount.Add(1)
		}(i)
	}
	wg.Wait()
	return int(okCount.Load()), int(errCount.Load())
}
{% endhighlight %}

จากตัวอย่างยิงพร้อมกัน 6 Goroutines จะผ่านเข้าทำงานได้ 2 งาน ส่วนอีก 4 งานที่รอเกิน 10ms จะถูกปฏิเสธด้วย `bulkhead.ErrFull` ทันที (หรือ `ratelimiter.ErrExceeded` หากเกินโควตาอัตราการเรียก)

## 4. HedgePolicy: ลด Tail Latency ด้วย Backup Request

บางครั้งปลายทางไม่ได้ล่ม แต่เกิดอาการช้าเป็นบาง Request (Tail Latency) `hedgepolicy` ช่วยลดเวลาคอยได้โดยตั้งเกณฑ์ว่าถ้ารอเกิน `30ms` แล้วยังไม่ตอบ ให้ยิงสำรองออกไปอีก 1 Request แล้วเอาผลลัพธ์ตัวแรกที่เสร็จกลับมาก่อน พร้อมสั่งยกเลิก `exec.Context()` ของตัวที่ช้ากว่าให้เอง:

{% highlight go %}
func demoHedge() (string, int32, error) {
	var callCount atomic.Int32
	hedge := hedgepolicy.NewBuilderWithDelay[string](30 * time.Millisecond).
		WithMaxHedges(1).
		Build()

	res, err := failsafe.With(hedge).GetWithExecution(func(exec failsafe.Execution[string]) (string, error) {
		n := callCount.Add(1)
		if n == 1 {
			// จำลอง Request แรกที่ตอบช้า และรองรับการ cancel จาก HedgePolicy
			select {
			case <-exec.Context().Done():
				return "", exec.Context().Err()
			case <-time.After(300 * time.Millisecond):
				return "slow-primary", nil
			}
		}
		// Backup request ตอบกลับทันที
		return "fast-hedge", nil
	})
	return res, callCount.Load(), err
}
{% endhighlight %}

> **ข้อควรระวัง**: `HedgePolicy` เหมาะกับงานที่เป็น **Idempotent / Read-only** (เช่น `GET` หรือ Query ข้อมูล) เท่านั้น ไม่ควรใช้กับงานสร้างรายการซ้ำอย่างตัดเงินหรือสร้าง Order

## 5. ใช้งานกับ `net/http` แบบ Drop-in ด้วย `failsafehttp`

สำหรับการยิง HTTP Client ใน Go เราไม่จำเป็นต้องห่อ `failsafe.With(...)` รอบทุก `client.Do(req)` เอง เพราะแพ็กเกจ `failsafehttp` มี **`NewRoundTripper`** ที่เสียบเข้ากับ `http.Client.Transport` ได้เลย และยังมี **`failsafehttp.NewRetryPolicyBuilder()`** ที่ตั้งค่าการ Retry สำหรับ HTTP มาให้พร้อม:

- Retry อัตโนมัติเมื่อได้ `429 Too Many Requests` หรือ `5xx` (ยกเว้น `501`)
- อ่าน header **`Retry-After`** มาใช้เป็น Delay ให้อัตโนมัติผ่าน `failsafehttp.DelayFunc`
- อ่านและปิด Response Body ของรอบที่ถูกทิ้งอย่างปลอดภัย (สูงสุด 4KB) เพื่อให้ Go HTTP Connection Pool นำ TCP connection กลับมาใช้ซ้ำได้

{% highlight go %}
func demoHTTPClient() (string, error) {
	var reqCount atomic.Int32
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if reqCount.Add(1) <= 2 {
			w.Header().Set("Retry-After", "0")
			w.WriteHeader(http.StatusTooManyRequests)
			return
		}
		_, _ = io.WriteString(w, "healthy-response")
	}))
	defer srv.Close()

	retryPolicy := failsafehttp.NewRetryPolicyBuilder().
		WithMaxRetries(3).
		WithDelay(10 * time.Millisecond).
		Build()

	cb := circuitbreaker.NewBuilder[*http.Response]().
		HandleIf(func(resp *http.Response, err error) bool {
			return err != nil || (resp != nil && resp.StatusCode >= 500)
		}).
		WithFailureThreshold(5).
		Build()

	client := &http.Client{
		Transport: failsafehttp.NewRoundTripper(nil, retryPolicy, cb),
	}

	req, err := http.NewRequestWithContext(context.Background(), http.MethodGet, srv.URL, nil)
	if err != nil {
		return "", err
	}
	resp, err := client.Do(req)
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return "", err
	}
	return string(body), nil
}
{% endhighlight %}

ฝั่ง Server เองก็ใช้ `failsafehttp.NewHandler(mux, policies...)` เพื่อครอบ `http.Handler` ด้วย Timeout, Bulkhead หรือ Rate Limiter ได้เช่นเดียวกัน

## ทดสอบและผลลัพธ์จริง

นอกจากทดสอบโฟลว์ทั้งหมดแล้ว เรายังเขียน Unit Test ตรวจพฤติกรรม `AbortOnErrors` และใช้ `-race` detector เพื่อยืนยันความปลอดภัยเรื่อง Concurrency:

{% highlight go %}
func TestRetryAbortOnInvalidToken(t *testing.T) {
	var attempts atomic.Int32
	rp := retrypolicy.NewBuilder[string]().
		HandleErrors(ErrUpstreamBusy).
		AbortOnErrors(ErrInvalidToken).
		WithMaxRetries(3).
		WithDelay(5 * time.Millisecond).
		Build()

	_, err := failsafe.With(rp).Get(func() (string, error) {
		attempts.Add(1)
		return "", ErrInvalidToken
	})
	if !errors.Is(err, ErrInvalidToken) {
		t.Fatalf("expected ErrInvalidToken, got %v", err)
	}
	if got := attempts.Load(); got != 1 {
		t.Fatalf("expected 1 attempt (immediate abort), got %d", got)
	}
}
{% endhighlight %}

ผลจากการรัน `go vet ./... && go test -v -race ./... && go run .`:

{% highlight text %}
=== RUN   TestRetryAbortOnInvalidToken
--- PASS: TestRetryAbortOnInvalidToken (0.00s)
=== RUN   TestDemoFlows
retry #1 scheduled in 21.984724ms (err=upstream busy)
retry #2 scheduled in 39.297269ms (err=upstream busy)
demoRetry result: ok-after-retry
call 1 -> {Symbol:USD/THB PriceTHB:34.5 Source:stale-cache (connection refused)} (cb=closed)
circuit state: closed -> open
call 2 -> {Symbol:USD/THB PriceTHB:34.5 Source:stale-cache (connection refused)} (cb=open)
call 3 -> {Symbol:USD/THB PriceTHB:34.5 Source:stale-cache (circuit breaker open)} (cb=open)
circuit state: open -> half-open
circuit state: half-open -> closed
--- PASS: TestDemoFlows (0.21s)
PASS
ok  	failsafe_demo	1.703s
{% endhighlight %}

## สรุป: เมื่อไรควรเลือกใช้ Failsafe-go

| จุดเด่น | รายละเอียดการใช้งานจริง |
| --- | --- |
| **All-in-One Composable Policies** | รวม Retry, Circuit Breaker, Fallback, Timeout, Bulkhead, Rate Limiter และ Hedge ไว้ใน API เดียว |
| **Unified `failsafe.With(...)`** | อ่านลำดับการห่อหุ้มจากซ้ายไปขวาได้ชัดเจน ไม่ต้องซ้อน callback ซับซ้อน |
| **Type-Safe Generics** | กำหนด Result Type ชัดเจนตั้งแต่ Compile-time ไม่ต้อง cast `any` |
| **พร้อมใช้กับ `net/http` & gRPC** | เสียบเข้า `http.Client.Transport` หรือ `http.Handler` ได้ทันที จัดการ Connection Reuse และ `Retry-After` ให้พร้อม |

ถ้าบริการ Go ของคุณต้องเชื่อมต่อ API ภายนอก, Database หรือ Microservice อื่นอยู่ตลอด `Failsafe-go` ช่วยยกระดับความเสถียรของระบบได้ทันทีโดยไม่ต้องเขียนโค้ด Retry/Breaker เองซ้ำ ๆ และควบคุมพฤติกรรมทุกชั้นได้ในที่เดียว
