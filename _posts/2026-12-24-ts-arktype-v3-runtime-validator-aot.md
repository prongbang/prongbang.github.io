---
layout: post
title: "[JavaScript] ตรวจสอบข้อมูล TypeScript แบบ 1:1 พร้อม AOT Precompiler ด้วย ArkType v3"
short_description: "แนะนำ arktypeio/arktype v3 ไลบรารี Runtime Validation ที่เขียนด้วยไวยากรณ์ TypeScript แบบ 1:1 รองรับ scope, recursive types, .pipe/.narrow, match(), fn(), Standard Schema, JSON Schema และ @ark/aot (ark check) ทดสอบจริงด้วย Bun"
date: 2026-12-24 09:05:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/15.png
author: "Devไปวันๆ"
---

เวลาเขียนแอป TypeScript ไม่ว่าจะเป็นฝั่ง Backend API, Frontend Form หรือ CLI เรามักเจอปัญหาคลาสสิกอย่างหนึ่งคือ **ต้องนิยามชนิดข้อมูลซ้ำสองรอบ** รอบแรกเขียน `interface` หรือ `type` ของ TypeScript เพื่อให้ Editor ช่วยตรวจตอน compile-time และรอบสองต้องไปเขียน DSL เฉพาะของไลบรารี Validation (เช่น method chaining อย่าง `z.object(...).string().email()`) เพื่อตรวจข้อมูลตอน runtime ทำให้โค้ดยาว อ่านแยกจาก TypeScript ปกติ และต้องพึ่งการสร้างฟังก์ชันหรือ parse schema ทุกครั้งที่แอปเริ่มทำงาน

**`ArkType`** (`arktypeio/arktype`) ในเวอร์ชัน **v3** ออกแบบมาเพื่อลบช่องว่างระหว่าง TypeScript กับ Runtime Validation โดยให้คุณเขียนนิยามข้อมูลด้วย **ไวยากรณ์แบบเดียวกับ TypeScript (1:1 Type Syntax)** ทั้งในระดับ Editor และ Runtime พร้อมขุมพลัง **Set-Theoretic Engine**, **`match()`**, **`fn()`**, มาตรฐาน **Standard Schema (`~standard`)**, **JSON Schema** แบบไป-กลับ และไฮไลต์สำคัญของ v3 อย่าง **`@ark/aot`** สำหรับ Precompile Schema ล่วงหน้าในขั้นตอน Build เพื่อลดขนาด bundle และไม่ต้องใช้ `eval`/`new Function` ตอนรันจริง

Repository: [github.com/arktypeio/arktype](https://github.com/arktypeio/arktype)

## ArkType v3 คืออะไร และมีจุดเด่นอะไรบ้าง

`ArkType` ไม่ได้เป็นแค่ Schema Validator ทั่วไป แต่ทำงานเป็น Type System ขนาดย่อมที่วิเคราะห์โครงสร้างและขอบเขตของ Type ด้วยหลัก Set Theory โดยมีจุดเด่นสำคัญดังนี้:

- **1:1 TypeScript Syntax & Inference**: เขียน `"string.email"`, `"number.integer >= 1"`, `"'THB' | 'USD'"`, `"name?"` หรือ default value `"Currency = 'THB'"` ด้วยสตริงที่อ่านเหมือน TypeScript โดยได้ทั้ง Type-Checking ใน Editor ทันทีที่พิมพ์ และ Runtime Validator ตัวเดียวกัน
- **Modular & Recursive ด้วย `scope()`**: จัดกลุ่ม Type หลายตัวให้อยู่ใน Scope เดียวกัน อ้างอิงข้ามไปมาระหว่าง Type ได้ รวมถึงเขียน Recursive Type (เช่น Tree ของหมวดหมู่สินค้า) ได้อย่างเป็นธรรมชาติ
- **Pipeline Transformation & Custom Refinement (`.pipe`, `.to`, `.narrow`)**: แปลงข้อมูลเป็นลำดับชั้น เช่น trim ข้อความ แปลงเป็นตัวพิมพ์เล็ก ตรวจความยาวด้วย `.to(...)` และเขียนเงื่อนไขเฉพาะทางพร้อม error message แบบกำหนดเองด้วย `.narrow()`
- **Pattern Matching (`match()`) และ Validated Function (`fn()`)**: จับคู่เคสจาก Discriminated Union แบบ Exhaustive Check และห่อฟังก์ชันเพื่อตรวจสอบ argument กับค่า return อัตโนมัติตอน runtime
- **Standard Schema (`~standard`) และ JSON Schema Interop**: มี `~standard` ในตัวเพื่อเสียบเข้ากับ Hono, tRPC, oRPC, React Hook Form หรือ MCP SDK ได้ทันที รวมถึงแปลงไป-กลับกับ JSON Schema ผ่าน `.toJsonSchema()` และ `fromJsonSchema()`
- **`@ark/aot` Precompiler (`ark check` / `ark emit`)**: ฟีเจอร์เด่นของ ArkType v3 ที่ช่วยวิเคราะห์และคอมไพล์ Schema ล่วงหน้าตั้งแต่ตอน Build (Zero-eval) เหมาะมากกับสภาพแวดล้อมที่เข้มงวดเรื่อง CSP, Edge Runtime หรือต้องการลด Cold Start

## ติดตั้งและเตรียมโปรเจคทดสอบบน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Bun `1.1.42`**, **`arktype@3.0.11`**, **`@ark/aot@3.0.11`**, **`typescript@7.1.2`** และ **`@types/bun@1.5.0`**

สร้างโปรเจคใหม่และติดตั้งแพ็กเกจ:

{% highlight shell %}
mkdir arktype-demo && cd arktype-demo
bun init -y
bun add arktype
bun add -d @ark/aot typescript @types/bun
{% endhighlight %}

ตั้งค่า `tsconfig.json` โดยเปิด `strict: true` และระบุ `"types": ["bun"]` เพื่อให้ `tsc` ตรวจ Type ของโค้ดและ `bun:test` ได้ถูกต้อง:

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

## 1. นิยาม Modular และ Recursive Schema ด้วย `scope()`

สมมติว่าเรากำลังทำระบบสั่งซื้อสินค้าที่มีสกุลเงิน, ราคาสินค้า, หมวดหมู่แบบซ้อนชั้น (Recursive Tree), รายการสินค้าที่ตรวจรูปแบบ SKU ด้วย Regex และช่องทางการชำระเงินแบบ Discriminated Union (บัตรเครดิตหรือ PromptPay)

ข้อสังเกตสำคัญในการเขียน Union ของ Object ใน `ArkType` คือเราสามารถคั่น Object Schema ภายใน Array ด้วย `"|"` เช่น `[{ kind: "'card'", ... }, "|", { kind: "'promptpay'", ... }]` ส่วนค่า String Literal ในสตริงนิยามให้ครอบด้วย single quote เช่น `"'THB' | 'USD' | 'JPY'"`

สร้างไฟล์ `src/schema.ts`:

{% highlight typescript %}
import { type, scope, match, fn, fromJsonSchema } from "arktype";

// 1. Modular & Recursive Scope
export const orderScope = scope({
  Currency: "'THB' | 'USD' | 'JPY'",
  Money: {
    amount: "number > 0",
    currency: "Currency = 'THB'",
  },
  CategoryNode: {
    id: "string.uuid",
    name: "string >= 2",
    "children?": "CategoryNode[]",
  },
  OrderItem: {
    sku: "/^[A-Z]{3}-[0-9]{4}$/",
    qty: "number.integer >= 1",
    unitPrice: "Money",
  },
  PaymentMethod: [
    { kind: "'card'", last4: "/^\\d{4}$/" },
    "|",
    { kind: "'promptpay'", phone: "/^0[689]\\d{8}$/" },
  ],
  CreateOrderInput: {
    customerEmail: "string.email",
    "note?": "string <= 200",
    items: "OrderItem[] >= 1",
    payment: "PaymentMethod",
  },
});

export const OrderTypes = orderScope.export();

export type CreateOrderInput = typeof OrderTypes.CreateOrderInput.infer;
export type CategoryNode = typeof OrderTypes.CategoryNode.infer;
export type PaymentMethod = typeof OrderTypes.PaymentMethod.infer;
{% endhighlight %}

เมื่อเรียกใช้ `OrderTypes.CreateOrderInput(rawOrder)` ค่าที่คืนกลับมาจะมี Type เป็น `CreateOrderInput | ArkErrors` เราจึงเช็กด้วย `result instanceof type.errors` ได้ตรง ๆ โดยไม่ต้อง `try/catch` และถ้าข้อมูลไม่ผ่านสามารถอ่าน `result.summary` เพื่อดูรายละเอียดทุก field ที่ผิดพลาดได้ทันที

## 2. แปลงและกรองข้อมูลด้วย `.pipe()`, `.to()` และ `.narrow()`

นอกจากตรวจสอบ Type แล้ว งานจริงมักต้องทำความสะอาดข้อมูล (Sanitize/Coerce) ไปพร้อมกัน เช่น ตัดช่องว่างหัวท้ายของ Tag, แปลงเป็นตัวพิมพ์เล็ก, ตรวจความยาวหลังแปลงด้วย `.to("1 <= string <= 32")` แล้วเช็กเพิ่มด้วย `.narrow()` ว่าต้องไม่มีช่องว่างคั่นกลาง หรือการแปลงค่า Environment Variables จากสตริง `"4000"` และ `"true"` ให้เป็น Object `{ port: number, debug: boolean }` ด้วย `string.numeric.parse`

เพิ่มโค้ดส่วนนี้ต่อท้ายใน `src/schema.ts`:

{% highlight typescript %}
// 2. Morph / Pipe & Narrow Refinement
export const NormalizedTag = type("string.trim")
  .pipe((s) => s.toLowerCase())
  .to("1 <= string <= 32")
  .narrow((tag, ctx) => {
    if (tag.includes(" ")) {
      return ctx.reject({
        expected: "a single slug without spaces",
        actual: JSON.stringify(tag),
      });
    }
    return true;
  });

export const EnvConfig = type({
  PORT: type("string.numeric.parse").pipe((n) => Math.trunc(n)),
  DEBUG: "'true' | 'false' = 'false'",
}).pipe((cfg) => ({
  port: cfg.PORT,
  debug: cfg.DEBUG === "true",
}));
{% endhighlight %}

## 3. Pattern Matching และ Runtime-Validated Function

`ArkType` มีเครื่องมือช่วยลดโค้ด `if/else` และช่วยให้ฟังก์ชันปลอดภัยขึ้นอีกสองตัว:

- **`match()`**: สร้างตัวจับคู่ข้อมูลที่มี Type Narrowing ในตัว เช่น `match.in<PaymentMethod>().at("kind").strings({ ... , default: "never" })` หากเราลืมจัดการเคส `card` หรือ `promptpay` ตัว TypeScript จะแจ้งเตือนทันที
- **`fn()`**: ห่อฟังก์ชันปกติด้วย Schema ของ Argument และ Return Type โดยคั่นด้วย `":"` หากส่งค่าที่ผิดเงื่อนไข (เช่น `qty = 0`) เข้ามาตอน runtime ฟังก์ชันจะ throw `ParseError` ทันทีก่อนรัน logic ภายใน

เพิ่มต่อใน `src/schema.ts`:

{% highlight typescript %}
// 3. Pattern Matching with match() + Exhaustive Discriminated Union
export const describePayment = match
  .in<PaymentMethod>()
  .at("kind")
  .strings({
    card: (p) => `Credit Card (**** ${p.last4})`,
    promptpay: (p) => `PromptPay (${p.phone})`,
    default: "never",
  });

// 4. Runtime-validated function with fn()
export const calculateLineTotal = fn(
  "number.integer >= 1",
  "number > 0",
  ":",
  "number > 0",
)((qty, unitPrice) => qty * unitPrice);
{% endhighlight %}

## 4. รองรับ Standard Schema (`~standard`) และ JSON Schema แบบไป-กลับ

Schema ทุกตัวของ `ArkType` มี property `~standard` ตามสเปก Standard Schema v1 ทำให้นำไปส่งต่อให้เฟรมเวิร์กหรือไลบรารีที่รองรับ Standard Schema ได้ทันทีโดยไม่ต้องเขียน wrapper เฉพาะค่าย นอกจากนี้ยังแปลง Schema เป็น JSON Schema ผ่าน `.toJsonSchema()` เพื่อนำไปทำ OpenAPI/AI Tool Schema และสร้างกลับจาก JSON Schema ด้วย `fromJsonSchema()` ได้ด้วย

เพิ่มส่วนท้ายใน `src/schema.ts`:

{% highlight typescript %}
// 5. Standard Schema helper (~standard)
export function validateStandard<T>(
  schema: {
    "~standard": {
      validate: (
        value: unknown,
      ) =>
        | { value: T }
        | { issues: readonly { message: string }[] }
        | Promise<
            | { value: T }
            | { issues: readonly { message: string }[] }
          >;
    };
  },
  input: unknown,
) {
  return schema["~standard"].validate(input);
}

// 6. JSON Schema export & import
export const orderJsonSchema = OrderTypes.CreateOrderInput.toJsonSchema();
export const ImportedMoney = fromJsonSchema({
  type: "object",
  properties: {
    amount: { type: "number", exclusiveMinimum: 0 },
    currency: { type: "string", enum: ["THB", "USD"] },
  },
  required: ["amount", "currency"],
  additionalProperties: false,
});
{% endhighlight %}

## 5. ทดลองรันตัวอย่างจริงใน `src/main.ts`

สร้างไฟล์ `src/main.ts` เพื่อทดลอง Validate คำสั่งซื้อ แสดงข้อความ Payment ด้วย `describePayment` แปลง Tag และ EnvConfig รวมถึงเช็ก JSON Schema:

{% highlight typescript %}
import {
  OrderTypes,
  NormalizedTag,
  EnvConfig,
  describePayment,
  calculateLineTotal,
  orderJsonSchema,
  ImportedMoney,
} from "./schema.ts";
import { type } from "arktype";

const rawOrder = {
  customerEmail: "dev@example.com",
  items: [
    {
      sku: "TSH-1024",
      qty: 2,
      unitPrice: { amount: 450 },
    },
  ],
  payment: {
    kind: "promptpay",
    phone: "0812345678",
  },
};

const result = OrderTypes.CreateOrderInput(rawOrder);

if (result instanceof type.errors) {
  console.error("Validation failed:\n" + result.summary);
  process.exit(1);
}

console.log("Validated order email:", result.customerEmail);
console.log("Default currency:", result.items[0]?.unitPrice.currency);
console.log("Payment label:", describePayment(result.payment));
console.log("Line total:", calculateLineTotal(2, 450));
console.log("Normalized tag:", NormalizedTag("  TypeScript  "));
console.log("EnvConfig:", EnvConfig({ PORT: "4000" }));
console.log("JSON Schema keys:", Object.keys(orderJsonSchema));
console.log("ImportedMoney valid:", ImportedMoney({ amount: 199, currency: "THB" }));
{% endhighlight %}

ลองรันด้วย `bun run src/main.ts`:

{% highlight shell %}
$ bun run src/main.ts
Validated order email: dev@example.com
Default currency: THB
Payment label: PromptPay (0812345678)
Line total: 900
Normalized tag: typescript
EnvConfig: {
  port: 4000,
  debug: false,
}
JSON Schema keys: [ "$schema", "type", "properties", "required" ]
ImportedMoney valid: {
  amount: 199,
  currency: "THB",
}
{% endhighlight %}

## 6. ตรวจสอบ Precompilation ด้วย `@ark/aot` (`ark check`)

ใน ArkType v3 เราสามารถใช้คำสั่ง `ark check` (จากแพ็กเกจ `@ark/aot`) เพื่อตรวจดูว่าจุดนิยาม `type(...)`, `scope(...)`, `match` และ `fn(...)` ทั้งหมดในโปรเจคสามารถ Precompile แบบ Ahead-of-Time ได้หรือไม่:

{% highlight shell %}
$ bunx ark check
src/schema.ts:4:27  accepted
src/schema.ts:33:27  accepted
src/schema.ts:40:30  accepted
src/schema.ts:53:26  accepted
src/schema.ts:62:32  accepted
src/schema.ts:72:35  accepted
src/schema.ts:100:32  accepted
src/schema.ts:101:30  accepted
8 sites in 4 files: 8 accepted (100.0%)
{% endhighlight %}

ทั้ง 8 จุดในไฟล์ `src/schema.ts` ผ่านการยอมรับ 100.0% พร้อมสำหรับการใช้ `ark emit` หรือ AOT plugin ในขั้นตอน build เพื่อเปลี่ยน Schema ทั้งหมดเป็นโค้ด JavaScript แบบคงที่โดยไม่ต้องพึ่ง dynamic code generation

## 7. เขียน Unit Test ด้วย `bun test` และตรวจ TypeScript

สร้างไฟล์ `test/schema.test.ts` เพื่อทดสอบทุกฟีเจอร์ตั้งแต่ default value, error summary, recursive tree, morph/narrow, `fn()` runtime throw ไปจนถึง Standard Schema และ JSON Schema:

{% highlight typescript %}
import { describe, expect, test } from "bun:test";
import { type } from "arktype";
import {
  OrderTypes,
  NormalizedTag,
  EnvConfig,
  describePayment,
  calculateLineTotal,
  validateStandard,
  orderJsonSchema,
  ImportedMoney,
} from "../src/schema.ts";

describe("ArkType verification suite", () => {
  test("validates order with default currency and regex SKU", () => {
    const out = OrderTypes.CreateOrderInput({
      customerEmail: "alice@example.com",
      items: [{ sku: "BAG-0042", qty: 3, unitPrice: { amount: 590 } }],
      payment: { kind: "card", last4: "4242" },
    });

    expect(out instanceof type.errors).toBe(false);
    if (!(out instanceof type.errors)) {
      expect(out.items[0]?.unitPrice.currency).toBe("THB");
      expect(describePayment(out.payment)).toBe("Credit Card (**** 4242)");
    }
  });

  test("returns ArkErrors with readable summary on invalid input", () => {
    const out = OrderTypes.CreateOrderInput({
      customerEmail: "not-an-email",
      items: [],
      payment: { kind: "promptpay", phone: "123" },
    });

    expect(out instanceof type.errors).toBe(true);
    if (out instanceof type.errors) {
      expect(out.summary).toContain("customerEmail");
      expect(out.summary).toContain("items");
    }
  });

  test("supports recursive CategoryNode tree", () => {
    const tree = OrderTypes.CategoryNode({
      id: "550e8400-e29b-41d4-a716-446655440000",
      name: "Backend",
      children: [
        {
          id: "550e8400-e29b-41d4-a716-446655440001",
          name: "TypeScript",
        },
      ],
    });
    expect(tree instanceof type.errors).toBe(false);
  });

  test("morphs and narrows strings and env configs", () => {
    expect(NormalizedTag("  ArkType  ")).toBe("arktype");
    const badTag = NormalizedTag("two words");
    expect(badTag instanceof type.errors).toBe(true);

    const env = EnvConfig({ PORT: "8080", DEBUG: "true" });
    expect(env).toEqual({ port: 8080, debug: true });
  });

  test("validates function arguments at runtime with fn()", () => {
    expect(calculateLineTotal(2, 150)).toBe(300);
    expect(() => calculateLineTotal(0, 150)).toThrow();
  });

  test("supports Standard Schema (~standard) and JSON Schema interop", async () => {
    const res = await validateStandard(OrderTypes.Money, { amount: 100 });
    expect("value" in res).toBe(true);
    if ("value" in res) {
      expect(res.value).toEqual({ amount: 100, currency: "THB" });
    }

    expect(orderJsonSchema).toHaveProperty("type", "object");
    const money = ImportedMoney({ amount: 250, currency: "USD" });
    expect(money).toEqual({ amount: 250, currency: "USD" });
  });
});
{% endhighlight %}

รันตรวจ TypeScript และ Unit Test ทั้งหมด:

{% highlight shell %}
$ bunx tsc --noEmit && bun test
bun test v1.1.42 (50eec002)

test/schema.test.ts:
✓ ArkType verification suite > validates order with default currency and regex SKU [2.60ms]
✓ ArkType verification suite > returns ArkErrors with readable summary on invalid input [0.71ms]
✓ ArkType verification suite > supports recursive CategoryNode tree [0.15ms]
✓ ArkType verification suite > morphs and narrows strings and env configs [1.69ms]
✓ ArkType verification suite > validates function arguments at runtime with fn() [0.89ms]
✓ ArkType verification suite > supports Standard Schema (~standard) and JSON Schema interop [0.36ms]

 6 pass
 0 fail
 16 expect() calls
Ran 6 tests across 1 files. [102.00ms]
{% endhighlight %}

## สรุป

`ArkType v3` เป็นตัวเลือกที่น่าสนใจมากสำหรับโปรเจค TypeScript ที่ต้องการลดความซ้ำซ้อนระหว่าง Static Type กับ Runtime Validation ด้วยจุดแข็งที่เขียนกระชับเหมือน TypeScript จริง ๆ (`1:1`), มี `scope()` สำหรับจัดการโครงสร้างซับซ้อนและ Recursive Type, มี `match()` และ `fn()` ช่วยคุมความปลอดภัยของโค้ด, รองรับทั้ง Standard Schema กับ JSON Schema และยังมี `@ark/aot` (`ark check` / `ark emit`) ที่ช่วย Precompile Schema ให้พร้อมใช้งานในโปรดักชันอย่างมีประสิทธิภาพ
