---
layout: post
title: "[Database] เจาะลึก Valkey 9.0: สถาปัตยกรรม Cluster, Atomic Slot Migration, HEXPIRE และ Client-Side Caching"
short_description: "เจาะลึก Valkey 9.0.9 โอเพนซอร์ส In-Memory Data Store ภายใต้ Linux Foundation: สถาปัตยกรรม Multi-threaded I/O (io-threads), Atomic Slot Migration ที่ย้าย Slot ทั้งก้อนแบบ Move-then-Delete, Numbered Databases ใน Cluster Mode, Hash Field Expiration (HEXPIRE/HTTL), Atomic Lock Release ด้วย DELIFEQ และ RESP3 Client-Side Caching ด้วย Go (valkey-go v1.0.81)"
date: 2026-12-31 18:10:00 +0700
categories: [database]
tags: [database, valkey, caching, distributed-systems, architecture, golang, cluster]
cover_image: /assets/images/database/8.webp
author: "Devไปวันๆ"
---

ระบบ Backend ที่รองรับ Traffic สูงมักพึ่งพา In-Memory Data Store อย่าง Redis หรือ Valkey เป็นหัวใจหลักทั้งสำหรับ Caching, Session Store, Rate Limiting และ Distributed Lock แต่เมื่อระบบโตขึ้นระดับ Cluster หลายทีมมักชน 5 ปัญหาคลาสสิกที่ฝังอยู่ในสถาปัตยกรรมรุ่นเก่า:

1. **การ Rebalance/Resharding สะดุด**: เดิมการย้าย Hash Slot ต้องลูปย้ายทีละ Key (`MIGRATE`) ซึ่งเมื่อเจอ Key ขนาดใหญ่หรือ Hot Key จะทำให้เกิด Latency Spike และ Client เจอ `-ASK` Redirect ต่อเนื่อง
2. **Cluster Mode ถูกบังคับให้ใช้ได้แค่ `db 0`**: ทำให้ระบบ Multi-tenant หรือแยก Workload ต้องใช้วิธีต่อ Key Prefix เองทั้งหมด
3. **TTL กำหนดได้แค่ระดับ Key**: ถ้าเก็บข้อมูล Session หรือ User Attributes ใน Hash เดียวกัน แต่ต้องการให้บาง Field หมดอายุเร็วกว่า Field อื่น ต้องแตกเป็นหลาย Key จนเปลือง Memory Metadata
4. **การปล่อย Distributed Lock อย่างปลอดภัยต้องพึ่ง Lua Script**: แค่ตรวจค่าแล้วลบต้องส่ง Lua Script (`EVAL`) ไปรัน
5. **Network Round-Trip บน Hot Read**: ข้อมูลอย่าง Feature Flag หรือ Config ที่แทบไม่เปลี่ยนแต่ถูกอ่านทุก Request ยังต้องวิ่งข้าม Network ไปถาม Server ทุกครั้ง

**Valkey 9.0** (โปรเจกต์โอเพนซอร์ส BSD-3-Clause ภายใต้ Linux Foundation; ทดสอบจริงในบทความนี้บน **`9.0.9`**) เข้ามาแก้คอขวดเชิงโครงสร้างเหล่านี้พร้อมกัน ทั้ง **Atomic Slot Migration**, **Numbered Databases in Cluster Mode**, **`HEXPIRE` / `HTTL`**, **`DELIFEQ`**, **Multipath TCP (MPTCP)** และ **SIMD Acceleration** บทความนี้จะพาเจาะลึกสถาปัตยกรรมและทดลองเขียนโค้ด **Go (`valkey-go v1.0.81`)** รันทดสอบจริงกับ Valkey 9.0.9 รวมถึง Checklist ก่อนขึ้น Production

Repository: [github.com/valkey-io/valkey](https://github.com/valkey-io/valkey) | Docs: [valkey.io/docs](https://valkey.io/docs) | Go Client: [github.com/valkey-io/valkey-go](https://github.com/valkey-io/valkey-go)

---

## 1. ภาพรวมสถาปัตยกรรม Valkey 9.0 เทียบกับโมเดลเดิม

| มิติเชิงสถาปัตยกรรม | โมเดลเดิม (Pre-9.0 / Legacy) | Valkey 9.0 (`9.0.9`) |
| --- | --- | --- |
| **Cluster Resharding** | ย้ายทีละ Key (`CLUSTER GETKEYSINSLOT` + `MIGRATE`) เกิด Stall และ `-ASK` Redirect บ่อย | **Atomic Slot Migration** (`CLUSTER MIGRATESLOTS`) ย้ายทั้ง Slot แบบ Move-then-Delete เร็วขึ้นสูงสุด ~9 เท่า |
| **Database ใน Cluster Mode** | จำกัดเฉพาะ `db 0` เท่านั้น | รองรับ **Numbered Databases** (`cluster-databases` + `SELECT`) บน Cluster Mode |
| **Expiration ใน Hash** | ตั้ง TTL ได้เฉพาะระดับ Key หลัก | **`HEXPIRE` / `HTTL`** ตั้งและเช็ก TTL แยกราย Field พร้อม Condition `NX / XX / GT / LT` |
| **Atomic Conditional Delete** | ต้องเขียน Lua Script (`GET` + `DEL`) | **`DELIFEQ key value`** คำสั่งเดียวจบแบบ Atomic ไม่ต้องใช้ Lua |
| **Network & CPU Optimization** | Single TCP path และ Scalar ops เดิม | รองรับ **Multipath TCP (MPTCP)**, **Zero-copy responses** และ **SIMD** (`BITCOUNT`, HyperLogLog) |
| **I/O Scaling** | มักคอขวดที่ Socket Read/Write บน Single Thread | **`io-threads`** แยก Thread อ่าน/เขียน Socket และ Parse โปรโตคอล RESP2/RESP3 ขนานกัน |

---

## 2. เจาะลึกกลไกสำคัญของ Valkey 9.0

### 2.1 Atomic Slot Migration: ย้าย Slot ทั้งก้อนแบบ Move-then-Delete

ในระบบ Valkey Cluster ข้อมูลทั้งหมดถูกแบ่งออกเป็น **16,384 Hash Slots (`0–16383`)** ปัญหาของการเพิ่ม Node ใหม่ (Scale-out) ในแบบเดิมคือต้องวนลูปย้าย Key ทีละตัวระหว่าง Source และ Target Node ซึ่งถ้ามี Big Key หรือ Traffic สูง Client จะติดจังหวะ Sync Lock และ Redirect Loop

ใน Valkey 9.0 คำสั่งใหม่ **`CLUSTER MIGRATESLOTS`** เปลี่ยนโมเดลเป็น **Move-then-Delete ทั้ง Slot**:

1. **Stream ทั้ง Slot ใน Background**: Source Node ส่งข้อมูลของทั้ง Slot Range ไปยัง Target Node ผ่าน Pipeline คล้ายกลไก Replication โดยที่ Source Node **ยังเก็บข้อมูลและให้บริการ Request ตามปกติ**
2. **Atomic Ownership Handover**: เมื่อ Target Node รับข้อมูลและ Sync Delta ทันทั้งหมดแล้ว ระบบจึงสลับสิทธิ์เจ้าของ Slot แบบ Atomic และ Broadcast Topology ใหม่ให้ Cluster รับทราบ ก่อนที่ Source Node จะเคลียร์ Slot เดิมทิ้ง
3. **ควบคุมและ Rollback ได้**: ระหว่างย้ายสามารถตรวจสอบสถานะด้วย `CLUSTER GETSLOTMIGRATIONS`, ดูสถิติการใช้งานราย Slot ด้วย `CLUSTER SLOT-STATS` หรือยกเลิกกลางคันได้ทันทีด้วย `CLUSTER CANCELSLOTMIGRATIONS ALL`

{% highlight shell %}
# ตัวอย่างการสั่ง Atomic Slot Migration บน Valkey 9.0 Cluster
CLUSTER MIGRATESLOTS SLOTSRANGE 0 2047 NODE <target-node-id>

# ตรวจสอบสถานะการย้ายหรือยกเลิกหากเกิดปัญหา
CLUSTER GETSLOTMIGRATIONS
CLUSTER CANCELSLOTMIGRATIONS ALL
{% endhighlight %}

### 2.2 Numbered Databases ใน Cluster Mode และ `io-threads`

Valkey 9.0 ยกเลิกข้อจำกัดที่ Cluster Mode ใช้ได้เฉพาะ `db 0` โดยเปิดให้กำหนดค่า `cluster-databases` (ค่าเริ่มต้นคือ `1`) เพื่อให้แต่ละ Workload หรือ Tenant แยก Keyspace ผ่านคำสั่ง `SELECT` ได้โดยไม่ต้องพึ่ง Key Prefix เพียงอย่างเดียว ส่วนด้าน Throughput ตัว **`io-threads`** ช่วยกระจายงานอ่าน/เขียน Socket และ Parse คำสั่ง RESP ออกไปยัง I/O Thread Pool ขณะที่การ Execute คำสั่งต่อ Data Structure ยังคงความเรียบง่ายและ Atomic บน Main Thread

ตัวอย่างไฟล์คอนฟิก `valkey.conf` ที่ตรวจสอบแล้วว่าโหลดทำงานได้จริงบน `Valkey server v=9.0.9`:

{% highlight ini %}
port 6379
io-threads 4
maxmemory 256mb
maxmemory-policy allkeys-lfu
activedefrag yes

# Cluster Mode + Multiple Logical DBs + Slot Metrics
cluster-enabled yes
cluster-databases 16
cluster-slot-stats-enabled yes
{% endhighlight %}

> **ข้อควรระวังเรื่อง `io-threads`**: ค่า `io-threads 4` ไม่ได้แปลว่าต้องเปิดเท่ากับจำนวน Core ทั้งเครื่อง แนวทางที่ปลอดภัยคือตั้งไม่เกินจำนวน Physical Cores (เช่น 4–6 Threads บนเครื่อง 8 Cores) และควรเหลือ Core ให้ OS Kernel, Network IRQ และ Background Fork (`BGSAVE` / `AOF`) ด้วย

### 2.3 `HEXPIRE` และ `DELIFEQ`: ลด Memory Overhead และตัด Lua Boilerplate

- **`HEXPIRE key seconds [NX | XX | GT | LT] FIELDS numfields field [field ...]`**: ช่วยให้เราเก็บ Object ที่มี Lifecycle ต่างกันไว้ใน Hash เดียวกันได้ เช่น เก็บ `access_token` (หมดอายุสั้น) คู่กับ `profile_tier` (อายุยาว) ภายใต้ Key `session:user:<id>` เดียว ช่วยลดจำนวน Key Metadata ใน RAM และประหยัด Hash Table Bucket ของ Server
- **`DELIFEQ key value`**: ลบ Key แบบ Atomic เฉพาะเมื่อ Value ตรงกับ Token ที่ส่งมาเท่านั้น แก้ปัญหา Worker A ถือ Lock เกิน TTL แล้วเผลอลบ Lock ของ Worker B โดยไม่ต้องส่ง Lua Script (`EVAL`) ไปรันให้เสี่ยง Script Cache Miss หรือ Latency Spike

---

## 3. ลงมือทดสอบจริงด้วย Go (`valkey-go v1.0.81`) และ Docker

ตัวอย่างทั้งหมดในบทความนี้คอมไพล์และรันทดสอบจริงกับ **Valkey `9.0.9`** (`valkey/valkey:9.0-alpine`), **Go `1.26.4`** และ **`github.com/valkey-io/valkey-go v1.0.81`**

### 3.1 รัน Valkey 9.0.9 และสร้างโปรเจกต์ Go

{% highlight shell %}
# รัน Valkey 9.0.9 พร้อมเปิด io-threads
docker run -d --name valkey9-demo -p 16379:6379 \
  valkey/valkey:9.0-alpine valkey-server --io-threads 4 --save ""

# สร้าง Go module และติดตั้ง official valkey-go client
mkdir valkey-demo && cd valkey-demo
go mod init valkey-demo
go get github.com/valkey-io/valkey-go@v1.0.81
{% endhighlight %}

### 3.2 ทดสอบ `HEXPIRE/HTTL`, `DELIFEQ` และ `DoCache` (RESP3 Client-Side Caching)

จุดเด่นของ `valkey-go` คือรองรับ **Auto-Pipelining** ข้าม Goroutines โดยอัตโนมัติ และมี **Server-Assisted Client-Side Caching (`DoCache`)** ที่อาศัยโปรโตคอล **RESP3 (`CLIENT TRACKING`)** ให้ Server แจ้ง Invalidate มายัง Client Memory ทันทีที่มีการแก้ไข Key นั้นจากเครื่องไหนก็ตาม

{% highlight go %}
package valkeydemo

import (
	"context"
	"fmt"
	"os"
	"testing"
	"time"

	"github.com/valkey-io/valkey-go"
)

func newTestClient(t *testing.T) valkey.Client {
	t.Helper()
	addr := os.Getenv("VALKEY_ADDR")
	if addr == "" {
		addr = "127.0.0.1:16379"
	}
	client, err := valkey.NewClient(valkey.ClientOption{
		InitAddress: []string{addr},
	})
	if err != nil {
		t.Fatalf("failed to create valkey client: %v", err)
	}
	t.Cleanup(client.Close)
	return client
}

func TestHashFieldExpiration(t *testing.T) {
	ctx := context.Background()
	client := newTestClient(t)
	key := fmt.Sprintf("session:user:%d", time.Now().UnixNano())

	err := client.Do(ctx, client.B().Hset().Key(key).FieldValue().
		FieldValue("access_token", "tok_short_123").
		FieldValue("profile_tier", "pro").
		Build()).Error()
	if err != nil {
		t.Fatalf("HSET failed: %v", err)
	}

	// กำหนด TTL แยกราย Field ภายใน Hash เดียวกัน: access_token 1s, profile_tier 60s
	res1, err := client.Do(ctx, client.B().Hexpire().Key(key).Seconds(1).
		Fields().Numfields(1).Field("access_token").Build()).AsIntSlice()
	if err != nil || len(res1) != 1 || res1[0] != 1 {
		t.Fatalf("HEXPIRE access_token failed: res=%v err=%v", res1, err)
	}
	res2, err := client.Do(ctx, client.B().Hexpire().Key(key).Seconds(60).Nx().
		Fields().Numfields(1).Field("profile_tier").Build()).AsIntSlice()
	if err != nil || len(res2) != 1 || res2[0] != 1 {
		t.Fatalf("HEXPIRE profile_tier failed: res=%v err=%v", res2, err)
	}

	ttls, err := client.Do(ctx, client.B().Httl().Key(key).
		Fields().Numfields(2).Field("access_token", "profile_tier").Build()).AsIntSlice()
	if err != nil {
		t.Fatalf("HTTL failed: %v", err)
	}
	t.Logf("Initial HTTL [access_token, profile_tier] = %v", ttls)

	time.Sleep(1200 * time.Millisecond)

	fields, err := client.Do(ctx, client.B().Hgetall().Key(key).Build()).AsStrMap()
	if err != nil {
		t.Fatalf("HGETALL failed: %v", err)
	}
	if _, exists := fields["access_token"]; exists {
		t.Fatalf("expected access_token to expire, still present: %v", fields)
	}
	if fields["profile_tier"] != "pro" {
		t.Fatalf("expected profile_tier=pro to remain, got: %v", fields)
	}
	t.Logf("After 1.2s HGETALL = %v", fields)
}

func TestAtomicDistributedLockWithDelIfEq(t *testing.T) {
	ctx := context.Background()
	client := newTestClient(t)
	lockKey := fmt.Sprintf("lock:order:%d", time.Now().UnixNano())
	ownerToken := "worker-a-token-9f8e"
	wrongToken := "worker-b-token-0000"

	if err := client.Do(ctx, client.B().Set().Key(lockKey).Value(ownerToken).
		Nx().PxMilliseconds(10000).Build()).Error(); err != nil {
		t.Fatalf("SET NX PX failed: %v", err)
	}

	// Worker อื่นที่ถือ Token ไม่ตรง ต้องลบ Lock ไม่ได้ (คืนค่า 0)
	deletedWrong, err := client.Do(ctx, client.B().Delifeq().Key(lockKey).Value(wrongToken).Build()).AsInt64()
	if err != nil || deletedWrong != 0 {
		t.Fatalf("expected 0 for wrong token, got=%d err=%v", deletedWrong, err)
	}

	// เจ้าของ Lock ตัวจริงลบแบบ Atomic ด้วย DELIFEQ ในคำสั่งเดียว (คืนค่า 1)
	deletedOwner, err := client.Do(ctx, client.B().Delifeq().Key(lockKey).Value(ownerToken).Build()).AsInt64()
	if err != nil || deletedOwner != 1 {
		t.Fatalf("expected 1 for owner token, got=%d err=%v", deletedOwner, err)
	}
	t.Logf("DELIFEQ mismatch=%d owner=%d", deletedWrong, deletedOwner)
}

func TestClientSideCachingInvalidation(t *testing.T) {
	ctx := context.Background()
	client := newTestClient(t)
	key := fmt.Sprintf("config:feature:%d", time.Now().UnixNano())

	if err := client.Do(ctx, client.B().Set().Key(key).Value("v1").Build()).Error(); err != nil {
		t.Fatalf("SET v1 failed: %v", err)
	}

	// อ่านรอบที่ 1: ดึงจาก Valkey Server แล้วแคชลง Go Memory ผ่าน RESP3 Tracking
	resp1 := client.DoCache(ctx, client.B().Get().Key(key).Cache(), 30*time.Second)
	v1, err := resp1.ToString()
	if err != nil || v1 != "v1" || resp1.IsCacheHit() {
		t.Fatalf("first DoCache unexpected: val=%q hit=%v err=%v", v1, resp1.IsCacheHit(), err)
	}

	// อ่านรอบที่ 2: Hit จาก RAM ในแอป Go โดยตรง (0 Network RTT)
	resp2 := client.DoCache(ctx, client.B().Get().Key(key).Cache(), 30*time.Second)
	v2, err := resp2.ToString()
	if err != nil || v2 != "v1" || !resp2.IsCacheHit() {
		t.Fatalf("second DoCache expected cache hit: val=%q hit=%v err=%v", v2, resp2.IsCacheHit(), err)
	}

	// เมื่อข้อมูลบน Server ถูกแก้ -> Server Push Invalidation มาล้าง Cache ฝั่ง Client
	if err := client.Do(ctx, client.B().Set().Key(key).Value("v2").Build()).Error(); err != nil {
		t.Fatalf("SET v2 failed: %v", err)
	}

	var v3 string
	var hit3 bool
	for range 20 {
		resp3 := client.DoCache(ctx, client.B().Get().Key(key).Cache(), 30*time.Second)
		v3, err = resp3.ToString()
		hit3 = resp3.IsCacheHit()
		if err == nil && v3 == "v2" {
			break
		}
		time.Sleep(20 * time.Millisecond)
	}
	if v3 != "v2" || hit3 {
		t.Fatalf("expected invalidated fresh value v2 (cache miss), got val=%q hit=%v", v3, hit3)
	}
	t.Logf("DoCache flow: read1(hit=%v,val=%s) -> read2(hit=%v,val=%s) -> mutated -> read3(hit=%v,val=%s)",
		resp1.IsCacheHit(), v1, resp2.IsCacheHit(), v2, hit3, v3)
}
{% endhighlight %}

ผลลัพธ์จากการรันทดสอบจริงด้วย `go test -v -race ./...`:

{% highlight text %}
=== RUN   TestHashFieldExpiration
    valkey_test.go:56: Initial HTTL [access_token, profile_tier] = [1 60]
    valkey_test.go:73: After 1.2s HGETALL = map[profile_tier:pro]
--- PASS: TestHashFieldExpiration (1.21s)
=== RUN   TestAtomicDistributedLockWithDelIfEq
    valkey_test.go:110: DELIFEQ mismatch=0 owner=1
--- PASS: TestAtomicDistributedLockWithDelIfEq (0.01s)
=== RUN   TestClientSideCachingInvalidation
    valkey_test.go:156: DoCache flow: read1(hit=false,val=v1) -> read2(hit=true,val=v1) -> mutated -> read3(hit=false,val=v2)
--- PASS: TestClientSideCachingInvalidation (0.03s)
PASS
ok  	valkey-demo	2.687s
{% endhighlight %}

---

## 4. Production Pitfalls, Trade-offs และ Checklist ก่อนใช้งานจริง

1. **ห้ามเอา Cache กับ Distributed Lock/Queue มาอยู่บน Instance เดียวกันหากตั้ง `allkeys-*`**:
   หากใช้ `maxmemory-policy allkeys-lfu` เพื่อทำ Cache แล้วเผลอเอา Key ของ Lock (`SET NX`) หรือ Rate-Limit State มาปน เมื่อ RAM เต็ม Valkey อาจ Evict Key ของ Lock ทิ้งจนเกิด Race Condition ได้ ควรแยก Instance หรือแยกกลุ่มงานที่ไม่ยอมให้โดน Evict ไปใช้ `noeviction` หรือ `volatile-lru` (โดยไม่ตั้ง TTL ให้ Key ที่ห้ามหาย)
2. **ระวัง Hash Tag Skew (`{tenant_id}:...`) ใน Cluster Mode**:
   การใส่ `{...}` เพื่อบังคับ Key ให้อยู่ Slot เดียวกันสำหรับ Multi-Key Transaction มีประโยชน์ แต่ถ้า Tenant รายใหญ่มีข้อมูล 60% ของระบบ Shard นั้นจะกลายเป็น Hot Shard ทันที ควรเปิด `cluster-slot-stats-enabled yes` เพื่อเช็ก `CLUSTER SLOT-STATS` ก่อนเกิดคอขวด
3. **ขอบเขตของ Client-Side Caching (`DoCache`)**:
   การรับ Invalidation Message ผ่าน TCP มี Propagation Delay ระดับเสี้ยวถึงไม่กี่มิลลิวินาที และกิน RAM ฝั่ง Application Process ด้วย (ควบคุมขนาดได้ผ่าน `ClientOption.CacheSizeEachConn` ใน `valkey-go`) จึงเหมาะกับข้อมูล Read-Heavy ที่ยอมรับ Eventual Consistency สั้นๆ ได้ เช่น Feature Flags, Routing Rules หรือ Catalog Metadata **ไม่ควรใช้กับยอดเงินหรือ Inventory ที่ต้อง Strong Consistency ทุกมิลลิวินาที**
4. **ความคาดหวังเรื่อง `DELIFEQ` กับ Redlock / Clock Drift**:
   `DELIFEQ` แก้ปัญหา Atomic Release ได้สะอาดและเร็วกว่า Lua Script แต่ไม่ได้แก้ปัญหา GC Pause หรือ Clock Drift หาก Worker หยุดทำงานนานเกิน Lock TTL ดังนั้นงานระดับ Critical ยังควรใช้ **Fencing Token** ที่เพิ่มขึ้นแบบ Monotonic ฝั่ง Storage ปลายทางควบคู่เสมอ
5. **Security & Hardening Baseline**:
   - ใช้ **ACL (`ACL SETUSER`)** แยกสิทธิ์ระดับ Command และ Key Pattern แทนการใช้ `default` user ที่มีสิทธิ์ทุกอย่าง
   - ปิดคำสั่งอันตรายใน Production หรือจำกัดเฉพาะ Admin เช่น `FLUSHALL`, `FLUSHDB`, `DEBUG` และ `CLUSTER` subcommands
   - เปิด **TLS** สำหรับ Traffic ข้าม Node/Cross-AZ และไม่เปิดพอร์ต `6379` / Cluster Bus `16379` ออก Public Internet เด็ดขาด

---

## 5. สรุป

**Valkey 9.0** ยกระดับ In-Memory Data Store จากแค่ Key-Value Cache ให้พร้อมรองรับ Cluster ขนาดใหญ่และการจัดการข้อมูลที่ละเอียดขึ้นจริงในระดับ Production: **Atomic Slot Migration** ช่วยให้ Scale-out ได้โดยไม่ต้องกังวล Key-by-Key Stall, **Numbered Databases** ลดภาระ Prefix Hack ใน Cluster Mode, **`HEXPIRE` / `DELIFEQ`** ช่วยประหยัด RAM และลดความซับซ้อนของ Lua Script ส่วน **`valkey-go`** ช่วยให้แอป Go ใช้ Auto-Pipelining และ **RESP3 Client-Side Caching** ได้ทันทีโดยไม่ต้องเขียนโค้ด Infrastructure เพิ่มเอง
