---
layout: post
title: "[JavaScript] จัดการ Error ใน TypeScript แบบ Type-Safe ไม่พึ่ง try/catch ด้วย neverthrow"
short_description: "แนะนำ supermacro/neverthrow 8.2.0 ไลบรารีจัดการ Error แบบ Type-Safe ด้วย Result และ ResultAsync สำหรับ TypeScript/JavaScript รองรับ fromThrowable, fromPromise, andThen, andThrough, orElse, combineWithAllErrors และ safeTry สไตล์ ? ของ Rust"
date: 2026-12-22 11:45:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/14.png
author: "Devไปวันๆ"
---

หนึ่งในข้อจำกัดคลาสสิกของภาษา TypeScript และ JavaScript คือระบบ Type ไม่ได้บังคับให้เราประกาศว่าฟังก์ชันหนึ่งจะ `throw` error อะไรออกมาได้บ้าง พอเราใช้ `try { ... } catch (err)` ตัวแปร `err` จะกลายเป็น `unknown` ทันที ทำให้ง่ายต่อการลืมดัก error บางกรณี, เผลอปล่อย exception หลุดไปจนโปรเซสพัง หรือไม่รู้เลยว่าโค้ดที่เรียกใช้ข้างในสามารถพังได้ด้วยสาเหตุอะไรบ้าง

**`neverthrow`** (`supermacro/neverthrow`) เป็นไลบรารีจัดการ Error แบบ Type-Safe สำหรับ TypeScript/JavaScript ที่นำแนวคิด `Result<T, E>` (แบบภาษา Rust) มาใช้แทนการโยน Exception ทำให้ฟังก์ชันประกาศชนิดของทั้งค่าสำเร็จ (`Ok`) และค่าผิดพลาด (`Err`) ไว้ใน Return Type อย่างชัดเจน บังคับให้คนเรียกต้องจัดการกรณีผิดพลาดให้ครบก่อนใช้งานค่าข้างใน

Repository: [github.com/supermacro/neverthrow](https://github.com/supermacro/neverthrow) | npm: [npmjs.com/package/neverthrow](https://www.npmjs.com/package/neverthrow)

## neverthrow คืออะไร และแก้ปัญหาอะไรได้บ้าง

แนวคิดหลักของ `neverthrow` คือ **"Return Errors, Don't Throw Them"** โดยห่อผลลัพธ์ไว้ใน `Result<T, E>` (สำหรับงาน Synchronous) และ `ResultAsync<T, E>` (สำหรับงาน Asynchronous) พร้อมเครื่องมือประกอบร่างและต่อสายงานแบบ Functional ที่มีจุดเด่นสำคัญดังนี้:

- **Type-Safe Error Signatures**: แทนที่จะคืนค่า `Promise<User>` แล้วแอบ `throw` ข้างใน ฟังก์ชันจะคืนค่า `ResultAsync<User, AppError>` ทำให้ TypeScript รู้ทันทีว่า error เป็นไปได้กี่แบบ และตรวจสอบความครบถ้วนใน `switch` (Exhaustive Check) ได้
- **Zero-Dependency & น้ำหนักเบา**: ไม่มี dependency ภายนอก ใช้ได้ทั้งใน Node.js, Bun, Deno, Edge Runtime และ Browser
- **Boundary Wrappers (`fromThrowable` / `fromPromise` / `fromAsyncThrowable`)**: แปลงโค้ดเดิมหรือไลบรารีภายนอกที่ชอบ `throw` (เช่น `JSON.parse`, `fetch`, `new URL`) ให้กลายเป็น `Result` หรือ `ResultAsync` ได้ตรงขอบระบบ
- **Railway-Oriented Chaining**: ต่อ pipeline ด้วย `.map()`, `.mapErr()`, `.andThen()`, `.andThrough()`, `.andTee()`, `.orTee()` และกู้คืน error ด้วย `.orElse()` โดยไม่ต้องซ้อน `if/else` หรือ `try/catch` หลายชั้น
- **รวมผลลัพธ์หลายงาน (`combine` & `combineWithAllErrors`)**: เลือกได้ทั้งแบบ Fail-Fast (หยุดทันทีเมื่อเจอ `Err` แรก) หรือรวบรวม error ทั้งหมดกลับมาในครั้งเดียว (เหมาะกับ Form/Input Validation)
- **เขียนโค้ดแบบเส้นตรงด้วย `safeTry` (`yield*`)**: เลียนแบบตัวดำเนินการ `?` ของภาษา Rust ผ่าน Generator (`function*` / `async function*`) ช่วยลด nested callback และ short-circuit `Err` กลับออกไปทันที

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างโค้ดและชุดทดสอบทั้งหมดในบทความนี้ทดสอบจริงกับ **`neverthrow@8.2.0`**, **`typescript@7.1.2`** และ **`Bun v1.1.42`** (ใช้ `bunx tsc --noEmit` และ `bun test`)

สร้างโปรเจคและติดตั้งแพ็กเกจด้วย `bun`:

{% highlight shell %}
mkdir neverthrow-demo && cd neverthrow-demo
bun init -y
bun add neverthrow
bun add -d typescript @types/bun
{% endhighlight %}

ตรวจสอบ `tsconfig.json` โดยเปิด `"strict": true` และเพิ่ม `"types": ["bun"]` เพื่อให้ `tsc` ตรวจชนิดข้อมูลและ `bun:test` ได้ครบถ้วน:

{% highlight json %}
{
  "compilerOptions": {
    "lib": ["ESNext", "DOM"],
    "types": ["bun"],
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "skipLibCheck": true,
    "noEmit": true
  }
}
{% endhighlight %}

## 1. ออกแบบ Error ด้วย Discriminated Union และห่อโค้ดที่ชอบ Throw

จุดเริ่มต้นที่ดีของการใช้ `neverthrow` คือการนิยาม Error ของแอปพลิเคชันเป็น Discriminated Union (`type AppError = ...`) เพื่อให้แยกกรณีต่าง ๆ ได้แม่นยำ

จากนั้นตรงขอบระบบที่ต้องเรียกใช้ฟังก์ชันที่โยน Exception ได้อย่าง `JSON.parse` ให้ใช้ `fromThrowable` แปลงเป็นฟังก์ชันที่คืนค่า `Result` แทน:

{% highlight typescript %}
import {
  Result,
  ResultAsync,
  err,
  errAsync,
  fromAsyncThrowable,
  fromPromise,
  fromThrowable,
  ok,
  okAsync,
  safeTry,
} from "neverthrow";

export type AppError =
  | { type: "INVALID_JSON"; message: string }
  | { type: "VALIDATION_ERROR"; field: string; message: string }
  | { type: "COUPON_INVALID"; code: string }
  | { type: "OUT_OF_STOCK"; sku: string }
  | { type: "USER_NOT_FOUND"; userId: string }
  | { type: "NETWORK_ERROR"; cause: string };

export interface User {
  id: string;
  name: string;
  tier: "standard" | "vip";
}

export interface OrderInput {
  userId: string;
  sku: string;
  quantity: number;
  unitPriceThb: number;
  couponCode?: string;
}

export interface OrderReceipt {
  orderId: string;
  customerName: string;
  subtotalThb: number;
  discountThb: number;
  totalThb: number;
}

// ห่อ JSON.parse ที่อาจ throw SyntaxError ให้คืนค่าเป็น Result แทน
const parseJson = fromThrowable(
  (raw: string): unknown => JSON.parse(raw),
  (e): AppError => ({
    type: "INVALID_JSON",
    message: e instanceof Error ? e.message : "Invalid JSON payload",
  })
);

export function parseOrderPayload(raw: string): Result<OrderInput, AppError> {
  return parseJson(raw).andThen((data): Result<OrderInput, AppError> => {
    if (typeof data !== "object" || data === null) {
      return err({
        type: "VALIDATION_ERROR",
        field: "body",
        message: "Payload must be a JSON object",
      });
    }
    const obj = data as Record<string, unknown>;
    if (typeof obj.userId !== "string" || obj.userId.trim() === "") {
      return err({
        type: "VALIDATION_ERROR",
        field: "userId",
        message: "userId is required",
      });
    }
    if (typeof obj.sku !== "string" || obj.sku.trim() === "") {
      return err({
        type: "VALIDATION_ERROR",
        field: "sku",
        message: "sku is required",
      });
    }
    if (typeof obj.quantity !== "number" || obj.quantity <= 0) {
      return err({
        type: "VALIDATION_ERROR",
        field: "quantity",
        message: "quantity must be > 0",
      });
    }
    if (typeof obj.unitPriceThb !== "number" || obj.unitPriceThb < 0) {
      return err({
        type: "VALIDATION_ERROR",
        field: "unitPriceThb",
        message: "unitPriceThb must be >= 0",
      });
    }

    return ok({
      userId: obj.userId,
      sku: obj.sku,
      quantity: obj.quantity,
      unitPriceThb: obj.unitPriceThb,
      couponCode: typeof obj.couponCode === "string" ? obj.couponCode : undefined,
    });
  });
}
{% endhighlight %}

> **ข้อควรสังเกตด้าน TypeScript**: เวลาเราเขียน `err({ type: "VALIDATION_ERROR", ... })` ภายใน callback อย่าง `.andThen((data) => ...)` ถ้าไม่ได้ระบุ return type ของ callback เป็น `: Result<OrderInput, AppError>` ตัว TypeScript จะ infer ค่า `type` เป็น `string` กว้าง ๆ แล้วทำให้ชนิดไม่ตรงกับ Union (`"VALIDATION_ERROR"`) ได้ ดังนั้นการระบุ return type บน callback หรือใช้ `as const` จะช่วยให้ type inference แม่นยำและอ่าน error message ง่ายขึ้นมาก

## 2. รวมผลลัพธ์และ Error ด้วย `combine` และ `combineWithAllErrors`

เวลาเราตรวจข้อมูลหลายฟิลด์พร้อมกัน (เช่น ฟอร์มลงทะเบียน) ถ้าใช้ `.andThen()` ต่อกันไปเรื่อย ๆ ผู้ใช้จะเห็น error ทีละช่อง แต่ถ้าใช้ `Result.combineWithAllErrors([...])` เราจะได้ **รายการของ Error ทั้งหมดที่ตรวจเจอพร้อมกัน** หรือถ้าทุกตัวผ่านก็จะได้ Tuple ของค่าที่ผ่านการ sanitize แล้วกลับมา:

{% highlight typescript %}
const validateEmail = (email: string): Result<string, AppError> =>
  email.includes("@")
    ? ok(email.trim().toLowerCase())
    : err({ type: "VALIDATION_ERROR", field: "email", message: "Invalid email format" });

const validateAge = (age: number): Result<number, AppError> =>
  age >= 18
    ? ok(age)
    : err({ type: "VALIDATION_ERROR", field: "age", message: "Must be at least 18" });

export function validateRegistration(email: string, age: number) {
  return Result.combineWithAllErrors([validateEmail(email), validateAge(age)]);
}
{% endhighlight %}

- ถ้าอยาก **หยุดทันทีเมื่อพังตัวแรก** (Fail-Fast) ให้ใช้ `Result.combine([...])` หรือ `ResultAsync.combine([...])`
- ถ้าอยาก **เก็บทุก Error ไว้แจ้งผู้ใช้รวดเดียว** ให้ใช้ `Result.combineWithAllErrors([...])` หรือ `ResultAsync.combineWithAllErrors([...])`

## 3. ต่อสาย Side Effect และกู้คืน Error (`andTee`, `orTee`, `andThrough`, `orElse`)

`neverthrow` แยกเมธอดสำหรับสายงานหลักและสายงานข้างเคียงไว้ชัดเจนมาก:

| เมธอด | ทำงานเมื่อ | สิ่งที่ส่งต่อไปยังขั้นตอนถัดไป |
| --- | --- | --- |
| `.map(fn)` | `Ok` | แปลงค่า `T -> U` (ไม่ควร throw) |
| `.andThen(fn)` | `Ok` | แปลง `T -> Result<U, F>` (อาจล้มเหลวเพิ่มได้) |
| `.andThrough(fn)` | `Ok` | รัน check ที่อาจคืน `Err` แต่ถ้า `Ok` **จะส่งค่า `T` เดิมต่อไป** |
| `.andTee(fn)` | `Ok` | รัน side effect (เช่น log/metric) แล้วคืน `Result` เดิมไม่สนใจค่ากลับของ `fn` |
| `.orTee(fn)` | `Err` | รัน side effect ฝั่ง error (เช่น log/alert) แล้วคง `Err` เดิมไว้ |
| `.orElse(fn)` | `Err` | กู้คืนจาก `Err` ให้กลับมาเป็น `Ok` หรือแปลงเป็น `Err` ชนิดใหม่ |

ตัวอย่างการใช้ `andTee`, `orTee` และ `orElse` เพื่อบันทึก log แล้ว fallback ส่วนลดเป็น `0` เมื่อคูปองใช้ไม่ได้:

{% highlight typescript %}
const COUPONS: Record<string, number> = {
  SAVE10: 0.1,
  VIP20: 0.2,
};

export function resolveDiscountRate(code?: string): Result<number, AppError> {
  if (!code) return ok(0);
  const rate = COUPONS[code.toUpperCase()];
  if (rate === undefined) {
    return err({ type: "COUPON_INVALID", code });
  }
  return ok(rate);
}

export function resolveDiscountWithFallback(
  code: string | undefined,
  logs: string[]
): Result<number, never> {
  return resolveDiscountRate(code)
    .andTee((rate) => logs.push(`coupon-applied:${rate}`))
    .orTee((e) => logs.push(`coupon-fallback:${e.type}`))
    .orElse(() => ok(0));
}
{% endhighlight %}

## 4. งาน Asynchronous ด้วย `ResultAsync`, `fromPromise` และ `fromAsyncThrowable`

สำหรับงานที่คืน `Promise` เช่น query ฐานข้อมูล หรือยิง HTTP API ตัว `ResultAsync<T, E>` implements `PromiseLike<Result<T, E>>` จึงสามารถ `await` ได้โดยตรง และต่อสาย `.map()`, `.andThen()`, `.match()` ได้เหมือน `Result` แบบ sync:

{% highlight typescript %}
const MOCK_USERS: Record<string, User> = {
  "u-1": { id: "u-1", name: "Somchai", tier: "vip" },
  "u-2": { id: "u-2", name: "Nattapong", tier: "standard" },
};

const MOCK_STOCK: Record<string, number> = {
  "SKU-KEYBOARD": 5,
  "SKU-MOUSE": 0,
};

export function fetchUser(userId: string): ResultAsync<User, AppError> {
  return fromPromise(
    Promise.resolve(MOCK_USERS[userId]),
    (e): AppError => ({
      type: "NETWORK_ERROR",
      cause: e instanceof Error ? e.message : String(e),
    })
  ).andThen((user): Result<User, AppError> =>
    user ? ok(user) : err({ type: "USER_NOT_FOUND", userId })
  );
}

export function checkStock(sku: string, quantity: number): ResultAsync<number, AppError> {
  const available = MOCK_STOCK[sku] ?? 0;
  if (available < quantity) {
    return errAsync({ type: "OUT_OF_STOCK", sku });
  }
  return okAsync(available);
}

export const fetchExternalQuote = fromAsyncThrowable(
  async (shouldFail: boolean): Promise<number> => {
    if (shouldFail) {
      throw new Error("Upstream timeout");
    }
    return 100;
  },
  (e): AppError => ({
    type: "NETWORK_ERROR",
    cause: e instanceof Error ? e.message : "Unknown network error",
  })
);
{% endhighlight %}

## 5. เขียน Pipeline แบบเส้นตรงสไตล์ Rust `?` ด้วย `safeTry`

เวลาต้องนำผลลัพธ์จากหลายขั้นตอน (ทั้ง sync และ async) มาคำนวณต่อกัน การ chain `.andThen()` ซ้อนกันหลายชั้นอาจทำให้อ่านยาก `neverthrow` จึงมี `safeTry` ที่ใช้ร่วมกับ Generator (`yield*`) เพื่อแกะค่า `Ok` ออกมาใช้งานแบบเส้นตรง และถ้าขั้นตอนไหนคืน `Err` มันจะ short-circuit คืน `Err` นั้นออกนอกฟังก์ชันทันที:

{% highlight typescript %}
export function processCheckout(
  rawPayload: string,
  auditLog: string[]
): ResultAsync<OrderReceipt, AppError> {
  return safeTry(async function* () {
    const input = yield* parseOrderPayload(rawPayload);

    const [user] = yield* ResultAsync.combine([
      fetchUser(input.userId),
      checkStock(input.sku, input.quantity),
    ]);

    const baseRate = yield* resolveDiscountRate(input.couponCode)
      .andThrough((rate) =>
        rate > 0.15 && user.tier !== "vip"
          ? err<never, AppError>({
              type: "COUPON_INVALID",
              code: input.couponCode ?? "",
            })
          : ok(undefined)
      )
      .andTee((rate) => auditLog.push(`rate=${rate}`))
      .orTee((e) => auditLog.push(`error=${e.type}`));

    const subtotalThb = input.quantity * input.unitPriceThb;
    const discountThb = Math.round(subtotalThb * baseRate);
    const totalThb = subtotalThb - discountThb;

    return ok({
      orderId: `ORD-${input.userId}-${input.sku}`,
      customerName: user.name,
      subtotalThb,
      discountThb,
      totalThb,
    });
  });
}

export function formatErrorMessage(error: AppError): string {
  switch (error.type) {
    case "INVALID_JSON":
      return `Invalid JSON: ${error.message}`;
    case "VALIDATION_ERROR":
      return `Invalid ${error.field}: ${error.message}`;
    case "COUPON_INVALID":
      return `Coupon ${error.code} is invalid or not eligible`;
    case "OUT_OF_STOCK":
      return `Product ${error.sku} is out of stock`;
    case "USER_NOT_FOUND":
      return `User ${error.userId} not found`;
    case "NETWORK_ERROR":
      return `Network error: ${error.cause}`;
  }
}
{% endhighlight %}

> หมายเหตุ: ใน `neverthrow v8` ทั้ง `Result` และ `ResultAsync` implement `[Symbol.iterator]` และ `[Symbol.asyncIterator]` มาให้แล้ว จึงสามารถเขียน `yield* result` และ `yield* resultAsync` ภายใน `safeTry` ได้โดยตรง ไม่ต้องเรียก `.safeUnwrap()` (ซึ่งถูก mark เป็น deprecated และเตรียมถอดออกใน v9.0.0)

## 6. ทดสอบพฤติกรรมทั้งหมดด้วย `bun test`

เขียนไฟล์ `test/checkout.test.ts` เพื่อตรวจทั้งเคสปกติ เคส JSON พัง การรวม error หลายฟิลด์ การ fallback และ `safeTry`:

{% highlight typescript %}
import { describe, expect, test } from "bun:test";
import { Result, err, ok, safeTry } from "neverthrow";
import {
  fetchExternalQuote,
  formatErrorMessage,
  parseOrderPayload,
  processCheckout,
  resolveDiscountWithFallback,
  validateRegistration,
} from "../src/checkout";

describe("neverthrow checkout & error handling", () => {
  test("fromThrowable catches invalid JSON cleanly", () => {
    const res = parseOrderPayload("{bad-json");
    expect(res.isErr()).toBe(true);
    if (res.isErr()) {
      expect(res.error.type).toBe("INVALID_JSON");
    }
  });

  test("combineWithAllErrors collects all validation errors", () => {
    const res = validateRegistration("invalid-email", 15);
    expect(res.isErr()).toBe(true);
    if (res.isErr()) {
      expect(res.error).toHaveLength(2);
      expect(
        res.error.map((e) => (e.type === "VALIDATION_ERROR" ? e.field : e.type))
      ).toEqual(["email", "age"]);
    }

    const valid = validateRegistration("  Alice@Example.com ", 20);
    expect(valid.isOk()).toBe(true);
    expect(valid._unsafeUnwrap()).toEqual(["alice@example.com", 20]);
  });

  test("andTee, orTee, and orElse handle side effects and recovery", () => {
    const logs: string[] = [];
    const recovered = resolveDiscountWithFallback("NOPE", logs);
    expect(recovered.unwrapOr(-1)).toBe(0);
    expect(logs).toEqual(["coupon-fallback:COUPON_INVALID"]);

    const applied = resolveDiscountWithFallback("save10", logs);
    expect(applied.unwrapOr(-1)).toBe(0.1);
    expect(logs).toEqual([
      "coupon-fallback:COUPON_INVALID",
      "coupon-applied:0.1",
    ]);
  });

  test("fromAsyncThrowable wraps async throwing function", async () => {
    const okRes = await fetchExternalQuote(false);
    expect(okRes.isOk()).toBe(true);
    expect(okRes.unwrapOr(0)).toBe(100);

    const errRes = await fetchExternalQuote(true);
    expect(errRes.isErr()).toBe(true);
    if (errRes.isErr()) {
      expect(errRes.error.type).toBe("NETWORK_ERROR");
    }
  });

  test("safeTry checkout succeeds for VIP with VIP20 coupon", async () => {
    const auditLog: string[] = [];
    const payload = JSON.stringify({
      userId: "u-1",
      sku: "SKU-KEYBOARD",
      quantity: 2,
      unitPriceThb: 2500,
      couponCode: "VIP20",
    });

    const result = await processCheckout(payload, auditLog);
    const summary = result.match(
      (receipt) => `${receipt.customerName}:${receipt.totalThb}`,
      (error) => formatErrorMessage(error)
    );

    expect(summary).toBe("Somchai:4000");
    expect(auditLog).toEqual(["rate=0.2"]);
  });

  test("safeTry short-circuits on non-VIP using VIP20 via andThrough", async () => {
    const auditLog: string[] = [];
    const payload = JSON.stringify({
      userId: "u-2",
      sku: "SKU-KEYBOARD",
      quantity: 1,
      unitPriceThb: 2500,
      couponCode: "VIP20",
    });

    const result = await processCheckout(payload, auditLog);
    expect(result.isErr()).toBe(true);
    if (result.isErr()) {
      expect(result.error).toEqual({ type: "COUPON_INVALID", code: "VIP20" });
    }
    expect(auditLog).toEqual(["error=COUPON_INVALID"]);
  });

  test("safeTry short-circuits on out-of-stock", async () => {
    const auditLog: string[] = [];
    const payload = JSON.stringify({
      userId: "u-1",
      sku: "SKU-MOUSE",
      quantity: 1,
      unitPriceThb: 1200,
    });

    const result = await processCheckout(payload, auditLog);
    expect(result.isErr()).toBe(true);
    if (result.isErr()) {
      expect(result.error.type).toBe("OUT_OF_STOCK");
    }
    expect(auditLog).toEqual([]);
  });

  test("sync safeTry works cleanly with Result.combine", () => {
    const calc = safeTry(function* () {
      const [a, b] = yield* Result.combine([ok(10), ok(20)]);
      if (a + b > 100) {
        return err("OVERFLOW" as const);
      }
      return ok(a + b);
    });
    expect(calc.unwrapOr(0)).toBe(30);
  });
});
{% endhighlight %}

รันตรวจ TypeScript และชุดทดสอบ:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
bun test v1.1.42 (50eec002)

test/checkout.test.ts:
✓ neverthrow checkout & error handling > fromThrowable catches invalid JSON cleanly [1.12ms]
✓ neverthrow checkout & error handling > combineWithAllErrors collects all validation errors [0.82ms]
✓ neverthrow checkout & error handling > andTee, orTee, and orElse handle side effects and recovery [0.11ms]
✓ neverthrow checkout & error handling > fromAsyncThrowable wraps async throwing function [0.51ms]
✓ neverthrow checkout & error handling > safeTry checkout succeeds for VIP with VIP20 coupon [1.40ms]
✓ neverthrow checkout & error handling > safeTry short-circuits on non-VIP using VIP20 via andThrough [0.12ms]
✓ neverthrow checkout & error handling > safeTry short-circuits on out-of-stock [0.03ms]
✓ neverthrow checkout & error handling > sync safeTry works cleanly with Result.combine [0.05ms]

 8 pass
 0 fail
 24 expect() calls
Ran 8 tests across 1 files. [55.00ms]
{% endhighlight %}

## ข้อแนะนำเมื่อนำไปใช้ในโปรเจคจริง

- **เปิดใช้ `eslint-plugin-neverthrow` (must-use-result)**: ช่วยเตือนหากเราเรียกฟังก์ชันที่คืน `Result` แล้วลืมเช็ค `.isOk()`, `.match()` หรือ `.unwrapOr()` ก่อนจบฟังก์ชัน
- **สงวน `_unsafeUnwrap()` ไว้ใช้เฉพาะใน Test**: ในโค้ด production ให้จบ pipeline ด้วย `.match()`, `.unwrapOr()` หรือส่ง `Result` กลับไปยัง layer ด้านบน (เช่น HTTP controller เพื่อ map เป็น status code)
- **แยก `neverthrow` vs `Effect`**: หากโปรเจคต้องการระบบ Error แบบ Type-Safe เบา ๆ เข้ากับโค้ด TypeScript เดิมได้ทันทีโดยไม่ต้องเปลี่ยนทั้งสถาปัตยกรรม `neverthrow` ตอบโจทย์และเรียนรู้ไวมาก แต่ถ้าต้องการ Dependency Injection, Fiber Concurrency และ Structured Telemetry ครบชุดในเฟรมเวิร์กเดียว ลองดูแนวทางของ `Effect` ควบคู่กันได้

## สรุป

`neverthrow` ช่วยเปลี่ยน Error ที่เคยมองไม่เห็นใน TypeScript ให้กลายเป็นข้อมูลที่มี Type ชัดเจน ตรวจสอบได้ตั้งแต่ตอน Compile ด้วย `fromThrowable`, `fromPromise`, `ResultAsync`, `combineWithAllErrors` และ `safeTry` โค้ด Business Logic จะอ่านง่ายขึ้น คาดเดาพฤติกรรมได้ และลดบั๊กจาก Unhandled Exception ใน Production ได้อย่างเป็นรูปธรรม
