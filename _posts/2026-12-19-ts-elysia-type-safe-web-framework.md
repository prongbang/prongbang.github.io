---
layout: post
title: "[JavaScript] สร้าง Backend Type-Safe บน Bun พร้อม Eden Treaty และ OpenAPI ด้วย ElysiaJS"
short_description: "แนะนำ elysiajs/elysia Web Framework สำหรับ Bun และ WinterTC ที่รวม Schema Validation (TypeBox + Standard Schema), Lifecycle Hooks, OpenAPI และ End-to-End Type Safety ผ่าน @elysiajs/eden โดยไม่ต้องทำ Codegen"
date: 2026-12-19 20:10:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/9.png
author: "Devไปวันๆ"
---

เวลาพัฒนา REST API ด้วย TypeScript ปัญหาที่เจอบ่อยคือ Type มักขาดตอนระหว่างฝั่ง Server กับ Client: ฝั่ง Backend แก้ชื่อ field ใน Request Body หรือเปลี่ยนรูปแบบ Response แต่ฝั่ง Frontend หรือชุด Test กลับไม่รู้เรื่องจนกว่าจะรันจริง หรือไม่ก็ต้องตั้งระบบสร้างโค้ด (Codegen) จาก OpenAPI เพิ่มอีกขั้น

`ElysiaJS` (`elysiajs/elysia`) เป็น Web Framework สำหรับภาษา TypeScript ที่ออกแบบมาให้ทำงานบน **Bun** ได้เต็มประสิทธิภาพและสอดคล้องกับมาตรฐาน **WinterTC** (Web Standard `Request`/`Response`) จุดเด่นที่สุดคือระบบ **Type Inference แบบ End-to-End** ที่นำ Schema Validation (ทั้ง TypeBox ในตัว และ Standard Schema อย่าง Zod หรือ Valibot) มาสร้างเป็น TypeScript Type ของ Route ให้อัตโนมัติ และส่งต่อผ่าน **`@elysiajs/eden`** (Eden Treaty) ให้ฝั่ง Client เรียก API พร้อม Autocomplete และ Compile-Time Type Checking ได้ทันทีโดยไม่ต้อง Generate Code

Repository: [github.com/elysiajs/elysia](https://github.com/elysiajs/elysia)

## ElysiaJS คืออะไร และมีจุดเด่นอะไรบ้าง

`Elysia` เป็น Open-Source Web Framework (MIT License) ที่เน้นทั้ง **Developer Experience (DX)** และ **Performance** สำหรับงาน Backend สมัยใหม่ โดยมีจุดเด่นหลักดังนี้:

- **End-to-End Type Safety โดยไม่ต้องพึ่ง Codegen**: ประกาศ Schema ที่ Route เพียงจุดเดียว Elysia จะอนุมาน Type ของ `params`, `query`, `body`, `headers` และ `response` ให้ครบทั้งใน Handler และฝั่ง Client ที่ใช้ `@elysiajs/eden`
- **รองรับทั้ง TypeBox ในตัว (`t`) และ Standard Schema**: เลือกใช้ `t.Object(...)` ที่มากับ Elysia หรือเสียบ `zod` / `valibot` / `arktype` เข้ากับ Route Schema ได้โดยตรงไม่ต้องมี Adapter เพิ่ม
- **Plugin Scope & Lifecycle Hooks ที่ชัดเจน**: แยกโมดูลด้วย `new Elysia({ name: '...' })`, ฉีดค่าที่ผ่านการตรวจสอบเข้า Context ด้วย `.resolve(...)` / `.derive(...)`, และจัดการ Error รวมศูนย์ด้วย `.error(...)` + `.onError(...)`
- **สร้าง OpenAPI Spec อัตโนมัติ**: ติดตั้ง `@elysiajs/openapi` เพื่อสร้างเอกสาร OpenAPI JSON และหน้า API Reference Interactive UI จาก Schema ที่เขียนไว้ได้ทันที
- **WinterTC & Zero-Network Testing**: รันผ่าน Web Standard `app.handle(new Request(...))` หรือส่ง `app` เข้า `treaty(app)` เพื่อรัน Integration Test ใน `bun test` ได้โดยไม่ต้องเปิด Port จริง

## ติดตั้งและเตรียมโปรเจคบน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Bun `1.1.42`**, **`elysia@1.4.33`**, **`@elysiajs/eden@1.4.9`**, **`@elysiajs/openapi@1.4.17`**, **`zod@4.6.7`** และ **`typescript@7.1.2`**

สร้างโปรเจคใหม่และติดตั้งแพ็กเกจด้วย `bun`:

{% highlight shell %}
mkdir elysia-demo && cd elysia-demo
bun init -y
bun add elysia @elysiajs/eden @elysiajs/openapi zod
bun add -D typescript @types/bun
{% endhighlight %}

ไฟล์ `package.json` ที่ได้:

{% highlight json %}
{
  "name": "elysia-demo",
  "module": "index.ts",
  "type": "module",
  "devDependencies": {
    "@types/bun": "^1.5.0"
  },
  "peerDependencies": {
    "typescript": "^7.1.2"
  },
  "dependencies": {
    "@elysiajs/eden": "^1.4.9",
    "@elysiajs/openapi": "^1.4.17",
    "elysia": "^1.4.33",
    "zod": "^4.6.7"
  }
}
{% endhighlight %}

## ออกแบบ Task Service API ด้วย Schema, Plugin และ Custom Error

ตัวอย่างด้านล่างจำลองบริการจัดการงาน (`Task Service`) ในไฟล์ `src/app.ts` โดยรวมความสามารถสำคัญของ Elysia ไว้ครบในที่เดียว:

1. **OpenAPI Plugin**: เปิดใช้งาน `.use(openapi(...))` เพื่อสร้างเอกสาร API ที่ `/openapi` และ `/openapi/json`
2. **Custom Error & Centralized `onError`**: ลงทะเบียน `TaskNotFoundError` ผ่าน `.error({ TASK_NOT_FOUND: TaskNotFoundError })` และจับคู่เป็น HTTP `404` รวมถึงจัดการ `VALIDATION` error ให้ตอบ `422` ในรูปแบบ JSON ที่สม่ำเสมอ
3. **Standard Schema (Zod) บน Route `/feedback`**: ส่ง `z.object(...)` เข้าช่อง `body` ของ Elysia ได้โดยตรง ระบบจะทั้ง Validate ข้อมูลตอน Runtime และ Infer Type ให้ `body.rating` กับ `body.comment` อัตโนมัติ
4. **Scoped Auth Plugin ด้วย `.resolve({ as: 'scoped' }, ...)`**: ดึง Bearer Token จาก `headers.authorization` ถ้าไม่มีให้คืน `status(401, ...)` และถ้าผ่านจะฉีด `currentUser` เข้าสู่ Route Context ภายใต้ `.group('/api/tasks', ...)`
5. **Typed Params, Query และ Response Schema**: ใช้ `t.Numeric()` แปลง `:id` จากสตริงเป็นตัวเลขให้ทันที พร้อม `response: { 200: ..., 201: ... }` เพื่อให้ฝั่ง Client รู้ Type ของผลลัพธ์อย่างแม่นยำ

สร้างไฟล์ `src/app.ts`:

{% highlight typescript %}
import { openapi } from '@elysiajs/openapi'
import { Elysia, status, t } from 'elysia'
import { z } from 'zod'

export class TaskNotFoundError extends Error {
  constructor(public readonly taskId: number) {
    super(`Task ${taskId} not found`)
  }
}

export interface TaskItem {
  id: number
  title: string
  priority: 'low' | 'medium' | 'high'
  done: boolean
  owner: string
}

const TaskSchema = t.Object({
  id: t.Number(),
  title: t.String(),
  priority: t.Union([t.Literal('low'), t.Literal('medium'), t.Literal('high')]),
  done: t.Boolean(),
  owner: t.String(),
})

const authPlugin = new Elysia({ name: 'auth-plugin' }).resolve(
  { as: 'scoped' },
  ({ headers }) => {
    const token = headers.authorization?.replace(/^Bearer\s+/i, '')
    if (!token) {
      return status(401, { message: 'Missing Bearer token' })
    }
    return {
      currentUser: token === 'admin-token' ? 'alice@example.com' : 'dev@example.com',
    }
  }
)

export function createApp() {
  const tasks: TaskItem[] = [
    { id: 1, title: 'Setup CI pipeline', priority: 'high', done: false, owner: 'alice@example.com' },
  ]
  let nextId = 2

  return new Elysia({ name: 'task-service' })
    .use(
      openapi({
        documentation: {
          info: {
            title: 'Task Service API',
            version: '1.0.0',
          },
        },
      })
    )
    .error({
      TASK_NOT_FOUND: TaskNotFoundError,
    })
    .onError(({ code, error, set }) => {
      if (code === 'TASK_NOT_FOUND') {
        set.status = 404
        return { error: 'NOT_FOUND', message: error.message }
      }
      if (code === 'VALIDATION') {
        set.status = 422
        return { error: 'VALIDATION_ERROR', message: error.message }
      }
    })
    .get('/health', () => ({ ok: true, runtime: 'bun' }))
    .post(
      '/feedback',
      ({ body }) => ({
        received: true,
        rating: body.rating,
        comment: body.comment,
      }),
      {
        body: z.object({
          rating: z.number().int().min(1).max(5),
          comment: z.string().min(3).max(200),
        }),
      }
    )
    .group('/api/tasks', (app) =>
      app
        .use(authPlugin)
        .get(
          '/',
          ({ query, currentUser }) => {
            const filtered = query.priority
              ? tasks.filter((item) => item.priority === query.priority)
              : tasks
            return {
              requestedBy: currentUser,
              items: filtered,
            }
          },
          {
            query: t.Object({
              priority: t.Optional(
                t.Union([t.Literal('low'), t.Literal('medium'), t.Literal('high')])
              ),
            }),
            response: {
              200: t.Object({
                requestedBy: t.String(),
                items: t.Array(TaskSchema),
              }),
            },
          }
        )
        .post(
          '/',
          ({ body, currentUser, set }) => {
            const created: TaskItem = {
              id: nextId++,
              title: body.title,
              priority: body.priority,
              done: false,
              owner: currentUser,
            }
            tasks.push(created)
            set.status = 201
            return created
          },
          {
            body: t.Object({
              title: t.String({ minLength: 2 }),
              priority: t.Union([t.Literal('low'), t.Literal('medium'), t.Literal('high')]),
            }),
            response: {
              201: TaskSchema,
            },
          }
        )
        .patch(
          '/:id/complete',
          ({ params }) => {
            const task = tasks.find((item) => item.id === params.id)
            if (!task) {
              throw new TaskNotFoundError(params.id)
            }
            task.done = true
            return task
          },
          {
            params: t.Object({
              id: t.Numeric(),
            }),
            response: {
              200: TaskSchema,
            },
          }
        )
    )
}

export type App = ReturnType<typeof createApp>
{% endhighlight %}

จากนั้นสร้างไฟล์ `src/server.ts` สำหรับรัน HTTP Server จริงบน Bun:

{% highlight typescript %}
import { createApp } from './app'

const app = createApp().listen(3000)
console.log(`Elysia running at http://${app.server?.hostname}:${app.server?.port}`)
{% endhighlight %}

## เรียกใช้งานแบบ End-to-End Type-Safe ด้วย Eden Treaty

ข้อดีที่ทำให้ Elysia แตกต่างจากเฟรมเวิร์กทั่วไปคือ **`export type App = ReturnType<typeof createApp>`** เพียงบรรทัดเดียว ก็สามารถนำไปให้ฝั่ง Frontend หรือ Service อื่นใช้งานผ่าน **`treaty<App>`** จาก `@elysiajs/eden` ได้ทันที

สร้างไฟล์ `src/client.ts`:

{% highlight typescript %}
import { treaty } from '@elysiajs/eden'
import type { App } from './app'

export async function runClientDemo(baseUrl = 'http://localhost:3000') {
  const api = treaty<App>(baseUrl, {
    headers: {
      authorization: 'Bearer admin-token',
    },
  })

  const health = await api.health.get()
  const created = await api.api.tasks.post({
    title: 'Deploy Elysia service',
    priority: 'high',
  })

  return { health, created }
}
{% endhighlight %}

สังเกตว่าเมธอด `api.api.tasks.post(...)` จะบังคับให้ส่ง `title` และ `priority` ที่ตรงกับ `TaskSchema` ตั้งแต่ตอนเขียนโค้ด หากพิมพ์ชื่อฟิลด์ผิดหรือส่ง `priority: 'urgent'` ตัว TypeScript compiler (`tsc`) จะฟ้อง error ทันที

## เขียน Unit Test แบบ Zero-Network ด้วย `app.handle()` และ `treaty(app)`

สำหรับการทดสอบใน CI/CD หรือ Local เราไม่จำเป็นต้องเปิดพอร์ตจริงให้เสี่ยงพอร์ตชนกัน เพราะ Elysia รองรับทั้ง Web Standard `app.handle(new Request(...))` และการส่ง `app` เข้าไปใน `treaty(app)` โดยตรง

สร้างไฟล์ `test/app.test.ts`:

{% highlight typescript %}
import { treaty } from '@elysiajs/eden'
import { describe, expect, it } from 'bun:test'
import { createApp } from '../src/app'

describe('Elysia Task Service', () => {
  it('handles health check via Web Standard app.handle', async () => {
    const app = createApp()
    const res = await app.handle(new Request('http://localhost/health'))

    expect(res.status).toBe(200)
    expect(await res.json()).toEqual({ ok: true, runtime: 'bun' })
  })

  it('validates Standard Schema (Zod) on /feedback', async () => {
    const app = createApp()
    const api = treaty(app)

    const valid = await api.feedback.post({
      rating: 5,
      comment: 'Very fast DX!',
    })
    expect(valid.error).toBeNull()
    expect(valid.data).toEqual({
      received: true,
      rating: 5,
      comment: 'Very fast DX!',
    })

    const invalid = await api.feedback.post({
      rating: 10,
      comment: 'ok',
    })
    expect(invalid.data).toBeNull()
    expect(invalid.status).toBe(422)
  })

  it('enforces auth plugin, creates task, and completes it with Eden Treaty', async () => {
    const app = createApp()
    const unauthApi = treaty(app)

    const denied = await unauthApi.api.tasks.get()
    expect(denied.status).toBe(401)

    const api = treaty(app, {
      headers: {
        authorization: 'Bearer admin-token',
      },
    })

    const created = await api.api.tasks.post({
      title: 'Write blog post',
      priority: 'medium',
    })
    expect(created.status).toBe(201)
    expect(created.data).toEqual({
      id: 2,
      title: 'Write blog post',
      priority: 'medium',
      done: false,
      owner: 'alice@example.com',
    })

    const listed = await api.api.tasks.get({ query: { priority: 'medium' } })
    expect(listed.error).toBeNull()
    expect(listed.data?.requestedBy).toBe('alice@example.com')
    expect(listed.data?.items).toHaveLength(1)

    const completed = await api.api.tasks({ id: 2 }).complete.patch()
    expect(completed.error).toBeNull()
    expect(completed.data?.done).toBe(true)

    const missing = await api.api.tasks({ id: 999 }).complete.patch()
    expect(missing.status).toBe(404)
  })

  it('serves OpenAPI JSON specification at /openapi/json', async () => {
    const app = createApp()
    const res = await app.handle(new Request('http://localhost/openapi/json'))
    expect(res.status).toBe(200)
    const spec = (await res.json()) as { info: { title: string }; paths: Record<string, unknown> }
    expect(spec.info.title).toBe('Task Service API')
    expect(spec.paths['/api/tasks/']).toBeDefined()
  })
})
{% endhighlight %}

รันตรวจ TypeScript และทดสอบทั้งหมดด้วยคำสั่ง:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์ที่ได้จากการรันจริง:

{% highlight text %}
bun test v1.1.42 (50eec002)

test/app.test.ts:
✓ Elysia Task Service > handles health check via Web Standard app.handle [6.98ms]
✓ Elysia Task Service > validates Standard Schema (Zod) on /feedback [3.63ms]
✓ Elysia Task Service > enforces auth plugin, creates task, and completes it with Eden Treaty [6.17ms]
✓ Elysia Task Service > serves OpenAPI JSON specification at /openapi/json [3.17ms]

 4 pass
 0 fail
 18 expect() calls
Ran 4 tests across 1 files. [57.00ms]
{% endhighlight %}

## ข้อควรระวังในการใช้งาน ElysiaJS

- **การ Export Type ใน Monorepo**: เพื่อให้ TypeScript อนุมาน `App` Type จาก Eden Treaty ได้ครบถ้วน แนะนำให้เปิด `"strict": true` ใน `tsconfig.json` และตรวจสอบเวอร์ชันของ `elysia` กับ `@elysiajs/eden` ให้สอดคล้องกันในสาย `1.4.x`
- **Plugin Scope (`as: 'scoped'` vs `'global'`)**: ค่าเริ่มต้นของ `.resolve()` หรือ `.derive()` ใน Elysia จะมีผลเฉพาะกับ Instance ที่ประกาศไว้ หากต้องการให้ Route ภายใน `.group()` หรือ Plugin ปลายทางมองเห็น Context ที่ฉีดเข้าไป ต้องระบุ `{ as: 'scoped' }` หรือ `{ as: 'global' }` ให้ชัดเจน
- **เลือก Schema ให้เหมาะกับโปรเจค**: หากเน้นความเร็วสูงสุดและการสร้าง OpenAPI ที่ลื่นไหล ใช้ TypeBox (`t`) ที่ติดมากับ Elysia ได้เลย แต่ถ้าโปรเจคมีชุด Validation เดิมเป็น Zod หรือ Valibot อยู่แล้ว ก็ใช้งานผ่าน Standard Schema ร่วมกันได้ทันที

## สรุป

`ElysiaJS` เป็นตัวเลือกที่ลงตัวมากสำหรับทีมที่พัฒนา Backend ด้วย **Bun + TypeScript** และต้องการลดความซ้ำซ้อนระหว่าง Schema Validation, Type Definition, OpenAPI Documentation และ Client SDK เพียงนิยาม Route และ Schema ครั้งเดียวก็ได้ทั้งระบบตรวจสอบข้อมูลตอน Runtime, เอกสาร API อัตโนมัติ, และ End-to-End Type Safety ผ่าน `@elysiajs/eden` รวมถึงการทดสอบแบบ Zero-Network ที่รันได้ในระดับมิลลิวินาที
