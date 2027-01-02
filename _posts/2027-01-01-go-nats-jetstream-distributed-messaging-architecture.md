---
layout: post
title: "[Golang] ออกแบบระบบ Distributed Messaging ที่ทนทานด้วย NATS JetStream 2.12: Atomic Batch, Priority Groups และ Backpressure"
short_description: "เจาะลึกสถาปัตยกรรม NATS JetStream 2.12 ร่วมกับ nats.go v1.56: ป้องกัน Partial Write ด้วย Atomic Batch Publishing, Idempotent Publish ด้วย Nats-Msg-Id, คุม Backpressure ด้วย MaxAckPending และ NakWithDelay, จัดสรร Worker ข้ามโซนด้วย Priority Groups พร้อม Optimistic Locking ผ่าน JetStream KV"
date: 2027-01-01 18:00:00 +0700
categories: [golang]
tags: [golang, nats, jetstream, distributed-systems, messaging, architecture, reliability]
cover_image: /assets/images/golang/37.webp
author: "Devไปวันๆ"
---

เวลาออกแบบระบบ Distributed Microservices เรามักเริ่มจากแนวคิดง่าย ๆ คือแยก Event หรือ Background Job ออกไปประมวลผลแบบ Asynchronous ผ่าน Message Broker แต่เมื่อระบบเจอทราฟฟิกจริงใน Production ปัญหาเชิงสถาปัตยกรรมที่หลีกเลี่ยงไม่ได้จะโผล่ขึ้นมาทันที:

1. **Dual/Partial Write ระหว่างหลาย Events**: เมื่อหนึ่ง Business Transaction ต้องส่งหลาย Message ต่อเนื่อง (เช่น `orders.reserved` ตามด้วย `orders.charged`) ถ้าเครือข่ายตัดกลางคันหลังส่งข้อความแรก จะเกิดสถานะครึ่ง ๆ กลาง ๆ ที่ Consumer มองเห็นทันที
2. **Duplicate Delivery จากการ Retry**: เมื่อ Publisher ไม่ได้ `PubAck` ทันเวลาแล้วส่งซ้ำ ถ้าไม่มี Deduplication ฝั่ง Broker ระบบปลายทางอาจตัดเงินซ้ำหรือสร้างข้อมูลซ้ำได้
3. **Consumer Overload และ Poison Pill**: หาก Producer ยิงข้อความเร็วเกินกว่า Worker จะประมวลผลไหว (ไม่มี Backpressure) หรือมีข้อความพังที่ Retry รัว ๆ แบบไร้ Delay ตัว Worker ทั้งคลัสเตอร์จะล่มตามกันไป
4. **Cross-Region Routing & Failover**: การแบ่งงานแบบ Round-Robin อย่างเดียวทำให้ Worker ในอีก Zone/Region ดึงงานข้ามไปทำจนเกิด Latency หรือ Egress Cost สูง ทั้งที่ Worker ท้องถิ่นยังว่างอยู่

**NATS JetStream** (บน `nats-server 2.12`, Apache-2.0 License) ถูกออกแบบมาเพื่อแก้โจทย์เหล่านี้โดยใช้ Binary เดียวที่เบาแต่มี Raft Consensus ในตัว และในรุ่น **v2.11–v2.12** ยังเพิ่มฟีเจอร์สำคัญระดับ Production อย่าง **Atomic Batch Publishing** (`AllowAtomicPublish`) และ **Consumer Priority Groups** (`overflow`, `pinned_client`, `prioritized`) เข้ามาในตัว Broker โดยตรง บทความนี้จะพาเจาะลึกสถาปัตยกรรมและตัวอย่างโค้ด Go (`github.com/nats-io/nats.go v1.56.0`) ที่รันทดสอบจริงกับ `nats:2.12` (`nats-server 2.12.15`)

Repository: [github.com/nats-io/nats-server](https://github.com/nats-io/nats-server) | Go SDK: [github.com/nats-io/nats.go](https://github.com/nats-io/nats.go) | Docs: [docs.nats.io/nats-concepts/jetstream](https://docs.nats.io/nats-concepts/jetstream)

---

## 1. Core NATS vs JetStream และ Trade-offs เทียบ Kafka / RabbitMQ

Core NATS ปกติทำงานแบบ **At-Most-Once (Fire-and-Forget)** คือส่งต่อข้อความในหน่วยความจำแบบ Realtime Latency ต่ำมาก แต่ถ้าไม่มี Subscriber ฟังอยู่ ณ วินาทีนั้น ข้อความจะหายทันที

**JetStream** เป็น Persistence Engine ที่ฝังอยู่ใน `nats-server` เพื่ออัปเกรดขึ้นเป็น **At-Least-Once** (หรือ **Exactly-Once** ภายใน Deduplication Window เมื่อใช้คู่กับ Idempotent Publish + Ack) โดยแยก Layer ชัดเจน:

- **Stream**: เก็บข้อความตาม Wildcard Subject (เช่น `orders.>`) ลง Disk (`FileStorage`) หรือ RAM (`MemoryStorage`) และ Replicate ผ่าน **Raft Group** (`Replicas: 3` หรือ `5`)
- **Consumer**: เป็น View/Cursor ที่จำสถานะการส่งและ Ack ของข้อความแยกตามกลุ่มงาน โดยเฉพาะ **Pull Consumer** ที่ให้ Worker เป็นฝ่ายดึงงานตามกำลังที่ตัวเองรับไหว (Client-Driven Backpressure)

| มิติเปรียบเทียบ | NATS JetStream (`v2.12`) | Apache Kafka (KRaft) | RabbitMQ (Quorum Queues) |
| --- | --- | --- | --- |
| **Deployment Footprint** | Single Go Binary (~20–30 MB), ใช้ RAM น้อย | JVM Cluster + Storage หนักกว่า | Erlang/BEAM VM |
| **Routing Model** | Subject-based Wildcard (`orders.*.created`) | Topic + Static Partitions | Exchange + Binding + Queue |
| **Concurrency Scaling** | Pull Consumer + Priority Groups ไม่ต้อง Fix Partition ล่วงหน้า | จำกัดตามจำนวน Partition ใน Consumer Group | Competing Consumers ต่อ Queue |
| **Built-in State / KV** | มี Key-Value (CAS Revision) และ Object Store ในตัว | ต้องทำ Compacted Topic + State Store เอง | ไม่มี KV Store ในตัว |
| **จุดแข็งที่สุด** | Latency ต่ำ, Multi-Region Leaf Nodes, Edge-to-Cloud, Ops ง่าย | Event Streaming ปริมาณมหาศาล (TB/day) และ Log Replay ระยะยาว | Complex Routing & Traditional AMQP Workflow |

---

## 2. เลือก Stream Retention Policy ให้ถูกกับงาน

การตั้ง `RetentionPolicy` ผิดตั้งแต่แรกเป็นสาเหตุหลักที่ทำให้ Disk เต็มหรือข้อมูลหายโดยไม่ตั้งใจ:

| `RetentionPolicy` | พฤติกรรมการลบข้อความ | เหมาะกับสถาปัตยกรรมแบบไหน |
| --- | --- | --- |
| **`LimitsPolicy`** (ค่าเริ่มต้น) | เก็บตามโควตา `MaxMsgs`, `MaxBytes`, `MaxAge` ถึงแม้ Consumer จะ Ack ครบแล้ว | Event Log / Audit Trail / Multiple Independent Services ที่ต่างคนต่างอ่านย้อนหลังได้ |
| **`WorkQueuePolicy`** | ลบข้อความออกจาก Stream ทันทีเมื่อถูก Consumer **Ack** สำเร็จ | Distributed Job Queue (ต้องไม่มี Consumer อ่านซ้ำคนละ Cursor; ปกติใช้ 1 Durable Consumer หรือ Consumer ที่ Filter Subject ไม่ซ้อนกัน) |
| **`InterestPolicy`** | เก็บข้อความตราบใดที่ยังมี Registered Consumer ที่สนใจอยู่ และลบทันทีเมื่อทุก Consumer Ack ครบ | Fan-out Event ที่มีหลาย Subscriber แน่นอนและไม่ต้องการเก็บ Log เก่าค้าง Disk |

> **ข้อควรระวังเรื่อง Subject Overlap:** ใน NATS Cluster เดียวกัน **สอง Stream ห้ามมี Subject ทับซ้อนกัน** (เช่น Stream A จับ `orders.>` และ Stream B จับ `orders.created`) มิฉะนั้น JetStream จะ Reject ด้วย `err_code=10065: subjects overlap with an existing stream` ควรออกแบบ Subject Hierarchy ให้ชัดเจนตั้งแต่ต้น

---

## 3. Idempotent Publish และ Atomic Batch Publishing (NATS 2.12)

### 3.1 Idempotent Publish ด้วย `Nats-Msg-Id`

เมื่อ Network กระตุกหลัง Client ส่งข้อความไปแล้วแต่ไม่ได้รับ `PubAck` การ Retry จะทำให้ข้อความซ้ำ JetStream แก้ปัญหานี้ด้วยการส่ง Header `Nats-Msg-Id` ผ่าน `jetstream.WithMsgID(...)` คู่กับการตั้งค่า `Duplicates` Window บน Stream (ค่าเริ่มต้น `2 * time.Minute`):

- Broker จะเก็บ Hash/Index ของ MsgID ในช่วงเวลา `Duplicates`
- หากมีการ Publish MsgID เดิมซ้ำเข้ามา Server จะไม่เขียนลง Log ซ้ำ แต่จะตอบ `PubAck` กลับมาพร้อม `Duplicate: true` และชี้ไปที่ `Sequence` เดิม

### 3.2 Atomic Batch Publishing (ADR-50 ใน NATS 2.12)

ฟีเจอร์ใหม่ใน **NATS Server 2.12** คือ **Atomic Batch Publishing** สำหรับเคสที่ต้องส่งหลายข้อความเข้า Stream เดียวกันแบบ **All-or-Nothing** (เช่น สร้าง Order พร้อมตัดสต็อกและบันทึก Invoice Event พร้อมกัน):

1. เปิด `AllowAtomicPublish: true` บน Stream (ใช้ได้กับ Synchronous persistence เท่านั้น ไม่รองรับ `PersistMode: async`)
2. ข้อความที่ยังอยู่ในช่วง Staging ให้ส่งผ่าน Core `nc.PublishMsg(...)` พร้อม Header `Nats-Batch-Id` และ `Nats-Batch-Sequence` (เริ่มจาก `"1"`, `"2"`, ...) — **Consumer จะยังมองไม่เห็นข้อความเหล่านี้**
3. ข้อความสุดท้ายของ Batch ให้เพิ่ม Header `Nats-Batch-Commit: "1"` แล้วส่งผ่าน `js.PublishMsg(...)` เพื่อรอรับ `PubAck` ยืนยันการ Commit ทั้งก้อนพร้อมกัน (ค่าเริ่มต้นรับได้สูงสุด 1,000 ข้อความ/Batch และ Timeout 10 วินาที หากมี Sequence ขาดหรือ Timeout ทั้ง Batch จะถูกทิ้งทั้งหมด)

ตัวอย่างโค้ด Go ที่ทดสอบจริงกับ `nats-server 2.12.15` และ `nats.go v1.56.0`:

{% highlight go %}
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/nats-io/nats.go"
	"github.com/nats-io/nats.go/jetstream"
)

func publishOrderFlow(ctx context.Context, nc *nats.Conn, js jetstream.JetStream) error {
	stream, err := js.CreateOrUpdateStream(ctx, jetstream.StreamConfig{
		Name:               "ORDERS",
		Subjects:           []string{"orders.>"},
		Retention:          jetstream.LimitsPolicy,
		Storage:            jetstream.FileStorage,
		Duplicates:         2 * time.Minute,
		AllowAtomicPublish: true, // เปิดใช้งาน Atomic Batch ใน NATS 2.12
	})
	if err != nil {
		return err
	}

	// 1) Idempotent Publish: ส่งซ้ำด้วย MsgID เดิม Broker จะ Deduplicate ให้อัตโนมัติ
	ack1, err := js.Publish(ctx, "orders.created", []byte(`{"order_id":"ORD-1001"}`),
		jetstream.WithMsgID("evt-ord-1001"))
	if err != nil {
		return err
	}
	ack2, err := js.Publish(ctx, "orders.created", []byte(`{"order_id":"ORD-1001"}`),
		jetstream.WithMsgID("evt-ord-1001"))
	if err != nil {
		return err
	}
	fmt.Printf("Idempotent seq=%d dup=%v\n", ack2.Sequence, ack2.Duplicate) // seq=1 dup=true

	// 2) Atomic Batch Publish: Stage ข้อความที่ 1 -> Commit พร้อมข้อความที่ 2
	batchID := fmt.Sprintf("batch-%d", time.Now().UnixNano())

	msg1 := nats.NewMsg("orders.reserved")
	msg1.Data = []byte(`{"order_id":"ORD-1002","step":"inventory"}`)
	msg1.Header.Set("Nats-Batch-Id", batchID)
	msg1.Header.Set("Nats-Batch-Sequence", "1")
	if err := nc.PublishMsg(msg1); err != nil {
		return err
	}

	msg2 := nats.NewMsg("orders.charged")
	msg2.Data = []byte(`{"order_id":"ORD-1002","step":"payment"}`)
	msg2.Header.Set("Nats-Batch-Id", batchID)
	msg2.Header.Set("Nats-Batch-Sequence", "2")
	msg2.Header.Set("Nats-Batch-Commit", "1")
	commitAck, err := js.PublishMsg(ctx, msg2)
	if err != nil {
		return err
	}

	info, err := stream.Info(ctx)
	if err != nil {
		return err
	}
	log.Printf("Atomic batch committed seq=%d totalMsgs=%d (ack1=%d)",
		commitAck.Sequence, info.State.Msgs, ack1.Sequence)
	return nil
}
{% endhighlight %}

---

## 4. Pull Consumer Backpressure, Priority Groups และ Dead-Letter Advisory

### 4.1 คุม Backpressure และ Retry ด้วย `MaxAckPending` + `NakWithDelay`

แทนที่จะใช้ Push Consumer ที่ Server ดันข้อความใส่ Worker จน Buffer ล้น ฝั่ง Production ควรใช้ **Pull Consumer** ร่วมกับพารามิเตอร์ 3 ตัวนี้:

- **`MaxAckPending`**: เพดานจำนวนข้อความที่กำลังประมวลผลค้างอยู่ (ยังไม่ได้ `Ack`) ทั้ง Consumer ถ้า Worker ช้าจนค้างครบโควตา Server จะหยุดส่งเพิ่มโดยอัตโนมัติ (Natural Backpressure)
- **`AckWait`**: ระยะเวลารอ `Ack` ก่อน Server ถือว่า Worker ตายแล้วส่งซ้ำ (หากงานใช้นานกว่า `AckWait` ให้เรียก `msg.InProgress()` เพื่อต่อเวลา)
- **`msg.NakWithDelay(delay)` + `MaxDeliver`**: เมื่อ Worker เจอ Transient Error ให้ส่ง Negative Ack พร้อมดีเลย์แบบ Exponential Backoff เพื่อไม่ให้ Retry ถล่ม Downstream และเมื่อครบ `MaxDeliver` Server จะหยุดส่งแล้วปล่อย Event ออกมาที่ Subject `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<STREAM>.<CONSUMER>` ให้บริการ DLQ มารับไปเก็บต่อได้ทันที

{% highlight go %}
// Subscribe DLQ Advisory เพื่อเก็บ Poison Pill หลัง Retry ครบ MaxDeliver
advisorySubj := "$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.RETRY.dlq_worker"
sub, _ := nc.Subscribe(advisorySubj, func(m *nats.Msg) {
	// ตัวอย่าง Payload: {"type":"io.nats.jetstream.advisory.v1.max_deliver","stream":"RETRY","consumer":"dlq_worker","stream_seq":1,"deliveries":3}
	log.Printf("DLQ advisory: %s", string(m.Data))
})
defer sub.Unsubscribe()

cons, err := stream.CreateOrUpdateConsumer(ctx, jetstream.ConsumerConfig{
	Durable:       "dlq_worker",
	AckPolicy:     jetstream.AckExplicitPolicy,
	AckWait:       30 * time.Second,
	MaxDeliver:    3,
	MaxAckPending: 64,
})
if err != nil {
	return err
}

cc, err := cons.Consume(func(msg jetstream.Msg) {
	meta, _ := msg.Metadata()
	if err := processJob(msg.Data()); err != nil {
		// หน่วงเวลา Retry แบบ Backoff ตามจำนวนรอบที่ส่งมาแล้ว
		_ = msg.NakWithDelay(time.Duration(meta.NumDelivered) * 500 * time.Millisecond)
		return
	}
	_ = msg.Ack()
})
defer cc.Stop()
{% endhighlight %}

### 4.2 Consumer Priority Groups (NATS 2.11 / 2.12)

ในระบบ Multi-Zone หรือ Active-Standby Worker เดิม Pull Consumer จะกระจายงานแบบ Round-Robin ทำให้ Worker สำรองต่าง Region แย่งงานไปทำตั้งแต่ปกติ ตั้งแต่ **NATS 2.11–2.12** สามารถตั้ง `PriorityPolicy` บน Pull Consumer ได้ 3 โหมด:

1. **`PriorityPolicyOverflow`** (v2.11): ส่งงานให้กลุ่มหลักก่อน เมื่อค้างเกิน threshold จึงจะ "ล้น" (Spillover) ไปให้กลุ่มสำรองช่วยทำ
2. **`PriorityPolicyPinned`** (v2.11): ปักหมุดส่งงานให้ Active Client เพียงตัวเดียวภายในช่วง `PinnedTTL` เมื่อหลุดหรือหยุดดึง Server จะสลับไปให้ตัวอื่นทันที (ลดความจำเป็นในการใช้ Distributed Lock ภายนอก)
3. **`PriorityPolicyPrioritized`** (v2.12): กำหนดลำดับความสำคัญเป็นตัวเลข `0–9` (`0` สูงสุด) หาก Worker ระดับ `0` ยังทำงานอยู่ Server จะส่งงานให้ระดับ `0` ทั้งหมด แต่ทันทีที่ระดับ `0` หยุดดึงหรือหลุดไป งานจะสลับไปให้ระดับ `1` ทันทีแบบ Zero-Delay

{% highlight go %}
cons, err := stream.CreateOrUpdateConsumer(ctx, jetstream.ConsumerConfig{
	Durable:        "payment_workers",
	AckPolicy:      jetstream.AckExplicitPolicy,
	MaxAckPending:  32,
	PriorityPolicy: jetstream.PriorityPolicyPrioritized,
	PriorityGroups: []string{"region_th"},
})
if err != nil {
	return err
}

// Primary Worker (Priority 0 = สูงสุด)
primarySub, err := cons.Consume(handlePayment,
	jetstream.PullPriorityGroup("region_th"),
	jetstream.PullPrioritized(0),
	jetstream.PullMaxMessages(10),
)
defer primarySub.Stop()

// Standby Worker (Priority 1 = รับงานทันทีเมื่อ Primary หยุดดึง)
standbySub, err := cons.Consume(handlePayment,
	jetstream.PullPriorityGroup("region_th"),
	jetstream.PullPrioritized(1),
	jetstream.PullMaxMessages(10),
)
defer standbySub.Stop()
{% endhighlight %}

> **Gotcha สำคัญ:** เมื่อ Consumer เปิดใช้ `PriorityPolicy` แล้ว **ทุกคำสั่ง `Consume()` / `Messages()` / `Fetch()` ต้องระบุ `PullPriorityGroup(...)` (หรือ `FetchPriorityGroup(...)`) เสมอ** ไม่อย่างนั้น Server จะตอบ Error `Bad Request - Priority Group missing`

---

## 5. Optimistic Concurrency Control ด้วย JetStream Key-Value (CAS)

JetStream ไม่ได้มีแค่ Message Stream แต่สร้าง **Key-Value Store** บน Stream ให้อัตโนมัติ (Prefix `$KV_<bucket>`) ซึ่งรองรับ **Compare-And-Swap (CAS)** ผ่าน Revision Number โดยไม่ต้องพึ่ง Redis/Etcd แยกอีกก้อน:

{% highlight go %}
kv, err := js.CreateOrUpdateKeyValue(ctx, jetstream.KeyValueConfig{
	Bucket:  "ORDER_STATES",
	History: 5,
	TTL:     24 * time.Hour,
	Storage: jetstream.FileStorage,
})
if err != nil {
	return err
}

// Create จะสำเร็จเฉพาะเมื่อ Key ยังไม่มีอยู่
rev1, err := kv.Create(ctx, "order.ORD-1001", []byte(`{"status":"pending"}`))
if err != nil {
	return err
}

// Update ด้วย rev1 สำเร็จ และได้ rev2 กลับมา
rev2, err := kv.Update(ctx, "order.ORD-1001", []byte(`{"status":"paid"}`), rev1)
if err != nil {
	return err
}

// หากมี Worker อีกตัวถือ rev1 เก่ามาแก้ซ้ำ จะถูก Reject ทันที (err_code=10071: wrong last sequence)
_, conflictErr := kv.Update(ctx, "order.ORD-1001", []byte(`{"status":"cancelled"}`), rev1)
log.Printf("rev1=%d -> rev2=%d | stale update rejected: %v", rev1, rev2, conflictErr)
{% endhighlight %}

---

## 6. ข้อควรระวังและ Production Checklist

1. **Cluster Quorum (Odd Number)**: สำหรับ Production HA ควรตั้ง NATS Cluster จำนวน **3 หรือ 5 Nodes** และกำหนด Stream/Consumer `Replicas: 3` (Raft Quorum `2f+1` ยอมให้ล่มได้ 1 Node จาก 3) ห้ามใช้ 2 Nodes เพราะถ้า Split จะเสีย Quorum ทันที
2. **Storage & File Descriptors**: ใช้ `FileStorage` สำหรับข้อมูลที่ห้ามหาย และตั้ง `DiscardOld` (ค่าเริ่มต้น) หรือ `DiscardNew` พร้อม `MaxBytes` ป้องกัน Disk เต็มจน Server หยุดรับ Write ทั้งโหนด
3. **Stream Subject Isolation**: วาง Convention Subject เช่น `<domain>.<entity>.<event>` และอย่าให้สอง Stream ใช้ Pattern ทับกัน
4. **Explicit `AckWait` + `MaxAckPending`**: อย่าปล่อย `MaxAckPending` เป็นค่า Default (`1000`) ถ้างบ Memory/DB Pool ของ Worker รับไหวแค่หลักสิบข้อความต่อตัว
5. **Security & Auth**: ใน Production ควรปิด Plain Connection แล้วเปิด **TLS + NATS Callout / Decentralized JWT (`nkeys` + Account Isolation)** เพื่อแยก Subject Permission ระหว่างแต่ละ Microservice อย่างเด็ดขาด
6. **รัน Local Test ยืนยันเสมอ**: ตัวอย่างทั้งหมดในบทความนี้ถูกคอมไพล์และทดสอบจริงด้วย `go test -v` (`github.com/nats-io/nats.go v1.56.0`) กับ Container `nats:2.12` (`nats-server 2.12.15`) ครบทั้ง 4 รูปแบบ (`Idempotent Publish`, `Atomic Batch`, `PriorityGroups`, `NakWithDelay` + `MAX_DELIVERIES` Advisory และ `KeyValue CAS`)

---

## สรุป

**NATS JetStream 2.12** ไม่ได้เป็นแค่ Message Queue น้ำหนักเบาอีกต่อไป แต่เป็น Distributed Messaging Platform ที่รวมเอา Raft Replication, Pull Backpressure, **Atomic Batch Publishing** และ **Consumer Priority Groups** เข้าไว้ใน Binary เดียว ช่วยให้ทีมพัฒนา Go สร้างระบบ Event-Driven และ Job Queue ที่ทนทานต่อ Network Partition และ Worker Failover ได้โดยไม่ต้องดูแล Infrastructure ซับซ้อนหลายชิ้น
