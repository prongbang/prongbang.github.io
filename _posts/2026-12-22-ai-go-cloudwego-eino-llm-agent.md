---
layout: post
title: "[AI] สร้าง AI Agent และ LLM Graph Workflow ในภาษา Go ด้วย CloudWeGo Eino"
short_description: "แนะนำ cloudwego/eino เฟรมเวิร์กสำหรับสร้างแอปพลิเคชัน LLM และ AI Agent ในภาษา Go รองรับ Type-Safe Graph, Prompt Template, utils.InferTool, ReAct Agent, Streaming และ Callbacks สำหรับ Observability"
date: 2026-12-22 13:20:00 +0700
categories: [ai]
tags: [ai, golang]
cover_image: /assets/images/ai/4.png
author: "Devไปวันๆ"
---

เวลาพัฒนาแอปพลิเคชันสาย **LLM และ AI Agent** ในงาน Production นักพัฒนาส่วนใหญ่คุ้นเคยกับเฟรมเวิร์กฝั่ง Python อย่าง LangChain หรือ LangGraph แต่พอขยับมาสร้าง Backend ที่ต้องการ **Concurrency สูง, Static Type Safety และ Binary ที่ deploy ง่าย** ในภาษา Go มักจะต้องเขียนโค้ดต่อ API, จัดการ Streaming Chunk, วน Loop เรียก Tool และดัก Tracing เองทั้งหมด

**`CloudWeGo Eino`** (`github.com/cloudwego/eino`) เป็นเฟรมเวิร์กพัฒนาแอปพลิเคชัน LLM ในภาษา Go ที่พัฒนาโดยทีม CloudWeGo (ByteDance) โดยออกแบบแนวคิดการประกอบ Component และ Graph Orchestration ให้เข้ากับ Go Generics โดยเฉพาะ ช่วยให้คอมไพเลอร์ตรวจจับชนิดข้อมูลระหว่าง Node ใน Flow ได้ตั้งแต่ตอน Compile พร้อมระบบจัดการ Stream และ Callback ในตัว

Repository: [github.com/cloudwego/eino](https://github.com/cloudwego/eino)

## Eino คืออะไร และมีจุดเด่นอะไรบ้าง

แกนหลักของ Eino แบ่งออกเป็น **Components** (หน่วยย่อยมาตรฐาน เช่น ChatModel, Prompt, Tool, Retriever, Embedding) และ **Compose** (ระบบประกอบ Flow ทั้งแบบ Chain, Graph และ Workflow) โดยมีจุดเด่นสำคัญดังนี้:

- **Type-Safe Graph & Branch Orchestration (`compose.NewGraph[I, O]`)**: เชื่อมต่อ Node ด้วย Go Generics หาก Input/Output ระหว่าง Node ไม่ตรงกันจะฟ้องตั้งแต่ตอน Compile หรือสร้าง Graph พร้อมรองรับ Conditional Branching, Cyclic Graph (สำหรับ Agent Loop) และ Local State ระหว่าง Node (`compose.WithGenLocalState`)
- **Infer Tool Schema อัตโนมัติ (`utils.InferTool`)**: แปลง Go Struct และ Function ให้เป็น `tool.InvokableTool` พร้อมสร้าง JSON Schema จาก struct tag (`json`, `jsonschema`, `jsonschema_description`) รวมถึง Unmarshal arguments และ Marshal ผลลัพธ์ให้อัตโนมัติ
- **ReAct Agent สำเร็จรูป (`react.NewAgent`)**: สร้าง Reasoning + Acting Agent Loop (Model → Tools → Model) ได้ทันที และสามารถ `ExportGraph()` เพื่อนำไปฝังเป็น Node ย่อยภายใน Graph ใหญ่ได้
- **จัดการ Streaming แบบ End-to-End**: รองรับทั้ง `Invoke`/`Generate` และ `Stream` โดย Eino จัดการการคัดลอก รวม (Concat) และแปลง Stream ระหว่าง Node ให้อัตโนมัติ
- **Safe Tool Binding (`model.ToolCallingChatModel`)**: เมธอด `WithTools(tools)` คืนค่า ChatModel instance ใหม่โดยไม่ mutate receiver เดิม ทำให้แชร์ Base Model ข้าม Goroutine ได้อย่างปลอดภัย
- **Aspect & Callbacks (`callbacks.HandlerBuilder`)**: ดักจับจังหวะ `OnStart`, `OnEnd`, `OnEndWithStreamOutput` และ `OnError` เพื่อเก็บ Token Usage, Latency หรือส่ง Trace ออกไปยังระบบ Observability ได้โดยไม่ปะปนกับ Business Logic

| องค์ประกอบ | แพ็กเกจหลักใน Eino | หน้าที่หลัก |
| --- | --- | --- |
| **Prompt Template** | `components/prompt` | จัดรูปข้อความจากตัวแปรด้วย `FromMessages` (`FString`, `GoTemplate`, `Jinja2`) |
| **Chat Model** | `components/model` | อินเทอร์เฟซ `ToolCallingChatModel` (`Generate`, `Stream`, `WithTools`) |
| **Tools** | `components/tool/utils` | สร้าง Tool พร้อม JSON Schema ด้วย `utils.InferTool` |
| **Orchestration** | `compose` | สร้าง `NewGraph`, `NewChain`, `NewGraphBranch`, `ToolsNode` |
| **ReAct Agent** | `flow/agent/react` | วนลูปให้ Model ตัดสินใจเรียก Tool จนได้คำตอบสุดท้าย |
| **Observability** | `callbacks` | ดัก Event ทุก Node ผ่าน `HandlerBuilder` และ `compose.WithCallbacks` |

## ติดตั้งและเตรียมโปรเจค Go

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`** และ **`github.com/cloudwego/eino v0.9.24`**

สร้างโปรเจคใหม่และติดตั้งแพ็กเกจหลัก:

{% highlight shell %}
mkdir einodemo && cd einodemo
go mod init einodemo
go get github.com/cloudwego/eino@latest
{% endhighlight %}

> หมายเหตุ: สำหรับการเชื่อมต่อกับ LLM จริงใน Production (เช่น OpenAI, Anthropic Claude, Gemini หรือ Ollama) ให้ติดตั้งโมดูลเสริมจาก [`github.com/cloudwego/eino-ext`](https://github.com/cloudwego/eino-ext) เช่น `openai.NewChatModel(ctx, &openai.ChatModelConfig{...})` ซึ่ง implement อินเทอร์เฟซ `model.ToolCallingChatModel` เดียวกัน ส่วนในบทความนี้เราจะสร้าง `ScriptedOrderModel` เพื่อสาธิตการทำงานและเขียน `go test` แบบ Offline ได้ 100% โดยไม่ต้องใช้ API Key

## 1. สร้าง Type-Safe Tool ด้วย `utils.InferTool`

เวลาสร้าง Tool ให้ AI เรียกใช้งาน แทนที่จะต้องเขียน JSON Schema ด้วยมือ เราสามารถกำหนด Go Struct แล้วใช้ `utils.InferTool` ให้ Eino สร้าง Schema จาก struct tag ได้เลย

ข้อควรจำสำหรับ struct tag ของ `utils.InferTool` ใน Eino:

- ใช้ `json:"..."` เพื่อกำหนดชื่อพารามิเตอร์ที่ส่งให้ Model
- ใช้ `jsonschema:"required"` เพื่อระบุฟิลด์บังคับ
- แยกคำอธิบายไว้ใน `jsonschema_description:"..."` (ไม่ควรใส่ description รวมใน tag `jsonschema` เพื่อป้องกันปัญหา comma parsing)

สร้างไฟล์ `main.go` และเริ่มต้นด้วยการนิยาม Tool สำหรับตรวจสอบสถานะคำสั่งซื้อ:

{% highlight go %}
package main

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"log"
	"regexp"
	"strings"
	"sync/atomic"

	"github.com/cloudwego/eino/callbacks"
	"github.com/cloudwego/eino/components/model"
	"github.com/cloudwego/eino/components/prompt"
	"github.com/cloudwego/eino/components/tool"
	"github.com/cloudwego/eino/components/tool/utils"
	"github.com/cloudwego/eino/compose"
	"github.com/cloudwego/eino/flow/agent"
	"github.com/cloudwego/eino/flow/agent/react"
	"github.com/cloudwego/eino/schema"
)

// OrderLookupArgs defines the schema inferred for the LLM tool call.
type OrderLookupArgs struct {
	OrderID string `json:"order_id" jsonschema:"required" jsonschema_description:"Order ID to check, e.g. ORD-1001"`
}

// OrderLookupResult represents the structured output returned by the tool.
type OrderLookupResult struct {
	OrderID  string `json:"order_id"`
	Status   string `json:"status"`
	Courier  string `json:"courier"`
	ETAHours int    `json:"eta_hours"`
}

var mockOrders = map[string]OrderLookupResult{
	"ORD-1001": {OrderID: "ORD-1001", Status: "กำลังจัดส่ง (In Transit)", Courier: "Flash Express", ETAHours: 4},
	"ORD-1002": {OrderID: "ORD-1002", Status: "จัดส่งสำเร็จ (Delivered)", Courier: "Kerry Express", ETAHours: 0},
}

// NewOrderLookupTool builds a type-safe Eino InvokableTool via struct tag inference.
func NewOrderLookupTool() (tool.InvokableTool, error) {
	return utils.InferTool(
		"check_order_status",
		"ตรวจสอบสถานะคำสั่งซื้อและเวลาจัดส่งโดยประมาณจากรหัสคำสั่งซื้อ",
		func(ctx context.Context, args OrderLookupArgs) (OrderLookupResult, error) {
			id := strings.ToUpper(strings.TrimSpace(args.OrderID))
			res, ok := mockOrders[id]
			if !ok {
				return OrderLookupResult{}, fmt.Errorf("ไม่พบข้อมูลคำสั่งซื้อ %s", id)
			}
			return res, nil
		},
	)
}
{% endhighlight %}

## 2. อินเทอร์เฟซ `model.ToolCallingChatModel` และ Mock สำหรับเทสต์

Eino ใช้ `model.ToolCallingChatModel` เป็นอินเทอร์เฟซกลางที่ประกอบด้วย `Generate`, `Stream` และ `WithTools`

สังเกตการทำงานของ `WithTools`: ตัว ReAct Agent จะเรียก `WithTools` เพื่อแนบรายการ `[]*schema.ToolInfo` เข้าไปกับสำเนาใหม่ของ Model โดยไม่แก้ไข instance ต้นฉบับ และเมื่อ Model ตอบกลับมาในรูปแบบ `ToolCalls` ตัว `ToolsNode` ของ Eino จะรัน Tool ที่ตรงชื่อแล้วส่งข้อความที่มี `Role: schema.Tool` กลับเข้าสู่รอบถัดไปของ Model

เพิ่ม `ScriptedOrderModel` ลงใน `main.go` เพื่อจำลองทั้งโหมด `Generate` และ `Stream`:

{% highlight go %}
// ScriptedOrderModel implements model.ToolCallingChatModel for deterministic offline tests.
// In production, swap this with openai.NewChatModel from cloudwego/eino-ext.
type ScriptedOrderModel struct {
	tools []*schema.ToolInfo
}

var orderIDPattern = regexp.MustCompile(`ORD-\d+`)

func (m *ScriptedOrderModel) WithTools(tools []*schema.ToolInfo) (model.ToolCallingChatModel, error) {
	copied := make([]*schema.ToolInfo, len(tools))
	copy(copied, tools)
	return &ScriptedOrderModel{tools: copied}, nil
}

func (m *ScriptedOrderModel) Generate(ctx context.Context, input []*schema.Message, opts ...model.Option) (*schema.Message, error) {
	if len(input) == 0 {
		return nil, errors.New("empty messages")
	}

	last := input[len(input)-1]
	if last.Role == schema.Tool {
		var result OrderLookupResult
		if err := json.Unmarshal([]byte(last.Content), &result); err == nil && result.OrderID != "" {
			reply := fmt.Sprintf("ออเดอร์ %s สถานะ: %s ผ่านขนส่ง %s (ถึงภายใน %d ชม.)",
				result.OrderID, result.Status, result.Courier, result.ETAHours)
			return &schema.Message{
				Role:    schema.Assistant,
				Content: reply,
				ResponseMeta: &schema.ResponseMeta{
					FinishReason: "stop",
					Usage:        &schema.TokenUsage{PromptTokens: 40, CompletionTokens: 28, TotalTokens: 68},
				},
			}, nil
		}
		return schema.AssistantMessage("ขออภัย ไม่สามารถอ่านผลลัพธ์จากเครื่องมือได้: "+last.Content, nil), nil
	}

	// If the user message includes an order ID and check_order_status is bound, emit a tool call.
	if match := orderIDPattern.FindString(last.Content); match != "" && len(m.tools) > 0 {
		argsJSON, _ := json.Marshal(OrderLookupArgs{OrderID: match})
		return schema.AssistantMessage("", []schema.ToolCall{
			{
				ID:   "call_order_01",
				Type: "function",
				Function: schema.FunctionCall{
					Name:      "check_order_status",
					Arguments: string(argsJSON),
				},
			},
		}), nil
	}

	return schema.AssistantMessage("กรุณาระบุรหัสคำสั่งซื้อ เช่น ORD-1001 เพื่อให้ระบบตรวจสอบให้ครับ", nil), nil
}

func (m *ScriptedOrderModel) Stream(ctx context.Context, input []*schema.Message, opts ...model.Option) (*schema.StreamReader[*schema.Message], error) {
	msg, err := m.Generate(ctx, input, opts...)
	if err != nil {
		return nil, err
	}

	// Tool call chunks must be sent cleanly so StreamToolCallChecker sees ToolCalls on the first chunk.
	if len(msg.ToolCalls) > 0 {
		idx := 0
		msg.ToolCalls[0].Index = &idx
		return schema.StreamReaderFromArray([]*schema.Message{msg}), nil
	}

	// Split text response into multiple chunks to verify streaming concatenation.
	runes := []rune(msg.Content)
	mid := len(runes) / 2
	chunks := []*schema.Message{
		{Role: schema.Assistant, Content: string(runes[:mid])},
		{Role: schema.Assistant, Content: string(runes[mid:]), ResponseMeta: msg.ResponseMeta},
	}
	return schema.StreamReaderFromArray(chunks), nil
}
{% endhighlight %}

> หมายเหตุสำหรับโหมด Streaming: `react.NewAgent` มีค่าเริ่มต้น `StreamToolCallChecker` ที่ตรวจจับ `ToolCalls` จาก chunk แรกของ stream หากใช้โมเดลอย่าง Claude ที่ส่งข้อความมาก่อนค่อยส่ง tool call ท้าย stream สามารถกำหนด `StreamToolCallChecker` เองใน `react.AgentConfig` ได้

## 3. ดักจับ Metrics และ Logs ด้วย `callbacks.HandlerBuilder`

ในงานจริงเราจำเป็นต้องรู้ว่าแต่ละ Node ใช้เวลาเท่าไร กิน Token ไปกี่หน่วย หรือพังที่จุดไหน `callbacks.NewHandlerBuilder()` ช่วยให้เราสร้าง Aspect Callback แล้วฉีดเข้าไปตอนเรียก `Invoke` หรือ `Stream` ได้ทันที

ข้อควรระวังเมื่อใช้ `OnEndWithStreamOutputFn`: Eino จะส่งสำเนาของ Stream (`*schema.StreamReader[CallbackOutput]`) มาให้ callback ดังนั้น handler **ต้องเรียก `output.Close()`** ทุกครั้งเพื่อป้องกัน Goroutine และ Memory Leak

เพิ่มส่วน Callback ใน `main.go`:

{% highlight go %}
// AuditStats tracks callback invocations across Eino graph and agent nodes.
type AuditStats struct {
	Starts atomic.Int64
	Ends   atomic.Int64
	Errors atomic.Int64
}

func NewAuditCallback(stats *AuditStats) callbacks.Handler {
	return callbacks.NewHandlerBuilder().
		OnStartFn(func(ctx context.Context, info *callbacks.RunInfo, input callbacks.CallbackInput) context.Context {
			stats.Starts.Add(1)
			return ctx
		}).
		OnEndFn(func(ctx context.Context, info *callbacks.RunInfo, output callbacks.CallbackOutput) context.Context {
			stats.Ends.Add(1)
			if mo := model.ConvCallbackOutput(output); mo != nil && mo.Message != nil && mo.Message.ResponseMeta != nil && mo.Message.ResponseMeta.Usage != nil {
				log.Printf("[Callback] %s (%s) tokens=%d", info.Name, info.Component, mo.Message.ResponseMeta.Usage.TotalTokens)
			}
			return ctx
		}).
		OnEndWithStreamOutputFn(func(ctx context.Context, info *callbacks.RunInfo, output *schema.StreamReader[callbacks.CallbackOutput]) context.Context {
			stats.Ends.Add(1)
			output.Close()
			return ctx
		}).
		OnErrorFn(func(ctx context.Context, info *callbacks.RunInfo, err error) context.Context {
			stats.Errors.Add(1)
			log.Printf("[Callback] ERROR %s: %v", info.Name, err)
			return ctx
		}).
		Build()
}
{% endhighlight %}

## 4. ประกอบ Graph, Branching และ ReAct Agent (`compose.NewGraph`)

จุดที่ทรงพลังที่สุดของ Eino คือการนำ **Prompt Template**, **Conditional Branch** และ **ReAct Agent** มาต่อเป็น Graph เดียวกันแบบ Type-Safe:

1. รับ `map[string]any` เข้าที่ `prompt_tpl` (`prompt.FromMessages`) เพื่อเรนเดอร์ System + User message เป็น `[]*schema.Message`
2. ผ่าน `compose.NewGraphBranch` เพื่อตรวจข้อความลูกค้า:
   - หากมีรหัสคำสั่งซื้อ (`ORD-...`) ให้วิ่งเข้าโหนด `order_agent` (โดย export จาก `reActAgent.ExportGraph()` มาฝังด้วย `AddGraphNode`)
   - หากเป็นคำถามทั่วไป ให้วิ่งเข้าโหนด `quick_faq` (`compose.InvokableLambda`) เพื่อตอบทันทีโดยไม่ต้องเสียค่าเรียก Agent Loop

เพิ่มฟังก์ชัน `BuildSupportGraph` และ `main()` ลงใน `main.go`:

{% highlight go %}
type SupportState struct {
	Route string
}

// BuildSupportGraph composes a PromptTemplate -> Branch -> (ReAct Agent | Quick FAQ) Graph.
func BuildSupportGraph(ctx context.Context, chatModel model.ToolCallingChatModel, orderTool tool.InvokableTool) (compose.Runnable[map[string]any, *schema.Message], error) {
	reActAgent, err := react.NewAgent(ctx, &react.AgentConfig{
		ToolCallingModel: chatModel,
		ToolsConfig: compose.ToolsNodeConfig{
			Tools: []tool.BaseTool{orderTool},
		},
		MaxStep: 6,
	})
	if err != nil {
		return nil, err
	}

	tpl := prompt.FromMessages(
		schema.FString,
		schema.SystemMessage("คุณคือผู้ช่วยดูแลลูกค้าของร้านค้า ตอบคำถามเป็นภาษาไทยอย่างสุภาพ"),
		schema.UserMessage("ลูกค้า {customer}: {query}"),
	)

	graph := compose.NewGraph[map[string]any, *schema.Message](
		compose.WithGenLocalState(func(ctx context.Context) *SupportState {
			return &SupportState{}
		}),
	)

	if err := graph.AddChatTemplateNode("prompt_tpl", tpl); err != nil {
		return nil, err
	}

	agentGraph, agentOpts := reActAgent.ExportGraph()
	if err := graph.AddGraphNode("order_agent", agentGraph, agentOpts...); err != nil {
		return nil, err
	}

	faqLambda := compose.InvokableLambda(func(ctx context.Context, msgs []*schema.Message) (*schema.Message, error) {
		return schema.AssistantMessage("นโยบายร้านค้า: จัดส่งทุกวัน จันทร์-เสาร์ ตัดรอบเวลา 14:00 น. ครับ", nil), nil
	})
	if err := graph.AddLambdaNode("quick_faq", faqLambda); err != nil {
		return nil, err
	}

	branch := compose.NewGraphBranch(func(ctx context.Context, msgs []*schema.Message) (string, error) {
		last := msgs[len(msgs)-1].Content
		if orderIDPattern.MatchString(last) {
			return "order_agent", nil
		}
		return "quick_faq", nil
	}, map[string]bool{
		"order_agent": true,
		"quick_faq":   true,
	})

	_ = graph.AddEdge(compose.START, "prompt_tpl")
	_ = graph.AddBranch("prompt_tpl", branch)
	_ = graph.AddEdge("order_agent", compose.END)
	_ = graph.AddEdge("quick_faq", compose.END)

	return graph.Compile(ctx)
}

func main() {
	ctx := context.Background()
	orderTool, err := NewOrderLookupTool()
	if err != nil {
		log.Fatal(err)
	}

	baseModel := &ScriptedOrderModel{}
	stats := &AuditStats{}
	cb := NewAuditCallback(stats)

	// 1. Run ReAct Agent directly with Stream + Callbacks
	reActAgent, err := react.NewAgent(ctx, &react.AgentConfig{
		ToolCallingModel: baseModel,
		ToolsConfig:      compose.ToolsNodeConfig{Tools: []tool.BaseTool{orderTool}},
		MaxStep:          6,
	})
	if err != nil {
		log.Fatal(err)
	}

	sr, err := reActAgent.Stream(
		ctx,
		[]*schema.Message{schema.UserMessage("ช่วยเช็กออเดอร์ ORD-1001 ให้หน่อย")},
		agent.WithComposeOptions(compose.WithCallbacks(cb)),
	)
	if err != nil {
		log.Fatal(err)
	}
	defer sr.Close()

	fmt.Print("[Stream] ")
	for {
		chunk, err := sr.Recv()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			log.Fatal(err)
		}
		fmt.Print(chunk.Content)
	}
	fmt.Println()

	// 2. Run composed Support Graph
	runner, err := BuildSupportGraph(ctx, baseModel, orderTool)
	if err != nil {
		log.Fatal(err)
	}

	faqResp, err := runner.Invoke(ctx, map[string]any{
		"customer": "สมชาย",
		"query":    "ร้านตัดรอบส่งของกี่โมงครับ",
	}, compose.WithCallbacks(cb))
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("[FAQ Graph]", faqResp.Content)
	fmt.Printf("[Callbacks] starts=%d ends=%d errors=%d\n", stats.Starts.Load(), stats.Ends.Load(), stats.Errors.Load())
}
{% endhighlight %}

## 5. เขียน Unit Test ครอบคลุม Tool, ReAct Agent และ Graph Branch

สร้างไฟล์ `main_test.go` เพื่อทดสอบทั้งการ infer JSON Schema ของ Tool, การรัน ReAct Agent แบบ `Generate`/`Stream` พร้อม Callback และเส้นทาง Branch ของ Support Graph:

{% highlight go %}
package main

import (
	"context"
	"encoding/json"
	"errors"
	"io"
	"strings"
	"testing"

	"github.com/cloudwego/eino/components/tool"
	"github.com/cloudwego/eino/compose"
	"github.com/cloudwego/eino/flow/agent"
	"github.com/cloudwego/eino/flow/agent/react"
	"github.com/cloudwego/eino/schema"
)

func TestInferToolSchemaAndInvoke(t *testing.T) {
	ctx := context.Background()
	orderTool, err := NewOrderLookupTool()
	if err != nil {
		t.Fatalf("NewOrderLookupTool failed: %v", err)
	}

	info, err := orderTool.Info(ctx)
	if err != nil {
		t.Fatalf("Tool Info failed: %v", err)
	}
	if info.Name != "check_order_status" {
		t.Fatalf("unexpected tool name: %s", info.Name)
	}

	out, err := orderTool.InvokableRun(ctx, `{"order_id":"ORD-1001"}`)
	if err != nil {
		t.Fatalf("InvokableRun failed: %v", err)
	}

	var parsed OrderLookupResult
	if err := json.Unmarshal([]byte(out), &parsed); err != nil {
		t.Fatalf("failed to decode tool output: %v", err)
	}
	if parsed.Courier != "Flash Express" || parsed.ETAHours != 4 {
		t.Fatalf("unexpected tool output: %+v", parsed)
	}
}

func TestReactAgentGenerateAndStream(t *testing.T) {
	ctx := context.Background()
	orderTool, err := NewOrderLookupTool()
	if err != nil {
		t.Fatalf("NewOrderLookupTool failed: %v", err)
	}

	stats := &AuditStats{}
	cb := NewAuditCallback(stats)

	reActAgent, err := react.NewAgent(ctx, &react.AgentConfig{
		ToolCallingModel: &ScriptedOrderModel{},
		ToolsConfig:      compose.ToolsNodeConfig{Tools: []tool.BaseTool{orderTool}},
		MaxStep:          6,
	})
	if err != nil {
		t.Fatalf("react.NewAgent failed: %v", err)
	}

	// Test Generate
	msg, err := reActAgent.Generate(
		ctx,
		[]*schema.Message{schema.UserMessage("เช็กสถานะ ORD-1001")},
		agent.WithComposeOptions(compose.WithCallbacks(cb)),
	)
	if err != nil {
		t.Fatalf("agent.Generate failed: %v", err)
	}
	if !strings.Contains(msg.Content, "Flash Express") {
		t.Fatalf("expected Flash Express in response, got: %s", msg.Content)
	}
	if stats.Starts.Load() == 0 || stats.Ends.Load() == 0 || stats.Errors.Load() != 0 {
		t.Fatalf("unexpected callback stats: starts=%d ends=%d errors=%d",
			stats.Starts.Load(), stats.Ends.Load(), stats.Errors.Load())
	}

	// Test Stream
	sr, err := reActAgent.Stream(ctx, []*schema.Message{schema.UserMessage("เช็ก ORD-1002")})
	if err != nil {
		t.Fatalf("agent.Stream failed: %v", err)
	}
	defer sr.Close()

	var sb strings.Builder
	chunkCount := 0
	for {
		chunk, err := sr.Recv()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			t.Fatalf("sr.Recv failed: %v", err)
		}
		sb.WriteString(chunk.Content)
		chunkCount++
	}
	if chunkCount < 2 {
		t.Fatalf("expected multiple stream chunks, got %d", chunkCount)
	}
	if !strings.Contains(sb.String(), "Kerry Express") {
		t.Fatalf("expected Kerry Express in streamed output, got: %s", sb.String())
	}
}

func TestSupportGraphBranching(t *testing.T) {
	ctx := context.Background()
	orderTool, err := NewOrderLookupTool()
	if err != nil {
		t.Fatalf("NewOrderLookupTool failed: %v", err)
	}

	runner, err := BuildSupportGraph(ctx, &ScriptedOrderModel{}, orderTool)
	if err != nil {
		t.Fatalf("BuildSupportGraph failed: %v", err)
	}

	// Branch 1: Order ID -> routes to ReAct order_agent
	orderOut, err := runner.Invoke(ctx, map[string]any{
		"customer": "นัท",
		"query":    "ช่วยเช็กพัสดุ ORD-1001",
	})
	if err != nil {
		t.Fatalf("Invoke order branch failed: %v", err)
	}
	if !strings.Contains(orderOut.Content, "ORD-1001") || !strings.Contains(orderOut.Content, "Flash Express") {
		t.Fatalf("unexpected order branch output: %s", orderOut.Content)
	}

	// Branch 2: General question -> routes to quick_faq
	faqOut, err := runner.Invoke(ctx, map[string]any{
		"customer": "นัท",
		"query":    "ตัดรอบส่งกี่โมง",
	})
	if err != nil {
		t.Fatalf("Invoke faq branch failed: %v", err)
	}
	if !strings.Contains(faqOut.Content, "14:00") {
		t.Fatalf("unexpected faq branch output: %s", faqOut.Content)
	}
}
{% endhighlight %}

รันคำสั่งตรวจสอบโค้ด ทดสอบ และรันตัวอย่างจริง:

{% highlight shell %}
go mod tidy && go vet ./... && go test -v ./... && go run .
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
=== RUN   TestInferToolSchemaAndInvoke
--- PASS: TestInferToolSchemaAndInvoke (0.00s)
=== RUN   TestReactAgentGenerateAndStream
2026/12/22 13:17:28 [Callback] ChatModel (ChatModel) tokens=68
2026/12/22 13:17:28 [Callback] ReActAgent (Graph) tokens=68
--- PASS: TestReactAgentGenerateAndStream (0.00s)
=== RUN   TestSupportGraphBranching
--- PASS: TestSupportGraphBranching (0.00s)
PASS
ok  	einodemo	0.410s
[Stream] ออเดอร์ ORD-1001 สถานะ: กำลังจัดส่ง (In Transit) ผ่านขนส่ง Flash Express (ถึงภายใน 4 ชม.)
[FAQ Graph] นโยบายร้านค้า: จัดส่งทุกวัน จันทร์-เสาร์ ตัดรอบเวลา 14:00 น. ครับ
[Callbacks] starts=7 ends=8 errors=0
{% endhighlight %}

## ข้อแนะนำเมื่อนำไปใช้ใน Production

- **สลับมาใช้โมเดลจริงผ่าน `eino-ext`**: เปลี่ยนเฉพาะการสร้าง `ToolCallingChatModel` (เช่น `openai.NewChatModel`, Claude หรือ Ollama จาก `github.com/cloudwego/eino-ext`) โดยไม่ต้องแก้ไข Graph, Tools หรือ Test โครงสร้างเดิม
- **กำหนด `MaxStep` และ Context Timeout เสมอ**: สำหรับ `react.NewAgent` ควรตั้ง `MaxStep` ให้เหมาะสมและส่ง `context.WithTimeout` เพื่อป้องกันการวนเรียก Tool ไม่รู้จบหากโมเดลตอบผิดพลาด
- **ใช้ `compose.WithCallbacks` เก็บ Telemetry ส่วนกลาง**: รวมการวัด Latency, Error Rate และ Token Usage ไว้ใน Callback Handler เดียว เพื่อให้ทุก Node ในระบบมี Observability มาตรฐานเดียวกัน
- **แยก `ToolCallingChatModel` เป็น Interface ใน Test**: การเขียน Mock ตาม `model.ToolCallingChatModel` ทำให้ทดสอบ Logic ของ Agent Loop และ Branching ใน CI ได้รวดเร็วในระดับมิลลิวินาทีโดยไม่พึ่งพา Network

## สรุป

`CloudWeGo Eino` เป็นเฟรมเวิร์กสาย AI ในภาษา Go ที่ออกแบบสถาปัตยกรรมมาอย่างเป็นระบบ ตั้งแต่การนิยาม Tool แบบ Type-Safe ด้วย `utils.InferTool`, การประกอบ Flow ด้วย `compose.NewGraph` ที่มี Branching และ State ชัดเจน, การสร้าง ReAct Agent ไปจนถึงการจัดการ Streaming และ Callbacks ที่พร้อมใช้งานจริงในระดับ Production ใครที่กำลังวางระบบ LLM Backend หรือ AI Agent บนภาษา Go แนะนำให้ลองนำ Eino ไปใช้งานดูครับ
