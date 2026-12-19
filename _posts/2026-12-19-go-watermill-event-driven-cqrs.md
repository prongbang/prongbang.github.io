---
layout: post
title: "[Golang] สร้างระบบ Event-Driven และ CQRS ใน Go ด้วย ThreeDotsLabs/watermill"
short_description: "แนะนำ ThreeDotsLabs/watermill ไลบรารีสำหรับสร้างระบบ Event-Driven, Message Router, Retry/PoisonQueue Middleware และ CQRS ในภาษา Go ที่สลับ Broker ได้อย่างอิสระตั้งแต่ GoChannel จนถึง Kafka, NATS และ SQL"
date: 2026-12-19 20:20:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/27.png
author: "Devไปวันๆ"
---

เวลาพัฒนาระบบ Microservices หรือ Modular Monolith ในภาษา Go แล้วต้องการสื่อสารแบบ Asynchronous ผ่าน Event หรือ Message Queue ปัญหาที่เจอบ่อยคือโค้ดธุรกิจมักไปผูกติดกับ SDK ของ Message Broker ตัวใดตัวหนึ่งโดยตรง (เช่น Kafka, RabbitMQ หรือ NATS) แถมยังต้องเขียน logic ซ้ำ ๆ อย่างการทำ Retry, Exponential Backoff, Panic Recovery, Dead-Letter Queue (DLQ) และการไล่ `CorrelationID` เองทุก service

**`Watermill`** (`ThreeDotsLabs/watermill`) เป็นไลบรารีภาษา Go ที่ออกแบบมาเพื่อแก้ปัญหานี้โดยเฉพาะ แนวคิดของมันคล้ายกับ "HTTP Router แต่สำหรับ Message" ที่ช่วยแยกโค้ดธุรกิจออกจากตัว Transport/Broker พร้อมให้ Middleware และเครื่องมือทำ CQRS ที่พร้อมใช้งานจริงใน production

Repository: [github.com/ThreeDotsLabs/watermill](https://github.com/ThreeDotsLabs/watermill)

## ThreeDotsLabs/watermill คืออะไร และมีจุดเด่นอะไรบ้าง

`Watermill` วางสถาปัตยกรรมเป็นเลเยอร์ที่เรียบง่ายแต่ยืดหยุ่นสูง ทำให้เปลี่ยนระบบรับส่งข้อความจาก In-Memory (`GoChannel`) ไปเป็น Broker ระดับ production ได้โดยแทบไม่ต้องแก้ handler:

- **Unified `Publisher` / `Subscriber` Interface**: นิยามการส่งและรับข้อความผ่าน interface กลางเดียวกัน ทำให้สลับใช้ได้ทั้ง `GoChannel` (in-memory), Kafka (`watermill-kafka`), NATS/JetStream (`watermill-nats`), AMQP/RabbitMQ (`watermill-amqp`), Redis Stream (`watermill-redisstream`), Google Cloud Pub/Sub และ SQL/PostgreSQL (`watermill-sql`) สำหรับทำ Transactional Outbox
- **Message Router แบบเดียวกับ HTTP Router**: กำหนดเส้นทาง `Subscribe Topic -> Handler -> Publish Topic` พร้อมจัดการ `Ack()` / `Nack()` และปิดระบบอย่างปลอดภัย (Graceful Shutdown) ในตัว
- **Production Middlewares พร้อมใช้**: มี `CorrelationID`, `Retry` (รองรับ Exponential Backoff), `PoisonQueue` (Dead-Letter Queue), `Recoverer` (ดัก panic ไม่ให้ worker ตาย), `Timeout` และ `Throttle`
- **Builtin `slog` Integration**: รองรับ `watermill.NewSlogLogger(...)` เพื่อเชื่อมกับ `log/slog` ใน Go standard library ได้ทันที
- **CQRS Package ในตัว (`components/cqrs`)**: ช่วยแยก Command และ Event ออกจากกันด้วย `CommandBus`, `CommandProcessor`, `EventBus` และ `EventProcessor` แบบ Type-Safe ผ่าน Go Generics

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`** และ **`github.com/ThreeDotsLabs/watermill v1.5.3`**

สร้างโปรเจคและติดตั้งไลบรารีด้วยคำสั่ง:

{% highlight shell %}
mkdir watermilldemo && cd watermilldemo
go mod init watermilldemo
go get github.com/ThreeDotsLabs/watermill@latest
{% endhighlight %}

ไฟล์ `go.mod` ที่ได้:

{% highlight text %}
module watermilldemo

go 1.26.4

require github.com/ThreeDotsLabs/watermill v1.5.3
{% endhighlight %}

## ออกแบบ Message Router พร้อม Retry, Recoverer และ PoisonQueue

จุดที่ทำให้โค้ด Event-Driven ทนทานต่อความผิดพลาดคือการเรียงลำดับ Middleware ให้ถูกต้อง ใน Watermill **Middleware ที่ใส่ไว้ลำดับแรกจะหุ้มอยู่ด้านนอกสุด**:

1. `middleware.CorrelationID` — คัดลอกหรือสร้าง `correlation_id` ให้ message ขาออกอัตโนมัติเพื่อให้ trace ข้าม service ได้
2. `middleware.PoisonQueue` — ดักจับ error ที่หลุดมาจากชั้นใน แล้วส่ง message ที่ประมวลผลไม่สำเร็จไปยัง Dead-Letter Topic (`orders.dead_letter`) พร้อมแนบสาเหตุไว้ใน metadata และส่ง Ack เพื่อไม่ให้ consumer วนลูปติดค้าง
3. `middleware.Retry` — ลองรัน handler ซ้ำตามจำนวนครั้งและช่วงเวลา (Exponential Backoff) เมื่อเจอ transient error เช่น network สะดุดชั่วคราว
4. `middleware.Recoverer` — แปลง `panic` ที่อาจเกิดขึ้นใน handler ให้กลายเป็น `error` ธรรมดาเพื่อให้ `Retry` และ `PoisonQueue` รับช่วงต่อได้

สร้างไฟล์ `main.go` สำหรับโครงสร้าง Message Router และ Pub/Sub ผ่าน `gochannel`:

{% highlight go %}
package main

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"log/slog"
	"sync/atomic"
	"time"

	"github.com/ThreeDotsLabs/watermill"
	"github.com/ThreeDotsLabs/watermill/components/cqrs"
	"github.com/ThreeDotsLabs/watermill/message"
	"github.com/ThreeDotsLabs/watermill/message/router/middleware"
	"github.com/ThreeDotsLabs/watermill/pubsub/gochannel"
)

type OrderCreated struct {
	OrderID string `json:"order_id"`
	Amount  int    `json:"amount"`
}

type OrderProcessed struct {
	OrderID string `json:"order_id"`
	Status  string `json:"status"`
}

func NewOrderRouter(
	pubSub *gochannel.GoChannel,
	logger watermill.LoggerAdapter,
	processFn func(OrderCreated) error,
) (*message.Router, error) {
	router, err := message.NewRouter(message.RouterConfig{}, logger)
	if err != nil {
		return nil, err
	}

	poisonMiddleware, err := middleware.PoisonQueue(pubSub, "orders.dead_letter")
	if err != nil {
		return nil, err
	}

	router.AddMiddleware(
		middleware.CorrelationID,
		poisonMiddleware,
		middleware.Retry{
			MaxRetries:      2,
			InitialInterval: 10 * time.Millisecond,
			Multiplier:      2.0,
			Logger:          logger,
		}.Middleware,
		middleware.Recoverer,
	)

	router.AddHandler(
		"order_processor",
		"orders.created",
		pubSub,
		"orders.processed",
		pubSub,
		func(msg *message.Message) ([]*message.Message, error) {
			var evt OrderCreated
			if err := json.Unmarshal(msg.Payload, &evt); err != nil {
				return nil, err
			}
			if err := processFn(evt); err != nil {
				return nil, err
			}

			outPayload, err := json.Marshal(OrderProcessed{
				OrderID: evt.OrderID,
				Status:  "CONFIRMED",
			})
			if err != nil {
				return nil, err
			}

			outMsg := message.NewMessage(watermill.NewUUID(), outPayload)
			return message.Messages{outMsg}, nil
		},
	)

	return router, nil
}
{% endhighlight %}

## สร้างระบบ CQRS ด้วย `CommandBus` และ `EventProcessor`

นอกจาก `Router` ระดับล่างแล้ว Watermill ยังมีแพ็กเกจ `components/cqrs` ที่ช่วยให้เราเขียน handler ด้วย Go struct ตรง ๆ โดยไม่ต้องจัดการ `json.Marshal` / `json.Unmarshal` เองซ้ำ ๆ ในทุก handler

ในตัวอย่างด้านล่าง เมื่อส่งคำสั่ง `PlaceOrder` ผ่าน `CommandBus` ตัว `PlaceOrderHandler` จะตรวจสอบเงื่อนไขแล้วกระจาย Event `OrderPlaced` ผ่าน `EventBus` ไปยัง `ReserveInventoryHandler` และ `SendNotificationHandler` แบบ fan-out อัตโนมัติ:

{% highlight go %}
type PlaceOrder struct {
	OrderID string `json:"order_id"`
	UserID  string `json:"user_id"`
	Total   int    `json:"total"`
}

type OrderPlaced struct {
	OrderID string `json:"order_id"`
	UserID  string `json:"user_id"`
	Total   int    `json:"total"`
}

func NewCQRSOrderSystem(
	pubSub *gochannel.GoChannel,
	logger watermill.LoggerAdapter,
	onInventory func(OrderPlaced),
	onNotify func(OrderPlaced),
) (*message.Router, *cqrs.CommandBus, error) {
	router, err := message.NewRouter(message.RouterConfig{}, logger)
	if err != nil {
		return nil, nil, err
	}

	router.AddMiddleware(middleware.CorrelationID, middleware.Recoverer)

	marshaler := cqrs.JSONMarshaler{
		GenerateName: cqrs.StructName,
	}

	commandBus, err := cqrs.NewCommandBusWithConfig(pubSub, cqrs.CommandBusConfig{
		GeneratePublishTopic: func(params cqrs.CommandBusGeneratePublishTopicParams) (string, error) {
			return "commands." + params.CommandName, nil
		},
		Marshaler: marshaler,
		Logger:    logger,
	})
	if err != nil {
		return nil, nil, err
	}

	eventBus, err := cqrs.NewEventBusWithConfig(pubSub, cqrs.EventBusConfig{
		GeneratePublishTopic: func(params cqrs.GenerateEventPublishTopicParams) (string, error) {
			return "events." + params.EventName, nil
		},
		Marshaler: marshaler,
		Logger:    logger,
	})
	if err != nil {
		return nil, nil, err
	}

	commandProcessor, err := cqrs.NewCommandProcessorWithConfig(router, cqrs.CommandProcessorConfig{
		GenerateSubscribeTopic: func(params cqrs.CommandProcessorGenerateSubscribeTopicParams) (string, error) {
			return "commands." + params.CommandName, nil
		},
		SubscriberConstructor: func(params cqrs.CommandProcessorSubscriberConstructorParams) (message.Subscriber, error) {
			return pubSub, nil
		},
		Marshaler: marshaler,
		Logger:    logger,
	})
	if err != nil {
		return nil, nil, err
	}

	err = commandProcessor.AddHandlers(
		cqrs.NewCommandHandler("PlaceOrderHandler", func(ctx context.Context, cmd *PlaceOrder) error {
			if cmd.Total <= 0 {
				return errors.New("order total must be positive")
			}
			return eventBus.Publish(ctx, &OrderPlaced{
				OrderID: cmd.OrderID,
				UserID:  cmd.UserID,
				Total:   cmd.Total,
			})
		}),
	)
	if err != nil {
		return nil, nil, err
	}

	eventProcessor, err := cqrs.NewEventProcessorWithConfig(router, cqrs.EventProcessorConfig{
		GenerateSubscribeTopic: func(params cqrs.EventProcessorGenerateSubscribeTopicParams) (string, error) {
			return "events." + params.EventName, nil
		},
		SubscriberConstructor: func(params cqrs.EventProcessorSubscriberConstructorParams) (message.Subscriber, error) {
			return pubSub, nil
		},
		Marshaler: marshaler,
		Logger:    logger,
	})
	if err != nil {
		return nil, nil, err
	}

	err = eventProcessor.AddHandlers(
		cqrs.NewEventHandler("ReserveInventoryHandler", func(ctx context.Context, evt *OrderPlaced) error {
			onInventory(*evt)
			return nil
		}),
		cqrs.NewEventHandler("SendNotificationHandler", func(ctx context.Context, evt *OrderPlaced) error {
			onNotify(*evt)
			return nil
		}),
	)
	if err != nil {
		return nil, nil, err
	}

	return router, commandBus, nil
}
{% endhighlight %}

## ทดลองรันตัวอย่าง `main()`

เพิ่มฟังก์ชัน `main()` ใน `main.go` เพื่อจำลองการส่ง message ที่มี `CorrelationID` และเกิด error ในครั้งแรก ก่อนจะ retry สำเร็จในครั้งที่ 2:

{% highlight go %}
func main() {
	logger := watermill.NewSlogLogger(slog.Default())
	pubSub := gochannel.NewGoChannel(gochannel.Config{
		OutputChannelBuffer: 16,
		Persistent:          true,
	}, logger)

	var attempts atomic.Int32
	router, err := NewOrderRouter(pubSub, logger, func(evt OrderCreated) error {
		n := attempts.Add(1)
		if n < 2 {
			return errors.New("temporary payment timeout")
		}
		fmt.Printf("Processed order %s (amount=%d) on attempt %d\n", evt.OrderID, evt.Amount, n)
		return nil
	})
	if err != nil {
		panic(err)
	}

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	go func() {
		if err := router.Run(ctx); err != nil {
			panic(err)
		}
	}()
	<-router.Running()

	processedCh, err := pubSub.Subscribe(ctx, "orders.processed")
	if err != nil {
		panic(err)
	}

	payload, _ := json.Marshal(OrderCreated{OrderID: "ORD-101", Amount: 1500})
	msg := message.NewMessage(watermill.NewUUID(), payload)
	middleware.SetCorrelationID("req-trace-001", msg)

	if err := pubSub.Publish("orders.created", msg); err != nil {
		panic(err)
	}

	out := <-processedCh
	out.Ack()
	fmt.Printf("Received processed event: %s | correlation_id=%s\n",
		string(out.Payload), middleware.MessageCorrelationID(out))
}
{% endhighlight %}

ผลลัพธ์เมื่อรันด้วย `go run .`:

{% highlight text %}
2026/12/19 20:17:31 INFO Adding handler handler_name=order_processor topic=orders.created
2026/12/19 20:17:31 INFO Running router handlers count=1
2026/12/19 20:17:31 INFO Starting handler subscriber_name=order_processor topic=orders.created
2026/12/19 20:17:31 ERROR Error occurred, retrying retry_no=1 max_retries=2 wait_time=10ms error="temporary payment timeout"
Processed order ORD-101 (amount=1500) on attempt 2
Received processed event: {"order_id":"ORD-101","status":"CONFIRMED"} | correlation_id=req-trace-001
{% endhighlight %}

## เขียน Automated Tests ตรวจสอบ Retry, PoisonQueue และ CQRS

สร้างไฟล์ `main_test.go` เพื่อทดสอบครบทั้ง 3 พฤติกรรมสำคัญ:

1. **Retry + CorrelationID**: ล้มเหลว 2 ครั้งแรก แล้วสำเร็จในครั้งที่ 3 พร้อมตรวจว่า `correlation_id` ถูกส่งต่อไปยัง message ปลายทาง
2. **PoisonQueue (DLQ)**: เมื่อ handler ล้มเหลวถาวรครบจำนวน retry (1 รอบแรก + 2 รอบ retry = 3 ครั้ง) message จะถูกย้ายไป `orders.dead_letter` พร้อม metadata `middleware.ReasonForPoisonedKey`
3. **CQRS Fan-Out**: ส่ง `PlaceOrder` 1 ครั้งแล้ว `ReserveInventoryHandler` กับ `SendNotificationHandler` ได้รับ `OrderPlaced` ครบทั้งคู่

{% highlight go %}
package main

import (
	"context"
	"encoding/json"
	"errors"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"github.com/ThreeDotsLabs/watermill"
	"github.com/ThreeDotsLabs/watermill/message"
	"github.com/ThreeDotsLabs/watermill/message/router/middleware"
	"github.com/ThreeDotsLabs/watermill/pubsub/gochannel"
)

func TestOrderRouter_RetryThenSucceedAndPreserveCorrelationID(t *testing.T) {
	logger := watermill.NopLogger{}
	pubSub := gochannel.NewGoChannel(gochannel.Config{
		OutputChannelBuffer: 16,
		Persistent:          true,
	}, logger)

	var attempts atomic.Int32
	router, err := NewOrderRouter(pubSub, logger, func(evt OrderCreated) error {
		if attempts.Add(1) < 3 {
			return errors.New("transient error")
		}
		return nil
	})
	if err != nil {
		t.Fatalf("NewOrderRouter: %v", err)
	}

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	go func() {
		_ = router.Run(ctx)
	}()
	<-router.Running()

	processedCh, err := pubSub.Subscribe(ctx, "orders.processed")
	if err != nil {
		t.Fatalf("Subscribe: %v", err)
	}

	payload, _ := json.Marshal(OrderCreated{OrderID: "ORD-202", Amount: 990})
	msg := message.NewMessage(watermill.NewUUID(), payload)
	middleware.SetCorrelationID("corr-xyz-99", msg)

	if err := pubSub.Publish("orders.created", msg); err != nil {
		t.Fatalf("Publish: %v", err)
	}

	select {
	case out := <-processedCh:
		out.Ack()
		if got := middleware.MessageCorrelationID(out); got != "corr-xyz-99" {
			t.Fatalf("expected correlation id corr-xyz-99, got %q", got)
		}
		if attempts.Load() != 3 {
			t.Fatalf("expected 3 attempts, got %d", attempts.Load())
		}
	case <-ctx.Done():
		t.Fatal("timed out waiting for processed message")
	}
}

func TestOrderRouter_PoisonQueueOnPermanentFailure(t *testing.T) {
	logger := watermill.NopLogger{}
	pubSub := gochannel.NewGoChannel(gochannel.Config{
		OutputChannelBuffer: 16,
		Persistent:          true,
	}, logger)

	var attempts atomic.Int32
	router, err := NewOrderRouter(pubSub, logger, func(evt OrderCreated) error {
		attempts.Add(1)
		return errors.New("card declined permanently")
	})
	if err != nil {
		t.Fatalf("NewOrderRouter: %v", err)
	}

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	go func() {
		_ = router.Run(ctx)
	}()
	<-router.Running()

	dlqCh, err := pubSub.Subscribe(ctx, "orders.dead_letter")
	if err != nil {
		t.Fatalf("Subscribe DLQ: %v", err)
	}

	payload, _ := json.Marshal(OrderCreated{OrderID: "ORD-FAIL", Amount: 500})
	msg := message.NewMessage(watermill.NewUUID(), payload)

	if err := pubSub.Publish("orders.created", msg); err != nil {
		t.Fatalf("Publish: %v", err)
	}

	select {
	case deadMsg := <-dlqCh:
		deadMsg.Ack()
		// 1 initial attempt + 2 retries = 3 attempts total
		if attempts.Load() != 3 {
			t.Fatalf("expected 3 attempts before DLQ, got %d", attempts.Load())
		}
		reason := deadMsg.Metadata.Get(middleware.ReasonForPoisonedKey)
		if reason == "" {
			t.Fatal("expected poison reason metadata to be populated")
		}
	case <-ctx.Done():
		t.Fatal("timed out waiting for dead-letter message")
	}
}

func TestCQRS_CommandToMultipleEventHandlers(t *testing.T) {
	logger := watermill.NopLogger{}
	pubSub := gochannel.NewGoChannel(gochannel.Config{
		OutputChannelBuffer: 16,
		Persistent:          true,
	}, logger)

	var wg sync.WaitGroup
	wg.Add(2)

	var mu sync.Mutex
	var results []string

	router, commandBus, err := NewCQRSOrderSystem(
		pubSub,
		logger,
		func(evt OrderPlaced) {
			mu.Lock()
			results = append(results, "inventory:"+evt.OrderID)
			mu.Unlock()
			wg.Done()
		},
		func(evt OrderPlaced) {
			mu.Lock()
			results = append(results, "notify:"+evt.OrderID)
			mu.Unlock()
			wg.Done()
		},
	)
	if err != nil {
		t.Fatalf("NewCQRSOrderSystem: %v", err)
	}

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	go func() {
		_ = router.Run(ctx)
	}()
	<-router.Running()

	if err := commandBus.Send(ctx, &PlaceOrder{
		OrderID: "ORD-CQRS-1",
		UserID:  "USR-77",
		Total:   2500,
	}); err != nil {
		t.Fatalf("commandBus.Send: %v", err)
	}

	done := make(chan struct{})
	go func() {
		wg.Wait()
		close(done)
	}()

	select {
	case <-done:
		if len(results) != 2 {
			t.Fatalf("expected 2 event handler results, got %v", results)
		}
	case <-ctx.Done():
		t.Fatal("timed out waiting for CQRS event handlers")
	}
}
{% endhighlight %}

รันทดสอบด้วย `go test -v ./...`:

{% highlight text %}
=== RUN   TestOrderRouter_RetryThenSucceedAndPreserveCorrelationID
--- PASS: TestOrderRouter_RetryThenSucceedAndPreserveCorrelationID (0.02s)
=== RUN   TestOrderRouter_PoisonQueueOnPermanentFailure
--- PASS: TestOrderRouter_PoisonQueueOnPermanentFailure (0.02s)
=== RUN   TestCQRS_CommandToMultipleEventHandlers
--- PASS: TestCQRS_CommandToMultipleEventHandlers (0.00s)
PASS
ok  	watermilldemo	0.478s
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้จริง

- **เรียงลำดับ Middleware ให้ถูกชั้น**: ควรวาง `PoisonQueue` ไว้นอก `Retry` และวาง `Recoverer` ไว้ใน `Retry` เพื่อให้ handler ที่ panic หรือ fail ชั่วคราวได้โอกาส retry จนครบก่อนจะถูกส่งไป Dead-Letter Queue
- **ตั้งค่า `Persistent: true` เฉพาะตอนเทสกับ `GoChannel`**: `GoChannel` เหมาะสำหรับ local development และ integration test ภายในโปรเซสเดียว แต่ใน production ที่รันหลาย instance หรือห้ามทำข้อความหายเมื่อ restart ควรเปลี่ยนไปใช้ Kafka, NATS JetStream, RabbitMQ หรือ `watermill-sql` ร่วมกับ Outbox Pattern
- **Idempotency ใน Handler**: ระบบ message broker ส่วนใหญ่ให้ guarantee แบบ *at-least-once delivery* จึงควรออกแบบให้ handler ทำงานซ้ำได้อย่างปลอดภัย (เช่น ตรวจ `msg.UUID` หรือใช้ database unique constraint)

## สรุป

`ThreeDotsLabs/watermill` เป็นไลบรารีที่ช่วยให้การทำระบบ Event-Driven และ CQRS ใน Go สะอาดและดูแลรักษาง่ายขึ้นมาก เพราะเราเขียน business handler เพียงชุดเดียวแต่ได้ครบทั้ง Routing, Retry, Dead-Letter Queue, Correlation Tracing และสลับ Message Broker ได้ตามขนาดของระบบตั้งแต่ระดับโปรโตไทป์ไปจนถึง distributed production ครับ
