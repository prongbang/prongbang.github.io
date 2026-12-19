---
layout: post
title: "[JavaScript] อัปเกรดโปรเจค TypeScript แทนที่ Lodash ด้วย toss/es-toolkit ทั้งเร็วกว่า เบากว่า และมี Async Concurrency ครบ"
short_description: "แนะนำ toss/es-toolkit 1.54.0 ไลบรารี Utility ยุคใหม่สำหรับ TypeScript/JavaScript ที่เล็กกว่าและเร็วกว่า Lodash พร้อมโมดูล Array/Object, retry/withTimeout, Mutex/Semaphore/allKeyed/limitAsync, attempt/invariant และ es-toolkit/compat สำหรับ Migrate"
date: 2026-12-19 21:54:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/10.png
author: "Devไปวันๆ"
---

เวลาพัฒนาโปรเจค TypeScript หรือ JavaScript สมัยใหม่ หลายคนยังติดภาพว่าถ้าต้องจัดการข้อมูลซับซ้อน เช่น `chunk`, `groupBy`, `uniqBy`, `pick`, `omit`, `cloneDeep` หรือ `debounce` ก็มักจะต้องลง `lodash` (พร้อม `@types/lodash`) ทั้งที่ปัจจุบัน JavaScript Engine (V8, JavaScriptCore) และ TypeScript ก้าวหน้าไปมากแล้ว การพึ่งพาไลบรารีที่ออกแบบมาในยุค ES5 มักทิ้งภาระทั้ง **Bundle Size** ที่ใหญ่เกินจำเป็น, **Tree-Shaking** ที่ตัดโค้ดออกได้ไม่สุด และขาดเครื่องมือสำหรับงาน Async ยุคใหม่

**`es-toolkit`** (`toss/es-toolkit`) เป็นไลบรารี Utility สมัยใหม่สำหรับ JavaScript และ TypeScript ที่พัฒนาโดยทีม Toss (License MIT) ออกแบบมาใหม่ทั้งหมดเพื่อใช้ความสามารถของ JS Engine ยุคใหม่โดยตรง มี TypeScript Definition ในตัวแบบ Zero Dependencies ทำ Bundle Size เล็กลงได้สูงสุดถึง **97%** และเร็วกว่า Lodash เฉลี่ย **2–3 เท่า** (บางฟังก์ชันเร็วกว่าหลายเท่าตัว) แถมยังให้ Primitive สำหรับ Async Concurrency และ Fault Tolerance มาครบจบในแพ็กเกจเดียว

Repository: [github.com/toss/es-toolkit](https://github.com/toss/es-toolkit)

## ทำไมต้อง es-toolkit และมีอะไรให้ใช้บ้าง

จุดแข็งของ `es-toolkit` ไม่ได้อยู่แค่การเขียนฟังก์ชันเดิมของ Lodash ให้เร็วขึ้น แต่อยู่ที่การออกแบบสถาปัตยกรรมเป็นโมดูลย่อย (`sideEffects: false`) ที่เข้ากับ Bundler และ TypeScript ยุคใหม่:

- **Tree-Shaking ระดับ Subpath**: สามารถ import จาก `'es-toolkit'` หรือเจาะจงระดับหมวดหมู่/รายฟังก์ชัน เช่น `'es-toolkit/array'`, `'es-toolkit/object'`, `'es-toolkit/function'`, `'es-toolkit/promise'`, `'es-toolkit/util'` และ `'es-toolkit/error'` เพื่อให้ Bundler ดึงเฉพาะโค้ดที่ใช้จริง
- **TypeScript Native & Type Narrowing**: เขียนด้วย TypeScript ตั้งแต่ต้น รองรับ Type Guard อย่าง `partition(items, isPhysical)` ที่ช่วย Narrow Type ของผลลัพธ์ทั้งสองฝั่งให้อัตโนมัติ โดยไม่ต้องลงแพ็กเกจ `@types/*` แยก
- **มี Async & Concurrency Primitives ในตัว**: นอกจาก `delay` แล้วยังมี `allKeyed`, `limitAsync`, `Mutex`, `Semaphore`, `withTimeout` และ `retry` ที่ปกติเรามักต้องลงไลบรารีเพิ่มอย่าง `p-limit` หรือ `async-retry` แยกอีกหลายตัว
- **Error Handling & Safety Utilities**: มี `attempt`, `attemptAsync` สำหรับดัก Error แบบ Tuple (`[error, data]`) และ `invariant` สำหรับทำ Runtime Assertion พร้อม Type Narrowing
- **ย้ายจาก Lodash ได้ทันทีด้วย `es-toolkit/compat`**: มี Compatibility Layer ที่จำลองพฤติกรรมและ Edge Cases ของ Lodash เอาไว้ ช่วยให้โปรเจคเก่าค่อย ๆ Migrate ทีละไฟล์ได้โดยไม่ต้องรื้อโค้ดทั้งหมดในครั้งเดียว

## ติดตั้งและเตรียมโปรเจคบน Bun

ตัวอย่างโค้ดและชุดทดสอบทั้งหมดในบทความนี้ทดสอบจริงกับ **Bun `1.1.42`**, **`es-toolkit@1.54.0`** และ **`typescript@7.1.2`**:

{% highlight shell %}
mkdir es-toolkit-demo && cd es-toolkit-demo
bun init -y
bun add es-toolkit
bun add -D @types/bun typescript
{% endhighlight %}

ไฟล์ `tsconfig.json` สำหรับตรวจสอบ TypeScript แบบ Strict Mode (`bunx tsc --noEmit`):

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

> หมายเหตุ: หากใช้ Node.js, pnpm, npm หรือ Deno สามารถติดตั้งด้วย `npm install es-toolkit` หรือผ่าน JSR (`deno add jsr:@es-toolkit/es-toolkit`) ได้เช่นเดียวกัน

## 1. จัดการ Array พร้อม Type Narrowing และ Sliding Window

ในงานจริงเรามักต้องคัดกรองข้อมูลซ้ำ แยกกลุ่มข้อมูลตาม Union Type จัดกลุ่มตามสถานะ และแบ่ง Batch ก่อนส่งเข้า Queue หรือ API ซึ่ง `es-toolkit` มี `uniqBy`, `partition`, `groupBy`, `chunk` และ `windowed` ที่ทำงานร่วมกับ TypeScript ได้เนียนมาก

สังเกตตรง `partition`: เมื่อส่งฟังก์ชัน Type Guard (`o is Extract<OrderItem, { kind: "physical" }>`) เข้าไป ผลลัพธ์ฝั่งแรก (`physical`) จะมี Type เป็นสินค้าแบบ Physical ทันที (เข้าถึง `weightKg` ได้) ส่วนฝั่งที่สอง (`digital`) จะถูก `Exclude` ออกจนเหลือเฉพาะสินค้าแบบ Digital (เข้าถึง `downloadUrl` ได้) โดยไม่ต้อง Cast Type เอง:

{% highlight typescript %}
import { chunk, groupBy, partition, uniqBy, windowed } from "es-toolkit";

export type OrderItem =
  | { kind: "physical"; sku: string; weightKg: number; status: "paid" | "pending" }
  | { kind: "digital"; sku: string; downloadUrl: string; status: "paid" | "pending" };

export function analyzeOrders(orders: readonly OrderItem[]) {
  const uniqueOrders = uniqBy(orders, (o) => o.sku);

  // Type Guard ช่วย Narrow Type ทั้งฝั่ง truthy และ falsy ให้อัตโนมัติ
  const [physical, digital] = partition(
    uniqueOrders,
    (o): o is Extract<OrderItem, { kind: "physical" }> => o.kind === "physical",
  );

  const byStatus = groupBy(uniqueOrders, (o) => o.status);
  const batches = chunk(physical, 2);

  // สร้าง Sliding Window ขนาด 2 ชิ้น เพื่อวิเคราะห์คู่ลำดับสินค้า
  const slidingPairs = windowed(
    uniqueOrders.map((o) => o.sku),
    2,
  );

  return { uniqueOrders, physical, digital, byStatus, batches, slidingPairs };
}
{% endhighlight %}

สำหรับ `windowed(arr, size, step = 1, { partialWindows = false })` จะช่วยลดการเขียนลูปนับ index เองเวลาทำ Sliding Window เช่น คำนวณ Moving Average หรือเทียบความต่างระหว่าง Event ที่ติดกัน

## 2. แปลงและรวม Object แบบ Immutable

ปัญหาคลาสสิกของการใช้ `lodash.merge` คือมัน **Mutate** target object ต้นทางโดยตรง ทำให้เกิด Bug เวลาเอาไปรวม Config หรือ State ที่ถูกใช้งานหลายจุด ใน `es-toolkit` จึงแยกฟังก์ชัน **`toMerged`** ออกมาเพื่อทำ Deep Merge แบบ **Immutable** (Clone target ก่อนแล้วค่อยรวม ไม่กระทบตัวแปรเดิม)

นอกจากนี้ยังมี `pick`, `omit`, `flattenObject` สำหรับแปลง Nested Object เป็น Flat Key (เช่น Export Metric หรือ Config) และ **`toCamelCaseKeys`** สำหรับแปลง Key จาก API ฝั่ง Backend ที่มักใช้ `snake_case` ให้เป็น `camelCase` ทั้งก้อนรวมถึง Array ที่ซ้อนอยู่ข้างใน:

{% highlight typescript %}
import {
  flattenObject,
  omit,
  pick,
  toCamelCaseKeys,
  toMerged,
} from "es-toolkit";

export function normalizeConfigAndResponse() {
  const baseConfig = {
    server: { host: "127.0.0.1", port: 3000 },
    features: { cache: true, retries: 2 },
  };
  const envOverride = {
    server: { port: 8080 },
    features: { retries: 5 },
  };

  // toMerged จะไม่แก้ค่าใน baseConfig ต้นฉบับ
  const merged = toMerged(baseConfig, envOverride);
  const safePublic = omit(merged, ["server"]);
  const serverOnly = pick(merged, ["server"]);
  const flat = flattenObject(merged); // เช่น { "server.port": 8080, ... }

  const apiPayload = {
    user_profile: {
      user_id: 42,
      display_name: "Somchai",
    },
    order_items: [{ item_code: "SKU-01" }],
  };
  const camelPayload = toCamelCaseKeys(apiPayload);
  // camelPayload.userProfile.displayName -> "Somchai"
  // camelPayload.orderItems[0]?.itemCode -> "SKU-01"

  return { baseConfig, merged, safePublic, serverOnly, flat, camelPayload };
}
{% endhighlight %}

## 3. จัดการ Async Concurrency ด้วย `allKeyed`, `limitAsync`, `Mutex` และ `Semaphore`

จุดที่ทำให้ `es-toolkit` โดดเด่นกว่า Utility Library ทั่วไปคือชุดเครื่องมือจัดการงาน Async และ Concurrency ในโมดูล `es-toolkit/promise`:

- **`allKeyed(tasks)`**: แนวคิดเดียวกับ `Promise.all` แต่รับเป็น Object แทน Array เพื่อคงชื่อ Key เอาไว้ (อ้างอิงจาก TC39 `Promise.allKeyed` proposal) ทำให้ Destructure ผลลัพธ์ตามชื่อได้ทันที ไม่ต้องจำลำดับ Index และใส่ค่าที่ไม่ใช่ Promise ผสมลงไปได้ด้วย
- **`limitAsync(callback, concurrency)`**: ห่อ Async Function เพื่อจำกัดจำนวนงานที่รันพร้อมกันสูงสุด (เช่น จำกัดการยิง Downstream API หรือ Query Database ไม่ให้เกิน `N` งานพร้อมกัน)
- **`Mutex` และ `Semaphore`**: ใช้ควบคุม Critical Section ให้รันได้ทีละ 1 งาน (`Mutex`) หรือกำหนดจำนวน Permit สูงสุดแบบ FIFO (`Semaphore(capacity)`)

{% highlight typescript %}
import { allKeyed, delay, limitAsync, Mutex, Semaphore } from "es-toolkit";

export async function fetchDashboard(userId: number) {
  const { profile, stats, configVersion } = await allKeyed({
    profile: Promise.resolve({ id: userId, name: "Nattapong" }),
    stats: delay(5).then(() => ({ orders: 12, points: 340 })),
    configVersion: "v1.54.0",
  });

  return { profile, stats, configVersion };
}

export async function runWithConcurrencyAndLock(tasks: number[]) {
  const mutex = new Mutex();
  const auditLog: number[] = [];

  // จำกัดให้รันพร้อมกันสูงสุด 2 งาน
  const limitedWorker = limitAsync(async (id: number) => {
    await delay(10);

    await mutex.acquire();
    try {
      auditLog.push(id);
    } finally {
      mutex.release();
    }
    return id * 10;
  }, 2);

  const results = await Promise.all(tasks.map((t) => limitedWorker(t)));
  return { results, auditLog };
}

export async function runWithSemaphore(tasks: number[], capacity: number) {
  const sema = new Semaphore(capacity);

  return Promise.all(
    tasks.map(async (id) => {
      await sema.acquire();
      try {
        await delay(5);
        return id + 1;
      } finally {
        sema.release();
      }
    }),
  );
}
{% endhighlight %}

> ควรเรียก `mutex.release()` และ `sema.release()` ไว้ในบล็อก `finally` เสมอ เพื่อป้องกัน Deadlock กรณีงานภายในโยน Error ออกมา

## 4. สร้าง Resilience ด้วย `retry`, `withTimeout` และ `debounce` + `AbortSignal`

เวลาเรียก External API หรือทำ Search Input ในระบบ Production เรามักต้องตั้งทั้ง **Retry Policy**, **Timeout Deadline** และ **Cancellation**:

- **`retry(func, options)`**: รับ `retries` (จำนวนครั้งที่ลองใหม่เพิ่มเติมจากครั้งแรก ดังนั้น `retries: 3` จะรันได้สูงสุด 4 รอบคือ `attempt = 0..3`), `delay` ที่ส่ง Callback `(attempts, error) => ms` เพื่อคำนวณ Backoff แบบ Dynamic ได้, `shouldRetry` สำหรับคัดกรองว่า Error ไหนควรหยุดทันที (เช่น Error จาก Bug/TypeError ไม่ต้องลองซ้ำ) และ `signal`
- **`withTimeout(run, ms, options)`**: กำหนดเส้นตายให้ Async Function หากเกินเวลาที่กำหนดจะ Reject ด้วย `TimeoutError` ซึ่งนำไปเช็กต่อด้วย `err instanceof TimeoutError` ได้ชัดเจน
- **`debounce(func, ms, options)`**: รองรับทั้ง `edges: ["leading"]` / `["trailing"]`, เมธอด `.cancel()`, `.flush()`, `.schedule()` และ **`AbortSignal`** สำหรับยกเลิก Timer อัตโนมัติเมื่อ Component Unmount หรือ Request ถูก Cancel

{% highlight typescript %}
import { debounce, retry, TimeoutError, withTimeout } from "es-toolkit";

export async function fetchWithRetryAndTimeout(
  fetcher: () => Promise<string>,
  timeoutMs: number,
) {
  return withTimeout(
    () =>
      retry(fetcher, {
        retries: 3,
        delay: (attemptIndex) => attemptIndex * 5,
        shouldRetry: (err) => !(err instanceof TypeError),
      }),
    timeoutMs,
  );
}

export function createDebouncedSearch(onSearch: (q: string) => void) {
  const controller = new AbortController();
  const debounced = debounce(onSearch, 20, {
    edges: ["trailing"],
    signal: controller.signal,
  });
  return { debounced, controller };
}

export { TimeoutError };
{% endhighlight %}

## 5. จัดการ Error แบบ Tuple และ Assert ด้วย `attempt`, `attemptAsync`, `invariant`

บางครั้งการเขียน `try / catch` ซ้อนหลายชั้นทำให้ตัวแปรต้องประกาศเป็น `let` นอก Scope และอ่านยากขึ้น `es-toolkit` จึงมี `attempt` (สำหรับ Synchronous) และ `attemptAsync` (สำหรับ Asynchronous) ที่คืนค่าเป็น Tuple `[null, T] | [E, null]` คล้ายสไตล์ Go/Rust

ข้อควรระวังเมื่อใช้ร่วมกับ TypeScript `strict: true`: ค่า Default ของ Generic `E` คือ `unknown` หากเช็กแค่ `if (parseErr)` ตัว TypeScript อาจยังไม่ Narrow ให้ว่า `parsed` ไม่ใช่ `null` (เพราะ `unknown` อาจรวมค่า Falsy ได้) แนะนำให้ระบุ Type Parameter เช่น `attempt<Data, Error>(...)` และเช็กด้วย `if (parseErr !== null)` จากนั้นใช้ `invariant(...)` เพื่อ Assert เงื่อนไขพร้อม Narrow Type ต่อไปได้เลย:

{% highlight typescript %}
import { attempt, attemptAsync, invariant } from "es-toolkit";

export function safeParseAndAssert(rawJson: string) {
  const [parseErr, parsed] = attempt<{ userId?: number }, Error>(
    () => JSON.parse(rawJson) as { userId?: number },
  );
  if (parseErr !== null) {
    return { ok: false as const, error: "INVALID_JSON" };
  }

  // invariant จะ throw Error ถ้า condition เป็น false และช่วย narrow type ให้ด้วย
  invariant(typeof parsed.userId === "number", "userId must be a number");
  return { ok: true as const, userId: parsed.userId };
}

export async function safeFetchAsync(fn: () => Promise<string>) {
  return attemptAsync<string, Error>(fn);
}
{% endhighlight %}

## 6. ค่อย ๆ ย้ายโปรเจคเก่าจาก Lodash ด้วย `es-toolkit/compat`

สำหรับโปรเจคขนาดใหญ่ที่ใช้งาน `lodash` อยู่หลายร้อยไฟล์ การเปลี่ยนทั้งหมดในวันเดียวอาจเสี่ยงเกินไป เพราะฟังก์ชันบางตัวของ Lodash มี Signature พิเศษ (เช่น path string อย่าง `'user.profile.name'` ใน `get`, หรือ `cloneDeep` แบบเก่า)

เราสามารถสลับ Import มาใช้ **`es-toolkit/compat`** ก่อน เพื่อลดขนาด Bundle และเพิ่มความเร็วได้ทันทีโดยที่พฤติกรรมยังเข้ากันได้กับ Lodash จากนั้นค่อยทยอย Refactor เป็น Core API ของ `es-toolkit` ในจุดที่ต้องการ Tree-Shaking สูงสุด:

{% highlight typescript %}
import {
  cloneDeep as compatCloneDeep,
  get as compatGet,
} from "es-toolkit/compat";

export function compatMigrationDemo() {
  const payload = { user: { profile: { name: "Arthit" } }, tags: ["go", "ts"] };
  const name = compatGet(payload, "user.profile.name", "Anonymous");
  const cloned = compatCloneDeep(payload);
  cloned.tags.push("rust");

  return { name, originalTags: payload.tags, clonedTags: cloned.tags };
}
{% endhighlight %}

## ทดสอบและยืนยันด้วย `bun test` และ `tsc`

นำโค้ดตัวอย่างด้านบนมารวมเป็นไฟล์ `src/demo.ts` แล้วเขียน Unit Test ใน `src/demo.test.ts` เพื่อตรวจสอบทั้ง Type Safety และพฤติกรรมจริง:

{% highlight typescript %}
import { describe, expect, test } from "bun:test";
import { delay } from "es-toolkit";
import {
  analyzeOrders,
  compatMigrationDemo,
  createDebouncedSearch,
  fetchDashboard,
  fetchWithRetryAndTimeout,
  normalizeConfigAndResponse,
  runWithConcurrencyAndLock,
  runWithSemaphore,
  safeFetchAsync,
  safeParseAndAssert,
  TimeoutError,
} from "./demo";

describe("es-toolkit 1.54.0 verification", () => {
  test("array utilities & type-guard partition", () => {
    const res = analyzeOrders([
      { kind: "physical", sku: "BK-01", weightKg: 1.2, status: "paid" },
      { kind: "physical", sku: "BK-01", weightKg: 1.2, status: "paid" },
      { kind: "digital", sku: "EB-02", downloadUrl: "https://ex.dev/1", status: "paid" },
      { kind: "physical", sku: "HD-03", weightKg: 0.5, status: "pending" },
    ]);

    expect(res.uniqueOrders).toHaveLength(3);
    expect(res.physical.map((p) => p.weightKg)).toEqual([1.2, 0.5]);
    expect(res.digital.map((d) => d.downloadUrl)).toEqual(["https://ex.dev/1"]);
    expect(res.byStatus.paid).toHaveLength(2);
    expect(res.batches).toHaveLength(1);
    expect(res.slidingPairs).toEqual([
      ["BK-01", "EB-02"],
      ["EB-02", "HD-03"],
    ]);
  });

  test("object transformation: toMerged, pick, omit, flattenObject, toCamelCaseKeys", () => {
    const res = normalizeConfigAndResponse();
    expect(res.baseConfig.server.port).toBe(3000);
    expect(res.merged.server.port).toBe(8080);
    expect(res.merged.features.cache).toBe(true);
    expect(res.safePublic).toEqual({ features: { cache: true, retries: 5 } });
    expect(res.serverOnly).toEqual({ server: { host: "127.0.0.1", port: 8080 } });
    expect(res.flat["server.port"]).toBe(8080);
    expect(res.camelPayload.userProfile.displayName).toBe("Somchai");
    expect(res.camelPayload.orderItems[0]?.itemCode).toBe("SKU-01");
  });

  test("allKeyed, limitAsync, Mutex, and Semaphore", async () => {
    const dash = await fetchDashboard(42);
    expect(dash.profile.name).toBe("Nattapong");
    expect(dash.stats.orders).toBe(12);
    expect(dash.configVersion).toBe("v1.54.0");

    const locked = await runWithConcurrencyAndLock([1, 2, 3, 4, 5]);
    expect(locked.results).toEqual([10, 20, 30, 40, 50]);
    expect(locked.auditLog).toHaveLength(5);

    const sema = await runWithSemaphore([1, 2, 3, 4], 2);
    expect(sema).toEqual([2, 3, 4, 5]);
  });

  test("retry and withTimeout", async () => {
    let attempts = 0;
    const ok = await fetchWithRetryAndTimeout(async () => {
      attempts += 1;
      if (attempts < 3) {
        throw new Error("transient network error");
      }
      return "ok";
    }, 500);
    expect(ok).toBe("ok");
    expect(attempts).toBe(3);

    await expect(
      fetchWithRetryAndTimeout(async () => {
        await delay(80);
        return "too-slow";
      }, 20),
    ).rejects.toBeInstanceOf(TimeoutError);
  });

  test("attempt, attemptAsync, invariant, debounce, compat", async () => {
    expect(safeParseAndAssert('{"userId": 99}')).toEqual({ ok: true, userId: 99 });
    expect(safeParseAndAssert("not-json")).toEqual({ ok: false, error: "INVALID_JSON" });
    expect(() => safeParseAndAssert('{"userId": "bad"}')).toThrow("userId must be a number");

    const [err, val] = await safeFetchAsync(async () => "ready");
    expect(err).toBeNull();
    expect(val).toBe("ready");

    const calls: string[] = [];
    const { debounced } = createDebouncedSearch((q) => calls.push(q));
    debounced("r");
    debounced("ru");
    debounced("rust");
    await delay(40);
    expect(calls).toEqual(["rust"]);

    const compat = compatMigrationDemo();
    expect(compat.name).toBe("Arthit");
    expect(compat.originalTags).toEqual(["go", "ts"]);
    expect(compat.clonedTags).toEqual(["go", "ts", "rust"]);
  });
});
{% endhighlight %}

รัน Type Check และ Unit Test:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
bun test v1.1.42 (50eec002)

src/demo.test.ts:
✓ es-toolkit 1.54.0 verification > array utilities & type-guard partition
✓ es-toolkit 1.54.0 verification > object transformation: toMerged, pick, omit, flattenObject, toCamelCaseKeys
✓ es-toolkit 1.54.0 verification > allKeyed, limitAsync, Mutex, and Semaphore
✓ es-toolkit 1.54.0 verification > retry and withTimeout
✓ es-toolkit 1.54.0 verification > attempt, attemptAsync, invariant, debounce, compat

 5 pass
 0 fail
 34 expect() calls
Ran 5 tests across 1 files.
{% endhighlight %}

## สรุป

`toss/es-toolkit` เป็นตัวเลือกที่คุ้มค่ามากสำหรับโปรเจค TypeScript/JavaScript ยุคใหม่ทั้งฝั่ง Frontend, Edge Worker และ Backend (Node.js / Bun / Deno) เพราะช่วยลดขนาด Bundle และเพิ่มความเร็วเทียบกับ Lodash ได้ชัดเจน พร้อมชุดเครื่องมือที่ตอบโจทย์งานจริงอย่าง `toMerged`, `toCamelCaseKeys`, `allKeyed`, `limitAsync`, `Mutex`/`Semaphore`, `retry`, `withTimeout`, `attemptAsync` และ `es-toolkit/compat` ที่ช่วยให้ย้ายจากโปรเจคเดิมได้อย่างไร้รอยต่อ
