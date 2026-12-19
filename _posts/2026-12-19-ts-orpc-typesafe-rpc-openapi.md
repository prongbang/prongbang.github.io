---
layout: post
title: "[JavaScript] สร้าง API แบบ Type-Safe ที่เป็นทั้ง RPC และ OpenAPI ในตัวเดียวด้วย oRPC"
short_description: "แนะนำ middleapi/orpc ไลบรารี TypeScript API Framework ที่รวมความเร็วและ Type Safety แบบ RPC เข้ากับมาตรฐาน OpenAPI 3.1 และ REST ใน Router เดียว พร้อม Zod v4, SmartCoercionPlugin, Scalar Docs, Typed Error, Middleware และ SSE Streaming บน Bun"
date: 2026-12-19 19:35:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/6.png
author: "Devไปวันๆ"
---

เวลาสร้าง Backend API ด้วย TypeScript เรามักต้องเลือกระหว่างสองโลก โลกแรกคือแนวทางแบบ **RPC (เช่น tRPC)** ที่เขียนฟังก์ชันฝั่ง Server แล้วฝั่ง Client ได้ Type-Safety ทันทีโดยไม่ต้องทำ codegen แต่ข้อจำกัดคือเปิดให้ระบบภายนอกหรือภาษาอื่นเรียกแบบ REST มาตรฐานได้ยาก ส่วนอีกโลกคือแนวทางแบบ **REST + OpenAPI** ที่คุยกับระบบภายนอกได้ง่ายและมีเอกสาร Swagger/Scalar แต่ฝั่ง TypeScript Client มักต้องคอยรันสคริปต์ generate types ทุกครั้งที่แก้ schema

`oRPC` (`middleapi/orpc` ซึ่งเดิมพัฒนาภายใต้ชื่อ `unnoq/orpc`) เป็น TypeScript API Framework ที่รวมจุดเด่นของทั้งสองโลกเข้าด้วยกัน จาก Router ชุดเดียวเราสามารถเสิร์ฟได้ทั้ง **RPCHandler** สำหรับ TypeScript Client ที่ส่งผ่านประเภทข้อมูลอย่าง `Date` หรือ SSE Stream ได้ตรง ๆ และ **OpenAPIHandler** ที่แปลง Router เดียวกันเป็น REST API พร้อมไฟล์ `spec.json` และหน้าเอกสาร **Scalar / Swagger UI** ให้อัตโนมัติ

Repository: [github.com/middleapi/orpc](https://github.com/middleapi/orpc) (เว็บไซต์เอกสาร: [orpc.dev](https://orpc.dev))

## oRPC คืออะไร และแก้ปัญหาอะไร

แนวคิดหลักของ `oRPC` คือการยึด **Single Source of Truth** ในโค้ด TypeScript โดยรองรับทั้งการเขียนแบบ Code-First (ใช้ `os`) และ Contract-First (`@orpc/contract` ด้วย `oc`) พร้อมความสามารถหลักดังนี้:

- **End-to-End Type Safety แบบ Zero Codegen**: แก้ input, output หรือ error schema ฝั่ง Server ปุ๊บ ฝั่ง Client (`createORPCClient`) รู้ type ใหม่ทันทีผ่าน TypeScript inference
- **Dual Protocol (RPC + OpenAPI 3.1 ใน Router เดียว)**: ใช้ `RPCHandler` เพื่อประสิทธิภาพและ native type fidelity (เช่น `Date`, `BigInt`, `Map`, `Set`, `File`) ควบคู่กับ `OpenAPIHandler` เพื่อเปิด REST endpoint มาตรฐานให้แอปภายนอกหรือ webhook เรียกใช้งาน
- **รองรับ Standard Schema (Zod, Valibot, ArkType)**: ใช้งานร่วมกับ `zod` (รวมถึง Zod v4 ผ่าน `@orpc/zod/zod4`) ได้ทันที พร้อม `SmartCoercionPlugin` ที่ช่วยแปลง query string และ path parameter ให้ตรงชนิดข้อมูลบน REST request
- **Built-in OpenAPI Docs UI**: มี `OpenAPIReferencePlugin` สำหรับเสิร์ฟ `/spec.json` และหน้าเว็บ Interactive API Docs ด้วย Scalar หรือ Swagger UI ในไม่กี่บรรทัด
- **Typed Error & Safe Client**: นิยาม error map ที่มี schema เฉพาะของแต่ละ error code และใช้ `createSafeClient` + `isDefinedError` ฝั่ง Client เพื่อตรวจ error แบบ type-safe โดยไม่ต้องเดาเอง
- **SSE Streaming & Multi-Runtime**: รองรับ Server-Sent Events ผ่าน `eventIterator` และทำงานบน Web Standards (`Request`/`Response`) จึงรันได้ทั้ง Bun, Node.js, Deno และ Cloudflare Workers

## ติดตั้งและเตรียมโปรเจคบน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงบน **Bun `1.1.42`** ร่วมกับ **`@orpc/*` เวอร์ชัน `1.17.4`** และ **`zod v4.6.7`**

เริ่มจากสร้างโปรเจคและติดตั้งแพ็กเกจที่จำเป็น:

{% highlight shell %}
mkdir orpc-demo && cd orpc-demo
bun init -y
bun add @orpc/server @orpc/client @orpc/openapi @orpc/zod @orpc/json-schema zod
bun add -d typescript
{% endhighlight %}

ข้อสังเกตสำคัญสำหรับผู้ใช้ **Zod v4**: ตัวแปลง JSON Schema สำหรับ Zod v4 จะแยกอยู่ที่ subpath `@orpc/zod/zod4` (`ZodToJsonSchemaConverter`) ส่วน `SmartCoercionPlugin` จะนำเข้าจาก `@orpc/json-schema` เพื่อให้ `OpenAPIHandler` แปลงค่าจาก URL query เช่น `?limit=5` จาก string เป็น number ได้ถูกต้องก่อนเข้า Zod validation

ใน `tsconfig.json` ให้ตรวจสอบว่ามี `"strict": true` และ `"types": ["bun"]` เพื่อให้ `bunx tsc --noEmit` ตรวจ type ของไฟล์ทดสอบ `bun:test` และ `Bun.serve` ได้ครบถ้วน:

{% highlight json %}
{
  "compilerOptions": {
    "lib": ["ESNext", "DOM"],
    "target": "ESNext",
    "module": "ESNext",
    "moduleDetection": "force",
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "types": ["bun"],
    "strict": true,
    "skipLibCheck": true
  }
}
{% endhighlight %}

## สร้าง Router พร้อม Middleware, Typed Errors และ SSE Streaming

สร้างไฟล์ `router.ts` เพื่อนิยาม `AppContext`, Typed Errors (`UNAUTHORIZED`, `NOT_FOUND`), Auth Middleware, CRUD Procedures และ SSE Streaming ด้วย `eventIterator`:

{% highlight typescript %}
import { ORPCError, os, eventIterator } from '@orpc/server'
import * as z from 'zod'

export interface AppContext {
  authToken?: string
}

export interface Task {
  id: string
  title: string
  done: boolean
  createdAt: Date
}

export const TaskSchema = z.object({
  id: z.string(),
  title: z.string().min(1),
  done: z.boolean(),
  createdAt: z.date(),
})

const store = new Map<string, Task>([
  [
    'task-1',
    {
      id: 'task-1',
      title: 'ลองใช้งาน oRPC กับ OpenAPI',
      done: true,
      createdAt: new Date('2026-12-19T10:00:00Z'),
    },
  ],
  [
    'task-2',
    {
      id: 'task-2',
      title: 'ตรวจสอบ Type-Safe Client และ SSE Streaming',
      done: false,
      createdAt: new Date('2026-12-19T11:30:00Z'),
    },
  ],
])

// กำหนด Context และ Typed Error Catalog ที่ใช้ร่วมกันทั้ง Router
const base = os.$context<AppContext>().errors({
  UNAUTHORIZED: {
    message: 'กรุณาส่ง Bearer token ที่ถูกต้อง',
  },
  NOT_FOUND: {
    message: 'ไม่พบข้อมูลที่ต้องการ',
    data: z.object({
      id: z.string(),
    }),
  },
})

// Middleware ตรวจสิทธิ์และฉีด userId เข้า context ต่อให้ handler
const authMiddleware = base.middleware(async ({ context, next, errors }) => {
  if (context.authToken !== 'Bearer secret-token') {
    throw errors.UNAUTHORIZED()
  }
  return next({
    context: {
      userId: 'dev-001',
    },
  })
})

const authed = base.use(authMiddleware)

export const listTasks = base
  .route({
    method: 'GET',
    path: '/tasks',
    summary: 'List tasks with optional limit',
    tags: ['Tasks'],
  })
  .input(
    z.object({
      limit: z.number().int().min(1).max(50).default(10),
    }),
  )
  .output(z.array(TaskSchema))
  .handler(async ({ input }) => {
    return Array.from(store.values()).slice(0, input.limit)
  })

export const getTask = base
  .route({
    method: 'GET',
    path: '/tasks/{id}',
    summary: 'Get a task by ID',
    tags: ['Tasks'],
  })
  .input(
    z.object({
      id: z.string(),
    }),
  )
  .output(TaskSchema)
  .handler(async ({ input, errors }) => {
    const task = store.get(input.id)
    if (!task) {
      throw errors.NOT_FOUND({
        data: { id: input.id },
      })
    }
    return task
  })

export const createTask = authed
  .route({
    method: 'POST',
    path: '/tasks',
    summary: 'Create a new task',
    tags: ['Tasks'],
  })
  .input(
    z.object({
      title: z.string().min(3),
    }),
  )
  .output(TaskSchema)
  .handler(async ({ input, context }) => {
    const id = `task-${store.size + 1}`
    const task: Task = {
      id,
      title: `${input.title} (by ${context.userId})`,
      done: false,
      createdAt: new Date(),
    }
    store.set(id, task)
    return task
  })

export const streamProgress = base
  .route({
    method: 'GET',
    path: '/tasks/stream',
    summary: 'Stream task progress via SSE',
    tags: ['Tasks'],
  })
  .output(
    eventIterator(
      z.object({
        step: z.number(),
        status: z.string(),
      }),
    ),
  )
  .handler(async function* () {
    yield { step: 1, status: 'queued' }
    yield { step: 2, status: 'processing' }
    yield { step: 3, status: 'completed' }
  })

export const router = {
  tasks: {
    list: listTasks,
    get: getTask,
    create: createTask,
    stream: streamProgress,
  },
}

export type AppRouter = typeof router
export { ORPCError }
{% endhighlight %}

สังเกตจุดเด่นสองอย่างใน `router.ts`:

1. เมธอด `.errors({ ... })` ทำให้ `errors.NOT_FOUND({ data: { id } })` มีการตรวจ `data` schema ตั้งแต่ตอน compile และส่ง type ของ error นั้นไปให้ Client อัตโนมัติ
2. `streamProgress` ใช้ `async function*` คู่กับ `eventIterator(...)` เพื่อส่งข้อมูลแบบทีละ chunk ผ่าน SSE โดยยังคง Type Safety ของทุก event ที่ `yield` ออกไป

## เสิร์ฟทั้ง RPCHandler และ OpenAPIHandler ใน Server เดียว

สร้างไฟล์ `server.ts` โดยใช้ Web Standard Fetch adapters (`@orpc/server/fetch` และ `@orpc/openapi/fetch`) เพื่อรับคำขอทั้งฝั่ง `/rpc` และ `/api` บน `Bun.serve`:

{% highlight typescript %}
import { RPCHandler } from '@orpc/server/fetch'
import { OpenAPIHandler } from '@orpc/openapi/fetch'
import { OpenAPIReferencePlugin } from '@orpc/openapi/plugins'
import { SmartCoercionPlugin } from '@orpc/json-schema'
import { ZodToJsonSchemaConverter } from '@orpc/zod/zod4'
import { onError } from '@orpc/server'
import { router } from './router'

const rpcHandler = new RPCHandler(router, {
  interceptors: [
    onError((error) => {
      console.error('[RPC Error]', error)
    }),
  ],
})

const openAPIHandler = new OpenAPIHandler(router, {
  plugins: [
    new SmartCoercionPlugin({
      schemaConverters: [new ZodToJsonSchemaConverter()],
    }),
    new OpenAPIReferencePlugin({
      schemaConverters: [new ZodToJsonSchemaConverter()],
      specPath: '/spec.json',
      docsPath: '/docs',
      docsTitle: 'Task API — oRPC Reference',
    }),
  ],
})

export async function handleRequest(request: Request): Promise<Response> {
  const context = {
    authToken: request.headers.get('authorization') ?? undefined,
  }

  const rpcResult = await rpcHandler.handle(request, {
    prefix: '/rpc',
    context,
  })
  if (rpcResult.matched) {
    return rpcResult.response
  }

  const apiResult = await openAPIHandler.handle(request, {
    prefix: '/api',
    context,
  })
  if (apiResult.matched) {
    return apiResult.response
  }

  return new Response('Not Found', { status: 404 })
}

if (import.meta.main) {
  const server = Bun.serve({
    port: 3000,
    fetch: handleRequest,
  })
  console.log(`Listening on ${server.url}`)
}
{% endhighlight %}

เมื่อรัน `bun run server.ts` เราจะได้ทั้ง 3 เส้นทางพร้อมกันทันที:

- `http://localhost:3000/rpc/*` — สำหรับ `RPCLink` จากแอป TypeScript/React/Next.js
- `http://localhost:3000/api/tasks` และ `/api/tasks/{id}` — สำหรับ REST Client, `curl` หรือ Webhook
- `http://localhost:3000/api/spec.json` และ `http://localhost:3000/api/docs` — OpenAPI 3.1 JSON Spec และหน้า Interactive Docs (Scalar)

## เรียกใช้งานฝั่ง Client ด้วย RPCLink, createSafeClient และ OpenAPI REST

ฝั่ง TypeScript Client สามารถใช้ `RPCLink` + `createORPCClient<RouterClient<AppRouter>>` เพื่อเรียก RPC พร้อมรับ native `Date` และ SSE stream กลับมาเป็น TypeScript object ที่ถูกต้อง และหากต้องการจัดการ error แบบ Result pattern (ไม่ต้อง `try/catch`) ก็ห่อด้วย `createSafeClient`:

{% highlight typescript %}
import { createORPCClient, createSafeClient, isDefinedError } from '@orpc/client'
import { RPCLink } from '@orpc/client/fetch'
import type { RouterClient } from '@orpc/server'
import type { AppRouter } from './router'

const link = new RPCLink({
  url: 'http://localhost:3000/rpc',
  headers: () => ({
    authorization: 'Bearer secret-token',
  }),
})

const client: RouterClient<AppRouter> = createORPCClient(link)
const safeClient = createSafeClient(client)

// 1. เรียก RPC ปกติ — tasks[0].createdAt เป็น instance ของ Date จริง ๆ
const tasks = await client.tasks.list({ limit: 5 })

// 2. จัดการ Typed Error แบบ Result pattern
const { error, data } = await safeClient.tasks.get({ id: 'missing-999' })
if (error && isDefinedError(error) && error.code === 'NOT_FOUND') {
  console.log('ไม่พบ Task ID:', error.data.id)
}

// 3. รับ SSE Streaming แบบ Type-Safe
const stream = await client.tasks.stream()
for await (const chunk of stream) {
  console.log(chunk.step, chunk.status)
}
{% endhighlight %}

ส่วนฝั่ง REST/OpenAPI ก็เรียกผ่าน HTTP ปกติได้ทันที:

{% highlight shell %}
curl "http://localhost:3000/api/tasks?limit=1"
curl -X POST "http://localhost:3000/api/tasks" \
  -H "Authorization: Bearer secret-token" \
  -H "Content-Type: application/json" \
  -d '{"title": "Deploy oRPC API"}'
{% endhighlight %}

## สร้าง OpenAPI Spec แบบ Programmatic และทดสอบด้วย bun test

นอกจากให้ `OpenAPIReferencePlugin` เสิร์ฟ spec บน HTTP แล้ว เรายังใช้ `OpenAPIGenerator` จาก `@orpc/openapi` เพื่อสร้าง OpenAPI document ใน build script หรือ integration test ได้โดยตรง

สร้างไฟล์ `router.test.ts` เพื่อทดสอบทั้ง RPC Client, `createSafeClient`, Middleware, SSE Streaming, `SmartCoercionPlugin`, `/api/spec.json`, `/api/docs` และ `OpenAPIGenerator`:

{% highlight typescript %}
import { describe, expect, test } from 'bun:test'
import { createORPCClient, createSafeClient, isDefinedError } from '@orpc/client'
import { RPCLink } from '@orpc/client/fetch'
import type { RouterClient } from '@orpc/server'
import { OpenAPIGenerator } from '@orpc/openapi'
import { ZodToJsonSchemaConverter } from '@orpc/zod/zod4'
import { handleRequest } from './server'
import { router, type AppRouter } from './router'

describe('oRPC end-to-end verification', () => {
  const link = new RPCLink({
    url: 'http://localhost/rpc',
    fetch: (request) => handleRequest(request as Request),
    headers: () => ({
      authorization: 'Bearer secret-token',
    }),
  })

  const client: RouterClient<AppRouter> = createORPCClient(link)
  const safeClient = createSafeClient(client)

  test('RPC client preserves Date type and infers types end-to-end', async () => {
    const tasks = await client.tasks.list({ limit: 2 })
    expect(tasks.length).toBe(2)
    expect(tasks[0]?.createdAt).toBeInstanceOf(Date)
  })

  test('Typed error handling with createSafeClient and isDefinedError', async () => {
    const { error, data } = await safeClient.tasks.get({ id: 'missing-999' })
    expect(data).toBeUndefined()
    expect(isDefinedError(error)).toBe(true)
    if (error && isDefinedError(error) && error.code === 'NOT_FOUND') {
      expect(error.data.id).toBe('missing-999')
    }
  })

  test('Authenticated mutation via middleware works', async () => {
    const created = await client.tasks.create({ title: 'เขียนบทความ oRPC' })
    expect(created.title).toContain('dev-001')
    expect(created.createdAt).toBeInstanceOf(Date)
  })

  test('SSE eventIterator streaming yields all typed chunks', async () => {
    const stream = await client.tasks.stream()
    const events: Array<{ step: number; status: string }> = []
    for await (const item of stream) {
      events.push(item)
    }
    expect(events).toEqual([
      { step: 1, status: 'queued' },
      { step: 2, status: 'processing' },
      { step: 3, status: 'completed' },
    ])
  })

  test('OpenAPIHandler serves REST endpoint with SmartCoercionPlugin', async () => {
    const res = await handleRequest(new Request('http://localhost/api/tasks?limit=1'))
    expect(res.status).toBe(200)
    const body = (await res.json()) as Array<{ id: string }>
    expect(body.length).toBe(1)
    expect(body[0]?.id).toBe('task-1')
  })

  test('OpenAPIHandler serves /api/spec.json and Scalar UI at /api/docs', async () => {
    const specRes = await handleRequest(new Request('http://localhost/api/spec.json'))
    expect(specRes.status).toBe(200)
    const spec = (await specRes.json()) as { openapi: string; paths: Record<string, unknown> }
    expect(spec.openapi).toStartWith('3.1')
    expect(spec.paths['/tasks']).toBeDefined()
    expect(spec.paths['/tasks/{id}']).toBeDefined()

    const docsRes = await handleRequest(new Request('http://localhost/api/docs'))
    expect(docsRes.status).toBe(200)
    const html = await docsRes.text()
    expect(html).toContain('Task API — oRPC Reference')
  })

  test('OpenAPIGenerator generates spec programmatically', async () => {
    const generator = new OpenAPIGenerator({
      schemaConverters: [new ZodToJsonSchemaConverter()],
    })
    const doc = await generator.generate(router, {
      info: { title: 'Task API', version: '1.0.0' },
    })
    expect(doc.info.title).toBe('Task API')
    expect(Object.keys(doc.paths ?? {})).toContain('/tasks')
  })
})
{% endhighlight %}

รันตรวจ type และทดสอบด้วย `bunx tsc --noEmit && bun test`:

{% highlight shell %}
bunx tsc --noEmit && bun test
#  7 pass
#  0 fail
#  19 expect() calls
{% endhighlight %}

## สรุปและข้อควรระวังเมื่อใช้งานจริง

- **เลือก converter ให้ตรงเวอร์ชัน Zod**: หากใช้ Zod v4 ต้องนำเข้า `ZodToJsonSchemaConverter` จาก `@orpc/zod/zod4` (ส่วน `@orpc/zod` ระดับ root สำหรับ Zod v3) และใส่ `SmartCoercionPlugin` จาก `@orpc/json-schema` เมื่อเปิด `OpenAPIHandler` เพื่อให้ query/path parameter แปลงชนิดข้อมูลได้ถูกต้อง
- **แยก Protocol ตามผู้เรียกใช้งาน**: ใช้ `/rpc` กับแอป TypeScript ภายในทีมเพื่อเก็บ native types (`Date`, `Map`, `Set`) และ SSE ได้เต็มรูปแบบ และเปิด `/api` พร้อม `/api/docs` สำหรับ Partner, Mobile App หรือบริการภายนอกที่ต้องการ REST + OpenAPI 3.1 มาตรฐาน
- **ต่อยอดได้ทั้ง Frontend และ AI**: ในระบบนิเวศของ `oRPC` ยังมี `@orpc/tanstack-query` สำหรับฝั่ง React/Vue/Solid/Svelte, `@orpc/otel` สำหรับ OpenTelemetry และการแปลง procedure เป็น MCP Tools ให้ AI Agent เรียกใช้งานได้จาก Router เดิมอีกด้วย
