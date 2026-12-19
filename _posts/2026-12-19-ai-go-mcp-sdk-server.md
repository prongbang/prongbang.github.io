---
layout: post
title: "[AI] สร้าง MCP Server ด้วย Official Go SDK (modelcontextprotocol/go-sdk)"
short_description: "แนะนำ github.com/modelcontextprotocol/go-sdk SDK อย่างเป็นทางการสำหรับภาษา Go ในการสร้าง Model Context Protocol (MCP) Server รองรับ Typed Tool พร้อม JSON Schema Validation อัตโนมัติ, Resource Template, Prompt, Streamable HTTP และ In-Memory Testing"
date: 2026-12-19 19:55:00 +0700
categories: [ai]
tags: [ai, golang]
cover_image: /assets/images/ai/2.png
author: "Devไปวันๆ"
---

เวลาที่เราอยากให้ AI Client อย่าง Claude, Cursor หรือ Coding Agent สามารถเข้าถึงข้อมูลภายในระบบ เรียกใช้ Internal API หรือดึงคู่มือ Runbook มาประกอบการวิเคราะห์ปัญหาได้โดยตรง มาตรฐานที่ถูกใช้งานแพร่หลายที่สุดในตอนนี้คือ **Model Context Protocol (MCP)** ซึ่งทำหน้าที่เป็นตัวกลางเชื่อมระหว่าง AI Client กับเครื่องมือและแหล่งข้อมูลภายนอก

สำหรับนักพัฒนาภาษา Go ปัจจุบันมี **`modelcontextprotocol/go-sdk`** ซึ่งเป็น **Official Go SDK** ที่พัฒนาและดูแลร่วมกันโดย Model Context Protocol และทีม Go จาก Google จุดเด่นคือออกแบบมาตามสำนวนภาษา Go อย่างแท้จริง รองรับ Go Generics สำหรับทำ Typed Tool, ตรวจสอบ JSON Schema อัตโนมัติ, รองรับทั้ง `StdioTransport` และ `StreamableHTTPHandler` รวมถึงมี `InMemoryTransport` ให้เขียน `go test` ทดสอบ Client–Server ได้ทันทีโดยไม่ต้องเปิดพอร์ตจริง

Repository: [github.com/modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk)

## MCP Go SDK คืออะไร และมีจุดเด่นอะไรบ้าง

`github.com/modelcontextprotocol/go-sdk/mcp` แยกองค์ประกอบหลักของ MCP Server ออกเป็น 3 ส่วนสำคัญ คือ **Tools** (ฟังก์ชันที่ให้ AI เรียกทำงาน), **Resources** (ข้อมูลหรือเอกสารที่ให้ AI อ่าน) และ **Prompts** (เทมเพลตคำสั่งสำเร็จรูปสำหรับผู้ใช้) โดยมีจุดเด่นที่ช่วยให้โค้ดสะอาดและปลอดภัยในงาน Production ดังนี้:

- **Typed Tool ด้วย Generics (`mcp.AddTool[In, Out]`)**: เพียงนิยาม Go Struct สำหรับ Input และ Output พร้อม struct tag `json` และ `jsonschema` ตัว SDK จะสร้าง Input/Output JSON Schema ให้อัตโนมัติ (ผ่าน `github.com/google/jsonschema-go`), unmarshal อาร์กิวเมนต์ และ **validate input ก่อนเรียก handler**
- **แยก Protocol Error ออกจาก Tool Error อัตโนมัติ**: เมื่อฟังก์ชัน Tool คืนค่า `error` กลับไป ตัว SDK จะห่อข้อความ error ไว้ใน `CallToolResult.Content` และตั้งค่า `IsError = true` ตามสเปก MCP เพื่อให้นำไปบอก AI แก้ไขพารามิเตอร์ต่อได้โดยไม่ทำให้การเชื่อมต่อหลุด
- **Structured Output ในตัว**: นอกเหนือจาก `TextContent` แล้ว Output struct ยังถูกใส่ลงใน `StructuredContent` ให้อัตโนมัติ ทำให้ AI Client หรือโปรแกรมฝั่งรับอ่านข้อมูลแบบมีโครงสร้างได้ทันที
- **Static Resource & URI Template**: รองรับทั้ง URI แบบคงที่ด้วย `AddResource` และ URI แบบมีพารามิเตอร์ด้วย `AddResourceTemplate` (เช่น `ops://services/{name}`) พร้อม `mcp.ResourceNotFoundError(uri)` เมื่อไม่พบข้อมูล
- **รองรับหลาย Transport**: ใช้ `&mcp.StdioTransport{}` สำหรับให้ Desktop AI Client เรียกทำงานแบบ subprocess หรือใช้ `mcp.NewStreamableHTTPHandler(...)` ร่วมกับ `net/http` มาตรฐานของ Go สำหรับให้บริการผ่าน HTTP/SSE
- **ทดสอบง่ายด้วย `mcp.NewInMemoryTransports()`**: จำลองท่อสื่อสารระหว่าง Server กับ Client ในหน่วยความจำได้โดยตรง รันผ่าน `go test` ในระดับมิลลิวินาที

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างในบทความนี้ทดสอบจริงกับ Go `1.26.4` และ `github.com/modelcontextprotocol/go-sdk` เวอร์ชัน `v1.9.1`

สร้างโปรเจคใหม่และติดตั้ง package `mcp`:

{% highlight shell %}
mkdir mcp-demo && cd mcp-demo
go mod init mcp-demo
go get github.com/modelcontextprotocol/go-sdk/mcp@v1.9.1
{% endhighlight %}

ไฟล์ `go.mod` จะอ้างอิงโมดูลหลักดังนี้:

{% highlight text %}
module mcp-demo

go 1.26.4

require github.com/modelcontextprotocol/go-sdk v1.9.1
{% endhighlight %}

## ออกแบบ Typed Tool ด้วย `mcp.AddTool`

ลองสร้างตัวอย่าง **Ops Assistant MCP Server** สำหรับช่วยเช็กสถานะของ internal service เช่น `auth-api` และ `billing-worker`

ข้อสังเกตของ struct tag `jsonschema`:
- ฟิลด์ที่ไม่มี `,omitempty` ใน tag `json` จะถูกกำหนดเป็น `required` ใน JSON Schema โดยอัตโนมัติ
- คำอธิบายใน tag `jsonschema:"..."` จะถูกส่งไปให้ AI Model อ่านเพื่อเข้าใจความหมายของแต่ละพารามิเตอร์

สร้างไฟล์ `main.go` และประกาศโครงสร้างข้อมูลพร้อม `NewOpsServer()`:

{% highlight go %}
package main

import (
	"context"
	"flag"
	"fmt"
	"log"
	"net/http"
	"os"
	"strings"

	"github.com/modelcontextprotocol/go-sdk/mcp"
)

type ServiceStatus struct {
	Name      string `json:"name"`
	Status    string `json:"status"`
	LatencyMs int    `json:"latency_ms"`
	Owner     string `json:"owner"`
}

type CheckServiceInput struct {
	Service     string `json:"service" jsonschema:"ชื่อ service ที่ต้องการตรวจสอบ เช่น auth-api หรือ billing-worker"`
	IncludeMeta bool   `json:"include_meta,omitempty" jsonschema:"ระบุ true เพื่อแนบข้อมูลทีมผู้ดูแล"`
}

type CheckServiceOutput struct {
	Service   string `json:"service" jsonschema:"ชื่อ service"`
	Healthy   bool   `json:"healthy" jsonschema:"สถานะความพร้อมใช้งาน"`
	LatencyMs int    `json:"latency_ms" jsonschema:"เวลาตอบสนองเฉลี่ยหน่วยมิลลิวินาที"`
	Summary   string `json:"summary" jsonschema:"ข้อความสรุปสถานะ"`
}

var serviceCatalog = map[string]ServiceStatus{
	"auth-api": {
		Name:      "auth-api",
		Status:    "healthy",
		LatencyMs: 18,
		Owner:     "platform-security",
	},
	"billing-worker": {
		Name:      "billing-worker",
		Status:    "degraded",
		LatencyMs: 420,
		Owner:     "payments-core",
	},
}

func NewOpsServer() *mcp.Server {
	server := mcp.NewServer(&mcp.Implementation{
		Name:    "ops-assistant-mcp",
		Version: "v1.0.0",
	}, nil)

	// 1. Typed Tool: ตรวจสอบสถานะ Service พร้อม JSON Schema Validation อัตโนมัติ
	mcp.AddTool(server, &mcp.Tool{
		Name:        "check_service_health",
		Description: "Check real-time health status and latency of an internal service",
	}, func(ctx context.Context, req *mcp.CallToolRequest, input CheckServiceInput) (*mcp.CallToolResult, CheckServiceOutput, error) {
		key := strings.TrimSpace(strings.ToLower(input.Service))
		svc, ok := serviceCatalog[key]
		if !ok {
			return nil, CheckServiceOutput{}, fmt.Errorf("service %q not found in catalog", input.Service)
		}

		healthy := svc.Status == "healthy"
		summary := fmt.Sprintf("%s is %s (%dms)", svc.Name, svc.Status, svc.LatencyMs)
		if input.IncludeMeta {
			summary = fmt.Sprintf("%s | owner=%s", summary, svc.Owner)
		}

		return nil, CheckServiceOutput{
			Service:   svc.Name,
			Healthy:   healthy,
			LatencyMs: svc.LatencyMs,
			Summary:   summary,
		}, nil
	})
{% endhighlight %}

จะเห็นว่า handler ของ `mcp.AddTool` สามารถคืน `*mcp.CallToolResult` เป็น `nil` ได้เลยเมื่อต้องการใช้การแปลงผลลัพธ์จาก `CheckServiceOutput` อัตโนมัติ โดยตัว SDK จะแปลง struct เป็น JSON text content และเติมค่า `StructuredContent` ให้ครบถ้วน

## เพิ่ม Resources, Resource Templates และ Prompts

ต่อมาใน `NewOpsServer()` เดียวกัน เราสามารถลงทะเบียน **Static Resource** สำหรับคู่มือ Runbook, **Resource Template** สำหรับเปิดดูสถานะราย service ตาม URI และ **Prompt Template** สำหรับสั่งวิเคราะห์เหตุขัดข้อง:

{% highlight go %}
	// 2. Static Resource: คู่มือรับมือเหตุขัดข้อง (Runbook)
	server.AddResource(&mcp.Resource{
		URI:         "ops://runbook/incident",
		Name:        "incident-runbook",
		Description: "ขั้นตอนมาตรฐานเมื่อเกิดเหตุขัดข้องใน Production",
		MIMEType:    "text/markdown",
	}, func(ctx context.Context, req *mcp.ReadResourceRequest) (*mcp.ReadResourceResult, error) {
		return &mcp.ReadResourceResult{
			Contents: []*mcp.ResourceContents{
				{
					URI:      req.Params.URI,
					MIMEType: "text/markdown",
					Text:     "# Incident Runbook\n1. Check service health via check_service_health\n2. Escalate to owning team if latency > 300ms\n",
				},
			},
		}, nil
	})

	// 3. Resource Template: อ่านข้อมูลตามชื่อ service แบบ dynamic
	server.AddResourceTemplate(&mcp.ResourceTemplate{
		URITemplate: "ops://services/{name}",
		Name:        "service-profile",
		Description: "ข้อมูลรายละเอียดของ service ตามชื่อ",
		MIMEType:    "text/plain",
	}, func(ctx context.Context, req *mcp.ReadResourceRequest) (*mcp.ReadResourceResult, error) {
		name := strings.TrimPrefix(req.Params.URI, "ops://services/")
		svc, ok := serviceCatalog[name]
		if !ok {
			return nil, mcp.ResourceNotFoundError(req.Params.URI)
		}
		return &mcp.ReadResourceResult{
			Contents: []*mcp.ResourceContents{
				{
					URI:      req.Params.URI,
					MIMEType: "text/plain",
					Text:     fmt.Sprintf("service=%s status=%s latency=%dms owner=%s", svc.Name, svc.Status, svc.LatencyMs, svc.Owner),
				},
			},
		}, nil
	})

	// 4. Prompt Template: สร้าง Prompt วิเคราะห์เหตุขัดข้องให้ AI Client
	server.AddPrompt(&mcp.Prompt{
		Name:        "triage_incident",
		Description: "Generate a structured incident triage prompt for a given service",
		Arguments: []*mcp.PromptArgument{
			{
				Name:        "service",
				Description: "ชื่อ service ที่เกิดปัญหา",
				Required:    true,
			},
		},
	}, func(ctx context.Context, req *mcp.GetPromptRequest) (*mcp.GetPromptResult, error) {
		serviceName := req.Params.Arguments["service"]
		return &mcp.GetPromptResult{
			Description: "Incident triage instructions",
			Messages: []*mcp.PromptMessage{
				{
					Role: "user",
					Content: &mcp.TextContent{
						Text: fmt.Sprintf("วิเคราะห์อาการผิดปกติของ service %q โดยเรียก tool check_service_health และอ้างอิงขั้นตอนจาก resource ops://runbook/incident", serviceName),
					},
				},
			},
		}, nil
	})

	return server
}
{% endhighlight %}

ข้อควรระวังสำหรับ `AddResource` และ `AddResourceTemplate` คือ URI ที่ลงทะเบียนต้องเป็น **Absolute URI** ที่มี scheme ชัดเจน (เช่น `ops://...` หรือ `file:///...`) มิฉะนั้น SDK จะ panic ทันทีตอนเริ่มรันเพื่อป้องกันการตั้งค่าผิดพลาด และถ้า Client ส่งคำขอ `prompts/get` โดยขาด argument ที่ตั้ง `Required: true` ไว้ ตัว SDK ก็จะ reject ด้วย invalid-params error ให้ก่อนถึง handler ของเราเช่นกัน

## รองรับทั้ง `StdioTransport` และ `StreamableHTTPHandler`

จุดแข็งอีกข้อของ `go-sdk` คือเราเขียน `NewOpsServer()` เพียงชุดเดียว แล้วเลือกเปิดใช้งานได้ทั้งโหมด Local CLI ผ่าน `StdioTransport` (สำหรับ Claude Desktop, Cursor หรือ Antigravity) และโหมด Remote HTTP Server ผ่าน `StreamableHTTPHandler` บน `net/http` มาตรฐาน:

{% highlight go %}
func NewHTTPHandler() http.Handler {
	sharedServer := NewOpsServer()
	handler := mcp.NewStreamableHTTPHandler(func(r *http.Request) *mcp.Server {
		return sharedServer
	}, &mcp.StreamableHTTPOptions{
		JSONResponse: true,
	})

	mux := http.NewServeMux()
	mux.Handle("/mcp", handler)
	return mux
}

func main() {
	httpAddr := flag.String("http", "", "run streamable HTTP server on addr (e.g. :8080)")
	flag.Parse()

	ctx := context.Background()
	if *httpAddr != "" {
		log.Printf("MCP Streamable HTTP server listening on %s/mcp", *httpAddr)
		if err := http.ListenAndServe(*httpAddr, NewHTTPHandler()); err != nil {
			log.Fatal(err)
		}
		return
	}

	// Default: StdioTransport สำหรับ AI Client อย่าง Claude Desktop, Cursor หรือ CLI
	server := NewOpsServer()
	if err := server.Run(ctx, &mcp.StdioTransport{}); err != nil {
		fmt.Fprintf(os.Stderr, "mcp server stopped: %v\n", err)
		os.Exit(1)
	}
}
{% endhighlight %}

สำหรับ `StreamableHTTPOptions` ยังมีออปชันสำคัญสำหรับงาน Production อีกหลายตัว เช่น:
- `Stateless: true` สำหรับเซิร์ฟเวอร์แบบไร้สถานะที่ไม่ต้องผูก `Mcp-Session-Id` (เหมาะกับ Serverless / Load Balancer)
- `SessionTimeout` สำหรับปิด idle session อัตโนมัติ
- `MaxRequestBodyBytes` สำหรับจำกัดขนาด payload เพื่อป้องกัน memory exhaustion
- **DNS Rebinding Protection ในตัว**: โดยค่าเริ่มต้น หาก request วิ่งเข้ามาทาง localhost แต่มี `Host` header ที่ไม่ใช่ localhost ตัว handler จะบล็อกด้วย `403 Forbidden` ให้อัตโนมัติ

## ทดสอบด้วย `InMemoryTransport` และ `httptest`

การทดสอบ MCP Server ใน Go ทำได้สะดวกมากโดยไม่ต้องต่อกับ LLM จริง เราสามารถสร้างไฟล์ `main_test.go` เพื่อทดสอบทั้งแบบ In-Memory (`mcp.NewInMemoryTransports()`) และแบบ End-to-End ผ่าน HTTP (`httptest.NewServer` + `mcp.StreamableClientTransport`):

{% highlight go %}
package main

import (
	"context"
	"net/http/httptest"
	"strings"
	"testing"

	"github.com/modelcontextprotocol/go-sdk/mcp"
)

func TestOpsServer_InMemory(t *testing.T) {
	ctx := context.Background()
	server := NewOpsServer()

	serverTransport, clientTransport := mcp.NewInMemoryTransports()
	serverSession, err := server.Connect(ctx, serverTransport, nil)
	if err != nil {
		t.Fatalf("server.Connect: %v", err)
	}
	defer serverSession.Close()

	client := mcp.NewClient(&mcp.Implementation{
		Name:    "test-client",
		Version: "v1.0.0",
	}, nil)
	clientSession, err := client.Connect(ctx, clientTransport, nil)
	if err != nil {
		t.Fatalf("client.Connect: %v", err)
	}
	defer clientSession.Close()

	// 1. ทดสอบเรียก Tool สำเร็จและตรวจสอบ StructuredContent
	res, err := clientSession.CallTool(ctx, &mcp.CallToolParams{
		Name: "check_service_health",
		Arguments: map[string]any{
			"service":      "billing-worker",
			"include_meta": true,
		},
	})
	if err != nil {
		t.Fatalf("CallTool failed: %v", err)
	}
	if res.IsError {
		t.Fatalf("expected non-error tool result, got error")
	}
	textContent, ok := res.Content[0].(*mcp.TextContent)
	if !ok || !strings.Contains(textContent.Text, "payments-core") {
		t.Fatalf("unexpected tool output: %#v", res.Content)
	}
	if res.StructuredContent == nil {
		t.Fatalf("expected StructuredContent to be populated")
	}

	// 2. ทดสอบกรณีไม่พบ service -> SDK จะตั้ง IsError = true ใน CallToolResult
	errRes, err := clientSession.CallTool(ctx, &mcp.CallToolParams{
		Name:      "check_service_health",
		Arguments: map[string]any{"service": "unknown-svc"},
	})
	if err != nil {
		t.Fatalf("unexpected protocol error: %v", err)
	}
	if !errRes.IsError {
		t.Fatalf("expected IsError=true for missing service")
	}

	// 3. ทดสอบอ่าน Static Resource และ Resource Template
	runbookRes, err := clientSession.ReadResource(ctx, &mcp.ReadResourceParams{
		URI: "ops://runbook/incident",
	})
	if err != nil {
		t.Fatalf("ReadResource static failed: %v", err)
	}
	if len(runbookRes.Contents) != 1 || !strings.Contains(runbookRes.Contents[0].Text, "Incident Runbook") {
		t.Fatalf("unexpected runbook contents: %#v", runbookRes.Contents)
	}

	readRes, err := clientSession.ReadResource(ctx, &mcp.ReadResourceParams{
		URI: "ops://services/auth-api",
	})
	if err != nil {
		t.Fatalf("ReadResource template failed: %v", err)
	}
	if len(readRes.Contents) != 1 || !strings.Contains(readRes.Contents[0].Text, "platform-security") {
		t.Fatalf("unexpected resource contents: %#v", readRes.Contents)
	}

	if _, err := clientSession.ReadResource(ctx, &mcp.ReadResourceParams{
		URI: "ops://services/missing",
	}); err == nil {
		t.Fatalf("expected error for missing resource")
	}

	// 4. ทดสอบ Prompt Template
	promptRes, err := clientSession.GetPrompt(ctx, &mcp.GetPromptParams{
		Name:      "triage_incident",
		Arguments: map[string]string{"service": "billing-worker"},
	})
	if err != nil {
		t.Fatalf("GetPrompt failed: %v", err)
	}
	if len(promptRes.Messages) != 1 {
		t.Fatalf("expected 1 prompt message, got %d", len(promptRes.Messages))
	}
}

func TestOpsServer_StreamableHTTP(t *testing.T) {
	ctx := context.Background()
	ts := httptest.NewServer(NewHTTPHandler())
	defer ts.Close()

	client := mcp.NewClient(&mcp.Implementation{
		Name:    "http-test-client",
		Version: "v1.0.0",
	}, nil)
	session, err := client.Connect(ctx, &mcp.StreamableClientTransport{
		Endpoint:             ts.URL + "/mcp",
		DisableStandaloneSSE: true,
	}, nil)
	if err != nil {
		t.Fatalf("HTTP client.Connect: %v", err)
	}
	defer session.Close()

	tools, err := session.ListTools(ctx, nil)
	if err != nil {
		t.Fatalf("ListTools failed: %v", err)
	}
	if len(tools.Tools) != 1 || tools.Tools[0].Name != "check_service_health" {
		t.Fatalf("unexpected tools: %#v", tools.Tools)
	}

	res, err := session.CallTool(ctx, &mcp.CallToolParams{
		Name:      "check_service_health",
		Arguments: map[string]any{"service": "auth-api"},
	})
	if err != nil || res.IsError {
		t.Fatalf("CallTool over HTTP failed: err=%v isError=%v", err, res.IsError)
	}
}
{% endhighlight %}

รันตรวจสอบด้วยคำสั่ง:

{% highlight shell %}
go vet ./... && go build ./... && go test -v ./...
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
=== RUN   TestOpsServer_InMemory
--- PASS: TestOpsServer_InMemory (0.00s)
=== RUN   TestOpsServer_StreamableHTTP
--- PASS: TestOpsServer_StreamableHTTP (0.00s)
PASS
ok  	mcp-demo	0.415s
{% endhighlight %}

## นำไปเชื่อมต่อกับ AI Client

เมื่อทดสอบเสร็จแล้ว สามารถ build binary เพื่อนำไปเสียบเข้ากับ AI Client ในเครื่องได้ทันที:

{% highlight shell %}
go build -o ops-assistant-mcp .
{% endhighlight %}

หรือถ้าต้องการรันเป็น HTTP Service สำหรับให้ทีมหรือ Agent ภายนอกเรียกใช้งานผ่าน `/mcp`:

{% highlight shell %}
./ops-assistant-mcp -http :8080
{% endhighlight %}

## สรุป

`github.com/modelcontextprotocol/go-sdk` ช่วยให้การสร้าง MCP Server ด้วยภาษา Go เป็นเรื่องตรงไปตรงมาและปลอดภัยระดับ Production ด้วย **Typed Tool (`mcp.AddTool`)** ที่ช่วยสร้างและตรวจ JSON Schema ให้ครบโดยไม่ต้องเขียน boilerplate เอง รองรับทั้ง **Resources**, **Prompts**, **StdioTransport** และ **StreamableHTTPHandler** รวมถึงชุดทดสอบ **In-Memory** ที่ช่วยให้มั่นใจว่าเครื่องมือที่ส่งให้ AI ใช้งานทำงานได้ถูกต้องทุกครั้งก่อน deploy
