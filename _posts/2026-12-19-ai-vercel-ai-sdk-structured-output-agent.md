---
layout: post
title: "[AI] สร้าง Structured Output, ToolLoopAgent และ Unit Test ด้วย Vercel AI SDK"
short_description: "แนะนำ vercel/ai (AI SDK) ชุดเครื่องมือ TypeScript สำหรับเชื่อมต่อ LLM แบบ Provider-Agnostic, สร้าง Structured Output ด้วย Zod, รัน Multi-step Agent ด้วย ToolLoopAgent และเขียน Unit Test แบบ Offline ด้วย MockLanguageModelV4 บน Bun"
date: 2026-12-19 19:25:00 +0700
categories: [ai]
tags: [ai]
cover_image: /assets/images/ai/1.png
author: "Devไปวันๆ"
---

เวลาพัฒนาฟีเจอร์ AI ด้วย TypeScript เช่น ระบบคัดแยก Ticket อัตโนมัติ, แชตบอตที่เรียกใช้ API ภายในได้ หรือระบบสตรีมคำตอบแบบ Real-time ปัญหาที่เจอบ่อยคือแต่ละค่าย (OpenAI, Anthropic, Google Gemini หรือ Local Model) มีรูปแบบ SDK, โครงสร้าง Tool Calling และวิธี parse JSON ที่ไม่เหมือนกัน พอเปลี่ยนโมเดลทีก็ต้องรื้อโค้ดทั้งชั้น แถมเวลาจะเขียน Automated Test ใน CI ก็ทำได้ยากเพราะไม่อยากยิง API จริงที่มีค่าใช้จ่ายและผลลัพธ์ไม่นิ่ง

`Vercel AI SDK` (`vercel/ai`) เป็น TypeScript Toolkit ยอดนิยมที่รวมการเรียกใช้งาน LLM ทุกค่ายไว้ภายใต้ API ชุดเดียว พร้อม **Structured Output** ที่ตรวจสอบด้วย Zod, **ToolLoopAgent** สำหรับรัน Agent Loop หลายขั้นตอนแบบ Type-Safe และชุดเครื่องมือ **`ai/test`** (`MockLanguageModelV4`, `simulateReadableStream`) ที่ช่วยให้เขียน Unit Test แบบ Deterministic ได้โดยไม่ต้องใช้ API Key จริง

Repository: [github.com/vercel/ai](https://github.com/vercel/ai)

## Vercel AI SDK คืออะไร และมีจุดเด่นอย่างไร

ตัวแพ็กเกจ `ai` ออกแบบมาให้แยกส่วน **Core Logic** ออกจาก **Model Provider** อย่างชัดเจน จุดเด่นหลัก ๆ ได้แก่:

- **Provider-Agnostic Interface**: โค้ดที่ใช้ `generateText`, `streamText` หรือ `ToolLoopAgent` จะรับเพียง `LanguageModel` ตัวเดียวกัน ทำให้สลับโมเดลระหว่าง OpenAI, Google, Anthropic หรือ Mock Model ใน Test ได้ทันทีโดยไม่แก้ Business Logic
- **Structured Output ด้วย `Output.object({ schema })`**: ใช้ `generateText` หรือ `streamText` คู่กับ `Output.object` และ Zod Schema เพื่อบังคับผลลัพธ์เป็น TypeScript Object ที่ผ่านการ Validate เรียบร้อยแล้ว
- **Multi-Step Agent ด้วย `ToolLoopAgent`**: นิยาม `tools` ด้วย `tool({ description, inputSchema, execute })` และกำหนดเงื่อนไขหยุดลูปอย่าง `stepCountIs(5)` ตัว SDK จะจัดการส่งผลลัพธ์จาก Tool กลับเข้า LLM รอบถัดไปให้อัตโนมัติ
- **ทดสอบแบบ Offline ด้วย `ai/test`**: มี `MockLanguageModelV4` สำหรับจำลองทั้ง `doGenerate` (ข้อความ, JSON, หรือ `tool-call`) และ `doStream` ร่วมกับ `simulateReadableStream` ทำให้รันเทสต์บน `bun test` ได้ในระดับมิลลิวินาที

## ติดตั้งและเตรียมโปรเจค TypeScript บน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ Bun `1.1.42`, `ai@7.1.15`, `zod@4.6.7`, `@types/bun@1.5.0` และ `typescript@7.1.2`

สร้างโปรเจคและติดตั้งแพ็กเกจ:

{% highlight shell %}
mkdir ai-sdk-demo && cd ai-sdk-demo
bun init -y
bun add ai zod
bun add -D @types/bun typescript
{% endhighlight %}

ตั้งค่า `tsconfig.json` โดยระบุ `"types": ["bun"]` เพื่อให้ `bunx tsc --noEmit` มองเห็น type ของ `bun:test` ได้ถูกต้อง:

{% highlight json %}
{
  "compilerOptions": {
    "lib": ["ESNext", "DOM"],
    "target": "ESNext",
    "module": "ESNext",
    "moduleDetection": "force",
    "types": ["bun"],
    "jsx": "react-jsx",
    "allowJs": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "strict": true,
    "skipLibCheck": true,
    "noFallthroughCasesInSwitch": true
  }
}
{% endhighlight %}

## สร้าง Structured Output, ToolLoopAgent และ Streaming Helper

สร้างไฟล์ `src/support-agent.ts` โดยรวม 3 รูปแบบการใช้งานจริงไว้ด้วยกัน ได้แก่:

1. `triageTicket` — ใช้ `generateText` + `Output.object({ schema: TicketTriageSchema })` เพื่อคัดแยกประเภทและความเร่งด่วนของข้อความลูกค้าเป็น Object ที่ Type-Safe
2. `createSupportAgent` — ใช้ `ToolLoopAgent` พร้อม Tool `lookupOrder` สำหรับค้นหาสถานะคำสั่งซื้อและเลขพัสดุ และจำกัดรอบสูงสุดด้วย `stepCountIs(5)`
3. `collectStreamReply` — ใช้ `streamText` สำหรับอ่านข้อความแบบ Streaming ผ่าน `result.textStream`

{% highlight typescript %}
import {
  Output,
  ToolLoopAgent,
  generateText,
  stepCountIs,
  streamText,
  tool,
  type LanguageModel,
} from "ai";
import { z } from "zod";

export const TicketTriageSchema = z.object({
  category: z.enum(["billing", "shipping", "technical", "general"]),
  priority: z.enum(["low", "medium", "high", "urgent"]),
  summary: z.string(),
  needsOrderLookup: z.boolean(),
});

export type TicketTriage = z.infer<typeof TicketTriageSchema>;

export async function triageTicket(
  model: LanguageModel,
  customerMessage: string,
): Promise<TicketTriage> {
  const { output } = await generateText({
    model,
    output: Output.object({ schema: TicketTriageSchema }),
    system: "Classify customer support tickets into structured JSON.",
    prompt: customerMessage,
  });

  return output;
}

export interface OrderRecord {
  orderId: string;
  status: "processing" | "shipped" | "delivered";
  trackingCode: string;
}

export function createSupportAgent(
  model: LanguageModel,
  findOrder: (orderId: string) => Promise<OrderRecord | null>,
) {
  return new ToolLoopAgent({
    model,
    instructions:
      "You are a helpful support assistant. Always check order status via lookupOrder before answering shipping questions.",
    stopWhen: stepCountIs(5),
    tools: {
      lookupOrder: tool({
        description: "Look up an order status and tracking code by order ID.",
        inputSchema: z.object({
          orderId: z.string().min(3),
        }),
        execute: async ({ orderId }) => {
          const order = await findOrder(orderId);
          if (!order) {
            return { found: false as const, orderId };
          }
          return { found: true as const, ...order };
        },
      }),
    },
  });
}

export async function collectStreamReply(
  model: LanguageModel,
  prompt: string,
): Promise<{ chunks: string[]; fullText: string }> {
  const result = streamText({
    model,
    prompt,
  });

  const chunks: string[] = [];
  for await (const delta of result.textStream) {
    chunks.push(delta);
  }

  return {
    chunks,
    fullText: await result.text,
  };
}
{% endhighlight %}

สังเกตว่าฟังก์ชันทั้งหมดรับ `model: LanguageModel` เข้ามาเป็น Dependency Injection ทำให้เวลาขึ้น Production เราสามารถส่งโมเดลจริงจาก `@ai-sdk/google`, `@ai-sdk/openai` หรือ `@ai-sdk/anthropic` เข้ามาได้ทันที ส่วนตอนรัน Test ก็ส่ง `MockLanguageModelV4` เข้ามาแทน

## เขียน Unit Test แบบ Deterministic ด้วย MockLanguageModelV4

จุดที่ทำให้ `ai` เหมาะกับงาน Software Engineering จริงจังคือ `ai/test` เพราะเราทดสอบได้ครบทั้ง Schema Validation ของ `Output.object`, การวนรอบ `ToolLoopAgent` ที่โมเดลสั่งเรียก `tool-call` ใน Step แรกแล้วสรุปคำตอบใน Step ที่สอง และ Streaming Chunks ผ่าน `simulateReadableStream`

สร้างไฟล์ `tests/support-agent.test.ts`:

{% highlight typescript %}
import { describe, expect, test } from "bun:test";
import { simulateReadableStream } from "ai";
import { MockLanguageModelV4 } from "ai/test";
import {
  collectStreamReply,
  createSupportAgent,
  triageTicket,
  type OrderRecord,
} from "../src/support-agent.ts";

const emptyUsage = {
  inputTokens: {
    total: 12,
    noCache: 12,
    cacheRead: undefined,
    cacheWrite: undefined,
  },
  outputTokens: {
    total: 18,
    text: 18,
    reasoning: undefined,
  },
};

describe("Vercel AI SDK v7 workflows", () => {
  test("triageTicket parses structured output validated by Zod", async () => {
    const mockModel = new MockLanguageModelV4({
      doGenerate: async () => ({
        content: [
          {
            type: "text",
            text: JSON.stringify({
              category: "shipping",
              priority: "high",
              summary: "Customer asks for tracking number of order ORD-404",
              needsOrderLookup: true,
            }),
          },
        ],
        finishReason: { unified: "stop", raw: undefined },
        usage: emptyUsage,
        warnings: [],
      }),
    });

    const result = await triageTicket(
      mockModel,
      "Where is my parcel for ORD-404?",
    );

    expect(result).toEqual({
      category: "shipping",
      priority: "high",
      summary: "Customer asks for tracking number of order ORD-404",
      needsOrderLookup: true,
    });
    expect(mockModel.doGenerateCalls.length).toBe(1);
  });

  test("ToolLoopAgent executes lookupOrder tool and completes multi-step loop", async () => {
    let step = 0;
    const mockModel = new MockLanguageModelV4({
      doGenerate: async () => {
        step += 1;
        if (step === 1) {
          return {
            content: [
              {
                type: "tool-call",
                toolCallId: "call_1",
                toolName: "lookupOrder",
                input: JSON.stringify({ orderId: "ORD-404" }),
              },
            ],
            finishReason: { unified: "tool-calls", raw: undefined },
            usage: emptyUsage,
            warnings: [],
          };
        }

        return {
          content: [
            {
              type: "text",
              text: "Order ORD-404 has shipped with tracking TH-998877.",
            },
          ],
          finishReason: { unified: "stop", raw: undefined },
          usage: emptyUsage,
          warnings: [],
        };
      },
    });

    const fakeDb: Record<string, OrderRecord> = {
      "ORD-404": {
        orderId: "ORD-404",
        status: "shipped",
        trackingCode: "TH-998877",
      },
    };

    const agent = createSupportAgent(mockModel, async (id) => fakeDb[id] ?? null);
    const result = await agent.generate({
      prompt: "Check order ORD-404 for me.",
    });

    expect(result.steps.length).toBe(2);
    expect(result.text).toBe(
      "Order ORD-404 has shipped with tracking TH-998877.",
    );
    expect(result.steps[0]?.toolResults[0]?.output).toEqual({
      found: true,
      orderId: "ORD-404",
      status: "shipped",
      trackingCode: "TH-998877",
    });
  });

  test("collectStreamReply receives incremental text deltas", async () => {
    const mockModel = new MockLanguageModelV4({
      doStream: async () => ({
        stream: simulateReadableStream({
          chunks: [
            { type: "text-start", id: "txt-1" },
            { type: "text-delta", id: "txt-1", delta: "สวัสดีครับ " },
            { type: "text-delta", id: "txt-1", delta: "พัสดุกำลังจัดส่ง" },
            { type: "text-end", id: "txt-1" },
            {
              type: "finish",
              finishReason: { unified: "stop", raw: undefined },
              usage: emptyUsage,
            },
          ],
        }),
      }),
    });

    const reply = await collectStreamReply(mockModel, "สถานะพัสดุ");
    expect(reply.chunks).toEqual(["สวัสดีครับ ", "พัสดุกำลังจัดส่ง"]);
    expect(reply.fullText).toBe("สวัสดีครับ พัสดุกำลังจัดส่ง");
  });
});
{% endhighlight %}

ตรวจสอบ Type ด้วย TypeScript และรัน Unit Test บน Bun:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์ที่ได้คือทั้ง 3 เคส (`triageTicket`, `ToolLoopAgent`, และ `collectStreamReply`) ผ่านครบทุกข้อโดยไม่ต้องต่ออินเทอร์เน็ตหรือใช้ API Key

## แนวทางใช้งานจริงใน Production

- **เลือก Provider Adapter ตามโมเดลที่ใช้**: ติดตั้งเพิ่มเฉพาะ provider ที่ต้องการ เช่น `@ai-sdk/google`, `@ai-sdk/openai` หรือ `@ai-sdk/anthropic` แล้วส่ง instance ของโมเดลเข้าสู่ `triageTicket` หรือ `createSupportAgent` ได้โดยไม่ต้องเปลี่ยน signature
- **ตั้ง `stopWhen` เสมอเมื่อใช้ Agent Loop**: เพื่อป้องกัน Agent เรียก Tool วนลูปไม่รู้จบเมื่อ Prompt คลุมเครือ ควรกำหนด `stepCountIs(N)` หรือใช้ `hasToolCall(...)` ร่วมกับ `timeout` ที่เหมาะสม
- **แยก `MockLanguageModelV4` ออกจาก Production Build**: นำเข้า `MockLanguageModelV4` เฉพาะในไฟล์ `*.test.ts` เพื่อไม่ให้โค้ดทดสอบติดเข้าไปใน bundle ฝั่ง Production

## สรุป

`Vercel AI SDK` ช่วยยกระดับการเขียนแอปพลิเคชัน AI ใน TypeScript จากการยิง HTTP เรียก LLM แบบดิบ ๆ มาเป็นโค้ดที่มี Type Safety ตั้งแต่ Prompt, Zod Schema, Tool Execution Loop ไปจนถึง Streaming และยังเขียน Unit Test แยกตรวจสอบพฤติกรรมของ Agent ได้รวดเร็วและแม่นยำผ่าน `ai/test`
