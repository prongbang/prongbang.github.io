---
layout: post
title: "[JavaScript] จัดการ Error, Dependency Injection และ Retry แบบ Type-Safe ด้วย Effect 4 บน TypeScript"
short_description: "แนะนำ Effect-TS/effect เวอร์ชัน 4 (LTS) ไลบรารีมาตรฐานสำหรับ TypeScript ที่รวม Typed Error Handling, Context.Service + Layer DI, Schema Validation, Schedule Retry และ Structured Concurrency ไว้ครบในตัว พร้อมทดสอบจริงด้วย bun test"
date: 2026-12-19 19:15:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/5.png
author: "Devไปวันๆ"
---

เวลาพัฒนาแอปหรือ Backend ด้วย TypeScript ปัญหาคลาสสิกที่เจอบ่อยคือ `Promise<T>` บอกได้แค่ชนิดของค่าที่สำเร็จ แต่ไม่เคยบอกเลยว่าฟังก์ชันนั้นจะ `throw` error อะไรออกมาได้บ้าง พอมี `try/catch` ซ้อนหลายชั้น error ก็กลายเป็น `unknown` ไปหมด แถมการจัดการ retry, timeout, concurrency หรือสลับ dependency ตอนเขียน Unit Test ก็มักต้องประกอบหลายไลบรารีเข้าด้วยกันเอง

`Effect` (`Effect-TS/effect`) ในเวอร์ชัน **4.x (LTS)** ถูกออกแบบมาเป็น **"The missing standard library for TypeScript"** เพื่อแก้ปัญหาเหล่านี้ด้วยโมเดลเดียวที่สอดคล้องกันทั้งระบบ ตั้งแต่ Typed Error, Dependency Injection (`Context.Service` + `Layer`), Data Validation (`Schema`), Retry Policy (`Schedule`) ไปจนถึง Structured Concurrency

Repository: [github.com/Effect-TS/effect](https://github.com/Effect-TS/effect)

## Effect 4 คืออะไร และมีจุดเด่นอย่างไร

หัวใจของ Effect คือประเภทข้อมูล `Effect<Success, Error, Requirements>` ซึ่งไม่ได้รันโค้ดทันทีที่สร้างเหมือน `Promise` แต่เป็น **พิมพ์เขียว (Blueprint)** ของการทำงานที่คอมไพเลอร์ TypeScript ตรวจสอบให้ครบทั้ง 3 แกน:

- **Success (`A`)**: ค่าที่จะได้เมื่อทำงานสำเร็จ
- **Error (`E`)**: ชนิดของ Error ที่คาดการณ์ได้และบังคับให้จัดการแบบ Type-Safe
- **Requirements (`R`)**: Service หรือ Dependency ที่ต้องส่งเข้ามาผ่าน `Layer` ก่อนนำไปรันจริง

จุดเด่นที่เปลี่ยนไปและน่าสนใจมากใน **Effect 4.x**:

- **รวมโมดูลสำคัญไว้ใน `effect` แพ็กเกจเดียว**: ฟีเจอร์หลักอย่าง `Effect`, `Schema`, `Layer`, `Schedule`, `Stream` รวมถึงโมดูลอย่าง `effect/sql`, `effect/http` และ `effect/cli` ถูกรวมไว้เป็น subpath ของแพ็กเกจ `effect` และเป็นรุ่น Long-Term Support (LTS)
- **`Context.Service` ที่กระชับขึ้น**: ลดความซ้ำซ้อนจากการใช้ `Context.Tag` ในเวอร์ชันก่อนหน้า มาเป็น `Context.Service` ที่ประกาศ interface และ static `layer` ไว้ในคลาสเดียวกันได้ทันที
- **`Schema.TaggedError` + `Effect.catchTag`**: นิยาม Error ที่มี `_tag` ชัดเจน ใช้ร่วมกับ `Schema` ได้ในตัว และดักจับแยกตามชนิด Error ได้โดยไม่หลุดเป็น `unknown`
- **`Effect.gen` และ `Effect.fn`**: เขียนโค้ดแบบลำดับขั้นด้วย `yield*` ที่อ่านง่ายคล้าย `async/await` แต่ได้ทั้ง Error tracking, Dependency Injection และ Span tracing
- **Testability ด้วย `Layer`**: สลับ Service จริงกับ Mock Implementation ใน `bun test` ได้ด้วย `Layer.succeed(...)` โดยไม่ต้องพึ่งการ monkey-patch โมดูล

## ติดตั้งและเตรียมโปรเจคบน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงบน Bun `1.1.42`, `effect@4.2.1`, `typescript@7.1.2` และ `@types/bun@1.5.0`

เริ่มต้นสร้างโปรเจคใหม่และติดตั้ง dependency:

{% highlight shell %}
mkdir effect4-bun-demo && cd effect4-bun-demo
bun init -y
bun add effect
bun add -D typescript @types/bun
{% endhighlight %}

Effect 4 ต้องการ TypeScript 5.9 ขึ้นไป (แนะนำ TypeScript 7+) และต้องเปิด `"strict": true` ใน `tsconfig.json` รวมถึงระบุ `"types": ["bun"]` เพื่อให้ TypeScript มองเห็น `bun:test` ได้ถูกต้อง:

{% highlight json %}
{
  "compilerOptions": {
    "lib": ["ESNext", "DOM"],
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "types": ["bun"],
    "skipLibCheck": true,
    "noEmit": true
  }
}
{% endhighlight %}

## นิยาม Typed Errors ด้วย `Schema.TaggedError`

แทนที่จะใช้ `throw new Error(...)` แล้วไปเดาเอาเองตอน `catch` ให้ประกาศ Error ของระบบด้วย `Schema.TaggedError` ในไฟล์ `src/errors.ts`:

{% highlight typescript %}
import { Schema } from "effect"

export class ValidationError extends Schema.TaggedError<ValidationError>()(
  "ValidationError",
  {
    message: Schema.String,
  }
) {}

export class InsufficientStockError extends Schema.TaggedError<InsufficientStockError>()(
  "InsufficientStockError",
  {
    sku: Schema.String,
    available: Schema.Int,
  }
) {}

export class PaymentGatewayError extends Schema.TaggedError<PaymentGatewayError>()(
  "PaymentGatewayError",
  {
    code: Schema.String,
    retryable: Schema.Boolean,
  }
) {}
{% endhighlight %}

ข้อดีคือทุก Error จะมีฟิลด์ `_tag` และโครงสร้าง payload ที่ชัดเจน แถมยัง `yield* new PaymentGatewayError(...)` เพื่อ fail ออกมาจาก `Effect.gen` ได้ทันทีโดยไม่ต้องห่อ `Effect.fail(...)` เพิ่ม

## ตรวจสอบ Input ด้วย `Schema.Class` และ `Schema.check`

ใน Effect 4 เราใช้ `Schema.Class` เพื่อสร้างทั้ง runtime validator และ TypeScript type ในตัวเดียวกัน พร้อมใช้ `Schema.check(...)` สำหรับเงื่อนไขเพิ่มเติม เช่น จำนวนเงินต้องมากกว่า 0 สร้างไฟล์ `src/schema.ts`:

{% highlight typescript %}
import { Effect, Schema } from "effect"
import { ValidationError } from "./errors.ts"

export class OrderInput extends Schema.Class<OrderInput>("app/OrderInput")({
  orderId: Schema.NonEmptyString,
  sku: Schema.NonEmptyString,
  amountBaht: Schema.Int.pipe(Schema.check(Schema.isGreaterThan(0))),
  currency: Schema.Literals(["THB", "USD"]),
}) {}

const decodeOrder = Schema.decodeUnknownEffect(OrderInput)

export const parseOrderInput = Effect.fn("parseOrderInput")(function* (
  raw: unknown
) {
  return yield* decodeOrder(raw).pipe(
    Effect.mapError((err) => new ValidationError({ message: err.message }))
  )
})
{% endhighlight %}

เมื่อมี input ที่ไม่ใช่ JSON schema ที่กำหนด เช่น `amountBaht: -50` หรือ `currency: "EUR"` ฟังก์ชัน `parseOrderInput` จะคืนค่า `Effect<OrderInput, ValidationError>` พร้อมข้อความ error ที่ระบุตำแหน่ง field ชัดเจน

## สร้าง Service, Layer, Retry Policy และ Flow การทำงาน

สร้างไฟล์ `src/services.ts` เพื่อจำลองระบบ Checkout ที่ประกอบด้วย:

1. `InventoryService` สำหรับจองสินค้า (ใช้ `Context.Service` + `Layer.succeed`)
2. `PaymentGateway` สำหรับตัดเงิน (ใช้ `Layer.effect` จำลองการล่มชั่วคราวในครั้งแรกแล้วสำเร็จในครั้งถัดไป)
3. `Schedule` ร่วมกับ `Effect.retry` เพื่อทำ Exponential Backoff เฉพาะ error ที่ `retryable: true`
4. `checkoutSafe` ที่ใช้ `Effect.catchTag` จัดการ Error แต่ละชนิดอย่างครบถ้วน

{% highlight typescript %}
import { Context, Effect, Layer, Schedule } from "effect"
import { InsufficientStockError, PaymentGatewayError } from "./errors.ts"
import { parseOrderInput } from "./schema.ts"

export class InventoryService extends Context.Service<
  InventoryService,
  {
    readonly reserve: (
      sku: string
    ) => Effect.Effect<void, InsufficientStockError>
  }
>()("app/InventoryService") {
  static readonly layer = Layer.succeed(
    InventoryService,
    InventoryService.of({
      reserve: Effect.fn("InventoryService.reserve")(function* (sku: string) {
        if (sku === "OUT-OF-STOCK") {
          return yield* new InsufficientStockError({ sku, available: 0 })
        }
        yield* Effect.logInfo(`Reserved stock for ${sku}`)
      }),
    })
  )
}

export class PaymentGateway extends Context.Service<
  PaymentGateway,
  {
    readonly charge: (
      orderId: string,
      amountBaht: number
    ) => Effect.Effect<string, PaymentGatewayError>
  }
>()("app/PaymentGateway") {
  static readonly layer = Layer.effect(
    PaymentGateway,
    Effect.gen(function* () {
      let attempts = 0
      const charge = Effect.fn("PaymentGateway.charge")(function* (
        orderId: string,
        amountBaht: number
      ) {
        attempts += 1
        if (attempts === 1) {
          return yield* new PaymentGatewayError({
            code: "GATEWAY_TIMEOUT",
            retryable: true,
          })
        }
        return `tx_${orderId}_${amountBaht}`
      })
      return PaymentGateway.of({ charge })
    })
  )
}

const retryTransient = Schedule.max([
  Schedule.exponential("20 millis"),
  Schedule.recurs(2),
]).pipe(
  Schedule.setInputType<PaymentGatewayError>(),
  Schedule.while(({ input }) => input.retryable)
)

export const checkoutOrder = Effect.fn("checkoutOrder")(function* (
  rawInput: unknown
) {
  const order = yield* parseOrderInput(rawInput)
  const inventory = yield* InventoryService
  const payment = yield* PaymentGateway

  yield* inventory.reserve(order.sku)
  const txId = yield* payment
    .charge(order.orderId, order.amountBaht)
    .pipe(Effect.retry(retryTransient))

  return {
    orderId: order.orderId,
    txId,
    status: "PAID" as const,
  }
})

export const checkoutSafe = (rawInput: unknown) =>
  checkoutOrder(rawInput).pipe(
    Effect.catchTag("ValidationError", (err) =>
      Effect.succeed({ ok: false as const, reason: `Invalid input: ${err.message}` })
    ),
    Effect.catchTag("InsufficientStockError", (err) =>
      Effect.succeed({
        ok: false as const,
        reason: `Out of stock: ${err.sku} (${err.available})`,
      })
    ),
    Effect.catchTag("PaymentGatewayError", (err) =>
      Effect.succeed({ ok: false as const, reason: `Payment failed: ${err.code}` })
    ),
    Effect.map((res) => ("ok" in res ? res : { ok: true as const, ...res }))
  )

export const AppLayer = Layer.mergeAll(
  InventoryService.layer,
  PaymentGateway.layer
)
{% endhighlight %}

จุดที่น่าสังเกตคือ `checkoutOrder` มี Type ของ Error เป็น `ValidationError | InsufficientStockError | PaymentGatewayError` และ Requirements เป็น `InventoryService | PaymentGateway` โดยอัตโนมัติ เมื่อเราใช้ `Effect.catchTag` ครบทุก Error และเชื่อมด้วย `Effect.provide(AppLayer)` โปรแกรมจะเหลือ Error และ Requirements เป็น `never` พร้อมรันได้อย่างมั่นใจ

## รันหลายงานพร้อมกันด้วย `Effect.all` และ `concurrency`

สร้างไฟล์ `src/main.ts` เพื่อรันชุดคำสั่ง Checkout แบบจำกัด Concurrency ไม่เกิน 2 งานพร้อมกัน และส่ง `AppLayer` เข้าไปที่จุดเดียวก่อน `Effect.runPromise`:

{% highlight typescript %}
import { Effect } from "effect"
import { AppLayer, checkoutOrder, checkoutSafe } from "./services.ts"

const program = Effect.gen(function* () {
  const results = yield* Effect.all(
    [
      checkoutSafe({
        orderId: "ORD-101",
        sku: "KB-MECH-01",
        amountBaht: 2590,
        currency: "THB",
      }),
      checkoutSafe({
        orderId: "ORD-102",
        sku: "OUT-OF-STOCK",
        amountBaht: 990,
        currency: "THB",
      }),
      checkoutSafe({
        orderId: "ORD-103",
        sku: "MOUSE-01",
        amountBaht: -50,
        currency: "THB",
      }),
    ],
    { concurrency: 2 }
  )

  for (const item of results) {
    console.log(JSON.stringify(item))
  }

  const direct = yield* checkoutOrder({
    orderId: "ORD-104",
    sku: "HEADSET-01",
    amountBaht: 3200,
    currency: "USD",
  })
  console.log("Direct checkout:", direct.txId)
}).pipe(Effect.provide(AppLayer))

await Effect.runPromise(program)
{% endhighlight %}

ตรวจสอบ TypeScript และรันโปรแกรม:

{% highlight shell %}
bunx tsc --noEmit
bun run src/main.ts
{% endhighlight %}

ผลลัพธ์ที่ได้จากการรันจริง:

{% highlight text %}
[19:10:44.256] INFO (#3): Reserved stock for KB-MECH-01
{"ok":true,"orderId":"ORD-101","txId":"tx_ORD-101_2590","status":"PAID"}
{"ok":false,"reason":"Out of stock: OUT-OF-STOCK (0)"}
{"ok":false,"reason":"Invalid input: Expected a value greater than 0\n  at [\"amountBaht\"]"}
[19:10:44.280] INFO (#1): Reserved stock for HEADSET-01
Direct checkout: tx_ORD-104_3200
{% endhighlight %}

จะเห็นว่า `ORD-101` ที่ gateway ล้มเหลวในครั้งแรกถูก retry อัตโนมัติจนสำเร็จ ส่วน `ORD-102` และ `ORD-103` ถูกแปลงเป็นผลลัพธ์ที่อ่านง่ายตามชนิดของ Error โดยไม่ทำให้ทั้ง batch ล่ม

## เขียน Unit Test ด้วย `bun:test` และ Mock Layer

ข้อได้เปรียบใหญ่ของ `Context.Service` + `Layer` คือการสลับ dependency ตอนทดสอบทำได้ตรงไปตรงมามาก สร้างไฟล์ `test/checkout.test.ts`:

{% highlight typescript %}
import { describe, expect, it } from "bun:test"
import { Effect, Layer } from "effect"
import { PaymentGatewayError } from "../src/errors.ts"
import {
  checkoutOrder,
  checkoutSafe,
  InventoryService,
  PaymentGateway,
} from "../src/services.ts"

describe("Effect 4 Checkout Service", () => {
  it("retries transient payment error and succeeds on second attempt", async () => {
    let calls = 0
    const TestLayer = Layer.mergeAll(
      InventoryService.layer,
      Layer.succeed(
        PaymentGateway,
        PaymentGateway.of({
          charge: (orderId, amount) =>
            Effect.suspend(() => {
              calls += 1
              if (calls === 1) {
                return Effect.fail(
                  new PaymentGatewayError({ code: "TEMP_DOWN", retryable: true })
                )
              }
              return Effect.succeed(`mock_tx_${orderId}_${amount}`)
            }),
        })
      )
    )

    const result = await Effect.runPromise(
      checkoutOrder({
        orderId: "ORD-200",
        sku: "SSD-1TB",
        amountBaht: 3500,
        currency: "THB",
      }).pipe(Effect.provide(TestLayer))
    )

    expect(calls).toBe(2)
    expect(result).toEqual({
      orderId: "ORD-200",
      txId: "mock_tx_ORD-200_3500",
      status: "PAID",
    })
  })

  it("does not retry non-retryable payment error", async () => {
    let calls = 0
    const TestLayer = Layer.mergeAll(
      InventoryService.layer,
      Layer.succeed(
        PaymentGateway,
        PaymentGateway.of({
          charge: () =>
            Effect.suspend(() => {
              calls += 1
              return Effect.fail(
                new PaymentGatewayError({ code: "CARD_DECLINED", retryable: false })
              )
            }),
        })
      )
    )

    const result = await Effect.runPromise(
      checkoutSafe({
        orderId: "ORD-201",
        sku: "SSD-1TB",
        amountBaht: 1200,
        currency: "THB",
      }).pipe(Effect.provide(TestLayer))
    )

    expect(calls).toBe(1)
    expect(result).toEqual({
      ok: false,
      reason: "Payment failed: CARD_DECLINED",
    })
  })

  it("rejects invalid payload via Schema validation", async () => {
    const TestLayer = Layer.mergeAll(InventoryService.layer, PaymentGateway.layer)

    const result = await Effect.runPromise(
      checkoutSafe({
        orderId: "",
        sku: "SSD-1TB",
        amountBaht: 0,
        currency: "EUR",
      }).pipe(Effect.provide(TestLayer))
    )

    expect(result.ok).toBe(false)
    if (!result.ok) {
      expect(result.reason.startsWith("Invalid input:")).toBe(true)
    }
  })
})
{% endhighlight %}

รันทดสอบด้วย `bun test`:

{% highlight text %}
bun test v1.1.42 (50eec002)

test/checkout.test.ts:
✓ Effect 4 Checkout Service > retries transient payment error and succeeds on second attempt [26.19ms]
✓ Effect 4 Checkout Service > does not retry non-retryable payment error [0.64ms]
✓ Effect 4 Checkout Service > rejects invalid payload via Schema validation [0.74ms]

 3 pass
 0 fail
 6 expect() calls
Ran 3 tests across 1 files. [83.00ms]
{% endhighlight %}

## สรุป

`Effect 4` เหมาะมากสำหรับโปรเจค TypeScript ที่เริ่มซับซ้อนและต้องการความน่าเชื่อถือสูงในระดับ production เพราะช่วยให้เราจัดการ **Typed Error**, **Schema Validation**, **Dependency Injection**, **Retry/Backoff** และ **Concurrency** ด้วยรูปแบบเดียวกันทั้งหมด โดยไม่ต้องปะติดปะต่อหลายไลบรารีเข้าด้วยกัน และยังเขียน Unit Test แยกแต่ละ Layer ได้สะอาดมากเมื่อใช้งานร่วมกับ Bun
