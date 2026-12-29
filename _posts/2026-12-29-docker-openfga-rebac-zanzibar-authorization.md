---
layout: post
title: "[Docker] ออกแบบ Fine-Grained Authorization แบบ Zanzibar ReBAC ด้วย OpenFGA: Graph Model, CEL Conditions, Consistency และ Production Hardening"
short_description: "เจาะลึกสถาปัตยกรรม Fine-Grained Authorization (ReBAC) สไตล์ Google Zanzibar ด้วย OpenFGA v1.23.1 (CNCF Incubating): ออกแบบ DSL Schema 1.1 แบบ Hierarchy, Group Nesting, Deny Override (but not), Hybrid ABAC ด้วย CEL Conditions, การจัดการ Read-After-Write Consistency (MINIMIZE_LATENCY vs HIGHER_CONSISTENCY vs Contextual Tuples), BatchCheck, ListObjects, การทดสอบด้วย Go SDK v0.8.4 และ Security Hardening สำหรับ Production"
date: 2026-12-29 18:10:00 +0700
categories: [docker]
tags: [docker, security, openfga, rebac, zanzibar, authorization, golang, architecture]
cover_image: /assets/images/docker/4.webp
author: "Devไปวันๆ"
---

เวลาออกแบบระบบ Backend หรือ SaaS ในช่วงเริ่มต้น หลายทีมมักเริ่มจาก **RBAC (Role-Based Access Control)** เช่น เก็บคอลัมน์ `role = 'admin' | 'editor' | 'viewer'` ไว้ในตาราง `users` หรือ `memberships` แต่พอระบบเริ่มเติบโตขึ้นจนมีฟีเจอร์ระดับองค์กร เช่น โฟลเดอร์ซ้อนโฟลเดอร์, กลุ่มผู้ใช้ที่ซ้อนกลุ่มได้, การแชร์เอกสารข้ามทีม, การให้สิทธิ์ชั่วคราวสำหรับ Contractor หรือการสั่งระงับบัญชี (`blocked`) ที่ต้องมีผลทันทีทั้งองค์กร ตาราง RBAC แบบเดิมจะเริ่มพังทลาย: แอปพลิเคชันต้องเขียน `JOIN` ข้าม 5–6 ตารางทุกครั้งที่เช็คสิทธิ์ เกิด Logic สิทธิ์ซ้ำซ้อนกระจายอยู่ทุก Microservice และแก้กติกาแต่ละครั้งเสี่ยงเกิดช่องโหว่ IDOR / Broken Object Level Authorization (BOLA) ได้ง่ายมาก

**OpenFGA** (`openfga/openfga`, ปัจจุบันอยู่ที่ **v1.23.1** และเป็น **CNCF Incubating Project**, Apache-2.0 License) คือ Fine-Grained Authorization Engine แบบ Open-Source ที่สร้างขึ้นตามแนวคิด **Google Zanzibar** โดยแยก Authorization Logic ออกมาจากโค้ดธุรกิจมาอยู่ในรูปแบบ **Relationship-Based Access Control (ReBAC)** ผสมผสานกับ **Attribute-Based Access Control (ABAC)** ผ่าน **CEL (Common Expression Language)** ทำให้เราตรวจสอบสิทธิ์ที่ซับซ้อนระดับ Object ได้อย่างแม่นยำ, Version-controlled, ตรวจสอบย้อนหลังได้ และ Scale รองรับ Production ได้จริง

Repository: [github.com/openfga/openfga](https://github.com/openfga/openfga) | Docs: [openfga.dev/docs](https://openfga.dev/docs) | Go SDK: [github.com/openfga/go-sdk](https://github.com/openfga/go-sdk)

---

## 1. ทำไม RBAC / ABAC แบบเดิมถึงติดคอขวด และ Zanzibar ReBAC แก้ยังไง

ความต่างหลักระหว่างการเช็คสิทธิ์แบบดั้งเดิมกับ **ReBAC (Relationship-Based Access Control)** ไม่ใช่แค่รูปแบบการเขียนโค้ด แต่เป็นการย้ายแหล่งความจริงของสิทธิ์จาก **โค้ดที่ Hardcode** ไปเป็น **Authorization Model + Relationship Tuples Graph**:

| มิติการออกแบบ | RBAC แบบตาราง SQL เดิม | ABAC ล้วน (Policy-Only) | Zanzibar ReBAC + CEL (`OpenFGA v1.23.1`) |
| --- | --- | --- | --- |
| **หน่วยความจริงของสิทธิ์** | Role String (`admin`, `viewer`) ในตาราง | Policy Rules + Attributes ใน JWT/Request | **Relationship Tuples** (`user`, `relation`, `object`) เก็บเป็น Graph |
| **Hierarchy & Inheritance** | ต้องเขียน Recursive CTE หรือ `JOIN` หลายชั้นเอง | จัดการโครงสร้าง Parent-Child ยาก | รองรับ **`relation from parent`** และ **Nested Groups** ใน Model ทันที |
| **Deny / Block Override** | มักลืมเช็คข้อยกเว้นในบาง Endpoint | เขียน Rule ซ้อนกันจนเกิด Precedence Bug | ใช้ Operator **`but not`** ระดับ Model (เช่น `but not blocked from org`) |
| **Time-Bound / Dynamic Rules** | ต้องมี Cron Job มาคอยลบสิทธิ์ที่หมดอายุ | เหมาะกับ Attribute ชั่วคราว | ผสม **`condition` (CEL)** ลงใน Tuple ได้ (Hybrid ReBAC + ABAC) |
| **Centralized Audit & Test** | กระจัดกระจายในแต่ละ Service | เทสต์คู่กับ Data Graph จริงได้ยาก | **Immutable Model ID** + **`.fga.yaml` Unit Tests** ใน CI |

หัวใจของ OpenFGA ประกอบด้วย 2 ส่วนที่แยกจากกันชัดเจน:
1. **Authorization Model (DSL Schema `1.1`)**: นิยามโครงสร้าง `type`, `relations`, กฎสืบทอดสิทธิ์ (`or`, `and`, `but not`, `from`) และ `condition` (CEL) — โมเดลใน OpenFGA เป็น **Immutable** ทุกครั้งที่แก้จะได้ `AuthorizationModelId` ใหม่เสมอ
2. **Relationship Tuples**: ข้อมูลจริงในฐานข้อมูล (PostgreSQL / MySQL / SQLite) รูปแบบ `(user, relation, object)` เช่น `user:alice` เป็น `member` ของ `group:platform`

---

## 2. ออกแบบ Authorization Model (Schema `1.1`): Hierarchy, Nested Group, Exclusion และ CEL Condition

ลองดูโมเดลจริงสำหรับระบบเอกสาร SaaS แบบ Multi-Tenant ที่รวม 4 Pattern สำคัญไว้ในไฟล์ `model.fga` เดียว:
- **Nested Group (`group#member`)**: กลุ่มซ้อนกลุ่มได้ไม่จำกัดชั้น
- **Hierarchical Inheritance (`from parent`)**: สิทธิ์ `viewer` และ `editor` บน `folder` ไหลลงมายัง Subfolder และ `document` อัตโนมัติ
- **Organization-wide Exclusion (`but not (blocked or blocked from org)`)**: ถ้า User ถูกสั่ง `blocked` ในระดับ `organization` หรือ `document` แม้จะยังอยู่ใน `group:engineering` ระบบจะปฏิเสธสิทธิ์ทันที (Fail-closed)
- **Hybrid ABAC ด้วย CEL (`with non_expired_grant`)**: ให้สิทธิ์ Contractor แบบจำกัดเวลา โดยไม่ต้องรัน Cron Job คอยไล่ลบ Tuple

{% highlight text %}
model
  schema 1.1

type user

type group
  relations
    define member: [user, group#member]

type organization
  relations
    define admin: [user]
    define member: [user, group#member] or admin
    define blocked: [user]

type folder
  relations
    define org: [organization]
    define parent: [folder]
    define owner: [user]
    define editor: [user, group#member] or owner or editor from parent
    define viewer: ([user, group#member] or editor or viewer from parent) but not blocked from org

type document
  relations
    define org: [organization]
    define parent: [folder]
    define owner: [user]
    define blocked: [user]
    define editor: ([user, group#member] or owner or editor from parent) but not (blocked or blocked from org)
    define viewer: ([user, user with non_expired_grant, group#member] or editor or viewer from parent) but not (blocked or blocked from org)

condition non_expired_grant(current_time: timestamp, grant_time: timestamp, grant_duration: duration) {
  current_time < grant_time + grant_duration
}
{% endhighlight %}

> **ข้อควรระวังเรื่อง Precedence และ Exclusion (`but not`)**: หากคุณใช้ `but not blocked from org` ให้ตรวจให้แน่ใจว่าทุก `folder` และ `document` มี Tuple `org` ผูกกับ `organization` ของตนเสมอเมื่อสร้าง Resource มิฉะนั้นการ Block ในระดับองค์กรจะมองไม่เห็นความสัมพันธ์ของ Resource นั้น

---

## 3. รัน OpenFGA Server บน Docker Compose (PostgreSQL + Production Flags)

ใน Production จริงไม่ควรใช้ In-Memory Datastore แต่ให้ใช้ **PostgreSQL** เป็นแหล่งเก็บ Tuple และเปิด **Check Query Cache** เพื่อเร่งความเร็วในการ Evaluate กราฟสิทธิ์ ตัวอย่าง `docker-compose.yml` สำหรับขึ้นระบบ (ใช้ค่า Placeholder แทน Credential จริง):

{% highlight yaml %}
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: openfga
      POSTGRES_PASSWORD: <YOUR_DB_PASSWORD>
      POSTGRES_DB: openfga
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U openfga"]
      interval: 5s
      timeout: 5s
      retries: 5

  migrate:
    image: openfga/openfga:v1.23.1
    depends_on:
      postgres:
        condition: service_healthy
    command: >
      migrate
      --datastore-engine postgres
      --datastore-uri "postgres://openfga:<YOUR_DB_PASSWORD>@postgres:5432/openfga?sslmode=disable"

  openfga:
    image: openfga/openfga:v1.23.1
    depends_on:
      migrate:
        condition: service_completed_successfully
    ports:
      - "8080:8080" # HTTP API
      - "8081:8081" # gRPC API
    environment:
      OPENFGA_DATASTORE_ENGINE: postgres
      OPENFGA_DATASTORE_URI: "postgres://openfga:<YOUR_DB_PASSWORD>@postgres:5432/openfga?sslmode=disable"
      OPENFGA_PLAYGROUND_ENABLED: "false"
      OPENFGA_CHECK_QUERY_CACHE_ENABLED: "true"
      OPENFGA_CHECK_QUERY_CACHE_TTL: "10s"
      OPENFGA_AUTHN_METHOD: preshared
      OPENFGA_AUTHN_PRESHARED_KEYS: "<YOUR_PRESHARED_KEY>"
    command: run
{% endhighlight %}

สังเกต 3 จุดสำคัญใน Config ด้านบน:
1. **`OPENFGA_PLAYGROUND_ENABLED: "false"`**: ปิด Playground UI เสมอใน Staging/Production เพื่อลด Attack Surface
2. **`OPENFGA_AUTHN_METHOD: preshared`** (หรือ `oidc` ในสภาพแวดล้อมองค์กร): บังคับ AuthN ก่อนเข้าถึง Authorization API และควรเปิด TLS (`--http-tls-enabled=true`) หรือวางหลัง mTLS Service Mesh
3. **`OPENFGA_CHECK_QUERY_CACHE_ENABLED: "true"`**: เปิด Sub-problem Caching เพื่อลด Query ซ้ำไปยัง PostgreSQL

---

## 4. เชื่อมต่อและทดสอบจริงด้วย OpenFGA Go SDK (`v0.8.4`)

โค้ดตัวอย่างด้านล่างผ่านการทดสอบจริงกับ **Go `1.26.4`**, **`github.com/openfga/openfga v1.23.1`**, **`github.com/openfga/go-sdk v0.8.4`** และ **`github.com/openfga/language/pkg/go v0.3.2`** โดยจำลอง OpenFGA Server พร้อม `CheckQueryCache` และรัน Test ครบทุก Pattern:

{% highlight shell %}
mkdir openfga-demo && cd openfga-demo
go mod init openfga-demo
go get github.com/openfga/go-sdk@v0.8.4
go get github.com/openfga/language/pkg/go@v0.3.2
{% endhighlight %}

### ตัวอย่างการแปลง DSL, เขียน Tuples และตรวจสอบสิทธิ์ครบวงจร (`main_test.go`)

{% highlight go %}
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net"
	"net/http"
	"testing"
	"time"

	openfga "github.com/openfga/go-sdk"
	"github.com/openfga/go-sdk/client"
	"github.com/openfga/language/pkg/go/transformer"
	"github.com/openfga/openfga/cmd/run"
	"github.com/openfga/openfga/pkg/logger"
	serverconfig "github.com/openfga/openfga/pkg/server/config"
)

func startOpenFGAServer(t *testing.T) string {
	t.Helper()
	lnHTTP, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatalf("listen http: %v", err)
	}
	httpAddr := lnHTTP.Addr().String()
	lnHTTP.Close()

	lnGRPC, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatalf("listen grpc: %v", err)
	}
	grpcAddr := lnGRPC.Addr().String()
	lnGRPC.Close()

	cfg := serverconfig.DefaultConfig()
	cfg.Datastore.Engine = "memory"
	cfg.HTTP.Enabled = true
	cfg.HTTP.Addr = httpAddr
	cfg.GRPC.Addr = grpcAddr
	cfg.Playground.Enabled = false
	cfg.CheckQueryCache.Enabled = true
	cfg.CheckQueryCache.TTL = 10 * time.Second
	cfg.Log.Level = "error"

	ctx, cancel := context.WithCancel(context.Background())
	t.Cleanup(cancel)

	go func() {
		s := &run.ServerContext{Logger: logger.NewNoopLogger()}
		_ = s.Run(ctx, cfg)
	}()

	apiURL := fmt.Sprintf("http://%s", httpAddr)
	deadline := time.Now().Add(10 * time.Second)
	for time.Now().Before(deadline) {
		resp, err := http.Get(apiURL + "/healthz")
		if err == nil {
			resp.Body.Close()
			if resp.StatusCode == http.StatusOK {
				return apiURL
			}
		}
		time.Sleep(50 * time.Millisecond)
	}
	t.Fatalf("openfga server did not become healthy")
	return ""
}
{% endhighlight %}

จากนั้นเมื่อเชื่อมต่อด้วย `client.NewSdkClient` เราสามารถแปลงไฟล์ DSL เป็น JSON, Pin `AuthorizationModelId` และเขียน Tuples ลง Store:

{% highlight go %}
	// 1. สร้าง Store และเขียน Authorization Model จาก DSL
	storeResp, err := fgaClient.CreateStore(ctx).Body(client.ClientCreateStoreRequest{
		Name: "saas-docs-store",
	}).Execute()
	if err != nil {
		t.Fatalf("CreateStore: %v", err)
	}
	fgaClient.SetStoreId(storeResp.GetId())

	modelJSON, err := transformer.TransformDSLToJSON(authModelDSL)
	if err != nil {
		t.Fatalf("TransformDSLToJSON: %v", err)
	}
	var modelReq client.ClientWriteAuthorizationModelRequest
	if err := json.Unmarshal([]byte(modelJSON), &modelReq); err != nil {
		t.Fatalf("unmarshal model: %v", err)
	}
	modelResp, err := fgaClient.WriteAuthorizationModel(ctx).Body(modelReq).Execute()
	if err != nil {
		t.Fatalf("WriteAuthorizationModel: %v", err)
	}
	modelID := modelResp.GetAuthorizationModelId()
	fgaClient.SetAuthorizationModelId(modelID) // Pin Model ID เสมอใน Production
{% endhighlight %}

ต่อมาคือการทดสอบ **Nested Group**, **Blocklist Override (`but not`)**, **CEL Condition (`non_expired_grant`)**, **Contextual Tuples**, **`ConsistencyPreference`**, **`BatchCheck`** และ **`ListObjects`**:

{% highlight go %}
	now := time.Now().UTC()
	validGrantTime := now.Add(-10 * time.Minute).Format(time.RFC3339)
	expiredGrantTime := now.Add(-3 * time.Hour).Format(time.RFC3339)

	_, err = fgaClient.Write(ctx).Body(client.ClientWriteRequest{
		Writes: []client.ClientTupleKey{
			{User: "user:alice", Relation: "member", Object: "group:platform"},
			{User: "user:mallory", Relation: "member", Object: "group:platform"},
			{User: "group:platform#member", Relation: "member", Object: "group:engineering"},

			{User: "organization:acme", Relation: "org", Object: "folder:root"},
			{User: "organization:acme", Relation: "org", Object: "folder:backend"},
			{User: "organization:acme", Relation: "org", Object: "document:arch-spec"},
			{User: "folder:root", Relation: "parent", Object: "folder:backend"},
			{User: "folder:backend", Relation: "parent", Object: "document:arch-spec"},

			{User: "group:engineering#member", Relation: "viewer", Object: "folder:root"},
			{User: "user:mallory", Relation: "blocked", Object: "organization:acme"},
			{User: "user:alice", Relation: "owner", Object: "document:runbook"},
			{User: "organization:acme", Relation: "org", Object: "document:runbook"},

			// Conditional Tuple 1: ยังไม่หมดอายุ (now - 10m, duration 2h -> ALLOWED)
			{
				User:     "user:bob-contractor",
				Relation: "viewer",
				Object:   "document:arch-spec",
				Condition: &openfga.RelationshipCondition{
					Name: "non_expired_grant",
					Context: &map[string]interface{}{
						"grant_time":     validGrantTime,
						"grant_duration": "2h",
					},
				},
			},
			// Conditional Tuple 2: หมดอายุแล้ว (now - 3h, duration 2h -> DENIED)
			{
				User:     "user:eve-expired",
				Relation: "viewer",
				Object:   "document:arch-spec",
				Condition: &openfga.RelationshipCondition{
					Name: "non_expired_grant",
					Context: &map[string]interface{}{
						"grant_time":     expiredGrantTime,
						"grant_duration": "2h",
					},
				},
			},
		},
	}).Execute()
{% endhighlight %}

> **ข้อค้นพบสำคัญจากการทดสอบจริงกับ OpenFGA `v1.23.1`:** Parameter `current_time` ใน CEL Condition **ไม่ได้ถูก Server เติมให้อัตโนมัติ** แอปพลิเคชันต้องส่ง `Context: &map[string]interface{}{"current_time": now.Format(time.RFC3339)}` ไปกับคำขอ `Check` / `ListObjects` ทุกครั้งที่มีการใช้ Conditional Tuple มิฉะนั้น Server จะคืน Error `validation_error: missing context parameters '[current_time]'` ทันที ซึ่งข้อดีคือทำให้การเขียน Unit Test จำลองเวลาในอนาคต/อดีตทำได้แบบ Deterministic 100%

### เช็คสิทธิ์, `BatchCheck` และ `ListObjects`

{% highlight go %}
	checkCtx := map[string]interface{}{
		"current_time": now.Format(time.RFC3339),
	}

	// 1. Contextual Tuples: ส่ง Tuple ชั่วคราวใน Request โดยไม่ต้องเขียนลง DB
	ctxRes, err := fgaClient.Check(ctx).Body(client.ClientCheckRequest{
		User:     "user:guest",
		Relation: "viewer",
		Object:   "document:arch-spec",
		Context:  &checkCtx,
		ContextualTuples: []client.ClientContextualTupleKey{
			{User: "user:guest", Relation: "viewer", Object: "document:arch-spec"},
		},
	}).Execute()
	// ctxRes.GetAllowed() == true (แม้ไม่มีใน DB)

	// 2. HIGHER_CONSISTENCY: ข้าม Cache เพื่ออ่านค่าล่าสุดจาก Primary Datastore ทันที
	higher := openfga.CONSISTENCYPREFERENCE_HIGHER_CONSISTENCY
	strictRes, err := fgaClient.Check(ctx).Body(client.ClientCheckRequest{
		User:     "user:alice",
		Relation: "viewer",
		Object:   "document:arch-spec",
		Context:  &checkCtx,
	}).Options(client.ClientCheckOptions{
		AuthorizationModelId: openfga.PtrString(modelID),
		Consistency:          &higher,
	}).Execute()

	// 3. BatchCheck: เช็คหลายสิทธิ์พร้อมกันใน 1 Round-Trip ลดปัญหา N+1
	batchRes, err := fgaClient.BatchCheck(ctx).Body(client.ClientBatchCheckRequest{
		Checks: []client.ClientBatchCheckItem{
			{CorrelationId: "c1", User: "user:alice", Relation: "viewer", Object: "document:arch-spec", Context: &checkCtx},
			{CorrelationId: "c2", User: "user:mallory", Relation: "viewer", Object: "document:arch-spec", Context: &checkCtx},
			{CorrelationId: "c3", User: "user:alice", Relation: "editor", Object: "document:runbook", Context: &checkCtx},
		},
	}).Execute()
	results := batchRes.GetResult()
	r1, r2, r3 := results["c1"], results["c2"], results["c3"]
	// r1.GetAllowed() == true, r2.GetAllowed() == false (blocked), r3.GetAllowed() == true

	// 4. ListObjects: ค้นหาเอกสารทั้งหมดที่ user:alice มีสิทธิ์ viewer
	listRes, err := fgaClient.ListObjects(ctx).Body(client.ClientListObjectsRequest{
		User:     "user:alice",
		Relation: "viewer",
		Type:     "document",
		Context:  &checkCtx,
	}).Execute()
	// listRes.GetObjects() -> [document:runbook document:arch-spec]
{% endhighlight %}

---

## 5. แก้ปัญหา Consistency, "New Enemy" และ Cache Staleness ใน Production

หนึ่งในปัญหาคลาสสิกของระบบ Authorization แบบ Caching คือ **Read-After-Write Staleness** (เช่น Admin เพิ่งกดถอดสิทธิ์ `user:mallory` หรือเพิ่งแชร์เอกสารให้ `user:alice` แต่พอลองเปิดหน้าเว็บในเสี้ยววินาทีถัดมา Cache ยังจำค่าเก่าอยู่) รวมถึงปัญหา **New Enemy** ที่ Google Zanzibar อธิบายไว้

OpenFGA ให้เครื่องมือรับมือเรื่องนี้ 3 ระดับที่เลือกใช้ตามความเหมาะสม:

1. **`MINIMIZE_LATENCY` (Default)**: อ่านจาก Sub-problem / Query Cache ก่อน เหมาะกับ Request ปกติ 95%+ เพื่อให้ Latency ระดับ ~1–5 ms
2. **`HIGHER_CONSISTENCY`**: ส่ง Option นี้เฉพาะจุดที่ Sensitive สูง เช่น หลังผู้ใช้เพิ่งเปลี่ยนสิทธิ์หรือเปลี่ยนรหัสผ่าน/เพิกถอน Access (เช่น ภายในกรอบเวลา `date_modified + cache_ttl > now`) เพื่อข้าม Cache ไปเช็คจาก Primary Datastore โดยตรงโดยไม่ทำให้ Load พุ่งทั้งระบบ
3. **Contextual Tuples (ไม่เกิน 100 Tuples/Request)**: เมื่อแอปเพิ่งสร้าง Resource ใหม่หรือคำนวณความสัมพันธ์ชั่วคราว (เช่น Session-scoped Invite Link) สามารถแนบ Tuple เข้าไปใน `Check` ได้ทันทีโดยไม่ต้องรอ Replication หรือ Cache Invalidation

---

## 6. ทดสอบ Authorization Model ใน CI ด้วย `.fga.yaml`

ก่อนนำ Model ขึ้น Production ควรเขียน Regression Test ด้วยไฟล์ `store.fga.yaml` และรันผ่าน OpenFGA CLI (`fga model test --tests store.fga.yaml`) ใน CI Pipeline ทุกครั้งที่มีการแก้ `model.fga`:

{% highlight yaml %}
name: SaaS Document Authorization Tests
model_file: ./model.fga

tuples:
  - user: user:alice
    relation: member
    object: group:platform
  - user: user:mallory
    relation: member
    object: group:platform
  - user: group:platform#member
    relation: member
    object: group:engineering
  - user: organization:acme
    relation: org
    object: folder:root
  - user: organization:acme
    relation: org
    object: document:arch-spec
  - user: folder:root
    relation: parent
    object: document:arch-spec
  - user: group:engineering#member
    relation: viewer
    object: folder:root
  - user: user:mallory
    relation: blocked
    object: organization:acme

tests:
  - name: "Nested group member inherits document viewer"
    check:
      - user: user:alice
        object: document:arch-spec
        assertions:
          viewer: true
  - name: "Org-blocked user is denied even if in engineering group"
    check:
      - user: user:mallory
        object: document:arch-spec
        assertions:
          viewer: false
{% endhighlight %}

---

## 7. Trade-offs และ Production Security Checklist

ก่อนตัดสินใจย้ายมาใช้ OpenFGA ในระบบ Production ควรชั่งน้ำหนัก Trade-offs เหล่านี้:

- **Dual-Write Consistency ระหว่าง App DB กับ OpenFGA**: เมื่อแอปสร้างหรือลบ Resource ใน PostgreSQL ของตัวเอง ต้องอัปเดต Tuple ใน OpenFGA ให้สอดคล้องกัน หากไม่อยากให้ข้อมูลหลุด Sync แนะนำใช้ **Transactional Outbox Pattern** ส่ง Event ไป Sync Tuples พร้อม Retry (Idempotent Writes)
- **`ListObjects` ที่ Scale ใหญ่**: แม้ `Check` จะเร็วมาก แต่ `ListObjects` กับ User ที่มีสิทธิ์เข้าถึงวัตถุหลักแสนชิ้นอาจใช้ทรัพยากรสูง หากเป็นหน้า Feed หรือ Table ขนาดใหญ่ควรใช้ `BatchCheck` กับ IDs ที่ Paginate มาแล้ว (เช่น 20–50 รายการต่อหน้า) แทนการดึงทั้งหมดในคราวเดียว
- **Pinned Model ID**: ใน Production ให้ระบุ `AuthorizationModelId` เสมอ (แทนที่จะปล่อยว่างเพื่อใช้ Latest) เพื่อกันปัญหา Model Migration ระหว่าง Deploy แบบ Rolling Update

### Production Security Checklist
1. **ปิด Playground (`OPENFGA_PLAYGROUND_ENABLED=false`)** และบังคับ **AuthN (`oidc` หรือ `preshared` + TLS/mTLS)** บน OpenFGA Endpoint เสมอ
2. **Pin `AuthorizationModelId`** ใน Config ของแต่ละ Service Release และ Deploy Model ใหม่แบบ Immutable Migration
3. **เปิด Query Cache + Hybrid Consistency**: ใช้ `MINIMIZE_LATENCY` เป็นค่าเริ่มต้น และสลับเป็น `HIGHER_CONSISTENCY` เฉพาะ Window ที่เพิ่งมีการ Revoke/Modify สิทธิ์ (เช่น `blocked`, `remove_member`)
4. **ส่ง `current_time` ใน `Context` ทุกครั้ง** หาก Model มี CEL Temporal Conditions และหลีกเลี่ยง Expression ที่ซับซ้อนเกิน `MaxConditionEvaluationCost`
5. **ตั้ง CI Gate ด้วย `fga model test`** ครอบคลุมทั้ง Positive Cases และ Negative/Deny Cases (เช่น `blocked`, Cross-Tenant Isolation) ก่อน Merge ทุก PR
6. **เปิด Observability (OpenTelemetry + Prometheus)**: Monitor Latency ของ `Check` / `ListObjects`, Cache Hit Rate และ Datastore Query Count

---

## สรุป

**OpenFGA** ช่วยยกระดับการออกแบบความปลอดภัยของระบบจาก Role Table แบบกระจัดกระจายมาเป็น **Centralized Fine-Grained Authorization Engine** ตามสถาปัตยกรรม Google Zanzibar เราได้ทั้งความยืดหยุ่นของ **Graph Inheritance + Nested Groups**, ความปลอดภัยแบบ Fail-Closed จาก **`but not` Exclusion**, ความสามารถระดับ Attribute ผ่าน **CEL Conditions** และความเร็วระดับ Production ด้วย **Sub-problem Caching + `BatchCheck`** ทำให้ทีมพัฒนาสามารถแยก Policy ออกจากโค้ดธุรกิจและพิสูจน์ความถูกต้องได้ตั้งแต่อยู่ใน CI

*(หมายเหตุ: โค้ด Go SDK และ OpenFGA Server Integration Test ทั้งหมดในบทความนี้ทดสอบจริงผ่าน `go vet ./...` และ `go test -v -race ./...` บน Go `1.26.4` ร่วมกับ `github.com/openfga/openfga v1.23.1` และ `github.com/openfga/go-sdk v0.8.4` แล้ว)*
