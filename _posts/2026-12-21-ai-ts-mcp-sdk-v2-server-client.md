---
layout: post
title: "[AI] สร้าง MCP Server และ Client ด้วย TypeScript SDK v2 (@modelcontextprotocol/server)"
short_description: "แนะนำ modelcontextprotocol/typescript-sdk v2 สำหรับสร้าง Model Context Protocol (MCP) Server และ Client ด้วย @modelcontextprotocol/server และ @modelcontextprotocol/client รองรับ Standard Schema, structuredContent, ResourceTemplate, Prompt Autocomplete, Stdio, Streamable HTTP และทดสอบด้วย InMemoryTransport"
date: 2026-12-21 21:25:00 +0700
categories: [ai]
tags: [ai, javascript]
cover_image: /assets/images/ai/3.png
author: "Devไปวันๆ"
---

เวลาพัฒนาเครื่องมือให้ AI Client อย่าง Claude, Cursor หรือ Coding Agent เชื่อมต่อกับระบบภายในขององค์กร เช่น เช็กสถานะ service, ดึงเอกสาร Runbook หรือเรียก internal API ได้อย่างเป็นมาตรฐาน **Model Context Protocol (MCP)** คือโปรโตคอลกลางที่ช่วยให้เขียน Server เพียงครั้งเดียวแล้วนำไปใช้ได้กับทุก AI Client ที่รองรับ

สำหรับฝั่ง JavaScript/TypeScript ปัจจุบัน **`modelcontextprotocol/typescript-sdk`** ได้ออกเวอร์ชัน **v2** เป็นรุ่นเสถียรหลักแล้ว โดยปรับโครงสร้างจากแพ็กเกจรวมก้อนเดียว (`@modelcontextprotocol/sdk` ใน v1) มาเป็นแพ็กเกจแบบแยกโมดูลที่เบาขึ้น ได้แก่ **`@modelcontextprotocol/server`** และ **`@modelcontextprotocol/client`** พร้อมรองรับสเปก **MCP 2026-07-28**, **Standard Schema** (เลือกใช้ได้ทั้ง Zod, Valibot หรือ ArkType) และ Web-Standard `createMcpHandler` สำหรับรันบน Bun, Cloudflare Workers หรือ Node.js ได้ทันที

Repository: [github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)

## MCP TypeScript SDK v2 คืออะไร และต่างจาก v1 อย่างไร

ในยุค v1 แพ็กเกจ `@modelcontextprotocol/sdk` รวมทุกอย่างไว้ในที่เดียว ทั้งฝั่ง server, client, Express, Hono และ dependency อีกจำนวนมาก แต่ใน v2 ทีมผู้พัฒนาได้แยกแพ็กเกจตามหน้าที่อย่างชัดเจนและเพิ่มความสามารถใหม่หลายด้าน:

| หัวข้อ | v1 (`@modelcontextprotocol/sdk`) | v2 (`@modelcontextprotocol/server` / `client`) |
| --- | --- | --- |
| **สถานะ** | Maintenance line (แก้บั๊กและความปลอดภัย) | **Current stable release** |
| **MCP Spec** | 2025-11-25 | **2026-07-28** (รองรับย้อนหลังแบบ stateless fallback) |
| **โครงสร้างแพ็กเกจ** | Monolithic package ก้อนเดียว | แยก `@modelcontextprotocol/server`, `@modelcontextprotocol/client` และ adapter (`@modelcontextprotocol/hono`, `express`, `fastify`, `node`) |
| **Schema Validation** | ผูกกับ Zod | **Standard Schema** (ใช้ Zod v4+, Valibot, ArkType ได้ตรง ๆ) |
| **HTTP Serving** | ผูกกับ transport เฉพาะทาง | **`createMcpHandler`** คืนค่า `{ fetch, close, notify, bus }` แบบ Web Standard `Request` / `Response` |

จุดเด่นสำคัญที่ทำให้การพัฒนา MCP Server ด้วย v2 สะอาดและทดสอบง่ายขึ้น ได้แก่:

- **Server Factory Pattern**: ทั้ง `serveStdio(() => createServer())` และ `createMcpHandler(() => createServer())` ใช้ factory pattern เดียวกัน เขียนนิยาม Tool, Resource และ Prompt ครั้งเดียวแล้วเลือกเสิร์ฟได้ทั้ง Local CLI (`stdio`) และ Remote HTTP
- **Typed Tool + `outputSchema` (`structuredContent`)**: กำหนดทั้ง `inputSchema` และ `outputSchema` ให้ `registerTool` เพื่อคืนข้อมูล JSON แบบมีโครงสร้างควบคู่กับข้อความปกติ และแยก application error ด้วย `isError: true` โดยไม่ทำลาย session
- **Static & Dynamic Resources (`ResourceTemplate`)**: รองรับทั้ง URI คงที่ และ URI template ที่มีพารามิเตอร์ พร้อม `list` callback ให้ client ค้นหา resource ได้อัตโนมัติ
- **Prompt Autocomplete ด้วย `completable()`**: ห่อ argument ของ `registerPrompt` เพื่อส่งคำแนะนำ (autocomplete) ให้ AI Client ขณะผู้ใช้พิมพ์ชื่อ argument
- **Zero-Network Testing ด้วย `InMemoryTransport`**: สร้างคู่ transport ในหน่วยความจำด้วย `InMemoryTransport.createLinkedPair()` สำหรับเขียนเทสต์ Client–Server ผ่าน `bun test` หรือ Vitest ได้ทันที

## ติดตั้งและเตรียมโปรเจค TypeScript บน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Bun `1.1.42`**, **`@modelcontextprotocol/server@2.6.0`**, **`@modelcontextprotocol/client@2.6.0`**, **`zod@4.6.7`**, `@types/bun@1.5.0` และ `typescript@7.1.2`

สร้างโปรเจคใหม่และติดตั้งแพ็กเกจ:

{% highlight shell %}
mkdir ts-mcp-v2-demo && cd ts-mcp-v2-demo
bun init -y
bun add @modelcontextprotocol/server @modelcontextprotocol/client zod
bun add -D @types/bun typescript
{% endhighlight %}

ตั้งค่า `tsconfig.json` โดยเพิ่ม `"types": ["bun"]` เพื่อให้ `tsc --noEmit` มองเห็น TypeScript declarations ของ Bun ได้ครบถ้วน (หมายเหตุจาก README ของ SDK: สำหรับ TypeScript 6+ ในโปรเจค Node.js ทั่วไปให้ใส่ `"types": ["node"]`):

{% highlight json %}
{
  "compilerOptions": {
    "lib": ["ESNext", "DOM"],
    "target": "ESNext",
    "module": "ESNext",
    "moduleDetection": "force",
    "types": ["bun"],
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src", "test"]
}
{% endhighlight %}

## สร้าง Ops Runbook MCP Server (`createOpsMcpServer`)

ลองสร้างตัวอย่าง **Ops Runbook MCP Server** สำหรับช่วยวิศวกรและ AI Agent ตรวจสอบสถานะ service (`auth-api`, `billing-worker`), เปิดอ่านคู่มือ Runbook ตามชื่อ service และสร้าง Prompt สำหรับ triage เหตุการณ์

สร้างไฟล์ `src/server.ts` โดยรวมองค์ประกอบหลักของ MCP ทั้ง 3 ส่วนไว้ในฟังก์ชัน factory `createOpsMcpServer()`:

{% highlight typescript %}
import {
  McpServer,
  ResourceNotFoundError,
  ResourceTemplate,
  completable,
} from "@modelcontextprotocol/server";
import * as z from "zod";

export interface ServiceInfo {
  name: string;
  status: "healthy" | "degraded";
  latencyMs: number;
  errorRate: number;
  runbook: string;
}

const SERVICES: Record<string, ServiceInfo> = {
  "auth-api": {
    name: "auth-api",
    status: "healthy",
    latencyMs: 18,
    errorRate: 0.001,
    runbook: "Check Redis token cache and JWKS rotation endpoint (/healthz).",
  },
  "billing-worker": {
    name: "billing-worker",
    status: "degraded",
    latencyMs: 420,
    errorRate: 0.045,
    runbook: "Inspect payment webhook retry queue and PostgreSQL lock waits.",
  },
};

export function createOpsMcpServer(): McpServer {
  const server = new McpServer({
    name: "ops-runbook-mcp",
    version: "1.0.0",
  });

  // 1. Tool with inputSchema + outputSchema (structuredContent)
  server.registerTool(
    "check-service-health",
    {
      title: "Check Service Health",
      description: "Inspect current latency, error rate, and health status for a service",
      inputSchema: z.object({
        service: z.string().min(1).describe("Service name, e.g. auth-api or billing-worker"),
      }),
      outputSchema: z.object({
        name: z.string(),
        status: z.enum(["healthy", "degraded"]),
        latencyMs: z.number(),
        errorRate: z.number(),
      }),
    },
    async ({ service }) => {
      const info = SERVICES[service];
      if (!info) {
        return {
          isError: true,
          content: [
            {
              type: "text",
              text: `Unknown service "${service}". Available: ${Object.keys(SERVICES).join(", ")}`,
            },
          ],
        };
      }

      const structured = {
        name: info.name,
        status: info.status,
        latencyMs: info.latencyMs,
        errorRate: info.errorRate,
      };

      return {
        content: [{ type: "text", text: JSON.stringify(structured) }],
        structuredContent: structured,
      };
    }
  );

  // 2. Static Resource
  server.registerResource(
    "services-overview",
    "runbook://overview",
    {
      title: "Services Overview",
      description: "List of registered production services",
      mimeType: "application/json",
    },
    async (uri) => ({
      contents: [
        {
          uri: uri.href,
          mimeType: "application/json",
          text: JSON.stringify({ services: Object.keys(SERVICES) }),
        },
      ],
    })
  );

  // 3. Dynamic Resource Template
  server.registerResource(
    "service-runbook",
    new ResourceTemplate("runbook://services/{service}", {
      list: async () => ({
        resources: Object.keys(SERVICES).map((name) => ({
          uri: `runbook://services/${name}`,
          name: `${name}-runbook`,
          title: `${name} Runbook`,
          mimeType: "text/markdown",
        })),
      }),
    }),
    {
      title: "Service Runbook",
      description: "Operational runbook steps for a specific service",
      mimeType: "text/markdown",
    },
    async (uri, variables) => {
      const service = String(variables.service ?? "");
      const info = SERVICES[service];
      if (!info) {
        throw new ResourceNotFoundError(uri.href);
      }
      return {
        contents: [
          {
            uri: uri.href,
            mimeType: "text/markdown",
            text: `# ${info.name}\n\n- Status: ${info.status}\n- Action: ${info.runbook}\n`,
          },
        ],
      };
    }
  );

  // 4. Prompt with Argument Autocomplete (completable)
  server.registerPrompt(
    "triage-incident",
    {
      title: "Triage Incident",
      description: "Generate a structured incident triage prompt for an engineer",
      argsSchema: z.object({
        service: completable(z.string().describe("Target service name"), (value) =>
          Object.keys(SERVICES).filter((s) => s.startsWith(value))
        ),
        severity: completable(z.string().describe("Severity level"), (value) =>
          ["sev1", "sev2", "sev3"].filter((lvl) => lvl.startsWith(value))
        ),
      }),
    },
    ({ service, severity }) => ({
      messages: [
        {
          role: "user",
          content: {
            type: "text",
            text: `Investigate [${severity.toUpperCase()}] incident on "${service}". First call check-service-health and read runbook://services/${service}.`,
          },
        },
      ],
    })
  );

  return server;
}
{% endhighlight %}

รายละเอียดสำคัญใน `src/server.ts`:

- **แยก Error ทางธุรกิจออกจาก Protocol Error**: เมื่อไม่พบชื่อ service ให้คืน `{ isError: true, content: [...] }` เพื่อให้ AI Agent อ่านรายชื่อ service ที่ถูกต้องแล้วเรียกซ้ำได้โดยไม่ทำให้ connection หลุด
- **คืนทั้ง `content` และ `structuredContent`**: ฝั่ง client ที่อ่านแค่ข้อความจะได้ JSON string ใน `content` ส่วน client หรือ test ที่ต้องการ object ตาม `outputSchema` ก็อ่านจาก `structuredContent` ได้เลย
- **`ResourceNotFoundError`**: เมื่อ client ขออ่าน `runbook://services/unknown` ตัว SDK จะแปลง exception นี้เป็น JSON-RPC error มาตรฐานของ MCP (`-32002`) ให้อัตโนมัติ

## เชื่อมต่อแบบ Stdio สำหรับ Claude Desktop / Cursor / Antigravity

สำหรับใช้งานบนเครื่อง local ร่วมกับ AI Client ที่ spawn process ผ่าน `stdin`/`stdout` ใน v2 มีฟังก์ชัน `serveStdio` จาก `@modelcontextprotocol/server/stdio` ที่จัดการ lifecycle และการต่อ connection ให้จบในไม่กี่บรรทัด

สร้างไฟล์ `src/stdio.ts`:

{% highlight typescript %}
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { createOpsMcpServer } from "./server.ts";

serveStdio(() => createOpsMcpServer(), {
  onerror: (err) => {
    // Always log to stderr in stdio mode so stdout stays clean JSON-RPC
    console.error("[mcp-stdio]", err);
  },
});
{% endhighlight %}

ข้อควรระวังสำคัญสำหรับโหมด `stdio` คือ **ห้ามใช้ `console.log()` เด็ดขาด** เพราะ `stdout` ถูกใช้รับส่งข้อความ JSON-RPC ระหว่าง Server กับ Client การพิมพ์ log ใด ๆ ต้องส่งออก `console.error()` (`stderr`) เท่านั้น

ตัวอย่างการนำไปผูกในไฟล์ตั้งค่า `mcpServers` ของ AI Client:

{% highlight json %}
{
  "mcpServers": {
    "ops-runbook": {
      "command": "bun",
      "args": ["run", "/path/to/ts-mcp-v2-demo/src/stdio.ts"]
    }
  }
}
{% endhighlight %}

## เปิดให้บริการ Streamable HTTP ด้วย `createMcpHandler` และ `Bun.serve`

ถ้าต้องการให้บริการ MCP Server ผ่านเครือข่าย (Remote MCP Server) ใน v2 ไม่ต้องผูกกับ Express หรือ Node HTTP เท่านั้น แต่ใช้ **`createMcpHandler`** ซึ่งคืนค่า handler ที่มีเมธอด `.fetch(request: Request)` ตามมาตรฐาน Web Standard ทำให้เสียบเข้ากับ `Bun.serve` ได้โดยตรง แถมรองรับทั้งโปรโตคอลยุคใหม่ `2026-07-28` และโหมด `stateless` fallback สำหรับ client ยุค `2025-11-25` ให้อัตโนมัติ

สร้างไฟล์ `src/http.ts`:

{% highlight typescript %}
import { createMcpHandler } from "@modelcontextprotocol/server";
import { createOpsMcpServer } from "./server.ts";

export function startHttpMcpServer(port = 0) {
  const handler = createMcpHandler(() => createOpsMcpServer(), {
    onerror: (err) => console.error("[mcp-http]", err),
  });

  const server = Bun.serve({
    port,
    async fetch(req) {
      const url = new URL(req.url);
      if (url.pathname === "/mcp") {
        return handler.fetch(req);
      }
      return new Response("Not Found", { status: 404 });
    },
  });

  return { server, handler };
}

if (import.meta.main) {
  const { server } = startHttpMcpServer(3001);
  console.log(`MCP HTTP Server listening at http://localhost:${server.port}/mcp`);
}
{% endhighlight %}

ถ้าต้องการเพิ่ม authentication เช่นตรวจ Bearer Token ก่อนส่งต่อให้ MCP ก็สามารถตรวจ header ใน `fetch(req)` แล้วส่ง `authInfo` เข้า `handler.fetch(req, { authInfo })` ได้ทันที

## เขียน Automated Test ครบทั้ง 3 Transport ด้วย `bun test`

จุดแข็งมาก ๆ ของ `@modelcontextprotocol/client` และ `@modelcontextprotocol/server` คือเราสามารถทดสอบครบทั้ง protocol flow ได้จริงใน `bun test` โดยทดสอบได้ทั้ง:

1. **`InMemoryTransport.createLinkedPair()`**: ทดสอบ Tool, `structuredContent`, `isError`, Static Resource, `ResourceTemplate`, Prompt และ `client.complete()` ในหน่วยความจำ
2. **`StreamableHTTPClientTransport`**: ยิง HTTP จริงเข้า `Bun.serve` + `createMcpHandler` ด้วยพอร์ตชั่วคราว (`port = 0`)
3. **`StdioClientTransport`**: ทดสอบ spawn process `bun run src/stdio.ts` จริงเหมือนตอน AI Client เรียกใช้งาน

สร้างไฟล์ `test/mcp.test.ts`:

{% highlight typescript %}
import { describe, expect, it } from "bun:test";
import {
  Client,
  InMemoryTransport,
  StreamableHTTPClientTransport,
} from "@modelcontextprotocol/client";
import { StdioClientTransport } from "@modelcontextprotocol/client/stdio";
import { createOpsMcpServer } from "../src/server.ts";
import { startHttpMcpServer } from "../src/http.ts";

describe("Ops Runbook MCP Server (v2)", () => {
  it("handles tools, structuredContent, resources, templates, and prompts via InMemoryTransport", async () => {
    const server = createOpsMcpServer();
    const client = new Client({ name: "ops-test-client", version: "1.0.0" });
    const [clientTransport, serverTransport] = InMemoryTransport.createLinkedPair();

    await Promise.all([
      server.connect(serverTransport),
      client.connect(clientTransport),
    ]);

    try {
      // 1. List & call tool with structuredContent
      const tools = await client.listTools();
      expect(tools.tools.map((t) => t.name)).toEqual(["check-service-health"]);

      const healthRes = await client.callTool({
        name: "check-service-health",
        arguments: { service: "billing-worker" },
      });
      expect(healthRes.isError).toBeUndefined();
      expect(healthRes.structuredContent).toEqual({
        name: "billing-worker",
        status: "degraded",
        latencyMs: 420,
        errorRate: 0.045,
      });

      // 2. Application error returns isError: true without dropping connection
      const missingRes = await client.callTool({
        name: "check-service-health",
        arguments: { service: "unknown-svc" },
      });
      expect(missingRes.isError).toBe(true);

      // 3. Static & templated resources
      const staticRes = await client.readResource({ uri: "runbook://overview" });
      const staticContent = staticRes.contents[0];
      expect(staticContent && "text" in staticContent).toBe(true);
      if (staticContent && "text" in staticContent) {
        expect(JSON.parse(staticContent.text)).toEqual({
          services: ["auth-api", "billing-worker"],
        });
      }

      const templates = await client.listResourceTemplates();
      expect(templates.resourceTemplates[0]?.uriTemplate).toBe(
        "runbook://services/{service}"
      );

      const dynamicRes = await client.readResource({
        uri: "runbook://services/auth-api",
      });
      const dynamicContent = dynamicRes.contents[0];
      expect(dynamicContent && "text" in dynamicContent).toBe(true);
      if (dynamicContent && "text" in dynamicContent) {
        expect(dynamicContent.text).toContain("auth-api");
      }

      // 4. Prompt + completion
      const promptRes = await client.getPrompt({
        name: "triage-incident",
        arguments: { service: "billing-worker", severity: "sev1" },
      });
      expect(promptRes.messages[0]?.content).toEqual({
        type: "text",
        text: 'Investigate [SEV1] incident on "billing-worker". First call check-service-health and read runbook://services/billing-worker.',
      });

      const completion = await client.complete({
        ref: { type: "ref/prompt", name: "triage-incident" },
        argument: { name: "service", value: "auth" },
      });
      expect(completion.completion.values).toEqual(["auth-api"]);
    } finally {
      await client.close();
      await server.close();
    }
  });

  it("serves Streamable HTTP via createMcpHandler and Bun.serve", async () => {
    const { server, handler } = startHttpMcpServer(0);
    const client = new Client({ name: "http-test-client", version: "1.0.0" });
    const transport = new StreamableHTTPClientTransport(
      new URL(`http://127.0.0.1:${server.port}/mcp`)
    );

    try {
      await client.connect(transport);
      const res = await client.callTool({
        name: "check-service-health",
        arguments: { service: "auth-api" },
      });
      expect(res.structuredContent).toEqual({
        name: "auth-api",
        status: "healthy",
        latencyMs: 18,
        errorRate: 0.001,
      });
    } finally {
      await client.close();
      await handler.close();
      server.stop(true);
    }
  });

  it("spawns and communicates over StdioServerTransport (serveStdio)", async () => {
    const client = new Client({ name: "stdio-test-client", version: "1.0.0" });
    const transport = new StdioClientTransport({
      command: "bun",
      args: ["run", "src/stdio.ts"],
      cwd: import.meta.dir + "/..",
    });

    try {
      await client.connect(transport);
      const res = await client.callTool({
        name: "check-service-health",
        arguments: { service: "billing-worker" },
      });
      expect(res.structuredContent).toEqual({
        name: "billing-worker",
        status: "degraded",
        latencyMs: 420,
        errorRate: 0.045,
      });
    } finally {
      await client.close();
    }
  });
});
{% endhighlight %}

รันตรวจ TypeScript และ Unit Tests ทั้งหมด:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์ที่ได้จากการรันจริง:

{% highlight text %}
bun test v1.1.42 (50eec002)

test/mcp.test.ts:
✓ Ops Runbook MCP Server (v2) > handles tools, structuredContent, resources, templates, and prompts via InMemoryTransport [28.09ms]
✓ Ops Runbook MCP Server (v2) > serves Streamable HTTP via createMcpHandler and Bun.serve [15.17ms]
✓ Ops Runbook MCP Server (v2) > spawns and communicates over StdioServerTransport (serveStdio) [74.91ms]

 3 pass
 0 fail
 13 expect() calls
Ran 3 tests across 1 files. [181.00ms]
{% endhighlight %}

## สรุปแนวทางนำไปใช้จริง

- ถ้าเริ่มโปรเจค MCP ใหม่ด้วย TypeScript แนะนำให้เลือก **`@modelcontextprotocol/server` และ `@modelcontextprotocol/client` (v2)** แทน `@modelcontextprotocol/sdk` (v1) เพราะเบากว่า รองรับ Standard Schema และพร้อมสำหรับสเปก `2026-07-28`
- ออกแบบการลงทะเบียน Tools, Resources และ Prompts ไว้ใน **Server Factory** (`() => McpServer`) เพื่อให้โค้ดชุดเดียวกันเสิร์ฟได้ทั้งโหมด `serveStdio` บนเครื่องและ `createMcpHandler` บน HTTP
- ใช้ `outputSchema` คู่กับ `structuredContent` สำหรับผลลัพธ์ที่ต้องนำไปประมวลผลต่อ และคืน `isError: true` สำหรับ error เชิงธุรกิจเพื่อให้ AI Agent แก้ไขพารามิเตอร์แล้วลองใหม่ได้ทันที
- ใช้ `InMemoryTransport.createLinkedPair()` เป็นฐานหลักของ test suite ใน CI เพื่อให้การทดสอบ MCP Server เร็วและเสถียรในระดับมิลลิวินาที
