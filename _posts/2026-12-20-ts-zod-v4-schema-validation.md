---
layout: post
title: "[JavaScript] เจาะลึก Zod v4: Schema Validation ที่เร็วขึ้น พร้อม JSON Schema, Codec, Zod Mini และ Locale ภาษาไทย"
short_description: "แนะนำ colinhacks/zod v4 (v4.6.7) ไลบรารี Schema Validation สำหรับ TypeScript ที่เขียนใหม่ทั้งระบบ รองรับ z.toJSONSchema(), z.codec(), z.stringbool(), z.templateLiteral(), z.compile(), zod/mini และ Locale ภาษาไทย (th) ในตัว"
date: 2026-12-20 09:20:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/11.png
author: "Devไปวันๆ"
---

สำหรับนักพัฒนา TypeScript ไม่ว่าจะฝั่ง Frontend, Backend API หรือ AI Agent แทบทุกคนน่าจะคุ้นเคยกับ `Zod` ในฐานะไลบรารีสำหรับ Validate ข้อมูลและทำ Type Inference ที่เขียนอ่านง่ายที่สุดตัวหนึ่ง แต่เมื่อโปรเจคใหญ่ขึ้นในยุค Zod v3 หลายคนมักเจอข้อจำกัดเรื่องความเร็วในการ parse, ภาระ Type Instantiation ของ `tsc`, ขนาด bundle และต้องพึ่งแพ็กเกจเสริมอย่าง `zod-to-json-schema`

`Zod v4` (`colinhacks/zod`) เป็นการเขียนแกนหลักใหม่ครั้งใหญ่เพื่อแก้ปัญหาเหล่านี้ทั้งหมด พร้อมเพิ่มความสามารถระดับมาตรฐานที่ใช้งานได้จริงทันทีในตัวเดียว

Repository: [github.com/colinhacks/zod](https://github.com/colinhacks/zod)

## Zod v4 มีอะไรใหม่และน่าสนใจบ้าง

- **ประสิทธิภาพสูงขึ้นและประหยัด Type Overhead**: ปรับสถาปัตยกรรมภายในใหม่ให้ parse เร็วขึ้นมาก ลดภาระการคำนวณ Type ของ TypeScript compiler และมี `z.compile(schema)` สำหรับสร้าง fast-path parser บนเส้นทางที่ถูกเรียกซ้ำบ่อย ๆ
- **Top-Level String Formats & Unified `error`**: แยกฟังก์ชันตรวจสอบรูปแบบออกมาเป็น top-level เช่น `z.email()`, `z.uuidv7()`, `z.url()`, `z.iso.datetime()` (แทน `.email()` บน `z.string()` ที่ถูก deprecated) และรวมการตั้งค่า error message เหลือพารามิเตอร์ `error` ตัวเดียว
- **Native JSON Schema (`z.toJSONSchema` / `z.fromJSONSchema`)**: แปลง Zod Schema เป็น JSON Schema ได้โดยตรง ไม่ต้องลงแพ็กเกจเสริม พร้อมรองรับ `.meta()` และ `z.registry()`
- **Bidirectional Codec (`z.codec`)**: แปลงข้อมูลไป–กลับระหว่าง Input กับ Output ด้วย `z.decode()` และ `z.encode()` ในตัวเดียว
- **ชนิดข้อมูลใหม่ที่ใช้งานจริงบ่อย**: เช่น `z.stringbool()` สำหรับแปลงค่า `"true"`/`"false"`/`"1"`/`"0"` จาก env หรือ query string และ `z.templateLiteral()` สำหรับตรวจสอบสตริงตามแพตเทิร์นของ TypeScript Template Literal
- **Recursive Schema ด้วย Getter**: เขียนโครงสร้างซ้อนทับตัวเอง (เช่น Tree / Category) ด้วย `get children()` ได้เลยโดยไม่ต้องพึ่ง `z.lazy()`
- **Tree-Shakeable `zod/mini`**: แยกโหมด functional API สำหรับ Frontend หรือ Edge Runtime ที่ต้องการลดขนาด bundle ให้เล็กที่สุด
- **Built-in Locales รวมถึงภาษาไทย (`th`)**: มีชุดข้อความ error หลายภาษาในตัว พร้อมตัวช่วยจัดรูปแบบอย่าง `z.prettifyError()` และ `z.treeifyError()`

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงบน `Bun 1.1.42` กับ `zod@4.6.7` และ `typescript@7.1.2`

{% highlight shell %}
mkdir zod-v4-demo && cd zod-v4-demo
bun init -y
bun add zod typescript @types/bun
{% endhighlight %}

## 1. Top-Level Formats, `z.stringbool()` และ `z.templateLiteral()`

ใน Zod v4 รูปแบบสตริงมาตรฐานถูกย้ายขึ้นมาเป็นฟังก์ชันระดับบนสุด เช่น `z.url()`, `z.email()`, `z.uuidv7()` ส่วนการตั้งค่าข้อความ error ใช้ `{ error: "..." }` แบบเดียวกันทั้งหมด นอกจากนี้ยังมี `z.stringbool()` ที่เหมาะกับ Environment Variables และ `z.templateLiteral()` สำหรับบังคับรูปแบบสตริงแบบ type-safe

{% highlight typescript %}
import * as z from "zod";

export const EnvConfigSchema = z.object({
  appEnv: z.enum(["development", "staging", "production"]),
  debug: z.stringbool(),
  strictMode: z.stringbool({
    truthy: ["yes", "on", "1"],
    falsy: ["no", "off", "0"],
  }),
  webhookUrl: z.url({ error: "URL ของ Webhook ไม่ถูกต้อง" }),
  eventKey: z.templateLiteral([
    "evt_",
    z.enum(["order", "payment"]),
    "_",
    z.string().min(4),
  ]),
});

export type EnvConfig = z.infer<typeof EnvConfigSchema>;
{% endhighlight %}

## 2. Metadata, Registry และ Native JSON Schema (`z.toJSONSchema`)

เราสามารถแนบ metadata อย่าง `id`, `title`, `description`, `examples` ผ่าน `.meta(...)` หรือสร้าง typed registry ด้วย `z.registry<T>()` แล้วสั่งแปลงเป็น JSON Schema (Draft 2020-12) ได้ทันทีด้วย `z.toJSONSchema()`

{% highlight typescript %}
import * as z from "zod";

export const CreateUserSchema = z
  .object({
    id: z.uuidv7().meta({ description: "UUID v7 ของผู้ใช้" }),
    email: z.email().meta({
      title: "Email Address",
      description: "อีเมลหลักสำหรับเข้าสู่ระบบ",
      examples: ["dev@example.com"],
    }),
    displayName: z.string().min(2).max(50).meta({
      description: "ชื่อที่แสดงผล",
    }),
    role: z.enum(["admin", "member"]).default("member"),
    createdAt: z.iso.datetime(),
  })
  .meta({
    id: "CreateUserRequest",
    title: "Create User Payload",
    description: "ข้อมูลสำหรับสร้างบัญชีผู้ใช้ใหม่",
  });

const jsonSchema = z.toJSONSchema(CreateUserSchema);
console.log(JSON.stringify(jsonSchema, null, 2));
{% endhighlight %}

เมื่อกำหนด `.meta({ id: "CreateUserRequest" })` ตัว `z.toJSONSchema()` จะจัดเก็บนิยามไว้ใน `$defs.CreateUserRequest` และอ้างอิงผ่าน `"$ref": "#/$defs/CreateUserRequest"` ให้อัตโนมัติ (เหมาะกับการนำไปใช้ต่อใน OpenAPI หรือ Structured Output ของ LLM)

หากต้องการเก็บ metadata เฉพาะทางของแอป (เช่น label/placeholder สำหรับ Form Builder) ก็สามารถสร้าง registry แยกได้แบบ type-safe:

{% highlight typescript %}
export interface FormFieldMeta {
  label: string;
  placeholder?: string;
}

export const formRegistry = z.registry<FormFieldMeta>();

export const LoginInputSchema = z.object({
  email: z.email().register(formRegistry, {
    label: "อีเมล",
    placeholder: "you@company.com",
  }),
  password: z.string().min(8).register(formRegistry, {
    label: "รหัสผ่าน",
  }),
});

const emailMeta = formRegistry.get(LoginInputSchema.shape.email);
{% endhighlight %}

## 3. แปลงข้อมูลไป–กลับด้วย `z.codec()`

ถ้าเคยต้องเขียน `.transform()` แล้วพบว่าแปลงย้อนกลับเป็นรูปแบบเดิมไม่ได้ Zod v4 มี `z.codec(inSchema, outSchema, { decode, encode })` สำหรับกำหนดการแปลงสองทิศทางอย่างชัดเจน:

{% highlight typescript %}
import * as z from "zod";

export const IsoDateCodec = z.codec(z.iso.datetime(), z.date(), {
  decode: (isoString) => new Date(isoString),
  encode: (date) => date.toISOString(),
});

const dateObj = z.decode(IsoDateCodec, "2026-12-20T09:00:00Z"); // Date
const isoStr = z.encode(IsoDateCodec, dateObj); // "2026-12-20T09:00:00.000Z"
{% endhighlight %}

## 4. Recursive Schema ด้วย Getter และ Fast-Path ด้วย `z.compile()`

การเขียน Schema ที่อ้างอิงถึงตัวเองทำได้ตรงไปตรงมาด้วย JavaScript getter และถ้าเป็น Schema ที่ถูกเรียก parse บ่อยใน hot path สามารถใช้ `z.compile(schema)` เพื่อสร้าง parser ที่เร็วขึ้นได้:

{% highlight typescript %}
import * as z from "zod";

export const CategoryNodeSchema = z.object({
  name: z.string().min(1),
  get children() {
    return z.array(CategoryNodeSchema).default([]);
  },
});

export const CompiledCreateUser = z.compile(CreateUserSchema);
{% endhighlight %}

## 5. Locale ภาษาไทยในตัว (`zod/locales`) และ `z.prettifyError()`

Zod v4 มาพร้อมแพ็กภาษาใน `zod/locales` รวมถึงภาษาไทย (`th`) เมื่อตั้งค่าผ่าน `z.config(th())` ข้อความ error จะถูกแปลเป็นภาษาไทยทันที และจัดรูปแบบให้อ่านง่ายด้วย `z.prettifyError()`:

{% highlight typescript %}
import * as z from "zod";
import { th, en } from "zod/locales";

export function validateWithThaiLocale(input: unknown) {
  z.config(th());
  try {
    const schema = z.object({
      username: z.string().min(4),
      age: z.int().min(18),
      email: z.email(),
    });
    const res = schema.safeParse(input);
    if (!res.success) {
      return z.prettifyError(res.error);
    }
    return "";
  } finally {
    z.config(en());
  }
}
{% endhighlight %}

ผลลัพธ์ที่ได้จาก `z.prettifyError(res.error)` เมื่อข้อมูลไม่ผ่าน:

{% highlight text %}
✖ น้อยกว่ากำหนด: string ควรมีอย่างน้อย 4 ตัวอักษร
  → at username
✖ น้อยกว่ากำหนด: number ควรมีอย่างน้อย 18
  → at age
✖ รูปแบบไม่ถูกต้อง: ที่อยู่อีเมล
  → at email
{% endhighlight %}

## 6. ลดขนาด Bundle ด้วย `zod/mini`

สำหรับงานฝั่ง Browser หรือ Edge Worker ที่ต้องการ bundle เล็กที่สุด สามารถ import จาก `zod/mini` ซึ่งเปลี่ยนจากการ chain method มาใช้ฟังก์ชันประกอบกับ `.check(...)` ทำให้ bundler ทำ Tree-Shaking ได้เต็มที่:

{% highlight typescript %}
import * as zm from "zod/mini";

export const MiniOrderSchema = zm.object({
  orderId: zm.uuid(),
  customerEmail: zm.email(),
  quantity: zm.number().check(zm.int(), zm.minimum(1)),
  note: zm.optional(zm.string().check(zm.maxLength(200))),
});
{% endhighlight %}

## ทดสอบด้วย `bun test`

ผลการรัน `bunx tsc --noEmit` และ `bun test` บนชุดทดสอบทั้ง 8 กรณี:

{% highlight text %}
bun test v1.1.42 (50eec002)

zod_demo.test.ts:
✓ Zod v4 Verification Suite > parses EnvConfig with stringbool and templateLiteral [1.38ms]
✓ Zod v4 Verification Suite > generates native JSON Schema with metadata [1.01ms]
✓ Zod v4 Verification Suite > supports bidirectional codec decode and encode [0.15ms]
✓ Zod v4 Verification Suite > validates recursive category tree via getter [0.40ms]
✓ Zod v4 Verification Suite > parses valid payload with z.compile fast path [0.12ms]
✓ Zod v4 Verification Suite > reads custom metadata from typed z.registry [0.02ms]
✓ Zod v4 Verification Suite > validates using tree-shakeable zod/mini [0.19ms]
✓ Zod v4 Verification Suite > formats Thai locale error messages [0.52ms]

 8 pass
 0 fail
 23 expect() calls
Ran 8 tests across 1 files. [22.00ms]
{% endhighlight %}

## สรุป

`Zod v4` (`colinhacks/zod`) ยกระดับจากไลบรารี validate ทั่วไปให้กลายเป็นชุดเครื่องมือจัดการ Schema ที่ครบเครื่อง ทั้งความเร็วที่สูงขึ้น, `z.toJSONSchema()` ในตัว, `z.codec()` สำหรับแปลงข้อมูลสองทาง, `zod/mini` สำหรับงานที่เน้นขนาดไฟล์เล็ก และ Locale ภาษาไทยที่พร้อมใช้งานทันทีโดยไม่ต้องเขียน error map เองตั้งแต่ต้น
