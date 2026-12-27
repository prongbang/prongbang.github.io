---
layout: post
title: "[JavaScript] สร้าง Type-Safe SDK, Zod v4 และ TanStack Query จาก OpenAPI อัตโนมัติด้วย @hey-api/openapi-ts"
short_description: "เจาะลึก @hey-api/openapi-ts (v0.99.0) เครื่องมือ OpenAPI to TypeScript Code Generator ที่แปลงสเปค OpenAPI 3.0/3.1 เป็น TypeScript Types, Native Fetch Client พร้อม Interceptors, Zod v4 Runtime Validators (requestValidator/responseValidator) และ TanStack Query Hooks อัตโนมัติ ทดสอบจริงด้วย Bun"
date: 2026-12-27 10:00:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/17.png
author: "Devไปวันๆ"
---

เวลาทีม Backend และ Frontend พัฒนาโปรเจคร่วมกัน ปัญหาคลาสสิกที่เจอบ่อยคือ **เขียน Type กับ API Client ซ้ำซ้อนและหลุดซิงก์** Backend แก้ชื่อ Field หรือเปลี่ยน Enum ใน OpenAPI (Swagger) แต่ฝั่ง Frontend ยังส่ง Payload เดิมหรือเขียน Type มือแยกเอง กว่าจะรู้ตัวก็พังตอน Runtime หรือตอน Integrate จริง แถมถ้าอยากได้ Runtime Validation ด้วย Zod หรือเขียน Query Key สำหรับ TanStack Query ก็ต้องมานั่งเขียน Boilerplate ซ้ำทุก Endpoint

**`@hey-api/openapi-ts`** (ในโปรเจค [hey-api/hey-api](https://github.com/hey-api/hey-api)) คือเครื่องมือ **OpenAPI to TypeScript Code Generator** ระดับ Production (MIT License) ที่อ่านสเปค OpenAPI (v2.0, v3.0, v3.1) แล้วสร้างทั้ง TypeScript Types, API SDK, Native Fetch Client, Runtime Validator (Zod / Valibot / ArkType) ไปจนถึง TanStack Query Hooks ให้ครบในคำสั่งเดียว

Repository: [github.com/hey-api/hey-api](https://github.com/hey-api/hey-api) | Docs: [heyapi.dev](https://heyapi.dev/)

## `@hey-api/openapi-ts` คืออะไร และต่างจาก Generator แบบเดิมอย่างไร

เครื่องมือ Gen โค้ดจาก OpenAPI ยุคเก่า (เช่น `openapi-generator` ที่รันบน Java หรือ `swagger-typescript-api`) มักได้โค้ดที่เทอะทะ ปรับแต่งยาก หรือสร้างเฉพาะ TypeScript Types ให้ แต่ไม่มี Middleware หรือ Validator เชื่อมต่อกันในตัว `@hey-api/openapi-ts` ออกแบบสถาปัตยกรรมแบบ **Plugin Pipeline** ที่ให้เราเลือกประกอบเฉพาะส่วนที่ใช้งานจริง:

| ความสามารถ | เขียน Client เอง / Generator แบบเดิม | `@hey-api/openapi-ts` (`v0.99.0`) |
| --- | --- | --- |
| **Runtime & Dependencies** | บางตัวต้องลง Java/Docker หรือแยกแพ็กเกจ Client เอง | รันบน Node.js/Bun ได้ทันที, Built-in `@hey-api/client-fetch` ไม่ต้องลง Client แยก |
| **Plugin Ecosystem** | มัก Gen แค่ Types หรือ Fetch Wrapper พื้นฐาน | มีปลั๊กอินในตัวกว่า **20+ ตัว** เช่น `zod`, `valibot`, `arktype`, `@tanstack/react-query`, `@hey-api/sdk` |
| **Runtime Validation** | ต้องนำ Schema มา `.parse()` เองในทุกฟังก์ชัน | เปิด `validator: true` ใน `@hey-api/sdk` เพื่อผูก `requestValidator` และ `responseValidator` ให้อัตโนมัติ |
| **HTTP Middleware** | ต้องห่อ `fetch` เองเพื่อใส่ Token หรือ Log Error | มี `client.interceptors.request`, `response`, `error` พร้อม `createClient` แยก Instance ได้ |
| **Framework Hooks** | ต้องเขียน `queryKey` และ `queryOptions` เอง | สร้าง `queryOptions`, `queryKey`, `mutationOptions` ให้ TanStack Query v5 แบบ Type-Safe |

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงด้วย **Bun `1.1.42`**, **`@hey-api/openapi-ts` `0.99.0`**, **`zod` `4.6.7`**, **`@tanstack/react-query` `5.108.10`** และ **`typescript` `6.0.3`** ผ่านการรัน `openapi-ts`, `tsc --noEmit` และ `bun test`

เริ่มต้นสร้างโปรเจคและติดตั้งแพ็กเกจ:

{% highlight shell %}
mkdir openapi_ts_demo && cd openapi_ts_demo
bun init -y
bun add -D @hey-api/openapi-ts typescript@^6.0.3
bun add zod @tanstack/react-query
{% endhighlight %}

> **ข้อควรระวัง (TypeScript Version):** ในเวอร์ชัน `0.99.0` ตัว Generator ใช้ TypeScript Compiler API (`ts.SyntaxKind`) ที่รองรับ **TypeScript 5.5+ ถึง 6.0.x** หากใช้ `bun init -y` แล้วปล่อย `typescript` ไว้ที่ `latest` จนดึง TypeScript 7.x ที่เปลี่ยนรูปแบบ ESM Export เข้ามาอาจเจอ `Cannot read properties of undefined (reading 'AnyKeyword')` จึงแนะนำให้ระบุ `typescript@^6.0.3` (หรือ `5.x`) ใน `devDependencies` ให้ชัดเจน และใส่ `"types": ["bun"]` ใน `tsconfig.json` หากเขียนเทสต์ด้วย `bun:test`

## 1. เตรียมสเปค `openapi.json` และตั้งค่า `openapi-ts.config.ts`

สมมติว่าเรามี REST API สำหรับจัดการงาน (`TaskFlow API`) ที่ไฟล์ `openapi.json` รองรับการดึงรายการงาน (`listTasks`), สร้างงานใหม่ (`createTask`) และดูรายละเอียดรายชิ้น (`getTaskById`) พร้อมข้อกำหนดด้าน Format (`uuid`, `email`, `date-time`) และ Error Schema (`ApiError`):

{% highlight json %}
{
  "openapi": "3.1.0",
  "info": {
    "title": "TaskFlow API",
    "version": "1.0.0"
  },
  "servers": [
    { "url": "https://api.taskflow.local/v1" }
  ],
  "paths": {
    "/tasks": {
      "get": {
        "operationId": "listTasks",
        "parameters": [
          {
            "name": "status",
            "in": "query",
            "required": false,
            "schema": { "$ref": "#/components/schemas/TaskStatus" }
          },
          {
            "name": "limit",
            "in": "query",
            "required": false,
            "schema": { "type": "integer", "minimum": 1, "maximum": 100, "default": 20 }
          }
        ],
        "responses": {
          "200": {
            "description": "รายการงาน",
            "content": {
              "application/json": {
                "schema": { "$ref": "#/components/schemas/TaskListResponse" }
              }
            }
          }
        }
      },
      "post": {
        "operationId": "createTask",
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": { "$ref": "#/components/schemas/CreateTaskRequest" }
            }
          }
        },
        "responses": {
          "201": {
            "description": "สร้างงานสำเร็จ",
            "content": {
              "application/json": {
                "schema": { "$ref": "#/components/schemas/Task" }
              }
            }
          },
          "400": {
            "description": "ข้อมูลไม่ถูกต้อง",
            "content": {
              "application/json": {
                "schema": { "$ref": "#/components/schemas/ApiError" }
              }
            }
          }
        }
      }
    },
    "/tasks/{taskId}": {
      "get": {
        "operationId": "getTaskById",
        "parameters": [
          {
            "name": "taskId",
            "in": "path",
            "required": true,
            "schema": { "type": "string", "format": "uuid" }
          }
        ],
        "responses": {
          "200": {
            "description": "รายละเอียดงาน",
            "content": {
              "application/json": {
                "schema": { "$ref": "#/components/schemas/Task" }
              }
            }
          },
          "404": {
            "description": "ไม่พบงาน",
            "content": {
              "application/json": {
                "schema": { "$ref": "#/components/schemas/ApiError" }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "TaskStatus": { "type": "string", "enum": ["todo", "in_progress", "done"] },
      "TaskPriority": { "type": "string", "enum": ["low", "medium", "high"] },
      "Task": {
        "type": "object",
        "required": ["id", "title", "status", "priority", "createdAt"],
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "title": { "type": "string", "minLength": 1, "maxLength": 120 },
          "status": { "$ref": "#/components/schemas/TaskStatus" },
          "priority": { "$ref": "#/components/schemas/TaskPriority" },
          "assigneeEmail": { "type": "string", "format": "email" },
          "createdAt": { "type": "string", "format": "date-time" }
        }
      },
      "CreateTaskRequest": {
        "type": "object",
        "required": ["title", "priority"],
        "properties": {
          "title": { "type": "string", "minLength": 1, "maxLength": 120 },
          "priority": { "$ref": "#/components/schemas/TaskPriority" },
          "assigneeEmail": { "type": "string", "format": "email" }
        }
      },
      "TaskListResponse": {
        "type": "object",
        "required": ["items", "total"],
        "properties": {
          "items": { "type": "array", "items": { "$ref": "#/components/schemas/Task" } },
          "total": { "type": "integer", "minimum": 0 }
        }
      },
      "ApiError": {
        "type": "object",
        "required": ["code", "message"],
        "properties": {
          "code": { "type": "string" },
          "message": { "type": "string" }
        }
      }
    }
  }
}
{% endhighlight %}

จากนั้นสร้างไฟล์ `openapi-ts.config.ts` เพื่อกำหนด Input/Output และปลั๊กอินที่ต้องการ:

{% highlight typescript %}
import { defineConfig } from '@hey-api/openapi-ts';

export default defineConfig({
  input: './openapi.json',
  output: {
    path: './src/client',
  },
  plugins: [
    '@hey-api/client-fetch',
    '@hey-api/typescript',
    {
      name: 'zod',
      compatibilityVersion: 4,
    },
    {
      name: '@hey-api/sdk',
      validator: true,
    },
    '@tanstack/react-query',
  ],
});
{% endhighlight %}

สั่ง Gen โค้ดด้วยคำสั่งเดียว:

{% highlight shell %}
bunx openapi-ts
{% endhighlight %}

ผลลัพธ์จะถูกสร้างใน `src/client/` ภายในเสี้ยววินาที (ในโปรเจคทดสอบใช้เวลาเพียง **54ms**):

{% highlight text %}
@hey-api/openapi-ts v0.99.0

[Job 1] ~ Generating...
[Job 1]   [1] ./openapi.json
[Job 1] ✓ .../src/client · 6 files · 54ms
{% endhighlight %}

## 2. สำรวจไฟล์ที่ถูก Generate ออกมา

เมื่อเปิดดูใน `src/client/` จะเห็นว่าโค้ดถูกแยกหน้าที่ไว้อย่างสะอาดและ Tree-shakeable:

1. **`types.gen.ts`** — รวม TypeScript Types ทั้ง `Task`, `TaskStatus`, `CreateTaskRequest`, ไปจนถึง Request/Response/Error Types ของทุก Operation เช่น `CreateTaskData`, `CreateTaskErrors`, `CreateTaskResponses`
2. **`zod.gen.ts`** — แปลง OpenAPI Schema เป็น **Zod v4** อัตโนมัติ (เช่น `z.uuid()`, `z.email()`, `z.iso.datetime()`, `z.int().gte(1).lte(100)`) ซึ่งเรานำไปใช้ตรวจ Form ฝั่ง Frontend ต่อได้ทันทีโดยไม่ต้องเขียนซ้ำ:

{% highlight typescript %}
// ตัวอย่างบางส่วนจาก src/client/zod.gen.ts
export const zTask = z.object({
    id: z.uuid(),
    title: z.string().min(1).max(120),
    status: zTaskStatus,
    priority: zTaskPriority,
    assigneeEmail: z.email().optional(),
    createdAt: z.iso.datetime()
});

export const zListTasksQuery = z.object({
    status: zTaskStatus.optional(),
    limit: z.int().gte(1).lte(100).optional().default(20)
});
{% endhighlight %}

3. **`sdk.gen.ts`** — เมื่อเปิด `validator: true` ตัว SDK จะสร้างฟังก์ชัน `listTasks`, `createTask`, `getTaskById` พร้อมผูก `requestValidator` และ `responseValidator` เข้ากับ Zod Schema ให้อัตโนมัติ:

{% highlight typescript %}
// ตัวอย่างจาก src/client/sdk.gen.ts
export const createTask = <ThrowOnError extends boolean = false>(
  options: Options<CreateTaskData, ThrowOnError>,
): RequestResult<CreateTaskResponses, CreateTaskErrors, ThrowOnError> =>
  (options.client ?? client).post<CreateTaskResponses, CreateTaskErrors, ThrowOnError>({
    requestValidator: async (data) => await z.object({
      body: zCreateTaskBody,
      path: z.never().optional(),
      query: z.never().optional(),
    }).parseAsync(data),
    responseValidator: async (data) => await zCreateTaskResponse.parseAsync(data),
    url: '/tasks',
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...options.headers,
    },
  });
{% endhighlight %}

4. **`@tanstack/react-query.gen.ts`** — สร้าง Helper สำหรับ TanStack Query v5 ทั้ง `listTasksQueryKey`, `listTasksOptions`, `createTaskMutation`, `getTaskByIdOptions`

## 3. ตั้งค่า Client, Interceptors และการจัดการ Error (`throwOnError`)

ตัว Fetch Client ที่สร้างใน `src/client/client.gen.ts` รองรับทั้งการปรับ Config แบบ Global ด้วย `client.setConfig()` และการสร้าง Instance แยกด้วย `createClient(createConfig(...))` (เหมาะมากสำหรับ SSR หรือ Multi-tenant ที่แต่ละ Request มี Header ไม่เหมือนกัน)

นอกจากนี้ยังมี `interceptors.request`, `interceptors.response` และ `interceptors.error` ให้แทรก Auth Token หรือ Log Error ได้เหมือน Axios แต่ทำงานบน Native `fetch`:

{% highlight typescript %}
import { client } from './client/client.gen';
import { createClient, createConfig } from './client/client';
import { listTasks, createTask, getTaskById } from './client';

// 1. ตั้งค่า baseUrl และ Auth Interceptor บน client หลัก
client.setConfig({
  baseUrl: 'https://api.taskflow.local/v1',
});

const authInterceptor = client.interceptors.request.use((request) => {
  request.headers.set('Authorization', 'Bearer secret-token-123');
  return request;
});

// 2. เรียกใช้งานแบบ Result Object (ค่าเริ่มต้น throwOnError = false)
const { data, error, response } = await listTasks({
  query: { status: 'in_progress', limit: 10 },
});

if (error) {
  console.error('Request failed:', response?.status, error);
} else {
  console.log('Total tasks:', data.total);
}

// ลบ interceptor ออกเมื่อไม่ใช้
client.interceptors.request.eject(authInterceptor);
{% endhighlight %}

### ข้อควรรู้เรื่อง `validator: true` กับ `throwOnError`

พฤติกรรมสำคัญของ `@hey-api/client-fetch` ที่ควรเข้าใจให้ตรงกันคือ **ค่าเริ่มต้น `throwOnError` เป็น `false`** ดังนั้นไม่ว่าจะเป็น:
- Request Validation ไม่ผ่านใน `requestValidator` (ซึ่งทำงาน **ก่อนยิง `fetch`** จึงไม่เปลือง Network Call)
- Server ตอบ HTTP `404` / `400`
- Payload จาก Server ผิด Schema ใน `responseValidator`

ทั้งหมดจะถูกจับเข้า Catch Flow เดียวกัน ผ่าน `interceptors.error` แล้วคืนค่าเป็น `{ error, data: undefined, response }` (โดยถ้า Request Validation ตกตั้งแต่ก่อนส่ง HTTP, `response` จะเป็น `undefined`) แต่ถ้าต้องการให้โยน Exception ทันที (เช่น ใช้กับ TanStack Query หรือ `try/catch`) สามารถส่ง `throwOnError: true` เข้าไปในแต่ละ Call หรือใน `createConfig({ throwOnError: true })` ได้เลย:

{% highlight typescript %}
// แบบคืนค่า { data, error, response }
const res = await getTaskById({
  path: { taskId: '550e8400-e29b-41d4-a716-446655449999' },
});
// res.response?.status === 404
// res.error === { code: 'NOT_FOUND', message: 'Task not found' }

// แบบโยน Error ทันทีเมื่อ HTTP status ไม่ใช่ 2xx หรือ Zod validate ไม่ผ่าน
try {
  const { data } = await getTaskById({
    path: { taskId: '550e8400-e29b-41d4-a716-446655449999' },
    throwOnError: true,
  });
  console.log(data.title);
} catch (err) {
  // err มี type ตรงกับ GetTaskByIdError (ApiError)
  console.error('API Error:', err);
}
{% endhighlight %}

## 4. ใช้งานร่วมกับ TanStack Query และนำ Zod Schema ไป Validate Form

ไฟล์ `@tanstack/react-query.gen.ts` จะสร้าง `queryOptions` และ `mutationOptions` ที่ตั้งค่า `throwOnError: true` มาให้แล้วโดยอัตโนมัติ เพื่อให้ `useQuery` และ `useMutation` เข้าสู่สถานะ `isError` ได้ถูกต้องตามมาตรฐาน TanStack Query v5:

{% highlight typescript %}
import { QueryClient, useMutation, useQuery } from '@tanstack/react-query';
import {
  createTaskMutation,
  listTasksOptions,
  listTasksQueryKey,
} from './client/@tanstack/react-query.gen';
import { zCreateTaskRequest } from './client/zod.gen';

// ตัวอย่างการใช้งานร่วมกับ React Component
export function TaskBoard() {
  const queryClient = new QueryClient();

  const { data, isPending } = useQuery(
    listTasksOptions({
      query: { status: 'todo', limit: 20 },
    }),
  );

  const mutation = useMutation({
    ...createTaskMutation(),
    onSuccess: () => {
      // Invalidate cache ด้วย Query Key ที่ Gen มาให้ตรงกัน 100%
      queryClient.invalidateQueries({
        queryKey: listTasksQueryKey(),
      });
    },
  });

  // ใช้ Zod Schema ที่ Gen มาตรวจฟอร์มฝั่ง Client ก่อนยิง API
  const validateInput = (input: unknown) => zCreateTaskRequest.safeParse(input);
  // ...
}
{% endhighlight %}

## 5. ทดสอบจริงด้วย Mock Server (`Bun.serve` + `bun test`)

เพื่อยืนยันว่าโค้ดที่ Gen ออกมาทำงานครบทุก Flow ทั้ง Interceptor, Zod v4 `requestValidator`, `responseValidator`, 404 Error Handling, Isolated Client และ TanStack Query Options เราสามารถเขียน Integration Test ด้วย `Bun.serve` บน Localhost ได้ทันที:

{% highlight typescript %}
import { afterAll, beforeAll, describe, expect, test } from 'bun:test';
import { QueryClient } from '@tanstack/react-query';
import { createClient, createConfig } from './client/client';
import { client } from './client/client.gen';
import { createTask, getTaskById, listTasks, type Task } from './client';
import { createTaskMutation, listTasksOptions, listTasksQueryKey } from './client/@tanstack/react-query.gen';
import { zCreateTaskRequest } from './client/zod.gen';

const SAMPLE_ID = '550e8400-e29b-41d4-a716-446655440000';

let server: ReturnType<typeof Bun.serve>;
let baseUrl = '';
let lastAuthHeader: string | null = null;

beforeAll(() => {
  const tasks: Array<Task> = [
    {
      id: SAMPLE_ID,
      title: 'Setup CI pipeline',
      status: 'in_progress',
      priority: 'high',
      assigneeEmail: 'dev@taskflow.local',
      createdAt: '2026-12-27T09:00:00Z',
    },
  ];

  server = Bun.serve({
    port: 0,
    async fetch(req) {
      lastAuthHeader = req.headers.get('authorization');
      const url = new URL(req.url);

      if (req.method === 'GET' && url.pathname === '/tasks') {
        const status = url.searchParams.get('status');
        const filtered = status ? tasks.filter((t) => t.status === status) : tasks;
        return Response.json({ items: filtered, total: filtered.length });
      }

      if (req.method === 'POST' && url.pathname === '/tasks') {
        const body = (await req.json()) as {
          title: string;
          priority: Task['priority'];
          assigneeEmail?: string;
        };
        const created: Task = {
          id: '550e8400-e29b-41d4-a716-446655440001',
          title: body.title,
          status: 'todo',
          priority: body.priority,
          assigneeEmail: body.assigneeEmail,
          createdAt: '2026-12-27T09:10:00Z',
        };
        tasks.push(created);
        return Response.json(created, { status: 201 });
      }

      if (req.method === 'GET' && url.pathname.startsWith('/tasks/')) {
        const id = url.pathname.replace('/tasks/', '');
        if (id === '550e8400-e29b-41d4-a716-44665544bad0') {
          return Response.json({ id: 'not-a-uuid' });
        }
        const found = tasks.find((t) => t.id === id);
        if (!found) {
          return Response.json({ code: 'NOT_FOUND', message: 'Task not found' }, { status: 404 });
        }
        return Response.json(found);
      }

      return new Response('Not Found', { status: 404 });
    },
  });

  baseUrl = `http://127.0.0.1:${server.port}`;
  client.setConfig({ baseUrl });
});

afterAll(() => {
  server.stop();
});

describe('@hey-api/openapi-ts generated client', () => {
  test('lists tasks and injects auth header via request interceptor', async () => {
    const interceptorId = client.interceptors.request.use((request) => {
      request.headers.set('Authorization', 'Bearer secret-token-123');
      return request;
    });

    try {
      const { data, error, response } = await listTasks({
        query: { status: 'in_progress', limit: 10 },
      });

      expect(response?.status).toBe(200);
      expect(error).toBeUndefined();
      expect(data?.total).toBe(1);
      expect(data?.items[0]?.title).toBe('Setup CI pipeline');
      expect(lastAuthHeader).toBe('Bearer secret-token-123');
    } finally {
      client.interceptors.request.eject(interceptorId);
    }
  });

  test('creates task and validates request/response with Zod v4 automatically', async () => {
    const { data, response } = await createTask({
      body: {
        title: 'Write blog post',
        priority: 'medium',
        assigneeEmail: 'writer@taskflow.local',
      },
    });

    expect(response?.status).toBe(201);
    expect(data?.status).toBe('todo');
    expect(data?.title).toBe('Write blog post');

    const invalidForm = zCreateTaskRequest.safeParse({
      title: '',
      priority: 'high',
      assigneeEmail: 'invalid-email',
    });
    expect(invalidForm.success).toBe(false);
  });

  test('rejects invalid request before hitting network via requestValidator', async () => {
    const invalidResult = await createTask({
      body: {
        title: 'Invalid email task',
        priority: 'low',
        assigneeEmail: 'not-an-email',
      },
    });
    expect(invalidResult.data).toBeUndefined();
    expect(invalidResult.response).toBeUndefined();
    expect(invalidResult.error).toBeDefined();

    await expect(
      createTask({
        body: {
          title: 'Invalid email task',
          priority: 'low',
          assigneeEmail: 'not-an-email',
        },
        throwOnError: true,
      }),
    ).rejects.toThrow();
  });

  test('returns typed 404 ApiError or throws when throwOnError is true', async () => {
    const missingId = '550e8400-e29b-41d4-a716-446655449999';
    const result = await getTaskById({ path: { taskId: missingId } });

    expect(result.data).toBeUndefined();
    expect(result.response?.status).toBe(404);
    expect(result.error).toEqual({ code: 'NOT_FOUND', message: 'Task not found' });

    await expect(
      getTaskById({ path: { taskId: missingId }, throwOnError: true }),
    ).rejects.toEqual({ code: 'NOT_FOUND', message: 'Task not found' });
  });

  test('catches malformed server payload via responseValidator', async () => {
    const result = await getTaskById({
      path: { taskId: '550e8400-e29b-41d4-a716-44665544bad0' },
    });
    expect(result.data).toBeUndefined();
    expect(result.response?.status).toBe(200);
    expect(result.error).toBeDefined();

    await expect(
      getTaskById({
        path: { taskId: '550e8400-e29b-41d4-a716-44665544bad0' },
        throwOnError: true,
      }),
    ).rejects.toThrow();
  });

  test('supports isolated client instances and TanStack Query options', async () => {
    const isolatedClient = createClient(
      createConfig({
        baseUrl,
        headers: { 'X-Tenant': 'acme' },
      }),
    );

    const queryClient = new QueryClient();
    const options = listTasksOptions({ client: isolatedClient, query: { limit: 5 } });
    const key = listTasksQueryKey({ client: isolatedClient, query: { limit: 5 } });
    expect(key[0]._id).toBe('listTasks');

    const result = await queryClient.fetchQuery(options);
    expect(result.total).toBeGreaterThanOrEqual(1);

    const mutationOpts = createTaskMutation({ client: isolatedClient });
    expect(typeof mutationOpts.mutationFn).toBe('function');
  });
});
{% endhighlight %}

รัน Type Check และ Unit Test:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์ผ่านครบทั้ง 6 เคส:

{% highlight text %}
 6 pass
 0 fail
 24 expect() calls
Ran 6 tests across 1 files. [30.00ms]
{% endhighlight %}

## สรุป

`@hey-api/openapi-ts` เป็นเครื่องมือที่ช่วยปิดช่องว่างระหว่างสเปค OpenAPI กับโค้ด TypeScript ฝั่ง Frontend/Client ได้แบบครบวงจร ตั้งแต่การสร้าง Type ที่แม่นยำ, Native Fetch Client ที่มี Interceptors, การผูก Zod v4 เข้ามาตรวจข้อมูลทั้งขาไปและขากลับอัตโนมัติ ไปจนถึง TanStack Query Options ที่ช่วยลดโค้ดซ้ำซ้อนและกัน Bug จาก API Drift ได้ตั้งแต่ Compile-time และ Runtime หากโปรเจคของคุณใช้ OpenAPI อยู่แล้ว การผูก `bunx openapi-ts` เข้ากับสคริปต์ Build หรือ CI ถือว่าคุ้มค่าและช่วยประหยัดเวลาทีมได้มากทีเดียวครับ
