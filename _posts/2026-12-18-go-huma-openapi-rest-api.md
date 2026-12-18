---
layout: post
title: "[Golang] สร้าง REST API พร้อม OpenAPI 3.1 และ Validation อัตโนมัติด้วย Huma v2"
short_description: "แนะนำ danielgtaylor/huma v2 เฟรมเวิร์กสำหรับสร้าง REST API ภาษา Go ที่สร้าง OpenAPI 3.1, JSON Schema Validation, RFC 9457 Problem Details และเอกสาร API อัตโนมัติจาก Go Struct พร้อมทดสอบด้วย humatest"
date: 2026-12-18 09:15:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/23.png
author: "Devไปวันๆ"
---

เวลาพัฒนา REST API ด้วยภาษา Go ปัญหาคลาสสิกที่เจอบ่อยคือโค้ดกับเอกสาร API มักจะไม่ตรงกัน พอแก้ field ใน struct แล้วลืมแก้ Swagger comment หรือฝั่ง validation ต้องมานั่งเขียน `validator` struct tag แยกต่างหากจากเอกสาร OpenAPI อีกที

`Huma` (`danielgtaylor/huma/v2`) เป็นเฟรมเวิร์กสมัยใหม่สำหรับสร้าง HTTP/REST API ใน Go ที่แก้ปัญหานี้จากรากฐาน โดยใช้ **Go Struct และ Struct Tags ชุดเดียว** เพื่อขับเคลื่อนทั้ง **Request/Response Validation**, **JSON Schema**, **OpenAPI 3.1 Specification** และ **Interactive API Docs** ไปพร้อมกัน และที่สำคัญคือ **ไม่ผูกติดกับ router ตัวใดตัวหนึ่ง**

Repository: [github.com/danielgtaylor/huma](https://github.com/danielgtaylor/huma)

## Huma v2 คืออะไร

`Huma` ออกแบบมาให้ทำงานเป็นเลเยอร์บน router ยอดนิยมใน Go (Bring Your Own Router) ทำให้เราเลือกใช้ `net/http.ServeMux` มาตรฐาน, `chi`, `gin`, `fiber`, `echo` หรือ `gorilla/mux` ได้ตามความถนัดของทีม

จุดเด่นสำคัญของ Huma v2:

- **OpenAPI 3.1 & JSON Schema Native**: สร้างไฟล์ `/openapi.json`, `/openapi.yaml` และ `/schemas/{name}.json` อัตโนมัติจาก Go type โดยไม่ต้องใช้ code generator หรือ comment annotation พิเศษ
- **Validation จาก Struct Tags ในตัว**: รองรับทั้ง `minLength`, `maxLength`, `minimum`, `maximum`, `pattern`, `enum`, `format`, `maxItems`, `uniqueItems` และ `default`
- **RFC 9457 Problem Details**: ส่ง error response ในรูปแบบมาตรฐาน `application/problem+json` พร้อมระบุ `location`, `message` และ `value` ของทุก field ที่ไม่ผ่านเงื่อนไขในครั้งเดียว (Exhaustive Errors)
- **Custom Resolver สำหรับ Business Rules**: เพิ่มเมธอด `Resolve(ctx huma.Context) []error` ให้ input struct เพื่อทำ normalization หรือตรวจเงื่อนไขข้าม field ก่อนเข้า handler
- **Interactive Docs พร้อมใช้**: เปลี่ยนตัวแสดงผลเอกสารที่ `/docs` ได้ทันที เช่น Stoplight Elements (ค่าเริ่มต้น) หรือ Scalar (`huma.DocsRendererScalar`)
- **ทดสอบง่ายด้วย `humatest`**: มี package `humatest` สำหรับจำลอง HTTP request เพื่อเทสต์ validation, error และ OpenAPI spec ได้ใน unit test โดยไม่ต้องเปิด port จริง

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ Go `1.26.10` และ `github.com/danielgtaylor/huma/v2` เวอร์ชัน `v2.41.0` (เวอร์ชันนี้กำหนดขั้นต่ำ `go >= 1.26.10` ใน `go.mod`)

สร้างโปรเจคใหม่และติดตั้ง `huma/v2`:

{% highlight shell %}
mkdir huma-task-api && cd huma-task-api
go mod init huma-task-api
go get github.com/danielgtaylor/huma/v2
{% endhighlight %}

ไฟล์ `go.mod` ที่ได้จะมี dependency หลักเพียงตัวเดียว:

{% highlight text %}
module huma-task-api

go 1.26.10

require github.com/danielgtaylor/huma/v2 v2.41.0
{% endhighlight %}

## ออกแบบ Input/Output Struct และ Custom Resolver

หัวใจของ Huma คือการประกาศโครงสร้าง Input และ Output ด้วย Go struct โดยระบุตำแหน่งของข้อมูลผ่าน tag เช่น `path`, `query`, `header` หรือฝัง struct `Body` สำหรับ JSON payload

ข้อควรรู้ที่สำคัญคือ **field ใน `Body` ที่ไม่มี `,omitempty` จะถูกถือเป็น `required` โดยอัตโนมัติ** ดังนั้นถ้า field ไหนต้องการให้เป็น optional พร้อมค่า `default` ต้องใส่ `,omitempty` กำกับไว้ด้วย

ตัวอย่างนี้สร้าง `CreateTaskInput` พร้อมเมธอด `Resolve` เพื่อ trim ช่องว่างของ `Title` และตรวจเงื่อนไขข้าม field (งานระดับ `high` ห้ามประเมินเกิน 40 ชั่วโมง):

{% highlight go %}
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"strings"
	"sync"

	"github.com/danielgtaylor/huma/v2"
	"github.com/danielgtaylor/huma/v2/adapters/humago"
)

type Task struct {
	ID            string   `json:"id" doc:"รหัสงาน"`
	Title         string   `json:"title" doc:"ชื่องาน"`
	Priority      string   `json:"priority" enum:"low,medium,high" doc:"ระดับความสำคัญ"`
	EstimateHours int      `json:"estimate_hours" doc:"ชั่วโมงประเมิน"`
	Tags          []string `json:"tags,omitempty" doc:"แท็ก"`
}

type CreateTaskInput struct {
	Body struct {
		Title         string   `json:"title" minLength:"3" maxLength:"100" example:"Build REST API" doc:"ชื่องาน"`
		Priority      string   `json:"priority,omitempty" enum:"low,medium,high" default:"medium" doc:"ระดับความสำคัญ"`
		EstimateHours int      `json:"estimate_hours" minimum:"1" maximum:"160" example:"8" doc:"ชั่วโมงประเมิน"`
		Tags          []string `json:"tags,omitempty" maxItems:"5" uniqueItems:"true" doc:"แท็กไม่ซ้ำกันสูงสุด 5 รายการ"`
	}
}

// Resolve ทำงานอัตโนมัติในขั้นตอน validation ก่อนเข้า handler
func (in *CreateTaskInput) Resolve(ctx huma.Context) []error {
	in.Body.Title = strings.TrimSpace(in.Body.Title)
	if len(in.Body.Title) < 3 {
		return []error{&huma.ErrorDetail{
			Location: "body.title",
			Message:  "title must contain at least 3 non-space characters",
			Value:    in.Body.Title,
		}}
	}
	if in.Body.Priority == "high" && in.Body.EstimateHours > 40 {
		return []error{&huma.ErrorDetail{
			Location: "body.estimate_hours",
			Message:  "high priority task must not exceed 40 hours",
			Value:    in.Body.EstimateHours,
		}}
	}
	return nil
}
{% endhighlight %}

## ลงทะเบียน Route และเปิดใช้งาน Scalar Docs

ในตัวอย่างนี้ใช้ `humago.New` ร่วมกับ `http.NewServeMux()` ของ Go standard library โดยแยกฟังก์ชัน `NewAPIConfig()` และ `RegisterRoutes()` ออกมา เพื่อให้ทั้ง `main()` และไฟล์เทสต์ใช้งานโครงสร้างเดียวกันได้

นอกจากนี้ยังใช้ `huma.Error404NotFound(...)` เพื่อส่ง error ตามมาตรฐาน RFC 9457 เมื่อค้นหาข้อมูลไม่พบ:

{% highlight go %}
type TaskOutput struct {
	Body Task
}

type GetTaskInput struct {
	ID string `path:"id" minLength:"1" example:"task-1" doc:"รหัสงาน"`
}

type ListTasksInput struct {
	Priority string `query:"priority" enum:"low,medium,high" required:"false" doc:"กรองตามระดับความสำคัญ"`
}

type ListTasksOutput struct {
	Body struct {
		Items []Task `json:"items" doc:"รายการงานทั้งหมด"`
		Total int    `json:"total" doc:"จำนวนรายการที่พบ"`
	}
}

type TaskStore struct {
	mu    sync.RWMutex
	seq   int
	tasks map[string]Task
}

func NewTaskStore() *TaskStore {
	return &TaskStore{
		tasks: make(map[string]Task),
	}
}

func RegisterRoutes(api huma.API, store *TaskStore) {
	huma.Register(api, huma.Operation{
		OperationID: "create-task",
		Method:      http.MethodPost,
		Path:        "/tasks",
		Summary:     "Create a new task",
		Description: "สร้างงานใหม่พร้อมตรวจสอบ JSON Schema และกติกาทางธุรกิจ",
		Tags:        []string{"Tasks"},
	}, func(ctx context.Context, input *CreateTaskInput) (*TaskOutput, error) {
		store.mu.Lock()
		defer store.mu.Unlock()

		store.seq++
		id := fmt.Sprintf("task-%d", store.seq)
		task := Task{
			ID:            id,
			Title:         input.Body.Title,
			Priority:      input.Body.Priority,
			EstimateHours: input.Body.EstimateHours,
			Tags:          input.Body.Tags,
		}
		store.tasks[id] = task

		return &TaskOutput{Body: task}, nil
	})

	huma.Register(api, huma.Operation{
		OperationID: "list-tasks",
		Method:      http.MethodGet,
		Path:        "/tasks",
		Summary:     "List tasks",
		Tags:        []string{"Tasks"},
	}, func(ctx context.Context, input *ListTasksInput) (*ListTasksOutput, error) {
		store.mu.RLock()
		defer store.mu.RUnlock()

		items := make([]Task, 0, len(store.tasks))
		for _, t := range store.tasks {
			if input.Priority != "" && t.Priority != input.Priority {
				continue
			}
			items = append(items, t)
		}

		out := &ListTasksOutput{}
		out.Body.Items = items
		out.Body.Total = len(items)
		return out, nil
	})

	huma.Register(api, huma.Operation{
		OperationID: "get-task",
		Method:      http.MethodGet,
		Path:        "/tasks/{id}",
		Summary:     "Get task by ID",
		Tags:        []string{"Tasks"},
	}, func(ctx context.Context, input *GetTaskInput) (*TaskOutput, error) {
		store.mu.RLock()
		defer store.mu.RUnlock()

		task, ok := store.tasks[input.ID]
		if !ok {
			return nil, huma.Error404NotFound(fmt.Sprintf("task %q not found", input.ID))
		}
		return &TaskOutput{Body: task}, nil
	})
}

func NewAPIConfig() huma.Config {
	cfg := huma.DefaultConfig("Task API", "1.0.0")
	cfg.DocsRenderer = huma.DocsRendererScalar
	return cfg
}

func main() {
	mux := http.NewServeMux()
	api := humago.New(mux, NewAPIConfig())
	RegisterRoutes(api, NewTaskStore())

	log.Println("Server listening on http://localhost:8080")
	log.Println("API Docs available at http://localhost:8080/docs")
	log.Fatal(http.ListenAndServe(":8080", mux))
}
{% endhighlight %}

หากต้องการเปลี่ยนไปใช้ router ตัวอื่นอย่าง `chi` หรือ `gin` ในอนาคต ก็เพียงเปลี่ยนบรรทัดสร้าง `api` จาก `humago.New(...)` เป็น `humachi.New(...)` หรือ `humagin.New(...)` โดยไม่ต้องแก้ handler หรือ struct ที่เขียนไว้เลย

## ทดสอบ API และ OpenAPI Spec ด้วย humatest

Huma มีแพ็คเกจ `humatest` สำหรับเขียน integration test แบบเร็ว ๆ โดยส่ง `NewAPIConfig()` เข้าไปใน `humatest.New(t, NewAPIConfig())` เพื่อให้ทั้ง route, validation, `/openapi.json` และ `/docs` ทำงานครบเหมือนตอนรันจริง

ตัวอย่างไฟล์ `main_test.go`:

{% highlight go %}
package main

import (
	"encoding/json"
	"net/http"
	"strings"
	"testing"

	"github.com/danielgtaylor/huma/v2/humatest"
)

func TestTaskLifecycleAndValidation(t *testing.T) {
	_, api := humatest.New(t, NewAPIConfig())
	store := NewTaskStore()
	RegisterRoutes(api, store)

	// 1. สร้างงานใหม่ (ไม่ส่ง priority ระบบจะเติมค่า default "medium" ให้อัตโนมัติ)
	resp := api.Post("/tasks", map[string]any{
		"title":          "Write Huma guide",
		"estimate_hours": 6,
		"tags":           []string{"go", "openapi"},
	})
	if resp.Code != http.StatusOK {
		t.Fatalf("expected 200, got %d: %s", resp.Code, resp.Body.String())
	}

	var created Task
	if err := json.Unmarshal(resp.Body.Bytes(), &created); err != nil {
		t.Fatalf("unmarshal created task: %v", err)
	}
	if created.ID != "task-1" || created.Priority != "medium" {
		t.Fatalf("unexpected created task: %+v", created)
	}

	// 2. ดึงข้อมูลและทดสอบ query filter
	getResp := api.Get("/tasks/task-1")
	if getResp.Code != http.StatusOK {
		t.Fatalf("expected 200 on GET, got %d", getResp.Code)
	}
	listResp := api.Get("/tasks?priority=medium")
	if listResp.Code != http.StatusOK || !strings.Contains(listResp.Body.String(), `"total":1`) {
		t.Fatalf("unexpected list response %d: %s", listResp.Code, listResp.Body.String())
	}

	// 3. ตรวจสอบ Validation Error รูปแบบ RFC 9457 (422)
	invalidResp := api.Post("/tasks", map[string]any{
		"title":          "Hi",
		"estimate_hours": 0,
	})
	if invalidResp.Code != http.StatusUnprocessableEntity {
		t.Fatalf("expected 422, got %d: %s", invalidResp.Code, invalidResp.Body.String())
	}
	if ct := invalidResp.Header().Get("Content-Type"); !strings.Contains(ct, "application/problem+json") {
		t.Fatalf("expected application/problem+json, got %q", ct)
	}
	if !strings.Contains(invalidResp.Body.String(), "body.title") {
		t.Fatalf("expected body.title in error response: %s", invalidResp.Body.String())
	}

	// 4. ตรวจสอบ Business Rule จาก Custom Resolver (422)
	ruleResp := api.Post("/tasks", map[string]any{
		"title":          "Huge critical migration",
		"priority":       "high",
		"estimate_hours": 80,
	})
	if ruleResp.Code != http.StatusUnprocessableEntity {
		t.Fatalf("expected 422 from resolver, got %d: %s", ruleResp.Code, ruleResp.Body.String())
	}
	if !strings.Contains(ruleResp.Body.String(), "high priority task must not exceed 40 hours") {
		t.Fatalf("unexpected resolver error body: %s", ruleResp.Body.String())
	}

	// 5. ตรวจสอบ 404 Not Found
	missingResp := api.Get("/tasks/task-999")
	if missingResp.Code != http.StatusNotFound {
		t.Fatalf("expected 404, got %d", missingResp.Code)
	}

	// 6. ตรวจสอบ OpenAPI 3.1 และหน้าเอกสาร Scalar
	specResp := api.Get("/openapi.json")
	if specResp.Code != http.StatusOK {
		t.Fatalf("expected 200 on /openapi.json, got %d", specResp.Code)
	}
	if !strings.Contains(specResp.Body.String(), `"openapi":"3.1.0"`) {
		t.Fatalf("expected OpenAPI 3.1.0 in spec: %s", specResp.Body.String())
	}

	docsResp := api.Get("/docs")
	if docsResp.Code != http.StatusOK || !strings.Contains(docsResp.Body.String(), "scalar") {
		t.Fatalf("expected Scalar docs page, got %d", docsResp.Code)
	}
}
{% endhighlight %}

รันคำสั่งทดสอบ:

{% highlight shell %}
go test -v ./...
{% endhighlight %}

เมื่อส่ง payload ที่ผิดหลายจุดพร้อมกัน (เช่น `title: "Hi"` และ `estimate_hours: 0`) Huma จะรวบรวม error ทั้งจาก JSON Schema และจาก `Resolve()` ส่งกลับมาในครั้งเดียวแบบ `application/problem+json`:

{% highlight json %}
{
  "$schema": "http://localhost/schemas/ErrorModel.json",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "validation failed",
  "errors": [
    {
      "message": "expected number >= 1",
      "location": "body.estimate_hours",
      "value": 0
    },
    {
      "message": "expected length >= 3",
      "location": "body.title",
      "value": "Hi"
    },
    {
      "message": "title must contain at least 3 non-space characters",
      "location": "body.title",
      "value": "Hi"
    }
  ]
}
{% endhighlight %}

## ข้อสังเกตและแนวทางใช้งานจริง

1. **แยก Validation Tag กับ Resolver ให้ชัด**: อะไรที่อธิบายได้ด้วย JSON Schema เช่น `minLength`, `minimum`, `enum`, `format:"email"` ให้ใช้ struct tag เพื่อให้ออกไปปรากฏใน OpenAPI spec ด้วย ส่วนเงื่อนไขที่ต้องคำนวณข้าม field หรือเช็ค state ภายนอกค่อยเขียนใน `Resolve()`
2. **อย่าลืม `,omitempty` กับค่า `default`**: ถ้า field ใน request body มีค่า `default` แต่ต้องการให้ client ละเว้นได้ ต้องใส่ `,omitempty` เสมอ ไม่อย่างนั้น Huma จะบังคับเป็น required property
3. **เปิดใช้ Docs และ OpenAPI spec ตั้งแต่เริ่ม**: เพราะ frontend หรือทีม QA สามารถดู `/docs` หรือดึง `/openapi.json` ไปสร้าง client SDK ต่อได้ทันทีโดยไม่มีปัญหา spec ล้าสมัย

## สรุป

`Huma v2` ช่วยลดช่องว่างระหว่างโค้ด Go, input validation, error format และเอกสาร OpenAPI 3.1 ได้อย่างลงตัว โดยไม่บังคับให้ทิ้ง router เดิมที่ทีมใช้อยู่ ใครที่กำลังเริ่มต้นทำ REST API หรือ microservice ด้วยภาษา Go และอยากได้ระบบที่ schema-first, มีมาตรฐาน RFC 9457 และเทสต์ง่ายด้วย `humatest` แนะนำให้ลองหยิบ Huma v2 ไปใช้งานดูครับ
