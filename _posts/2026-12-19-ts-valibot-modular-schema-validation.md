---
layout: post
title: "[JavaScript] ตรวจสอบและแปลงข้อมูล TypeScript แบบ Modular และเบาสุด ๆ ด้วย Valibot"
short_description: "แนะนำ fabian-hiller/valibot ไลบรารี Schema Validation สำหรับ TypeScript ที่ออกแบบแบบ modular และ tree-shakeable เหลือขนาดเล็กมาก รองรับ v.pipe, v.variant, Async Validation, Standard Schema v1, JSON Schema และทดสอบด้วย bun test"
date: 2026-12-19 19:10:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/4.png
author: "Devไปวันๆ"
---

เวลาเขียนแอป TypeScript ทั้งฝั่ง Frontend และ Backend สิ่งที่เราต้องทำซ้ำบ่อยที่สุดคือการ Validate ข้อมูลที่เข้ามาจากฟอร์ม, Query Params, Request Body หรือ Environment Variables พร้อมแปลง Type ให้ปลอดภัยก่อนใช้งานจริง แต่ปัญหาที่หลายคนเจอบ่อยในโปรเจค Frontend หรือ Edge Worker คือไลบรารี Validation แบบเดิมมักรวมทุก method ไว้ใน class เดียว ทำให้ bundler ทำ Tree-Shaking ได้ไม่เต็มที่และเพิ่มขนาด JavaScript bundle โดยไม่จำเป็น

`Valibot` (`fabian-hiller/valibot`) เป็นไลบรารี Schema Validation สำหรับ TypeScript ที่ออกแบบสถาปัตยกรรมใหม่ทั้งหมดในรูปแบบ **Modular Functions** คล้ายตัวต่อ LEGO โดยแยก Schema และ Action ออกเป็นฟังก์ชันเล็ก ๆ ที่ทำงานอิสระ ทำให้ Tree-Shaking ตัดโค้ดที่ไม่ได้ใช้ออกได้หมด เหลือขนาด bundle เริ่มต้นเพียงไม่กี่ร้อย byte ถึง ~1 kB เท่านั้น

Repository: [github.com/fabian-hiller/valibot](https://github.com/fabian-hiller/valibot)

## Valibot คืออะไร และต่างจาก Schema Library ทั่วไปอย่างไร

`Valibot` ออกแบบมาบนแนวคิด **Small Functions, Strict Type Safety, Zero Dependencies** โดยมีจุดเด่นสำคัญดังนี้:

- **Modular & Tree-Shakeable**: แทนที่จะใช้ method chaining อย่าง `.string().trim().email()` บน object ใหญ่ก้อนเดียว Valibot ใช้ `v.pipe(v.string(), v.trim(), v.email())` ซึ่งถ้าโปรเจคไหนไม่ได้ใช้ `v.url()` หรือ `v.uuid()` โค้ดส่วนนั้นจะไม่ถูกรวมเข้าไปใน bundle เลย
- **Pipeline Validation & Transformation**: ใช้ `v.pipe()` (และ `v.pipeAsync()`) ร้อยเรียงการตรวจสอบและการแปลงข้อมูลจากซ้ายไปขวา พร้อมหยุดทันที (early abort) เมื่อเจอขั้นตอนที่ไม่ผ่าน
- **Type Inference ครบทั้ง Input และ Output**: ดึง Type ก่อนแปลงด้วย `v.InferInput<typeof Schema>` และ Type หลังแปลงด้วย `v.InferOutput<typeof Schema>` ได้อัตโนมัติ
- **Discriminated Union ด้วย `v.variant()`**: ตรวจสอบข้อมูลที่มีหลายรูปแบบตามค่า discriminator field (เช่น `channel: "email" | "webhook"`) ได้ชัดเจนและอ่าน error message ง่าย
- **รองรับ Standard Schema v1 (`~standard`)**: Schema ทุกตัวของ Valibot มี property `~standard` ในตัว ทำให้ใช้งานร่วมกับเฟรมเวิร์กและไลบรารีที่รองรับ Standard Schema ได้ทันทีโดยไม่ต้องเขียน adapter เพิ่ม
- **แปลงเป็น JSON Schema ได้**: แยกแพ็กเกจ `@valibot/to-json-schema` ออกมาต่างหาก เพื่อไม่ให้กระทบขนาด bundle หลักเมื่อไม่ต้องการใช้

## ติดตั้งและเตรียมโปรเจคบน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ Bun `1.1.42`, `valibot@1.6.0`, `@valibot/to-json-schema@1.8.1` และ `typescript@7.1.2`

เริ่มต้นสร้างโปรเจคและติดตั้ง dependency:

{% highlight shell %}
mkdir valibot-demo && cd valibot-demo
bun init -y
bun add valibot @valibot/to-json-schema
bun add -D @types/bun @standard-schema/spec typescript
{% endhighlight %}

ไฟล์ `tsconfig.json` สำหรับตรวจสอบ type ด้วย `bunx tsc --noEmit`:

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
    "skipLibCheck": true,
    "noFallthroughCasesInSwitch": true
  }
}
{% endhighlight %}

## สร้าง Schema, Pipeline, Variant และ Type Inference

สร้างไฟล์ `src/schemas.ts` เพื่อนิยาม Schema สำหรับข้อมูลบทความ (`CreatePostSchema`) ที่รวมทั้งการ trim/lowercase, การตรวจสอบรูปแบบ, ค่า default, การแปลง ISO timestamp เป็น `Date` และ `v.variant()` สำหรับช่องทางแจ้งเตือน:

{% highlight typescript %}
import * as v from "valibot";

// 1. Pipeline Validation & Transformation
export const EmailSchema = v.pipe(
  v.string("กรุณากรอกอีเมลเป็นข้อความ"),
  v.trim(),
  v.toLowerCase(),
  v.email("รูปแบบอีเมลไม่ถูกต้อง"),
);

export const SlugSchema = v.pipe(
  v.string(),
  v.trim(),
  v.toLowerCase(),
  v.regex(/^[a-z0-9-]+$/, "ใช้ได้เฉพาะ a-z, 0-9 และเครื่องหมาย -"),
  v.minLength(3, "ต้องยาวอย่างน้อย 3 ตัวอักษร"),
);

// 2. Variant (Discriminated Union) สำหรับช่องทางแจ้งเตือน
export const NotificationSchema = v.variant("channel", [
  v.object({
    channel: v.literal("email"),
    to: EmailSchema,
    subject: v.pipe(v.string(), v.nonEmpty("กรุณาระบุหัวข้อ")),
  }),
  v.object({
    channel: v.literal("webhook"),
    url: v.pipe(v.string(), v.url("URL ไม่ถูกต้อง")),
    retryCount: v.optional(
      v.pipe(v.number(), v.integer(), v.minValue(0), v.maxValue(5)),
      3,
    ),
  }),
]);

// 3. Nested Object Schema + Type Inference
export const CreatePostSchema = v.object({
  title: v.pipe(v.string(), v.trim(), v.minLength(5, "หัวข้อสั้นเกินไป")),
  slug: SlugSchema,
  tags: v.optional(v.pipe(v.array(v.string()), v.maxLength(5)), []),
  publishedAt: v.optional(
    v.pipe(
      v.string(),
      v.isoTimestamp(),
      v.transform((iso) => new Date(iso)),
    ),
  ),
  notify: NotificationSchema,
});

export type CreatePostInput = v.InferInput<typeof CreatePostSchema>;
export type CreatePostOutput = v.InferOutput<typeof CreatePostSchema>;
{% endhighlight %}

สังเกตการทำงานของ `v.pipe()` ในตัวอย่างนี้:
1. ใน `SlugSchema`: รับ string -> `v.trim()` ตัดช่องว่างหัวท้าย -> `v.toLowerCase()` แปลงเป็นตัวพิมพ์เล็ก -> ตรวจ regex -> ตรวจ `minLength(3)` ตามลำดับ
2. ใน `publishedAt`: input เป็น `string | undefined` (`CreatePostInput`) แต่หลังจากผ่าน `v.transform((iso) => new Date(iso))` output จะเป็น `Date | undefined` (`CreatePostOutput`) โดยอัตโนมัติ
3. ใน `v.optional(..., defaultValue)`: ถ้าไม่ได้ส่ง `tags` หรือ `retryCount` เข้ามา ระบบจะเติมค่าเริ่มต้น `[]` และ `3` ให้ทันที

## จัดการ Error อย่างปลอดภัยด้วย safeParse และ flatten

ในการใช้งานจริงกับ API หรือ Form เราไม่ค่อยอยากให้โปรแกรม throw exception เมื่อผู้ใช้ส่งข้อมูลผิด Valibot จึงมี `v.safeParse()` ที่คืน `{ success: true, output }` หรือ `{ success: false, issues }` และใช้ `v.flatten()` เพื่อจัดกลุ่ม error message ตาม path ของแต่ละ field ได้ทันที:

{% highlight typescript %}
const result = v.safeParse(CreatePostSchema, {
  title: "Hi",
  slug: "a",
  notify: {
    channel: "email",
    to: "not-an-email",
    subject: "",
  },
});

if (!result.success) {
  const flat = v.flatten<typeof CreatePostSchema>(result.issues);
  // flat.nested จะได้ key แบบ dot-path เช่น:
  // {
  //   title: ["หัวข้อสั้นเกินไป"],
  //   slug: ["ต้องยาวอย่างน้อย 3 ตัวอักษร"],
  //   "notify.to": ["รูปแบบอีเมลไม่ถูกต้อง"],
  //   "notify.subject": ["กรุณาระบุหัวข้อ"]
  // }
}
{% endhighlight %}

ข้อดีคือเราส่ง `flat.nested` กลับไปแสดงใต้ input แต่ละช่องใน React/Svelte/Vue หรือคืนเป็น HTTP `400 Bad Request` JSON response ได้เลยโดยไม่ต้องเขียนโค้ด map path เอง

## Async Validation & Transformation ด้วย pipeAsync และ checkAsync

บางเงื่อนไขไม่สามารถตรวจแบบ synchronous ได้ เช่น การเช็กว่าอีเมลนี้ซ้ำในฐานข้อมูลหรือไม่ หรือการ hash รหัสผ่านหลังตรวจสอบผ่านแล้ว ในกรณีนี้ให้ใช้ `v.pipeAsync()`, `v.objectAsync()`, `v.checkAsync()` และ `v.transformAsync()` แล้วเรียกผ่าน `v.safeParseAsync()`

สร้างไฟล์ `src/async-register.ts`:

{% highlight typescript %}
import * as v from "valibot";

const takenEmails = new Set(["admin@example.com", "dev@example.com"]);

async function isEmailAvailable(email: string): Promise<boolean> {
  await Bun.sleep(5);
  return !takenEmails.has(email.toLowerCase());
}

export const RegisterUserSchema = v.pipeAsync(
  v.objectAsync({
    email: v.pipeAsync(
      v.string(),
      v.trim(),
      v.toLowerCase(),
      v.email("รูปแบบอีเมลไม่ถูกต้อง"),
      v.checkAsync(isEmailAvailable, "อีเมลนี้ถูกใช้งานแล้ว"),
    ),
    password: v.pipe(
      v.string(),
      v.minLength(8, "รหัสผ่านต้องมีอย่างน้อย 8 ตัวอักษร"),
    ),
  }),
  v.transformAsync(async (data) => {
    const passwordHash = await Bun.password.hash(data.password);
    return {
      email: data.email,
      passwordHash,
    };
  }),
);
{% endhighlight %}

กฎสำคัญของ Async Pipeline ใน Valibot คือ **ถ้ามี action แบบ async อยู่ข้างใน schema ระดับบนจะต้องเป็น async container ด้วย** เช่น ใช้ `v.objectAsync()` แทน `v.object()` และใช้ `v.pipeAsync()` แทน `v.pipe()` ส่วน field ที่ยังเป็น sync อย่าง `password` สามารถใช้ `v.pipe()` ปกติผสมกันได้

## ใช้งานร่วมกับ Standard Schema v1 และแปลงเป็น JSON Schema

ในระบบนิเวศ TypeScript ยุคใหม่ เฟรมเวิร์กจำนวนมากเริ่มรองรับมาตรฐาน **Standard Schema v1** (`~standard`) เพื่อให้ผู้ใช้เลือกได้อิสระว่าจะใช้ Valibot, Zod หรือ ArkType โดยไลบรารีปลายทางไม่ต้องเขียนโค้ดผูกติดกับเจ้าใดเจ้าหนึ่ง

ขณะเดียวกัน ถ้าต้องการนำ Schema ไปสร้าง OpenAPI spec หรือส่งให้ AI Tool / LLM Structured Output ก็สามารถใช้ `@valibot/to-json-schema` แปลงได้ทันที

สร้างไฟล์ `src/interop.ts`:

{% highlight typescript %}
import type { StandardSchemaV1 } from "@standard-schema/spec";
import { toJsonSchema } from "@valibot/to-json-schema";
import * as v from "valibot";

export async function validateWithStandardSchema<T extends StandardSchemaV1>(
  schema: T,
  input: unknown,
): Promise<StandardSchemaV1.Result<StandardSchemaV1.InferOutput<T>>> {
  return await schema["~standard"].validate(input);
}

export const ProductSchema = v.object({
  id: v.pipe(v.string(), v.uuid()),
  name: v.pipe(v.string(), v.minLength(2), v.maxLength(100)),
  price: v.pipe(v.number(), v.minValue(0)),
  inStock: v.boolean(),
});

export function buildProductJsonSchema() {
  return toJsonSchema(ProductSchema);
}
{% endhighlight %}

เมื่อเรียก `buildProductJsonSchema()` จะได้ JSON Schema (Draft-07) ออกมาดังนี้:

{% highlight json %}
{
  "type": "object",
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "name": {
      "type": "string",
      "minLength": 2,
      "maxLength": 100
    },
    "price": {
      "type": "number",
      "minimum": 0
    },
    "inStock": {
      "type": "boolean"
    }
  },
  "required": [
    "id",
    "name",
    "price",
    "inStock"
  ],
  "$schema": "http://json-schema.org/draft-07/schema#"
}
{% endhighlight %}

## ทดสอบจริงด้วย bun test และ TypeScript Typecheck

สร้างไฟล์ `tests/valibot.test.ts` เพื่อทดสอบทั้ง Pipeline Normalization, `v.flatten()`, Async Validation + Password Hashing, Standard Schema และ JSON Schema:

{% highlight typescript %}
import { describe, expect, test } from "bun:test";
import * as v from "valibot";
import { RegisterUserSchema } from "../src/async-register";
import {
  buildProductJsonSchema,
  ProductSchema,
  validateWithStandardSchema,
} from "../src/interop";
import { CreatePostSchema, type CreatePostOutput } from "../src/schemas";

describe("Valibot v1 verification", () => {
  test("pipe normalizes, validates, and transforms input", () => {
    const result = v.safeParse(CreatePostSchema, {
      title: "  เริ่มต้นใช้งาน Valibot  ",
      slug: " Getting-Started ",
      notify: {
        channel: "webhook",
        url: "https://example.com/hook",
      },
      publishedAt: "2026-12-19T12:00:00Z",
    });

    expect(result.success).toBe(true);
    if (result.success) {
      const data: CreatePostOutput = result.output;
      expect(data.title).toBe("เริ่มต้นใช้งาน Valibot");
      expect(data.slug).toBe("getting-started");
      expect(data.tags).toEqual([]);
      expect(data.notify).toEqual({
        channel: "webhook",
        url: "https://example.com/hook",
        retryCount: 3,
      });
      expect(data.publishedAt).toBeInstanceOf(Date);
    }
  });

  test("safeParse + flatten produces clean field error map", () => {
    const result = v.safeParse(CreatePostSchema, {
      title: "Hi",
      slug: "a",
      notify: {
        channel: "email",
        to: "not-an-email",
        subject: "",
      },
    });

    expect(result.success).toBe(false);
    if (!result.success) {
      const flat = v.flatten<typeof CreatePostSchema>(result.issues);
      expect(flat.nested?.title).toEqual(["หัวข้อสั้นเกินไป"]);
      expect(flat.nested?.slug).toEqual(["ต้องยาวอย่างน้อย 3 ตัวอักษร"]);
      expect(flat.nested?.["notify.to"]).toEqual(["รูปแบบอีเมลไม่ถูกต้อง"]);
      expect(flat.nested?.["notify.subject"]).toEqual(["กรุณาระบุหัวข้อ"]);
    }
  });

  test("pipeAsync + checkAsync + transformAsync rejects duplicate email and hashes valid password", async () => {
    const duplicate = await v.safeParseAsync(RegisterUserSchema, {
      email: " ADMIN@example.com ",
      password: "supersecret123",
    });
    expect(duplicate.success).toBe(false);
    if (!duplicate.success) {
      const flat = v.flatten<typeof RegisterUserSchema>(duplicate.issues);
      expect(flat.nested?.email).toEqual(["อีเมลนี้ถูกใช้งานแล้ว"]);
    }

    const ok = await v.safeParseAsync(RegisterUserSchema, {
      email: " NewUser@Example.com ",
      password: "supersecret123",
    });
    expect(ok.success).toBe(true);
    if (ok.success) {
      expect(ok.output.email).toBe("newuser@example.com");
      expect(ok.output.passwordHash.startsWith("$")).toBe(true);
    }
  });

  test("Standard Schema v1 (~standard) and toJsonSchema work out of the box", async () => {
    const stdResult = await validateWithStandardSchema(ProductSchema, {
      id: "550e8400-e29b-41d4-a716-446655440000",
      name: "Mechanical Keyboard",
      price: 3490,
      inStock: true,
    });
    expect(stdResult.issues).toBeUndefined();
    if (!stdResult.issues) {
      expect(stdResult.value.name).toBe("Mechanical Keyboard");
    }

    const jsonSchema = buildProductJsonSchema();
    expect(jsonSchema).toMatchObject({
      $schema: "http://json-schema.org/draft-07/schema#",
      type: "object",
      required: ["id", "name", "price", "inStock"],
    });
  });
});
{% endhighlight %}

รันตรวจสอบ type และ unit tests ด้วยคำสั่ง:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
bun test v1.1.42 (50eec002)

tests/valibot.test.ts:
✓ Valibot v1 verification > pipe normalizes, validates, and transforms input [0.31ms]
✓ Valibot v1 verification > safeParse + flatten produces clean field error map [0.42ms]
✓ Valibot v1 verification > pipeAsync + checkAsync + transformAsync rejects duplicate email and hashes valid password [58.38ms]
✓ Valibot v1 verification > Standard Schema v1 (~standard) and toJsonSchema work out of the box [0.80ms]

 4 pass
 0 fail
 19 expect() calls
Ran 4 tests across 1 files. [67.00ms]
{% endhighlight %}

## สรุป

`Valibot` เป็นทางเลือกที่น่าสนใจมากสำหรับโปรเจค TypeScript ที่ต้องการความเข้มงวดระดับ static type safety ควบคู่กับ bundle size ที่เล็กที่สุดเท่าที่จะเป็นไปได้ โครงสร้างแบบฟังก์ชันย่อยและ `v.pipe()` ช่วยให้ประกอบ logic การตรวจสอบและการแปลงข้อมูลได้ยืดหยุ่นทั้งแบบ sync และ async อีกทั้งยังรองรับ Standard Schema v1 และ `@valibot/to-json-schema` ทำให้เชื่อมต่อไปยัง form library, web API และเครื่องมือฝั่ง AI ได้อย่างราบรื่น
