---
layout: post
title: "[JavaScript] สร้าง API แบบ Type-Safe และเบาสุด ๆ ด้วย Hono บน Bun"
short_description: "แนะนำ honojs/hono เว็บเฟรมเวิร์กที่สร้างบน Web Standards ใช้งานได้ทั้ง Bun, Cloudflare Workers, Deno และ Node.js พร้อมตัวอย่าง Middleware, Zod Validation, Hono RPC และการทดสอบด้วย app.request"
date: 2026-12-16 22:05:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/2.png
author: "Devไปวันๆ"
---

เวลาเขียน REST API ในฝั่ง JavaScript/TypeScript ยุคใหม่ หลายคนเริ่มไม่อยากแบกเฟรมเวิร์กที่ผูกติดกับ Node.js API รุ่นเก่า หรือต้องคอยแปลงโค้ดเวลาจะย้ายไปรันบน Edge อย่าง Cloudflare Workers หรือ runtime สมัยใหม่อย่าง Bun และ Deno

`Hono` (ภาษาญี่ปุ่นแปลว่า เปลวไฟ) เป็นเว็บเฟรมเวิร์กขนาดเล็กและเร็วมากที่สร้างบน **Web Standards API** (`Request` และ `Response` มาตรฐาน) ทำให้เขียนโค้ดชุดเดียวแล้วนำไปรันได้แทบทุก runtime โดยไม่ต้องแก้ logic หลัก

Repository: [github.com/honojs/hono](https://github.com/honojs/hono)

## Hono คืออะไร

`Hono` ออกแบบมาให้เรียบง่าย เบา และได้ประสบการณ์การเขียน TypeScript ที่ดีตั้งแต่แกะกล่อง โดยไม่มี dependency ภายนอก (zero dependencies)

จุดเด่นที่ทำให้ Hono ได้รับความนิยมสูง

- **Ultrafast Router**: ใช้ Router ประสิทธิภาพสูงอย่าง `RegExpRouter` และ `SmartRouter` ที่จับคู่ route ได้เร็วมากและใช้ memory น้อย (preset `hono/tiny` มีขนาดเล็กกว่า 12 kB)
- **Multi-Runtime**: รันบน Bun, Cloudflare Workers, Deno, Node.js, Vercel และ AWS Lambda ได้ด้วยโค้ดชุดเดียวกัน เพราะอิงจาก Web Standard `fetch` API
- **Built-in Middleware ครบ**: มี middleware มาตรฐานมาให้เลย เช่น `logger`, `cors`, `bearerAuth`, `jwt`, `compress` และ `secureHeaders`
- **Type-Safe Validation & Hono RPC**: เชื่อมต่อกับ Zod หรือ Standard Schema เพื่อตรวจสอบ input และแชร์ type ของ API ไปยัง client ผ่าน `hc` ได้โดยไม่ต้องทำ codegen
- **Testing ง่ายมาก**: มี `app.request()` และ `testClient()` ในตัว ทำให้ทดสอบ endpoint ได้ทันทีโดยไม่ต้องเปิด port จริง

## ติดตั้งและเตรียมโปรเจคบน Bun

ถ้าอยากขึ้นโปรเจคใหม่แบบเร็วสุด สามารถใช้ CLI ของ Hono แล้วเลือก template `bun` ได้เลย

{% highlight shell %}
bun create hono@latest my-hono-app
cd my-hono-app
{% endhighlight %}

หรือถ้าต้องการติดตั้งในโปรเจค Bun ที่มีอยู่แล้ว ให้ติดตั้ง `hono` ร่วมกับ `@hono/zod-validator` และ `zod` (ตัวอย่างนี้ทดสอบกับ `hono@5.0.3`, `@hono/zod-validator@0.9.1` และ `zod@4.6.7`)

{% highlight shell %}
bun init -y
bun add hono @hono/zod-validator zod
bun add -d typescript @types/bun
{% endhighlight %}

ตรวจสอบใน `tsconfig.json` ให้เปิด `"strict": true` เพื่อให้ Hono RPC infer type ได้ครบถ้วน และใส่ `"types": ["bun"]` เพื่อให้ `tsc` รู้จักโมดูล `bun:test`

{% highlight json %}
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "skipLibCheck": true,
    "noEmit": true,
    "types": ["bun"]
  }
}
{% endhighlight %}

## สร้าง API พร้อม Middleware และ Zod Validation

หัวใจสำคัญเวลาใช้ Hono ร่วมกับ Hono RPC คือการ **chain method** (เช่น `app.get(...).post(...)`) ต่อเนื่องกันในตัวแปร `routes` เพื่อให้ TypeScript เก็บ schema ของทุก route ไว้ใน `AppType`

สร้างไฟล์ `src/index.ts`

{% highlight typescript %}
import { Hono } from 'hono'
import { cors } from 'hono/cors'
import { logger } from 'hono/logger'
import { zValidator } from '@hono/zod-validator'
import { z } from 'zod'

const app = new Hono()

// Built-in Middleware
app.use('/api/*', logger())
app.use('/api/*', cors())

const createTaskSchema = z.object({
  title: z.string().min(3),
  done: z.boolean().default(false),
})

type Task = {
  id: number
  title: string
  done: boolean
}

const tasks: Task[] = [
  { id: 1, title: 'Learn Hono with Bun', done: true },
]

// Chain routes เพื่อส่งต่อ Type ไปยัง RPC Client
const routes = app
  .get('/api/health', (c) => {
    return c.json({ status: 'ok', runtime: 'bun' }, 200)
  })
  .get('/api/tasks', (c) => {
    return c.json({ tasks }, 200)
  })
  .post('/api/tasks', zValidator('json', createTaskSchema), (c) => {
    const input = c.req.valid('json')
    const newTask: Task = {
      id: tasks.length + 1,
      title: input.title,
      done: input.done,
    }
    tasks.push(newTask)
    return c.json({ task: newTask }, 201)
  })

export type AppType = typeof routes

export default {
  port: 3000,
  fetch: app.fetch,
}
export { app, routes }
{% endhighlight %}

สังเกตว่าเมื่อใช้ `zValidator('json', createTaskSchema)`:

- ถ้า body ที่ส่งมาไม่ตรงตาม schema ตัว middleware จะตอบกลับ `400 Bad Request` ให้โดยอัตโนมัติ
- ภายใน handler เมื่อเรียก `c.req.valid('json')` จะได้ type `{ title: string; done: boolean }` ทันทีโดยไม่ต้อง cast เอง
- การรันเซิร์ฟเวอร์ในโหมดพัฒนาบน Bun ใช้คำสั่งเดียวพร้อม hot reload ได้เลย

{% highlight shell %}
bun --hot src/index.ts
{% endhighlight %}

## เรียกใช้งานฝั่ง Client แบบ End-to-End Type Safety ด้วย Hono RPC

ฝั่ง frontend หรือ service อื่นสามารถ import เฉพาะ type `AppType` มาใช้งานกับ `hc` จาก `hono/client` ได้โดยไม่ต้องพึ่ง OpenAPI codegen หรือ schema compiler เพิ่มเติม

สร้างไฟล์ `src/client.ts`

{% highlight typescript %}
import { hc } from 'hono/client'
import type { AppType } from './index'

export function createApiClient(baseUrl: string) {
  return hc<AppType>(baseUrl)
}

export async function exampleUsage() {
  const client = createApiClient('http://localhost:3000')
  const res = await client.api.tasks.$post({
    json: {
      title: 'Deploy Hono API',
      done: false,
    },
  })

  if (res.ok) {
    const data = await res.json()
    return data.task
  }
  return null
}
{% endhighlight %}

จุดที่ดีมากคือถ้าฝั่ง server มี `zValidator` อยู่ด้วย type ของ `res.json()` จะเป็น union ระหว่างผลลัพธ์สำเร็จ (`201`) กับ validation error (`400`) ดังนั้นเมื่อเช็ก `if (res.ok)` ก่อน TypeScript จะ narrow type ให้เหลือเฉพาะข้อมูลที่สำเร็จอย่างปลอดภัย

## ทดสอบ API ด้วย app.request และ testClient

Hono มีวิธีทดสอบมาให้ 2 รูปแบบที่ใช้งานร่วมกับ `bun:test` ได้อย่างลื่นไหล โดยไม่ต้อง bind TCP port จริง

1. **`app.request()`**: ส่ง HTTP request จำลองเข้า Hono instance ตรง ๆ เหมาะกับการทดสอบ status code, header และ error case (อย่าลืมใส่ `'Content-Type': 'application/json'` เมื่อส่ง JSON body ให้ validator)
2. **`testClient()`**: สร้าง RPC client สำหรับเทสต์โดยเฉพาะ ได้ type checking ครบเหมือน `hc`

สร้างไฟล์ `src/index.test.ts`

{% highlight typescript %}
import { describe, expect, it } from 'bun:test'
import { testClient } from 'hono/testing'
import { app, routes } from './index'

describe('Hono API', () => {
  it('GET /api/health returns 200 via app.request', async () => {
    const res = await app.request('/api/health')
    expect(res.status).toBe(200)
    expect(await res.json()).toEqual({ status: 'ok', runtime: 'bun' })
  })

  it('POST /api/tasks validates body via app.request', async () => {
    const badRes = await app.request('/api/tasks', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title: 'ab' }),
    })
    expect(badRes.status).toBe(400)
  })

  it('creates and lists tasks via type-safe testClient', async () => {
    const client = testClient(routes)

    const createRes = await client.api.tasks.$post({
      json: { title: 'Write blog post', done: false },
    })
    expect(createRes.status).toBe(201)
    if (!createRes.ok) {
      throw new Error('Unexpected validation error')
    }
    const created = await createRes.json()
    expect(created.task.title).toBe('Write blog post')

    const listRes = await client.api.tasks.$get()
    expect(listRes.status).toBe(200)
    const listed = await listRes.json()
    expect(listed.tasks.length).toBeGreaterThanOrEqual(2)
  })
})
{% endhighlight %}

รันตรวจสอบ type และ unit test ด้วยคำสั่ง

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

## สรุป

`Hono` เหมาะมากสำหรับโปรเจค API ยุคใหม่ที่ต้องการความเร็ว ขนาดเล็ก และความยืดหยุ่นในการย้าย runtime ระหว่าง Bun, Node.js, Deno หรือ Edge platform ต่าง ๆ จุดแข็งที่สุดคือการได้ทั้งความเรียบง่ายแบบ Express, ความพร้อมของ Web Standards API และระบบ type safety ตั้งแต่ validation ไปจนถึง RPC client โดยแทบไม่ต้องตั้งค่าอะไรซับซ้อน
