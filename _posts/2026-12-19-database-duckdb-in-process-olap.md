---
layout: post
title: "[Database] วิเคราะห์ข้อมูลความเร็วสูงด้วย DuckDB 2.0 และ @duckdb/node-api บน TypeScript"
short_description: "แนะนำ duckdb/duckdb และ @duckdb/node-api (DuckDB Node Neo) ฐานข้อมูล OLAP แบบ In-Process เวอร์ชัน 2.0 พร้อมตัวอย่างการโหลดข้อมูลด้วย Appender, คิวรี VARIANT, Window Function + QUALIFY, PIVOT, อ่าน CSV/Parquet แบบ Zero-ETL และทดสอบด้วย bun test"
date: 2026-12-19 19:45:00 +0700
categories: [database]
tags: [database]
cover_image: /assets/images/database/2.png
author: "Devไปวันๆ"
---

เวลาที่เราต้องทำระบบวิเคราะห์ข้อมูล (Analytics), Dashboard สรุปยอดขาย, หรือประมวลผลไฟล์ CSV/JSON/Parquet ขนาดใหญ่ใน Backend ด้วย Node.js หรือ TypeScript ปัญหาที่เจอบ่อยคือฐานข้อมูลสาย OLTP อย่าง PostgreSQL หรือ SQLite ออกแบบมาสำหรับการอ่านเขียนรายแถว (Row-oriented) เมื่อเจอคำสั่ง `GROUP BY`, `SUM`, `Window Function` หรือ `PIVOT` บนข้อมูลจำนวนมากมักเริ่มช้า หรือไม่ก็ต้องตั้ง Data Warehouse แยกให้วุ่นวาย

`DuckDB` (`duckdb/duckdb`) เป็นฐานข้อมูลสาย **OLAP (Online Analytical Processing)** แบบ In-Process ที่ฝังตัวรันในโปรเซสเดียวกับแอปพลิเคชันคล้าย SQLite แต่เก็บข้อมูลและประมวลผลแบบ **Columnar + Vectorized Execution** จึงรันงานวิเคราะห์ข้อมูลได้เร็วมากโดยไม่ต้องตั้ง Server แยก และในฝั่ง JavaScript/TypeScript ปัจจุบันก็มี client รุ่นใหม่อย่าง **`@duckdb/node-api`** (`duckdb/duckdb-node-neo`) ที่เขียนครอบ DuckDB C API โดยตรงพร้อมรองรับ Async/Await และ TypeScript เต็มรูปแบบ

Repository: [github.com/duckdb/duckdb](https://github.com/duckdb/duckdb) และ [github.com/duckdb/duckdb-node-neo](https://github.com/duckdb/duckdb-node-neo)

## DuckDB 2.0 และ @duckdb/node-api คืออะไร

`DuckDB` ถูกออกแบบให้เป็น "SQLite สำหรับงาน Analytics" โดยไม่ต้องพึ่ง external process หรือ cluster ใด ๆ ส่วน **`@duckdb/node-api`** (DuckDB Node Neo) คือ official Node-API client รุ่นใหม่ที่มาแทนแพ็กเกจ `duckdb` ตัวเก่า

จุดเด่นสำคัญที่ทำให้ DuckDB 2.0 น่าใช้งานมากในโปรเจคยุคใหม่:

- **In-Process Columnar OLAP**: ประมวลผลแบบ Vectorized Engine ในหน่วยความจำของโปรเซสเดียว ลด overhead ของ network round-trip และใช้ CPU cache ได้คุ้มค่า
- **Zero-ETL Query บนไฟล์ตรง ๆ**: ใช้ SQL คิวรีไฟล์ `CSV`, `JSON` และ `Apache Parquet` ได้ทันทีผ่าน `read_csv`, `read_json`, `read_parquet` หรือแปลงข้อมูลออกเป็น Parquet ด้วย `COPY ... TO ... (FORMAT PARQUET)`
- **ชนิดข้อมูล `VARIANT` สำหรับ Semi-Structured Data**: ใน DuckDB 2.0 รองรับคอลัมน์แบบ `VARIANT` ที่เก็บโครงสร้างข้อมูลแบบยืดหยุ่นคล้าย JSON/Object และดึงฟิลด์ออกมาด้วย dot notation เช่น `payload.device::VARCHAR`
- **SQL Analytical Syntax ที่อ่านง่าย**: รองรับ `QUALIFY` สำหรับกรองผลลัพธ์จาก Window Function โดยไม่ต้องห่อ Subquery และมี `PIVOT` / `UNPIVOT` ในตัว
- **DuckDB Node Neo (`@duckdb/node-api`)**: รองรับ `DuckDBInstance.fromCache()` เพื่อแชร์ instance ภายในโปรเซสเดียวกันโดยไม่ชน file lock, มี `DuckDBAppender` สำหรับ bulk insert ความเร็วสูง และแยก method ดึงผลลัพธ์ชัดเจนทั้ง `getRowObjectsJS()` และ `getRowObjectsJson()`

## ติดตั้งและเตรียมโปรเจค TypeScript บน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ Bun `1.1.42`, `@duckdb/node-api@2.0.1-r.1` (DuckDB Engine `v2.0.1`), `typescript@7.1.2`, `@types/bun@1.5.0` และ `@types/node@26.6.12`

สร้างโปรเจคใหม่และติดตั้งแพ็กเกจด้วย `bun`:

{% highlight shell %}
mkdir duckdb-demo && cd duckdb-demo
bun init -y
bun add @duckdb/node-api
bun add -D typescript @types/bun @types/node
{% endhighlight %}

ตรวจสอบ `tsconfig.json` ให้เปิด `strict: true` และระบุ `"types": ["bun", "node"]` เพื่อให้อ้างอิง type ของทั้ง `bun:test` และ `node:*` ได้ครบถ้วน:

{% highlight json %}
{
  "compilerOptions": {
    "lib": ["ESNext", "DOM"],
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "types": ["bun", "node"],
    "strict": true,
    "skipLibCheck": true,
    "noEmit": true
  }
}
{% endhighlight %}

## การใช้งานพื้นฐาน: Instance, Appender, VARIANT และ Analytical SQL

รูปแบบการใช้งาน `@duckdb/node-api` แบ่งวงจรชีวิตออกเป็น 3 ชั้นหลัก:

1. **`DuckDBInstance.create(':memory:')`** (หรือระบุ path ไฟล์ `.duckdb` สำหรับเก็บลงดิสก์)
2. **`instance.connect()`** เพื่อเปิด `DuckDBConnection`
3. **`conn.run(...)` / `conn.runAndReadAll(...)` / `conn.createAppender(...)`** สำหรับรันคำสั่ง SQL และโหลดข้อมูลจำนวนมาก

จุดที่ควรระวังสำหรับคอลัมน์ `VARIANT` เมื่อใช้ `DuckDBAppender` คือถ้าส่งเป็น `appendVarchar('{"device":"ios"}')` ตัว DuckDB จะเก็บค่านั้นเป็น string literal ภายใน `VARIANT` ไม่ใช่ object จึงต้องห่อด้วย `variantValue(structValue(...))` จาก `@duckdb/node-api` เพื่อให้เข้าถึงฟิลด์แบบ `payload.device::VARCHAR` ได้ทันที

สร้างไฟล์ `index.ts` เพื่อทดสอบตั้งแต่การโหลดข้อมูลด้วย `DuckDBAppender`, การคิวรีด้วย Window Function + `QUALIFY`, `PIVOT`, การอ่าน CSV แล้วแปลงเป็น Parquet และ `PreparedStatement`:

{% highlight typescript %}
import { DuckDBInstance, type DuckDBValue, structValue, variantValue } from '@duckdb/node-api';
import { mkdirSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';

const dataDir = './data';
mkdirSync(dataDir, { recursive: true });

async function main() {
  const instance = await DuckDBInstance.create(':memory:', { threads: '4' });
  const conn = await instance.connect();

  try {
    // 1. ตรวจสอบเวอร์ชันของ DuckDB Engine
    const verReader = await conn.runAndReadAll('SELECT version() AS duckdb_version');
    console.log('Version:', verReader.getRowObjectsJson());

    // 2. สร้างตารางพร้อมคอลัมน์ VARIANT (DuckDB 2.0) และ Bulk Insert ด้วย Appender
    await conn.run(`
      CREATE TABLE events (
        event_id INTEGER,
        user_id VARCHAR,
        action VARCHAR,
        amount DOUBLE,
        payload VARIANT
      )
    `);

    const appender = await conn.createAppender('events');
    const sampleEvents: Array<{
      id: number;
      user: string;
      action: string;
      amount: number;
      payload: Record<string, DuckDBValue>;
    }> = [
      { id: 1, user: 'u-01', action: 'view', amount: 0, payload: { device: 'ios', plan: 'free' } },
      { id: 2, user: 'u-01', action: 'purchase', amount: 1290.5, payload: { device: 'ios', coupon: 'WELCOME' } },
      { id: 3, user: 'u-02', action: 'purchase', amount: 450.0, payload: { device: 'web', plan: 'pro' } },
      { id: 4, user: 'u-02', action: 'purchase', amount: 890.0, payload: { device: 'web', plan: 'pro' } },
      { id: 5, user: 'u-03', action: 'purchase', amount: 2490.0, payload: { device: 'android', plan: 'team' } },
    ];

    for (const ev of sampleEvents) {
      appender.appendInteger(ev.id);
      appender.appendVarchar(ev.user);
      appender.appendVarchar(ev.action);
      appender.appendDouble(ev.amount);
      appender.appendVariant(variantValue(structValue(ev.payload)));
      appender.endRow();
    }
    appender.flushSync();
    appender.closeSync();

    // 3. Query ด้วย Window Function + QUALIFY + VARIANT field extraction + Named Parameters
    const topReader = await conn.runAndReadAll(
      `
      SELECT
        event_id,
        user_id,
        payload.device::VARCHAR AS device,
        amount,
        SUM(amount) OVER (PARTITION BY user_id) AS user_total,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC)::INTEGER AS rn
      FROM events
      WHERE action = $action AND amount >= $min_amount
      QUALIFY rn = 1
      ORDER BY amount DESC
      `,
      { action: 'purchase', min_amount: 400 }
    );
    console.log('Top purchases:', topReader.getRowObjectsJson());

    // 4. PIVOT ยอดขายตาม action และ device
    const pivotReader = await conn.runAndReadAll(`
      PIVOT (
        SELECT action, payload.device::VARCHAR AS device, amount
        FROM events
      )
      ON device
      USING SUM(amount)
      GROUP BY action
    `);
    console.log('Pivot:', pivotReader.getRowObjectsJson());

    // 5. อ่าน CSV โดยตรง (Zero-ETL) และ Export เป็น Parquet
    const csvPath = join(dataDir, 'orders.csv');
    const parquetPath = join(dataDir, 'orders.parquet');
    writeFileSync(
      csvPath,
      [
        'order_id,category,total,region',
        'ORD-1,cloud,1200,BKK',
        'ORD-2,ai,3500,BKK',
        'ORD-3,cloud,800,CNX',
      ].join('\n')
    );

    await conn.run(
      `COPY (SELECT * FROM read_csv($csv_path, header = true)) TO '${parquetPath}' (FORMAT PARQUET)`,
      { csv_path: csvPath }
    );

    const parquetReader = await conn.runAndReadAll(
      `
      SELECT
        category,
        COUNT(*)::INTEGER AS order_count,
        SUM(total)::DOUBLE AS revenue
      FROM read_parquet($parquet_path)
      GROUP BY category
      ORDER BY revenue DESC
      `,
      { parquet_path: parquetPath }
    );
    console.log('Parquet aggregation:', parquetReader.getRowObjectsJson());

    // 6. Prepared Statement สำหรับ Query ที่เรียกซ้ำบ่อย
    const stmt = await conn.prepare(
      'SELECT event_id, amount FROM events WHERE user_id = $1 AND amount > $2 ORDER BY event_id'
    );
    try {
      stmt.bindVarchar(1, 'u-02');
      stmt.bindDouble(2, 400);
      const prepReader = await stmt.runAndReadAll();
      console.log('Prepared rows:', prepReader.getRowObjectsJson());
    } finally {
      stmt.destroySync();
    }
  } finally {
    conn.closeSync();
    instance.closeSync();
  }
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
{% endhighlight %}

เมื่อรันด้วย `bun run index.ts` จะได้ผลลัพธ์ดังนี้:

{% highlight text %}
Version: [
  {
    duckdb_version: "v2.0.1",
  }
]
Top purchases: [
  {
    event_id: 5,
    user_id: "u-03",
    device: "android",
    amount: 2490,
    user_total: 2490,
    rn: 1,
  }, {
    event_id: 2,
    user_id: "u-01",
    device: "ios",
    amount: 1290.5,
    user_total: 1290.5,
    rn: 1,
  }, {
    event_id: 4,
    user_id: "u-02",
    device: "web",
    amount: 890,
    user_total: 1340,
    rn: 1,
  }
]
Pivot: [
  {
    action: "view",
    android: null,
    ios: 0,
    web: null,
  }, {
    action: "purchase",
    android: 2490,
    ios: 1290.5,
    web: 1340,
  }
]
Parquet aggregation: [
  {
    category: "ai",
    order_count: 1,
    revenue: 3500,
  }, {
    category: "cloud",
    order_count: 2,
    revenue: 2000,
  }
]
Prepared rows: [
  {
    event_id: 3,
    amount: 450,
  }, {
    event_id: 4,
    amount: 890,
  }
]
{% endhighlight %}

## ข้อควรรู้เรื่อง `getRowObjectsJS()` กับ `getRowObjectsJson()`

ใน `@duckdb/node-api` ตัว `DuckDBResultReader` มีเมธอดแปลงแถวเป็น object ให้เลือกใช้ตามบริบทของแอป:

| เมธอด | ชนิดข้อมูลที่คืน | เหมาะกับงานแบบไหน |
| --- | --- | --- |
| `getRowObjects()` | `DuckDBValue` (คลาสเฉพาะเช่น `DuckDBTimestampValue`) | ต้องการความแม่นยำระดับ nanosecond หรืออ่านค่าดิบจาก DuckDB |
| `getRowObjectsJS()` | JavaScript native types (`bigint`, `number`, `string`, `Date`) | ประมวลผลต่อในโค้ด TypeScript/JS (ระวัง `COUNT(*)` คืนเป็น `bigint` เช่น `1n`) |
| `getRowObjectsJson()` | JSON-safe types (`number`, `string`, `boolean`, `null`) | ส่งออกเป็น HTTP JSON response หรือเทียบกับ `expect().toEqual()` ใน unit test |

## ป้องกัน File Lock ด้วย `DuckDBInstance.fromCache()` และเขียน Test ด้วย `bun test`

หากใช้งาน DuckDB แบบไฟล์ถาวร (เช่น `analytics.duckdb`) ในเว็บเซิร์ฟเวอร์ที่มีหลาย module หรือหลาย endpoint เรียกเปิดไฟล์เดียวกัน การเรียก `DuckDBInstance.create(path)` ซ้ำซ้อนจะติด file lock ของ DuckDB ได้ ให้เปลี่ยนไปใช้ `DuckDBInstance.fromCache(path)` แทน เพื่อให้แต่ละส่วนได้ wrapper ที่แชร์ underlying database handle เดียวกันอย่างปลอดภัย

สร้างไฟล์ `duckdb.test.ts` เพื่อทดสอบทั้ง `DuckDBAppender`, `QUALIFY`, `VARIANT`, `DuckDBInstance.fromCache()` และการแปลง CSV เป็น Parquet:

{% highlight typescript %}
import { describe, expect, test } from 'bun:test';
import { DuckDBInstance, structValue, variantValue } from '@duckdb/node-api';
import { mkdtempSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

describe('DuckDB @duckdb/node-api analytics', () => {
  test('bulk appender, QUALIFY window query, and VARIANT extraction work cleanly', async () => {
    const instance = await DuckDBInstance.create(':memory:');
    const conn = await instance.connect();

    try {
      await conn.run(`
        CREATE TABLE orders (
          id INTEGER,
          customer VARCHAR,
          total DOUBLE,
          meta VARIANT
        )
      `);

      const appender = await conn.createAppender('orders');
      appender.appendInteger(1);
      appender.appendVarchar('alice');
      appender.appendDouble(500);
      appender.appendVariant(variantValue(structValue({ channel: 'mobile' })));
      appender.endRow();

      appender.appendInteger(2);
      appender.appendVarchar('alice');
      appender.appendDouble(1500);
      appender.appendVariant(variantValue(structValue({ channel: 'web', coupon: 'VIP' })));
      appender.endRow();

      appender.appendInteger(3);
      appender.appendVarchar('bob');
      appender.appendDouble(900);
      appender.appendVariant(variantValue(structValue({ channel: 'mobile' })));
      appender.endRow();

      appender.flushSync();
      appender.closeSync();

      const reader = await conn.runAndReadAll(
        `
        SELECT
          id,
          customer,
          meta.channel::VARCHAR AS channel,
          total,
          SUM(total) OVER (PARTITION BY customer) AS customer_total
        FROM orders
        WHERE total >= $min_total
        QUALIFY ROW_NUMBER() OVER (PARTITION BY customer ORDER BY total DESC) = 1
        ORDER BY total DESC
        `,
        { min_total: 400 }
      );

      expect(reader.getRowObjectsJson()).toEqual([
        { id: 2, customer: 'alice', channel: 'web', total: 1500, customer_total: 2000 },
        { id: 3, customer: 'bob', channel: 'mobile', total: 900, customer_total: 900 },
      ]);
    } finally {
      conn.closeSync();
      instance.closeSync();
    }
  });

  test('fromCache shares persistent file storage without lock conflict and queries Parquet', async () => {
    const dir = mkdtempSync(join(tmpdir(), 'duckdb-test-'));
    const dbFile = join(dir, 'analytics.duckdb');
    const csvFile = join(dir, 'sales.csv');
    const parquetFile = join(dir, 'sales.parquet');

    try {
      writeFileSync(csvFile, 'item,qty,price\nGPU,2,15000\nSSD,5,3000\n');

      const db1 = await DuckDBInstance.fromCache(dbFile);
      const db2 = await DuckDBInstance.fromCache(dbFile);
      const conn1 = await db1.connect();
      const conn2 = await db2.connect();

      try {
        await conn1.run(
          `COPY (SELECT item, qty * price AS subtotal FROM read_csv($csv, header = true)) TO '${parquetFile}' (FORMAT PARQUET)`,
          { csv: csvFile }
        );

        const reader = await conn2.runAndReadAll(
          `SELECT SUM(subtotal)::DOUBLE AS grand_total FROM read_parquet($pq)`,
          { pq: parquetFile }
        );
        expect(reader.getRowObjectsJson()).toEqual([{ grand_total: 45000 }]);
      } finally {
        conn2.closeSync();
        conn1.closeSync();
        db2.closeSync();
        db1.closeSync();
      }
    } finally {
      rmSync(dir, { recursive: true, force: true });
    }
  });
});
{% endhighlight %}

รันทดสอบและตรวจ TypeScript type check:

{% highlight shell %}
bun test
bunx tsc --noEmit
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
 2 pass
 0 fail
 2 expect() calls
Ran 2 tests across 1 files.
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้งานจริง

- **งาน OLAP vs OLTP**: `DuckDB` เหมาะกับงานวิเคราะห์, รายงาน, aggregation, ETL และ query ไฟล์ Parquet/CSV แต่ไม่เหมาะกับงาน transactional ที่มีการ `UPDATE`/`DELETE` รายแถวพร้อมกันจากหลาย client ถี่ ๆ (งานนั้นให้ใช้ PostgreSQL หรือ SQLite WAL)
- **ปิด Resource ใน `finally` เสมอ**: ฝั่ง `@duckdb/node-api` มีเมธอด `closeSync()` บน `DuckDBConnection`, `DuckDBAppender`, `DuckDBInstance` และ `destroySync()` บน `DuckDBPreparedStatement` เพื่อคืน native memory ทันทีไม่ให้รั่วไหลใน long-running service
- **Single-Writer File Lock**: แม้ `DuckDBInstance.fromCache()` จะช่วยแชร์ handle ภายในโปรเซสเดียวกันได้ แต่หากมีหลายโปรเซสเข้าถึงไฟล์ `.duckdb` เดียวกันพร้อมกัน ควรเปิดโหมด `access_mode: 'READ_ONLY'` สำหรับโปรเซสที่อ่านอย่างเดียว หรือแยก export ผลลัพธ์เป็นไฟล์ Parquet เพื่ออ่านร่วมกัน

## สรุป

`DuckDB 2.0` คู่กับ `@duckdb/node-api` ช่วยให้แอป TypeScript และ Bun มีเอนจินวิเคราะห์ข้อมูลระดับ OLAP ฝังอยู่ในตัวโดยไม่ต้องตั้ง cluster แยก ทั้งการโหลดข้อมูลความเร็วสูงผ่าน `DuckDBAppender`, การจัดการข้อมูลกึ่งโครงสร้างด้วย `VARIANT`, ฟีเจอร์ SQL อย่าง `QUALIFY` และ `PIVOT` รวมถึงการอ่านเขียนไฟล์ CSV/Parquet แบบ Zero-ETL ทำให้การสร้างระบบ reporting และ data pipeline ในโปรเจคขนาดกลางถึงใหญ่ทำได้กระชับและรวดเร็วขึ้นมาก
