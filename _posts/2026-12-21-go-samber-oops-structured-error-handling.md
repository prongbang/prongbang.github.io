---
layout: post
title: "[Golang] จัดการ Error ภาษา Go อย่างเป็นระบบด้วย samber/oops พร้อม Stacktrace และ log/slog"
short_description: "แนะนำ samber/oops ไลบรารีจัดการ Error แบบ Structured สำหรับภาษา Go รองรับ Immutable Builder, Stacktrace, Source Fragments, Context/Tenant/User Metadata, Panic Recovery, Multi-Return Wrap2 และ log/slog ในตัว"
date: 2026-12-21 11:30:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/30.png
author: "Devไปวันๆ"
---

ในการพัฒนา Backend Service ด้วยภาษา Go เรามักใช้รูปแบบ `fmt.Errorf("...: %w", err)` เพื่อห่อหุ้ม error ส่งต่อขึ้นไปยัง layer ด้านบน แต่เมื่อระบบเริ่มขยายตัว มีหลาย service หลาย domain และต้องส่ง log เข้าสู่ระบบ Observability อย่างจริงจัง แค่ข้อความ error string ยาว ๆ มักไม่เพียงพอสำหรับการ debug

ปัญหาที่พบบ่อยคือเราขาดข้อมูลบริบทสำคัญ เช่น `order_id`, `user_id`, `tenant_id`, domain ที่เกิดปัญหา, error code สำหรับฝั่ง client, stacktrace ตรงจุดที่เกิดเหตุ หรือแม้แต่การแยกข้อความสำหรับ developer (`Hint` / `Error()`) ออกจากข้อความที่แสดงให้ผู้ใช้ปลายทาง (`Public()`)

**`samber/oops`** เป็นไลบรารีจัดการ Error แบบ Structured สำหรับภาษา Go ที่ออกแบบมาให้ใช้งานร่วมกับ standard library `errors` และ `log/slog` ได้ทันทีโดยไม่ต้องรื้อโค้ดเดิม ใช้รูปแบบ Fluent Immutable Builder แนบ metadata, stacktrace, source code fragments, HTTP request context และกู้คืน panic ได้ในที่เดียว

Repository: [github.com/samber/oops](https://github.com/samber/oops)

## samber/oops คืออะไร และจุดเด่นที่น่าสนใจ

`oops` พัฒนาโดย Samuel Berthe (`samber`) และรองรับ Go 1.21 ขึ้นไป โดยยังคงเข้ากันได้เต็มที่กับ `errors.Is`, `errors.As` และ `errors.Unwrap` ของภาษา Go มีจุดเด่นหลักดังนี้:

- **Immutable Fluent Builder (`OopsErrorBuilder`)**: ต่อ chain method อย่าง `.In()`, `.Code()`, `.Tags()`, `.With()`, `.Hint()`, `.Public()`, `.User()`, `.Tenant()`, `.Owner()` ได้อย่างอิสระโดยไม่แก้ไข builder ต้นฉบับ สามารถสร้าง base builder แชร์ต่อใน service หรือแนบเข้า `context.Context` ได้ปลอดภัย
- **Stacktrace & Trace ULID อัตโนมัติ**: ทุก error ที่สร้างหรือ wrap ผ่าน `oops` จะเก็บ stacktrace แยกเป็นแต่ละ layer (`OopsErrorLayer`) พร้อมสร้าง `Trace` ID (ULID) ให้อัตโนมัติ หรือดึงจาก OpenTelemetry / `Trace()` เองได้
- **Source Code Fragments (`SourceFragmentsHidden = false`)**: สามารถแสดง snippet โค้ด Go รอบบรรทัดที่เกิด error พร้อมเครื่องหมายชี้ตำแหน่ง (`^^^`) เมื่อ format ด้วย `%+v` หรือ `oopsErr.Sources()` (ปิดไว้เป็นค่าเริ่มต้นเพื่อความปลอดภัยและประสิทธิภาพ)
- **แยกข้อความ Developer กับ User (`Hint` vs `Public`)**: แนบคำแนะนำสำหรับทีม dev ด้วย `.Hint(...)` และข้อความที่ปลอดภัยสำหรับผู้ใช้ด้วย `.Public(...)` พร้อม helper `oops.GetPublic(err, fallback)`
- **รองรับ `log/slog` ในตัว (`slog.Valuer`)**: โยน `err` เข้า `slog.Any("error", err)` ได้ทันที ตัว `OopsError` จะ serialize ทั้ง message, code, domain, context, user, tenant, stacktrace และ sources ออกมาเป็น structured JSON/attribute ให้อัตโนมัติ
- **Multi-Return Wrapper (`Wrap2` - `Wrap10`) & Panic Recovery (`Recover` / `Recoverf`)**: ช่วยแปลง panic ให้กลายเป็น `OopsError` พร้อม stacktrace และห่อหุ้มฟังก์ชันที่คืนค่าหลายตัวแบบไม่ต้องเขียน `if err != nil` ซ้ำในจังหวะส่งต่อ

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`** และ **`github.com/samber/oops v1.23.2`**

เริ่มต้นสร้าง Go module และติดตั้งไลบรารี:

{% highlight shell %}
mkdir oopsdemo && cd oopsdemo
go mod init oopsdemo
go get github.com/samber/oops@latest
{% endhighlight %}

## 1. Domain Builder, Context Propagation และแยกข้อความ Public

ลองจำลอง flow การชำระเงินที่ส่งต่อ `context.Context` ข้าม layer โดยฝั่ง entrypoint เตรียม `baseBuilder` ที่มี `Owner`, `Tenant`, `User` และดึง `request_id` จาก `context.Context` ไว้ล่วงหน้าด้วย `oops.WithBuilder` จากนั้นชั้นล่างเรียก `oops.FromContext(ctx)` เพื่อรับ metadata ทั้งหมดมาต่อยอดได้เลย

สร้างไฟล์ `main.go`:

{% highlight go %}
package main

import (
	"bytes"
	"context"
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"os"
	"strings"
	"time"

	"github.com/samber/oops"
)

var ErrInsufficientBalance = errors.New("insufficient balance")

type ctxKey string

const requestIDKey ctxKey = "request_id"

// processPayment demonstrates domain-scoped builder reuse and context propagation.
func processPayment(ctx context.Context, orderID string, balance, amount float64) error {
	start := time.Now()

	// Reusable immutable builder per domain/operation
	eb := oops.FromContext(ctx).
		In("payment").
		Tags("checkout", "billing").
		Since(start).
		With("order_id", orderID, "amount", amount)

	if err := validateBalance(ctx, balance, amount); err != nil {
		return eb.
			Code("PAYMENT_FAILED").
			Hint("ตรวจสอบยอดเงินคงเหลือหรือเปลี่ยนช่องทางชำระเงิน").
			Public("ไม่สามารถชำระเงินได้ กรุณาตรวจสอบยอดเงินของคุณ").
			Wrapf(err, "failed to charge order %s", orderID)
	}

	return nil
}

func validateBalance(ctx context.Context, balance, amount float64) error {
	if amount <= 0 {
		return oops.FromContext(ctx).
			Code("INVALID_AMOUNT").
			Public("จำนวนเงินต้องมากกว่า 0").
			Errorf("amount must be positive, got %.2f", amount)
	}
	if balance < amount {
		return oops.FromContext(ctx).
			With("balance", balance, "required", amount).
			Wrap(ErrInsufficientBalance)
	}
	return nil
}
{% endhighlight %}

สังเกตข้อดีสำคัญของรูปแบบนี้:

- `eb` เป็น **immutable linked-list builder** การเรียก `eb.Code(...).Wrapf(...)` ไม่ได้ไปแก้ไข `baseBuilder` ใน `ctx`
- `validateBalance` แนบเฉพาะข้อมูลเฉพาะจุด (`balance`, `required`) แล้ว `Wrap(ErrInsufficientBalance)` ส่วน `processPayment` เติม `Code`, `Hint`, `Public` และ `Wrapf(...)` ทับอีกชั้น
- การเช็ค `errors.Is(err, ErrInsufficientBalance)` ยังคงคืนค่า `true` ตามมาตรฐาน Go ทุกประการ

## 2. แกะ Metadata, Source Fragments และส่งเข้า `log/slog`

เมื่อ error ไหลมาถึง handler หรือ entrypoint เราสามารถดึงข้อความสำหรับผู้ใช้ด้วย `oops.GetPublic(err, defaultMsg)`, แกะรายละเอียดเชิงลึกผ่าน `oops.AsOops(err)`, พิมพ์รายงานละเอียดด้วย `%+v` และส่งเข้า `log/slog` ได้ทันที

> หมายเหตุ: หากต้องการให้ `%+v` และ `oopsErr.Sources()` แสดงโค้ดรอบบรรทัดที่เกิด error ให้กำหนด `oops.SourceFragmentsHidden = false` ตอนเริ่มต้นโปรแกรม (เหมาะกับ environment ที่ซอร์สโค้ดยังอยู่บนเครื่องหรือใน container และไม่มีข้อมูลลับปะปน)

{% highlight go %}
func loadConfigValue(raw string) (string, error) {
	trimmed := strings.TrimSpace(raw)
	if trimmed == "" {
		return "", errors.New("empty config value")
	}
	return trimmed, nil
}

func parseWithRecover(input string) (err error) {
	return oops.
		In("worker").
		Code("PANIC_RECOVERED").
		Recoverf(func() {
			if input == "boom" {
				panic("unexpected nil state")
			}
		}, "recovering worker job for input=%s", input)
}

func main() {
	// Opt-in to source code fragments in debug formatting (%+v)
	oops.SourceFragmentsHidden = false

	// Context with request ID + shared builder attached
	ctx := context.WithValue(context.Background(), requestIDKey, "req-9988")
	baseBuilder := oops.
		Owner("checkout-team@example.com").
		Tenant("tenant_th_01", "plan", "pro").
		User("user_42", "tier", "vip").
		WithContext(ctx, requestIDKey)
	ctx = oops.WithBuilder(ctx, baseBuilder)

	// 1. Domain error with wrapping & public message
	err := processPayment(ctx, "ORD-2026-001", 150.0, 299.0)
	if err != nil {
		fmt.Println("--- Error string ---")
		fmt.Println(err.Error())

		fmt.Println("--- Public message ---")
		fmt.Println(oops.GetPublic(err, "เกิดข้อผิดพลาดภายในระบบ"))

		fmt.Println("--- Standard errors.Is ---")
		fmt.Println("Is ErrInsufficientBalance:", errors.Is(err, ErrInsufficientBalance))

		if oopsErr, ok := oops.AsOops(err); ok {
			fmt.Println("--- OopsError metadata ---")
			fmt.Printf("Domain=%s Code=%v Owner=%s Tags=%v\n",
				oopsErr.Domain(), oopsErr.Code(), oopsErr.Owner(), oopsErr.Tags())
			fmt.Printf("Hint=%s\n", oopsErr.Hint())
			fmt.Printf("Context=%v\n", oopsErr.Context())
		}

		fmt.Println("--- Verbose format ---")
		fmt.Printf("%+v\n", err)

		fmt.Println("--- Structured log with log/slog ---")
		logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
		logger.Error("payment failed", slog.Any("error", err))
	}

	// 2. Package-level Wrap2 helper for multi-value return functions
	val, wrapErr := oops.Wrap2(loadConfigValue("  "))
	fmt.Printf("Wrap2 result=%q err=%v\n", val, wrapErr)

	// 3. Panic recovery
	recErr := parseWithRecover("boom")
	fmt.Println("Recovered:", recErr)

	// 4. HTTP request inspection
	req := httptest.NewRequest(http.MethodPost, "/api/v1/orders", bytes.NewBufferString(`{"sku":"A1"}`))
	httpErr := oops.In("http").Code(http.StatusBadGateway).Request(req, true).Errorf("upstream timeout")
	var buf bytes.Buffer
	slog.New(slog.NewJSONHandler(&buf, nil)).Error("http error", slog.Any("error", httpErr))
	fmt.Println("HTTP slog JSON:", buf.String())
}
{% endhighlight %}

ข้อควรระวังเล็กน้อยตอนใช้งานจริง: `Wrap2` ถึง `Wrap10` และ `Wrapf2` ถึง `Wrapf10` เป็น **package-level generic functions** (เช่น `oops.Wrap2(...)`) ไม่ใช่ method บน `OopsErrorBuilder` เพราะข้อจำกัดของ Go generics ที่ยังไม่อนุญาตให้มี type parameters บน method

## 3. ตัวอย่างผลลัพธ์จริงเมื่อรันโปรแกรม

เมื่อรัน `go run .` จะได้ทั้ง error string แบบสั้น, public message, stacktrace แยกชั้น, source code fragments และ JSON log จาก `log/slog`:

{% highlight text %}
--- Error string ---
failed to charge order ORD-2026-001: insufficient balance
--- Public message ---
ไม่สามารถชำระเงินได้ กรุณาตรวจสอบยอดเงินของคุณ
--- Standard errors.Is ---
Is ErrInsufficientBalance: true
--- OopsError metadata ---
Domain=payment Code=PAYMENT_FAILED Owner=checkout-team@example.com Tags=[checkout billing]
Hint=ตรวจสอบยอดเงินคงเหลือหรือเปลี่ยนช่องทางชำระเงิน
Context=map[amount:299 balance:150 order_id:ORD-2026-001 request_id:req-9988 required:299]
--- Verbose format ---
Oops: failed to charge order ORD-2026-001: insufficient balance
Code: PAYMENT_FAILED
Domain: payment
Tags: checkout, billing
Trace: 01MABDQT95C3DG4VEJBT5TE50Y
Hint: ตรวจสอบยอดเงินคงเหลือหรือเปลี่ยนช่องทางชำระเงิน
Owner: checkout-team@example.com
Context:
  * request_id: req-9988
  * order_id: ORD-2026-001
  * amount: 299
  * balance: 150
  * required: 299
User:
  * id: user_42
  * tier: vip
Tenant:
  * id: tenant_th_01
  * plan: pro
Stacktrace:
  Oops: insufficient balance
    --- at /tmp/blog-verify-go-oops/main.go:56 validateBalance()
    --- at /tmp/blog-verify-go-oops/main.go:35 processPayment()
  Thrown: failed to charge order ORD-2026-001
    --- at /tmp/blog-verify-go-oops/main.go:40 processPayment()
    --- at /tmp/blog-verify-go-oops/main.go:94 main()
{% endhighlight %}

และฝั่ง `slog.NewJSONHandler` จะได้ structured JSON ที่ระบบอย่าง Grafana Loki, Datadog หรือ OpenTelemetry collector นำไป index ต่อได้ทันที:

{% highlight json %}
{
  "level": "ERROR",
  "msg": "payment failed",
  "error": {
    "message": "failed to charge order ORD-2026-001",
    "err": "failed to charge order ORD-2026-001: insufficient balance",
    "code": "PAYMENT_FAILED",
    "domain": "payment",
    "tags": ["checkout", "billing"],
    "trace": "01MABDQT95C3DG4VEJBT5TE50Y",
    "hint": "ตรวจสอบยอดเงินคงเหลือหรือเปลี่ยนช่องทางชำระเงิน",
    "public": "ไม่สามารถชำระเงินได้ กรุณาตรวจสอบยอดเงินของคุณ",
    "owner": "checkout-team@example.com",
    "context": {
      "order_id": "ORD-2026-001",
      "amount": 299,
      "balance": 150,
      "required": 299,
      "request_id": "req-9988"
    }
  }
}
{% endhighlight %}

## 4. เขียน Unit Test ตรวจสอบ Metadata, Panic Recovery และ JSON Log

เราสามารถเขียน test ตรวจสอบทั้ง `errors.Is`, `oops.AsOops`, `oops.GetPublic`, `Assertf`, `Recoverf`, `Wrap2` และ `slog` handler ได้ตรง ๆ โดยไม่ต้อง mock อะไรซับซ้อนใน `main_test.go`:

{% highlight go %}
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"github.com/samber/oops"
)

func TestProcessPaymentContextAndMetadata(t *testing.T) {
	ctx := context.WithValue(context.Background(), requestIDKey, "req-abc-123")
	baseBuilder := oops.
		Owner("checkout-team").
		Tenant("t-100", "region", "ap-southeast-1").
		User("u-77", "role", "member").
		WithContext(ctx, requestIDKey)
	ctx = oops.WithBuilder(ctx, baseBuilder)

	err := processPayment(ctx, "ORD-77", 100.0, 250.0)
	if err == nil {
		t.Fatal("expected error, got nil")
	}

	if !errors.Is(err, ErrInsufficientBalance) {
		t.Fatalf("expected errors.Is(ErrInsufficientBalance) to be true")
	}

	oopsErr, ok := oops.AsOops(err)
	if !ok {
		t.Fatalf("expected oops.AsOops to succeed")
	}

	if oopsErr.Domain() != "payment" {
		t.Fatalf("expected domain payment, got %q", oopsErr.Domain())
	}
	if oopsErr.Code() != "PAYMENT_FAILED" {
		t.Fatalf("expected code PAYMENT_FAILED, got %v", oopsErr.Code())
	}
	if got := oops.GetPublic(err, "fallback"); got != "ไม่สามารถชำระเงินได้ กรุณาตรวจสอบยอดเงินของคุณ" {
		t.Fatalf("unexpected public message: %q", got)
	}

	errCtx := oopsErr.Context()
	if errCtx[string(requestIDKey)] != "req-abc-123" {
		t.Fatalf("expected request_id req-abc-123, got %v", errCtx[string(requestIDKey)])
	}
}

func TestAssertBehavior(t *testing.T) {
	defer func() {
		r := recover()
		if r == nil {
			t.Fatalf("expected Assertf(false) to panic")
		}
		if err, ok := r.(error); ok {
			if oopsErr, ok := oops.AsOops(err); ok {
				if oopsErr.Code() != "ASSERT_FAIL" {
					t.Fatalf("unexpected code: %v", oopsErr.Code())
				}
			}
		}
	}()
	oops.Code("ASSERT_FAIL").Assertf(false, "expected positive quantity")
}

func TestRecoverAndWrap2(t *testing.T) {
	err := parseWithRecover("boom")
	if err == nil {
		t.Fatal("expected recovered error")
	}
	oopsErr, ok := oops.AsOops(err)
	if !ok {
		t.Fatal("expected OopsError")
	}
	if oopsErr.Code() != "PANIC_RECOVERED" {
		t.Fatalf("expected PANIC_RECOVERED, got %v", oopsErr.Code())
	}
	if !strings.Contains(err.Error(), "recovering worker job") {
		t.Fatalf("unexpected error string: %s", err.Error())
	}

	_, wErr := oops.Wrap2(loadConfigValue(""))
	if wErr == nil {
		t.Fatal("expected Wrap2 error")
	}
}

func TestSlogAndHTTPRequest(t *testing.T) {
	req := httptest.NewRequest(http.MethodPost, "/v1/checkout", bytes.NewBufferString(`{"id":1}`))
	err := oops.In("gateway").Code(502).Request(req, true).Errorf("bad gateway")

	var buf bytes.Buffer
	logger := slog.New(slog.NewJSONHandler(&buf, nil))
	logger.Error("request failed", slog.Any("error", err))

	var parsed map[string]any
	if jsonErr := json.Unmarshal(buf.Bytes(), &parsed); jsonErr != nil {
		t.Fatalf("invalid JSON log: %v", jsonErr)
	}
	if _, hasErr := parsed["error"]; !hasErr {
		t.Fatalf("expected error field in JSON log")
	}
}
{% endhighlight %}

รันทดสอบด้วยคำสั่ง:

{% highlight shell %}
go test -v ./...
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
=== RUN   TestProcessPaymentContextAndMetadata
--- PASS: TestProcessPaymentContextAndMetadata (0.00s)
=== RUN   TestAssertBehavior
--- PASS: TestAssertBehavior (0.00s)
=== RUN   TestRecoverAndWrap2
--- PASS: TestRecoverAndWrap2 (0.00s)
=== RUN   TestSlogAndHTTPRequest
--- PASS: TestSlogAndHTTPRequest (0.00s)
PASS
ok  	oopsdemo	0.419s
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้จริง

- **อย่าเปิด `SourceFragmentsHidden = false` บน Production แบบไม่กรอง**: แม้ซอร์สโค้ดอาจไม่อยู่ใน container production (หาก compile แบบ stripped binary) แต่ถ้ามีไฟล์ซอร์สโค้ดอยู่ อาจเผลอ log snippet โค้ดออกไปในระบบ log ภายนอกได้ แนะนำเปิดเฉพาะ local/staging หรือตั้งใจเปิดเมื่อควบคุม log pipeline แล้ว
- **ระวังข้อมูลลับใน `Request(req, true)` และ `With(...)`**: การส่ง `withBody = true` จะอ่าน body ของ HTTP request เก็บไว้ใน error metadata จึงไม่ควรใช้กับ endpoint ที่มี password, token หรือข้อมูลส่วนบุคคล (PII) โดยไม่ sanitize ก่อน
- **กำหนด `oops.StackTraceMaxDepth` ให้เหมาะสม**: ค่าเริ่มต้นอยู่ที่ `10` เฟรม หากระบบมี call stack ลึกมากหรืออยากลดขนาด log payload สามารถปรับลดหรือเพิ่มตามความเหมาะสมได้

## สรุป

`samber/oops` เป็นตัวเลือกที่ลงตัวมากสำหรับทีมที่ต้องการอัปเกรดการจัดการ error ในภาษา Go จาก string ธรรมดาให้เป็น **Structured Error** เต็มรูปแบบ โดยไม่สูญเสียความเข้ากันได้กับ `errors.Is` / `errors.As` และ `log/slog` มีครบทั้ง domain grouping, error code, user/tenant metadata, public message แยกจาก dev hint, panic recovery และ stacktrace ใน package เดียว

## Reference

- [github.com/samber/oops](https://github.com/samber/oops)
- [pkg.go.dev/github.com/samber/oops](https://pkg.go.dev/github.com/samber/oops)
