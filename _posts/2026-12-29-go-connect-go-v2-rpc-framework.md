---
layout: post
title: "[Golang] เจาะลึก connect-go v2 สร้าง Connect, gRPC และ WebSocket RPC แบบไร้ Generic Wrapper พร้อม In-Process Testing"
short_description: "เจาะลึก connectrpc.com/connect/v2 (v2.2.0) เฟรมเวิร์ก RPC สำหรับภาษา Go ที่ยกเครื่องใหม่ใน v2: ตัด Generic Request/Response Wrapper ออก, แยก Transport ออกจาก net/http (connecthttp, connectinprocess, WebSocket Bidi-Streaming), ย้าย Metadata ไปไว้ใน CallInfo Context, Unified Interceptors และ Strict Error Masking ทดสอบจริงด้วย Go 1.26.4"
date: 2026-12-29 09:05:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/35.png
author: "Devไปวันๆ"
---

เวลาพัฒนา API แบบ Schema-first ด้วย Protocol Buffers ในภาษา Go หลายคนเลือกใช้ **`connect-go`** เพราะได้บริการที่พูดได้ทั้งโปรโตคอล **Connect** (ยิงผ่าน `curl`/JSON จากเบราว์เซอร์ได้ทันที), **gRPC** และ **gRPC-Web** บน `net/http` มาตรฐานของ Go แต่ตลอด 4 ปีของการใช้งาน v1 มีข้อจำกัดหลายอย่างที่แก้ไม่ได้โดยไม่เปลี่ยน Public API ทั้งการใช้ Generic Wrapper (`*connect.Request[T]` / `*connect.Response[T]`) ที่ทำให้โค้ดเทอะทะและขนาด Binary โต, การผูก Core แน่นกับ `net/http` จนเขียนเทสต์แบบไม่เปิด Socket ไม่ได้ ไปจนถึง Interceptor ที่รันหลัง Unmarshal ทำให้ทำ Auth ก่อนถอดรหัส Payload ไม่ได้

**`connect-go v2`** (`connectrpc.com/connect/v2`) คือการยกเครื่องใหญ่ครั้งสำคัญของโปรเจค [connectrpc/connect-go](https://github.com/connectrpc/connect-go) (Apache-2.0 License) ที่ยังคง Wire Format เดิม 100% คุยข้ามกับ v1 และ gRPC ได้ปกติ แต่ปรับ API ให้เรียบง่ายเป็นธรรมชาติแบบ Go ยุคใหม่ แยก Transport ออกเป็น Interface ชัดเจน รองรับทั้ง `connecthttp` (รวมถึง **WebSocket** สำหรับ Client/Bidi Streaming บน HTTP/1.1) และ **`connectinprocess`** สำหรับยิงเทสต์ใน Process เดียวกันโดยไม่ต้องผ่าน Network

Repository: [github.com/connectrpc/connect-go](https://github.com/connectrpc/connect-go) | Docs: [connectrpc.com](https://connectrpc.com/) | GoDoc: [pkg.go.dev/connectrpc.com/connect/v2](https://pkg.go.dev/connectrpc.com/connect/v2)

## `connect-go v2` คืออะไร และต่างจาก v1 อย่างไร

ใน v2 ทีม Connect ลด Top-level Exports ในแพ็กเกจหลักเหลือเพียง ~25 ตัว (จาก ~180 ตัวใน v1) และแยกความรับผิดชอบออกเป็น Package ย่อยชัดเจน ได้แก่ `connect` (Core), `connecthttp` (`net/http`), `connectproto` (Binary/JSON Codecs), `connectgzip` (gzip) และ `connectinprocess` (In-Memory Transport):

| ความสามารถ | `connect-go v1` | `connect-go v2` (`v2.2.0`) |
| --- | --- | --- |
| **Handler & Client Signature** | ห่อด้วย `*connect.Request[T]` และ `*connect.Response[T]` ทุกเมธอด | รับส่ง Protobuf ตรง ๆ `(ctx, *Req) (*Res, error)` ลด Boilerplate และลดขนาด Binary (~10% ในเคส Buf CLI) |
| **Core & Transport** | Core ผูกกับ `net/http` โดยตรง | Core ไร้ `net/http` แยกผ่าน `connect.Transport` (`connecthttp`, `connectinprocess` หรือ Custom Transport) |
| **In-Process Testing** | ต้องเปิด `httptest.Server` ผ่าน Loopback HTTP | มี **`connectinprocess.New(server)`** เรียกเข้า `connect.Server` ตรง ๆ ไร้ Socket และ Serialize |
| **Streaming & WebSocket** | Stream เป็น Concrete Struct ที่ Mock ยาก และไม่มี WebSocket ในตัว | `ClientStream` / `ServerStream` เป็น Interface และ `connecthttp.WithWebSocket()` รองรับ Bidi/Client Streaming บน HTTP/1.1 |
| **Interceptors** | แยก `WrapUnary` / `WrapStreamingClient` / `WrapStreamingHandler` | เหลือแค่ **`ClientInterceptor`** และ **`ServerInterceptor`** ครอบทั้ง Call ก่อน Unmarshal/Decompress |
| **Metadata & Stats** | อยู่ใน Wrapper `Request[T]` / `Response[T]` | ย้ายเข้า **`connect.CallInfo`** บน `context.Context` พร้อม `SendStats` / `ReceiveStats` |
| **Error Masking** | Error ทั่วไปอาจหลุดข้อความออกไปได้ ต้องคอยเช็คเอง | ส่งออกเฉพาะ `*connect.Error` จาก `NewError`/`Errorf` ส่วน Error อื่นถูก Mask เป็น `CodeUnknown` อัตโนมัติ |

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างและ Unit Test ทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`**, **`connectrpc.com/connect/v2 v2.2.0`**, **`google.golang.org/protobuf v1.36.12`** และ **`github.com/coder/websocket v1.8.15`** ผ่าน `protoc`, `go vet ./...` และ `go test -v -race ./...`

เริ่มต้นสร้างโปรเจคและติดตั้ง Dependencies รวมถึงตัว Generator `protoc-gen-connect-go` เวอร์ชัน v2 (สามารถใช้ `go get -tool` ของ Go 1.24+ หรือ `go install` ก็ได้):

{% highlight shell %}
mkdir connect_v2_demo && cd connect_v2_demo
go mod init demo
go get connectrpc.com/connect/v2@v2.2.0
go get google.golang.org/protobuf@latest
go get -tool connectrpc.com/connect/v2/cmd/protoc-gen-connect-go@v2.2.0
{% endhighlight %}

> **ข้อควรทราบ:** โมดูลใช้ Path `/v2` (`connectrpc.com/connect/v2`) ตามระบบ Semantic Import Versioning ของ Go จึงสามารถ Import คู่กับ `connect-go` v1 ในโปรเจคเดียวกันระหว่างทยอย Migrate ได้โดยไม่ชนกัน

## 1. ออกแบบ Protobuf Schema และ Generate โค้ดแบบไร้ Generic Wrapper

ในตัวอย่างนี้เราจะสร้างบริการ **`OrderService`** (`proto/order/v1/order.proto`) ที่ครอบคลุมทั้ง 3 รูปแบบการทำงาน: Unary (`CreateOrder`), Server Streaming (`WatchOrder`) และ Bidirectional Streaming (`SupportChat`):

{% highlight protobuf %}
syntax = "proto3";

package order.v1;

option go_package = "demo/gen/order/v1;orderv1";

message CreateOrderRequest {
  string item_id = 1;
  int32 quantity = 2;
}

message CreateOrderResponse {
  string order_id = 1;
  string status = 2;
}

message WatchOrderRequest {
  string order_id = 1;
}

message WatchOrderResponse {
  string order_id = 1;
  string status = 2;
  int32 step = 3;
}

message SupportMessage {
  string sender = 1;
  string text = 2;
}

service OrderService {
  rpc CreateOrder(CreateOrderRequest) returns (CreateOrderResponse);
  rpc WatchOrder(WatchOrderRequest) returns (stream WatchOrderResponse);
  rpc SupportChat(stream SupportMessage) returns (stream SupportMessage);
}
{% endhighlight %}

สั่ง Build `protoc-gen-connect-go` จาก Tool Dependency แล้วรัน `protoc` เพื่อสร้างไฟล์ `order.pb.go` และ `order.connect.go`:

{% highlight shell %}
mkdir -p gen bin
go build -o bin/protoc-gen-connect-go connectrpc.com/connect/v2/cmd/protoc-gen-connect-go
PATH="$PWD/bin:$PATH" protoc -I proto \
  --go_out=gen --go_opt=paths=source_relative \
  --connect-go_out=gen --connect-go_opt=paths=source_relative \
  proto/order/v1/order.proto
{% endhighlight %}

เมื่อเปิดดูไฟล์ `gen/order/v1/orderv1connect/order.connect.go` จะเห็น Signature ที่สะอาดขึ้นอย่างชัดเจน:
- **Unary**: `CreateOrder(context.Context, *v1.CreateOrderRequest) (*v1.CreateOrderResponse, error)` (ไม่มี `connect.Request[T]` / `connect.Response[T]` อีกต่อไป)
- **Streaming**: สร้าง Named Wrapper เช่น `OrderServiceWatchOrderServerStream` และ `OrderServiceSupportChatServerStream` ที่เปิดเฉพาะเมธอดที่ถูกทิศทาง (เช่น Server-Stream เปิดให้เรียก `Send` และ `SendHeaders` แต่ไม่มี `Receive`)
- **Registration**: สร้างฟังก์ชัน `RegisterOrderServiceHandler(server *connect.Server, svc OrderServiceHandler)` เพื่อนำ Service ไปลงทะเบียนบน `*connect.Server`

## 2. สร้าง Handler, Metadata (`CallInfo`) และ Safe Error Masking

ใน `connect-go v2` เรื่องของ Metadata (Request/Response Headers และ Trailers) ถูกย้ายเข้า **`connect.CallInfo`** บน `context.Context` โดยแยก Context Key ระหว่างฝั่ง Client และฝั่ง Server ออกจากกันอย่างเด็ดขาด (ป้องกันกรณี Handler ยิง Outbound RPC แล้วเผลอส่ง Inbound Header หลุดออกไป)

ส่วนการจัดการ Error ก็ปลอดภัยขึ้นมาก:
1. **`connect.NewError` / `connect.Errorf`**: ข้อความจะถูกส่งออกไปให้ Client เห็นตาม Code ที่ระบุ
2. **`.WithCause(err)`**: แนบ Error ต้นเหตุไว้ตรวจฝั่ง Server (`errors.Is`/`errors.As`) โดย **ไม่ Serialize ขึ้น Wire** ไปหา Client
3. **Bare `error` (เช่น `errDBConnectionLost`)**: ถ้าเผลอคืน Error ทั่วไปที่ไม่ใช่ `*connect.Error` ตัว Transport จะ Mask ให้เหลือแค่ `CodeUnknown` โดยไม่มีข้อความหลุดออกไป

มาดูโค้ด `OrderServer` ที่รวมทั้ง Unary, Server-Stream, Bidi-Stream, `CallInfo` และ Error Masking ในไฟล์ `server.go`:

{% highlight go %}
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"net/http"

	"connectrpc.com/connect/v2"
	"connectrpc.com/connect/v2/connecthttp"
	orderv1 "demo/gen/order/v1"
	"demo/gen/order/v1/orderv1connect"
)

var errDBConnectionLost = errors.New("postgres://admin:secret@10.0.0.12:5432 connection refused")

type OrderServer struct {
	orderv1connect.UnimplementedOrderServiceHandler
}

func (s *OrderServer) CreateOrder(
	ctx context.Context,
	req *orderv1.CreateOrderRequest,
) (*orderv1.CreateOrderResponse, error) {
	if req.GetQuantity() <= 0 {
		return nil, connect.Errorf(
			connect.CodeInvalidArgument,
			"quantity must be positive, got %d",
			req.GetQuantity(),
		)
	}
	if req.GetItemId() == "db-fail" {
		// Client เห็นเพียง "temporary order persistence failure" แต่ Cause เก็บไว้ดูฝั่ง Server เท่านั้น
		return nil, connect.NewError(
			connect.CodeInternal,
			"temporary order persistence failure",
		).WithCause(errDBConnectionLost)
	}
	if req.GetItemId() == "raw-fail" {
		// Bare error: connect-go v2 จะ Mask ข้อความทิ้งทั้งหมดและส่งแค่ CodeUnknown
		return nil, errDBConnectionLost
	}

	if info, ok := connect.CallInfoForServerContext(ctx); ok {
		reqID := info.RequestHeader().Get("X-Request-Id")
		info.ResponseHeader().Set("X-Trace-Id", "trace-"+reqID)
		info.ResponseTrailer().Set("X-Audit-Status", "accepted")
	}

	return &orderv1.CreateOrderResponse{
		OrderId: fmt.Sprintf("ord-%s-%d", req.GetItemId(), req.GetQuantity()),
		Status:  "CONFIRMED",
	}, nil
}

func (s *OrderServer) WatchOrder(
	ctx context.Context,
	req *orderv1.WatchOrderRequest,
	stream orderv1connect.OrderServiceWatchOrderServerStream,
) error {
	statuses := []string{"PAID", "PACKING", "SHIPPED"}
	for i, st := range statuses {
		if err := ctx.Err(); err != nil {
			return err
		}
		if err := stream.Send(&orderv1.WatchOrderResponse{
			OrderId: req.GetOrderId(),
			Status:  st,
			Step:    int32(i + 1),
		}); err != nil {
			return err
		}
	}
	return nil
}

func (s *OrderServer) SupportChat(
	ctx context.Context,
	stream orderv1connect.OrderServiceSupportChatServerStream,
) error {
	for {
		msg, err := stream.Receive()
		if errors.Is(err, io.EOF) {
			return nil
		}
		if err != nil {
			return err
		}
		if err := stream.Send(&orderv1.SupportMessage{
			Sender: "bot",
			Text:   "ack: " + msg.GetText(),
		}); err != nil {
			return err
		}
	}
}
{% endhighlight %}

## 3. Unified Interceptors ที่ทำงานทั้ง Unary และ Streaming ก่อน Unmarshal

ปัญหาใหญ่ใน v1 คือ `UnaryFunc` รับ Message ที่ถอดรหัสแล้ว ทำให้ Interceptor เช็ค Auth ก่อน Decompress/Unmarshal Payload ไม่ได้ ใน v2 จึงเปลี่ยนมาใช้ Function Type สองตัวที่ครอบทั้ง Unary และ Streaming เหมือนกัน:

- `connect.ServerInterceptor`: `func(next connect.ServerFunc) connect.ServerFunc`
- `connect.ClientInterceptor`: `func(next connect.ClientFunc) connect.ClientFunc`

เพิ่ม Interceptor 3 ตัวต่อใน `server.go` สำหรับตรวจ Bearer Token, Panic Recovery และฝั่ง Client ที่แนบ Token ให้อัตโนมัติ:

{% highlight go %}
func AuthServerInterceptor(expectedToken string) connect.ServerInterceptor {
	return func(next connect.ServerFunc) connect.ServerFunc {
		return func(ctx context.Context, spec connect.Spec, stream connect.ServerStream) error {
			info, ok := connect.CallInfoForServerContext(ctx)
			if !ok || info.RequestHeader().Get("Authorization") != "Bearer "+expectedToken {
				return connect.NewError(connect.CodeUnauthenticated, "invalid or missing bearer token")
			}
			return next(ctx, spec, stream)
		}
	}
}

func RecoveryServerInterceptor() connect.ServerInterceptor {
	return func(next connect.ServerFunc) connect.ServerFunc {
		return func(ctx context.Context, spec connect.Spec, stream connect.ServerStream) (err error) {
			defer func() {
				if r := recover(); r != nil {
					err = connect.NewError(connect.CodeInternal, "internal server error")
				}
			}()
			return next(ctx, spec, stream)
		}
	}
}

func BearerAuthClientInterceptor(token string) connect.ClientInterceptor {
	return func(next connect.ClientFunc) connect.ClientFunc {
		return func(ctx context.Context, spec connect.Spec) (connect.ClientStream, error) {
			// สำคัญ: ตรวจ CallInfoForClientContext ก่อนเสมอ เพื่อไม่ให้ทับ CallInfo ที่ผู้เรียกสร้างไว้ล่วงหน้า
			info, ok := connect.CallInfoForClientContext(ctx)
			if !ok {
				ctx, info = connect.NewClientContext(ctx)
			}
			if info.RequestHeader().Get("Authorization") == "" {
				info.RequestHeader().Set("Authorization", "Bearer "+token)
			}
			return next(ctx, spec)
		}
	}
}
{% endhighlight %}

> **ข้อควรระวังสำหรับ `ClientInterceptor`:** อย่าเรียก `connect.NewClientContext(ctx)` ทันทีโดยไม่เช็ค `connect.CallInfoForClientContext(ctx)` ก่อน เพราะ `NewClientContext` จะสร้าง `*CallInfo` ก้อนใหม่ทับของเดิมใน Context ทำให้ผู้เรียกที่สร้าง `ctx, info := connect.NewClientContext(...)` ไว้ก่อนหน้าไม่ได้รับ `ResponseHeader()` / `ResponseTrailer()` กลับมา

## 4. Mount ขึ้น `net/http` พร้อม WebSocket และทดสอบไร้ Network ด้วย `connectinprocess`

ใน v2 เราประกอบ Server ด้วย `connect.NewServer(...)` แล้วเลือก Transport ปลายทางได้อิสระ:
- **Production / HTTP**: ใช้ `connecthttp.Mount(mux, server, ...)` ลงทะเบียน Route ลง `http.ServeMux` ร่วมกับ Route ปกติอย่าง `/healthz` ได้เลย แถมเปิด **`connecthttp.WithWebSocket()`** เพื่อให้ Client/Bidi Streaming วิ่งผ่าน WebSocket บน HTTP/1.1 ได้ด้วย (อย่าลืมระบุ Header ที่อนุญาตผ่าน `connecthttp.WithWebSocketAllowedHeaders` เพราะเบราว์เซอร์ส่ง Custom Header ตอน Handshake ไม่ได้ ตัว Transport จะส่งผ่านเฟรมแรกแทน)
- **Unit Test / Co-located Service**: ใช้ **`connectinprocess.New(server)`** ยิง RPC เข้า `*connect.Server` ใน Process เดียวกันทันทีโดยไม่เปิด Port และไม่เสียเวลาจับ Serialize HTTP

เพิ่มฟังก์ชันประกอบ Server ใน `server.go`:

{% highlight go %}
func NewOrderConnectServer(expectedToken string) *connect.Server {
	server := connect.NewServer(
		RecoveryServerInterceptor(),
		AuthServerInterceptor(expectedToken),
	)
	orderv1connect.RegisterOrderServiceHandler(server, &OrderServer{})
	return server
}

func NewOrderHTTPHandler(server *connect.Server) http.Handler {
	mux := http.NewServeMux()
	connecthttp.Mount(
		mux,
		server,
		connecthttp.WithWebSocket(),
		connecthttp.WithWebSocketAllowedHeaders("Authorization", "X-Request-Id"),
	)
	mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, _ *http.Request) {
		w.WriteHeader(http.StatusOK)
		_, _ = w.Write([]byte("ok"))
	})
	return mux
}
{% endhighlight %}

จากนั้นเขียน Unit Test ครบทุกเคสใน `server_test.go` ทั้ง In-Process (`connectinprocess`), Error Masking, Server Streaming (`io.EOF`), HTTP ProtoJSON และ WebSocket Bidi Streaming:

{% highlight go %}
package main

import (
	"context"
	"errors"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"connectrpc.com/connect/v2"
	"connectrpc.com/connect/v2/connecthttp"
	"connectrpc.com/connect/v2/connectinprocess"
	orderv1 "demo/gen/order/v1"
	"demo/gen/order/v1/orderv1connect"
)

const testToken = "dev-secret-token"

func newInProcessClient(withAuth bool) orderv1connect.OrderServiceClient {
	server := NewOrderConnectServer(testToken)
	var interceptors []connect.ClientInterceptor
	if withAuth {
		interceptors = append(interceptors, BearerAuthClientInterceptor(testToken))
	}
	client := connect.NewClient(connectinprocess.New(server), interceptors...)
	return orderv1connect.NewOrderServiceClient(client)
}

func TestInProcessUnaryAndMetadata(t *testing.T) {
	client := newInProcessClient(true)

	ctx, info := connect.NewClientContext(t.Context())
	info.RequestHeader().Set("X-Request-Id", "req-901")

	res, err := client.CreateOrder(ctx, &orderv1.CreateOrderRequest{
		ItemId:   "sku42",
		Quantity: 3,
	})
	if err != nil {
		t.Fatalf("CreateOrder failed: %v", err)
	}
	if res.GetOrderId() != "ord-sku42-3" || res.GetStatus() != "CONFIRMED" {
		t.Fatalf("unexpected response: %+v", res)
	}
	if got := info.ResponseHeader().Get("X-Trace-Id"); got != "trace-req-901" {
		t.Fatalf("X-Trace-Id = %q, want trace-req-901", got)
	}
	if got := info.ResponseTrailer().Get("X-Audit-Status"); got != "accepted" {
		t.Fatalf("X-Audit-Status = %q, want accepted", got)
	}
}

func TestAuthAndErrorMasking(t *testing.T) {
	unauthClient := newInProcessClient(false)
	_, err := unauthClient.CreateOrder(t.Context(), &orderv1.CreateOrderRequest{
		ItemId:   "sku42",
		Quantity: 1,
	})
	if connect.CodeOf(err) != connect.CodeUnauthenticated {
		t.Fatalf("code = %v, want CodeUnauthenticated", connect.CodeOf(err))
	}

	client := newInProcessClient(true)

	_, err = client.CreateOrder(t.Context(), &orderv1.CreateOrderRequest{ItemId: "sku42", Quantity: 0})
	if connect.CodeOf(err) != connect.CodeInvalidArgument {
		t.Fatalf("code = %v, want CodeInvalidArgument", connect.CodeOf(err))
	}

	_, err = client.CreateOrder(t.Context(), &orderv1.CreateOrderRequest{ItemId: "db-fail", Quantity: 1})
	if connect.CodeOf(err) != connect.CodeInternal || strings.Contains(err.Error(), "postgres://") {
		t.Fatalf("unexpected internal error leak: %v", err)
	}

	_, err = client.CreateOrder(t.Context(), &orderv1.CreateOrderRequest{ItemId: "raw-fail", Quantity: 1})
	if connect.CodeOf(err) != connect.CodeUnknown || strings.Contains(err.Error(), "postgres://") {
		t.Fatalf("unexpected raw error leak: %v", err)
	}
}

func TestInProcessServerStream(t *testing.T) {
	client := newInProcessClient(true)
	stream, err := client.WatchOrder(t.Context(), &orderv1.WatchOrderRequest{OrderId: "ord-1"})
	if err != nil {
		t.Fatalf("WatchOrder failed: %v", err)
	}
	defer stream.Close()

	var got []string
	for {
		msg, err := stream.Receive()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			t.Fatalf("Receive failed: %v", err)
		}
		got = append(got, msg.GetStatus())
	}
	if len(got) != 3 || got[0] != "PAID" || got[2] != "SHIPPED" {
		t.Fatalf("unexpected statuses: %v", got)
	}
}

func TestHTTPJSONAndWebSocketBidiStream(t *testing.T) {
	server := NewOrderConnectServer(testToken)
	ts := httptest.NewServer(NewOrderHTTPHandler(server))
	defer ts.Close()

	// 1. Plain HTTP route บน ServeMux เดียวกัน
	healthResp, err := ts.Client().Get(ts.URL + "/healthz")
	if err != nil {
		t.Fatalf("GET /healthz failed: %v", err)
	}
	healthResp.Body.Close()
	if healthResp.StatusCode != http.StatusOK {
		t.Fatalf("/healthz status = %d, want 200", healthResp.StatusCode)
	}

	// 2. Connect over HTTP (ProtoJSON) + WebSocket Bidi-Streaming
	transport := connecthttp.NewTransport(
		ts.Client(),
		ts.URL,
		connecthttp.WithProtoJSON(),
		connecthttp.WithWebSocket(),
	)
	client := orderv1connect.NewOrderServiceClient(
		connect.NewClient(transport, BearerAuthClientInterceptor(testToken)),
	)

	res, err := client.CreateOrder(t.Context(), &orderv1.CreateOrderRequest{
		ItemId:   "kbd-1",
		Quantity: 2,
	})
	if err != nil {
		t.Fatalf("HTTP CreateOrder failed: %v", err)
	}
	if res.GetOrderId() != "ord-kbd-1-2" {
		t.Fatalf("unexpected order id: %q", res.GetOrderId())
	}

	chat, err := client.SupportChat(context.Background())
	if err != nil {
		t.Fatalf("SupportChat failed: %v", err)
	}
	defer chat.Close()

	if err := chat.Send(&orderv1.SupportMessage{Sender: "user", Text: "status?"}); err != nil {
		t.Fatalf("Send failed: %v", err)
	}
	reply, err := chat.Receive()
	if err != nil {
		t.Fatalf("Receive failed: %v", err)
	}
	if reply.GetText() != "ack: status?" {
		t.Fatalf("reply = %q, want %q", reply.GetText(), "ack: status?")
	}
	if err := chat.CloseSend(); err != nil {
		t.Fatalf("CloseSend failed: %v", err)
	}
	if _, err := chat.Receive(); !errors.Is(err, io.EOF) {
		t.Fatalf("expected io.EOF after CloseSend, got %v", err)
	}
}
{% endhighlight %}

รันคำสั่ง `go mod tidy && go vet ./... && go test -v -race ./...` เพื่อตรวจสอบ Race Condition และผลเทสต์จริง:

{% highlight shell %}
=== RUN   TestInProcessUnaryAndMetadata
--- PASS: TestInProcessUnaryAndMetadata (0.00s)
=== RUN   TestAuthAndErrorMasking
--- PASS: TestAuthAndErrorMasking (0.00s)
=== RUN   TestInProcessServerStream
--- PASS: TestInProcessServerStream (0.00s)
=== RUN   TestHTTPJSONAndWebSocketBidiStream
--- PASS: TestHTTPJSONAndWebSocketBidiStream (0.00s)
PASS
ok  	demo	1.414s
{% endhighlight %}

## การ Migrate จาก v1 และสรุป

สำหรับทีมที่มีโปรเจคบน `connect-go v1` อยู่แล้ว ทีมผู้พัฒนามีเครื่องมือ **`connect-go-v2-migrate`** (`go install connectrpc.com/connect/v2/cmd/connect-go-v2-migrate@latest`) ที่ช่วยแก้ `buf.gen.yaml`, เปลี่ยน Import Path, ถอด `Request[T]`/`Response[T]` และแปลง Metadata ไปเป็น `CallInfo` แบบอัตโนมัติใน 2 Pass (Dry-run ก่อนแล้วค่อย `-w` หลัง Gen โค้ด v2 ใหม่) โดย Ecosystem หลักอย่าง `grpchealth/v2`, `grpcreflect/v2`, `validate`, `otelconnect` และ `vanguard/v2` ก็รองรับ v2 เรียบร้อยแล้ว

**สรุป:** ถ้ากำลังเริ่ม Microservice ใหม่ในภาษา Go ที่ต้องการความเรียบง่ายแบบ gRPC + JSON/HTTP ในตัวเดียว **`connect-go v2`** คุ้มค่าที่จะเลือกใช้ทันที เพราะโค้ด Handler สะอาดขึ้นชัดเจน เทสต์ไวด้วย `connectinprocess` ปลอดภัยด้วย Strict Error Masking + Pre-decode Interceptor และยังต่อยอดสู่ WebSocket หรือ Custom Transport ได้โดยไม่ต้องทิ้ง `.proto` เดิม
