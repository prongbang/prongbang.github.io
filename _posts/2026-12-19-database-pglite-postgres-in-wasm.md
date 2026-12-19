---
layout: post
title: "[Database] รัน PostgreSQL เต็มรูปแบบใน WebAssembly ด้วย PGlite (@electric-sql/pglite)"
short_description: "แนะนำ electric-sql/pglite 0.6.3 ฐานข้อมูล PostgreSQL 19 ในรูปแบบ WebAssembly ที่รันได้ทั้งใน Bun, Node.js และ Browser โดยไม่ต้องตั้ง Docker พร้อมตัวอย่าง sql tagged template, Transaction, @electric-sql/pglite/template, Reactive Live Queries, pgvector/pg_trgm, LISTEN/NOTIFY และการ clone() สำหรับ Unit Test"
date: 2026-12-19 23:15:00 +0700
categories: [database]
tags: [database]
cover_image: /assets/images/database/3.png
author: "Devไปวันๆ"
---

เวลาที่เราพัฒนาแอปพลิเคชันหรือ Backend ที่ใช้งาน **PostgreSQL** เป็นฐานข้อมูลหลัก ปัญหาที่เจอบ่อยมากในการพัฒนาและเขียน Automated Test คือต้องพึ่งพา Docker Compose หรือ Postgres Server จริงตลอดเวลา บางทีมจึงแก้ขัดด้วยการเปลี่ยนไปใช้ SQLite ในหน่วยความจำตอนรัน Unit Test แทน ซึ่งสุดท้ายก็มักเจอปัญหา **SQL Dialect ไม่ตรงกัน** เช่น Type อย่าง `JSONB`, Array, `SERIAL`, `RETURNING`, `pg_trgm`, `pgvector` หรือ `LISTEN / NOTIFY` ไม่สามารถจำลองได้เหมือน Postgres จริง

**`PGlite`** (`electric-sql/pglite`) เป็นโปรเจคจากทีม ElectricSQL ที่คอมไพล์ **PostgreSQL** (เวอร์ชัน `19.0` ในแพ็กเกจ `@electric-sql/pglite@0.6.3`) ให้อยู่ในรูปของ **WebAssembly (WASM)** และห่อด้วย TypeScript Client ขนาดกะทัดรัด (ประมาณ 3.7MB gzipped) ทำให้สามารถรัน Postgres เต็มรูปแบบแบบ In-Process ได้ทั้งใน **Bun, Node.js, Deno และ Browser** โดยไม่ต้องลง Postgres หรือเปิด Docker Container เลย

Repository: [github.com/electric-sql/pglite](https://github.com/electric-sql/pglite) | เอกสารทางการ: [pglite.dev](https://pglite.dev)

## PGlite คืออะไร และมีจุดเด่นอะไรบ้าง

โดยปกติ PostgreSQL เป็นสถาปัตยกรรมแบบ Multi-Process ที่ใช้ `fork()` เพื่อสร้าง Process ใหม่ต่อการเชื่อมต่อหนึ่งครั้ง จึงรันบน Browser หรือ WASM Runtime ตรง ๆ ไม่ได้ ทีมพัฒนา PGlite จึงใช้โหมด **Single-User Mode** ของ PostgreSQL และต่อท่อ I/O ผ่าน JavaScript/Emscripten Virtual Filesystem แทน ทำให้ได้ Postgres Engine จริง ๆ ที่ทำงานในโปรเซสเดียว

จุดเด่นหลักที่ทำให้ PGlite เหมาะกับทั้งงานสาย Testing, CLI Tools, AI Local RAG และ Local-First Web Apps:

- **PostgreSQL แท้ ๆ ในโปรเซสเดียว**: ใช้ SQL Parser, Query Planner, `JSONB`, Constraints, Window Functions, CTEs และ `Transaction` ของ PostgreSQL 19 จริง ๆ ไม่ใช่ตัวจำลอง
- **Storage Backend หลายรูปแบบ**: เลือกเก็บข้อมูลได้ตั้งแต่ In-Memory (`memory://` หรือไม่ระบุ `dataDir`), ลงโฟลเดอร์บน Disk ผ่าน NodeFS ใน Bun/Node.js, ไปจนถึง `idb://` (IndexedDB) และ `opfs-ahp://` (Origin Private File System) บน Browser
- **รองรับ Extensions ยอดนิยม**: โหลด Extension ในตัว Postgres อย่าง `pg_trgm`, `uuid-ossp`, `pgcrypto`, `citext`, `ltree` รวมถึง `pgvector` ผ่าน `@electric-sql/pglite-pgvector` สำหรับงาน Semantic/Vector Search
- **Reactive Live Queries (`@electric-sql/pglite/live`)**: สมัครรับข้อมูลอัปเดตอัตโนมัติเมื่อตารางต้นทางมีการ `INSERT`, `UPDATE` หรือ `DELETE`
- **Snapshot & Isolation ด้วย `clone()` และ `dumpDataDir()`**: คัดลอก State ของฐานข้อมูลทั้งก้อนในหน่วยความจำเพื่อแยก Test Case ให้เป็นอิสระจากกันได้ในระดับเสี้ยววินาที

## ติดตั้งและเตรียมโปรเจค TypeScript บน Bun

ตัวอย่างโค้ดและชุดทดสอบทั้งหมดในบทความนี้ทดสอบจริงบน **Bun `1.1.42`** ร่วมกับ **`@electric-sql/pglite@0.6.3`**, **`@electric-sql/pglite-pgvector@0.1.3`**, **`typescript@7.1.2`**, **`@types/bun@1.5.0`** และ **`@types/node@26.6.12`**

สร้างโปรเจคและติดตั้งแพ็กเกจด้วย `bun`:

{% highlight shell %}
mkdir pglite-demo && cd pglite-demo
bun init -y
bun add @electric-sql/pglite @electric-sql/pglite-pgvector
bun add -D typescript @types/bun @types/node
{% endhighlight %}

ตั้งค่า `tsconfig.json` ให้เปิด Strict Type Checking และรองรับ Type ของทั้ง Bun และ Node APIs:

{% highlight json %}
{
  "compilerOptions": {
    "lib": ["ESNext", "DOM"],
    "target": "ESNext",
    "module": "ESNext",
    "moduleDetection": "force",
    "moduleResolution": "bundler",
    "types": ["bun", "node"],
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "strict": true,
    "skipLibCheck": true,
    "noFallthroughCasesInSwitch": true
  }
}
{% endhighlight %}

## 1. การใช้งานพื้นฐาน: `sql` Tagged Template, JSONB และ Transaction

การเริ่มต้นใช้งานทำได้ผ่าน `PGlite.create()` (ซึ่งรองรับ Type Inference ของ Extension ได้ดีกว่า `new PGlite()` ปกติ) โดยตัว Instance มีเมธอดหลัก 3 แบบ:

- `db.exec(sql)`: รัน SQL หลายคำสั่งต่อเนื่องกัน (เหมาะกับการสร้าง Schema หรือ Migration)
- `db.query<T>(sql, params)`: รันคำสั่ง SQL แบบส่ง Parameter `$1, $2, ...`
- `db.sql<T>\`...\``: Tagged Template Literal ที่แปลงตัวแปรที่แทรกเข้าไปเป็น Parameterized Query ให้อัตโนมัติ

นอกจากนี้ `db.transaction(async (tx) => ...)` จะทำหน้าที่ `BEGIN` และ `COMMIT` ให้อัตโนมัติ หากมี Error เกิดขึ้นภายใน Callback ก็จะ `ROLLBACK` คืนค่าทั้งหมดทันที:

{% highlight typescript %}
import { PGlite } from '@electric-sql/pglite'

interface OrderRow {
  id: number
  customer_name: string
  total_thb: number
  meta: { tier: string }
}

const db = await PGlite.create()

try {
  await db.exec(`
    CREATE TABLE orders (
      id SERIAL PRIMARY KEY,
      customer_name TEXT NOT NULL,
      total_thb INTEGER NOT NULL CHECK (total_thb >= 0),
      meta JSONB NOT NULL DEFAULT '{}'::jsonb
    );
  `)

  const customer = 'Somchai'
  const total = 1250
  const meta = JSON.stringify({ tier: 'gold' })

  const inserted = await db.sql<OrderRow>`
    INSERT INTO orders (customer_name, total_thb, meta)
    VALUES (${customer}, ${total}, ${meta}::jsonb)
    RETURNING id, customer_name, total_thb, meta;
  `
  console.log(inserted.rows[0])

  // หากเงื่อนไข CHECK (total_thb >= 0) พลาด ธุรกรรมทั้งหมดใน block จะถูก Rollback
  try {
    await db.transaction(async (tx) => {
      await tx.sql`INSERT INTO orders (customer_name, total_thb) VALUES ('Temp', 500);`
      await tx.sql`INSERT INTO orders (customer_name, total_thb) VALUES ('Invalid', -10);`
    })
  } catch (err) {
    console.error('Rolled back transaction:', err)
  }
} finally {
  await db.close()
}
{% endhighlight %}

## 2. สร้าง Dynamic SQL อย่างปลอดภัยด้วย `@electric-sql/pglite/template`

เวลาเขียน Query ที่มีเงื่อนไขตัวกรองแบบ Dynamic (เช่น มีหรือไม่มี `WHERE`, เลือกชื่อตารางหรือคอลัมน์) การต่อ String เองเสี่ยงต่อ SQL Injection แต่ PGlite มีโมดูล `@electric-sql/pglite/template` ที่ช่วยประกอบ Query โดยแยกส่วนที่เป็น **Identifier** (`identifier`), **เงื่อนไขซ้อน** (`sql`) และ **Parameter** ออกจากกันชัดเจน:

{% highlight typescript %}
import { PGlite } from '@electric-sql/pglite'
import { identifier, query as buildQuery, sql } from '@electric-sql/pglite/template'

const db = await PGlite.create()

try {
  await db.exec(`
    CREATE TABLE products (
      id SERIAL PRIMARY KEY,
      sku TEXT NOT NULL,
      price INTEGER NOT NULL
    );
    INSERT INTO products (sku, price) VALUES
      ('KB-01', 2500),
      ('MS-02', 990),
      ('MN-03', 8900);
  `)

  const tableName = 'products'
  const minPrice: number | undefined = 1000

  const built = buildQuery`
    SELECT id, sku, price
    FROM ${identifier`${tableName}`}
    ${minPrice !== undefined ? sql`WHERE price >= ${minPrice}` : sql``}
    ORDER BY price ASC;
  `
  // built.query  -> SELECT id, sku, price FROM "products" WHERE price >= $1 ORDER BY price ASC;
  // built.params -> [1000]

  const res = await db.query<{ id: number; sku: string; price: number }>(
    built.query,
    built.params,
  )
  console.log(res.rows)
} finally {
  await db.close()
}
{% endhighlight %}

## 3. Reactive Live Queries ด้วย `@electric-sql/pglite/live`

หนึ่งในฟีเจอร์เด่นของ PGlite คือ `live` Extension จาก `@electric-sql/pglite/live` ที่ช่วยให้ UI หรือ State Layer สมัครฟังผลลัพธ์ของ `SELECT` Query แบบ Reactive ได้ทันที เมื่อมีคำสั่งแก้ไขข้อมูลเกิดขึ้น Callback จะถูกเรียกพร้อมชุดข้อมูลล่าสุดโดยอัตโนมัติ (หรือใช้ `live.incrementalQuery()` / `live.changes()` สำหรับตารางขนาดใหญ่)

ข้อสังเกตสำคัญของ API ใน `@electric-sql/pglite@0.6.3`: `db.live.query(...)` คืนค่าเป็น `LiveQuery<T>` ซึ่งเก็บผลลัพธ์แรกไว้ใน `initialResults` และยกเลิกการติดตามด้วย `await lq.unsubscribe()`:

{% highlight typescript %}
import { PGlite } from '@electric-sql/pglite'
import { live } from '@electric-sql/pglite/live'

interface TaskRow {
  id: number
  title: string
  done: boolean
}

const db = await PGlite.create({
  extensions: { live },
})

try {
  await db.exec(`
    CREATE TABLE tasks (
      id SERIAL PRIMARY KEY,
      title TEXT NOT NULL,
      done BOOLEAN NOT NULL DEFAULT false
    );
  `)

  const lq = await db.live.query<TaskRow>(
    'SELECT id, title, done FROM tasks ORDER BY id ASC;',
    [],
    (res) => {
      console.log('Live updated:', res.rows)
    },
  )

  console.log('Initial rows:', lq.initialResults.rows)

  await db.sql`INSERT INTO tasks (title) VALUES ('Setup PGlite');`
  await db.sql`UPDATE tasks SET done = true WHERE title = 'Setup PGlite';`

  await Bun.sleep(50)
  await lq.unsubscribe()
} finally {
  await db.close()
}
{% endhighlight %}

## 4. ค้นหา Vector (AI Embeddings) ด้วย `pgvector` และ Fuzzy Search ด้วย `pg_trgm`

เพราะเป็น Postgres จริงใน WASM เราจึงสามารถเปิดใช้งาน Extension อย่าง **`pgvector`** (ผ่านแพ็กเกจเสริม `@electric-sql/pglite-pgvector`) คู่กับ **`pg_trgm`** (มากับ `@electric-sql/pglite/contrib/pg_trgm`) เพื่อทำ Hybrid Search ทั้ง Cosine Similarity (`<=>`) และ Trigram Fuzzy Matching ในฐานข้อมูลตัวเดียวกันได้ทันที:

{% highlight typescript %}
import { PGlite } from '@electric-sql/pglite'
import { pg_trgm } from '@electric-sql/pglite/contrib/pg_trgm'
import { vector } from '@electric-sql/pglite-pgvector'

const db = await PGlite.create({
  extensions: { vector, pg_trgm },
})

try {
  await db.exec(`
    CREATE EXTENSION IF NOT EXISTS vector;
    CREATE EXTENSION IF NOT EXISTS pg_trgm;

    CREATE TABLE articles (
      id SERIAL PRIMARY KEY,
      title TEXT NOT NULL,
      embedding vector(3) NOT NULL
    );

    INSERT INTO articles (title, embedding) VALUES
      ('Postgres WASM Guide', '[0.95, 0.10, 0.05]'),
      ('Frontend CSS Tricks', '[0.05, 0.92, 0.10]'),
      ('AI Embeddings in SQL', '[0.88, 0.15, 0.40]');
  `)

  const nearest = await db.query<{ title: string; distance: number }>(
    `
      SELECT title, (embedding <=> $1::vector) AS distance
      FROM articles
      ORDER BY distance ASC
      LIMIT 2;
    `,
    ['[0.92, 0.12, 0.08]'],
  )

  const fuzzy = await db.query<{ title: string; sim: number }>(
    `
      SELECT title, similarity(title, $1) AS sim
      FROM articles
      WHERE similarity(title, $1) > 0.2
      ORDER BY sim DESC;
    `,
    ['Postgress WASM'],
  )

  console.log({ nearest: nearest.rows, fuzzy: fuzzy.rows })
} finally {
  await db.close()
}
{% endhighlight %}

## 5. `LISTEN / NOTIFY`, Disk Persistence และ `clone()` สำหรับ Test Isolation

นอกจาก Query ทั่วไปแล้ว PGlite ยังรองรับความสามารถเฉพาะตัวของ PostgreSQL ที่ช่วยงานฝั่ง Backend และ Testing ได้ดีมาก:

- **Disk Persistence**: ส่ง Path โฟลเดอร์ให้ `PGlite.create('./pgdata')` เพื่อบันทึกลงไฟล์ระบบจริง (NodeFS) และเปิดกลับมาอ่านต่อได้
- **`LISTEN / NOTIFY`**: ดักฟัง Event ภายใน Postgres ผ่าน `db.listen(channel, callback)` ซึ่งคืนฟังก์ชัน `unlisten()` มาให้ใช้ยกเลิก
- **`db.clone()`**: สร้าง Instance ใหม่ที่โคลน Data Directory ของฐานข้อมูล ณ ปัจจุบันออกมาเป็นอิสระ เหมาะมากสำหรับ Pattern **"Migrate & Seed ครั้งเดียว แล้ว `clone()` แจกให้แต่ละ Test Case"** เพื่อให้รัน Test ขนานกันหรือทดสอบการแก้ไขข้อมูลโดยไม่ปนเปื้อน Instance ต้นทาง

## 6. ตัวอย่างชุดทดสอบครบชุดด้วย `bun test`

รวมทุกสถานการณ์ข้างต้นเป็นไฟล์ทดสอบ `pglite.test.ts` เพื่อยืนยันการทำงานของทั้ง TypeScript Types และ Runtime Behavior:

{% highlight typescript %}
import { describe, expect, test } from 'bun:test'
import { mkdtempSync, rmSync } from 'node:fs'
import { tmpdir } from 'node:os'
import { join } from 'node:path'
import { PGlite } from '@electric-sql/pglite'
import { pg_trgm } from '@electric-sql/pglite/contrib/pg_trgm'
import { live } from '@electric-sql/pglite/live'
import { identifier, query as buildQuery, sql } from '@electric-sql/pglite/template'
import { vector } from '@electric-sql/pglite-pgvector'

interface OrderRow {
  id: number
  customer_name: string
  total_thb: number
  meta: { tier: string }
}

describe('PGlite verified examples', () => {
  test('1. Basic CRUD, sql tagged template, JSONB, and Transaction rollback', async () => {
    const db = await PGlite.create()
    try {
      await db.exec(`
        CREATE TABLE orders (
          id SERIAL PRIMARY KEY,
          customer_name TEXT NOT NULL,
          total_thb INTEGER NOT NULL CHECK (total_thb >= 0),
          meta JSONB NOT NULL DEFAULT '{}'::jsonb
        );
      `)

      const customer = 'Somchai'
      const total = 1250
      const meta = JSON.stringify({ tier: 'gold' })

      const inserted = await db.sql<OrderRow>`
        INSERT INTO orders (customer_name, total_thb, meta)
        VALUES (${customer}, ${total}, ${meta}::jsonb)
        RETURNING id, customer_name, total_thb, meta;
      `
      expect(inserted.rows).toHaveLength(1)
      expect(inserted.rows[0]?.customer_name).toBe('Somchai')
      expect(inserted.rows[0]?.meta.tier).toBe('gold')

      await expect(
        db.transaction(async (tx) => {
          await tx.sql`
            INSERT INTO orders (customer_name, total_thb)
            VALUES ('Temp', 500);
          `
          await tx.sql`
            INSERT INTO orders (customer_name, total_thb)
            VALUES ('Invalid', -10);
          `
        }),
      ).rejects.toThrow()

      const countRes = await db.sql<{ count: string }>`
        SELECT COUNT(*)::text AS count FROM orders;
      `
      expect(countRes.rows[0]?.count).toBe('1')
    } finally {
      await db.close()
    }
  })

  test('2. Safe dynamic query building with @electric-sql/pglite/template', async () => {
    const db = await PGlite.create()
    try {
      await db.exec(`
        CREATE TABLE products (
          id SERIAL PRIMARY KEY,
          sku TEXT NOT NULL,
          price INTEGER NOT NULL
        );
        INSERT INTO products (sku, price) VALUES
          ('KB-01', 2500),
          ('MS-02', 990),
          ('MN-03', 8900);
      `)

      const tableName = 'products'
      const minPrice: number | undefined = 1000
      const built = buildQuery`
        SELECT id, sku, price
        FROM ${identifier`${tableName}`}
        ${minPrice !== undefined ? sql`WHERE price >= ${minPrice}` : sql``}
        ORDER BY price ASC;
      `

      const res = await db.query<{ id: number; sku: string; price: number }>(
        built.query,
        built.params,
      )
      expect(res.rows.map((r) => r.sku)).toEqual(['KB-01', 'MN-03'])
    } finally {
      await db.close()
    }
  })

  test('3. Reactive Live Queries with @electric-sql/pglite/live', async () => {
    const db = await PGlite.create({
      extensions: { live },
    })

    try {
      await db.exec(`
        CREATE TABLE tasks (
          id SERIAL PRIMARY KEY,
          title TEXT NOT NULL,
          done BOOLEAN NOT NULL DEFAULT false
        );
      `)

      const snapshots: Array<Array<{ id: number; title: string; done: boolean }>> = []

      const lq = await db.live.query<{ id: number; title: string; done: boolean }>(
        'SELECT id, title, done FROM tasks ORDER BY id ASC;',
        [],
        (res) => {
          snapshots.push(res.rows)
        },
      )

      snapshots.push(lq.initialResults.rows)
      expect(lq.initialResults.rows).toEqual([])

      await db.sql`INSERT INTO tasks (title) VALUES ('Setup PGlite');`
      await db.sql`INSERT INTO tasks (title) VALUES ('Write tests');`
      await db.sql`UPDATE tasks SET done = true WHERE title = 'Setup PGlite';`

      await Bun.sleep(50)

      const latest = snapshots.at(-1)
      expect(latest).toHaveLength(2)
      expect(latest?.[0]).toEqual({ id: 1, title: 'Setup PGlite', done: true })
      expect(latest?.[1]).toEqual({ id: 2, title: 'Write tests', done: false })

      await lq.unsubscribe()
    } finally {
      await db.close()
    }
  })

  test('4. Vector similarity search (pgvector) & fuzzy search (pg_trgm)', async () => {
    const db = await PGlite.create({
      extensions: { vector, pg_trgm },
    })

    try {
      await db.exec(`
        CREATE EXTENSION IF NOT EXISTS vector;
        CREATE EXTENSION IF NOT EXISTS pg_trgm;

        CREATE TABLE articles (
          id SERIAL PRIMARY KEY,
          title TEXT NOT NULL,
          embedding vector(3) NOT NULL
        );

        INSERT INTO articles (title, embedding) VALUES
          ('Postgres WASM Guide', '[0.95, 0.10, 0.05]'),
          ('Frontend CSS Tricks', '[0.05, 0.92, 0.10]'),
          ('AI Embeddings in SQL', '[0.88, 0.15, 0.40]');
      `)

      const queryVec = '[0.92, 0.12, 0.08]'
      const nearest = await db.query<{ title: string; distance: number }>(
        `
          SELECT title, (embedding <=> $1::vector) AS distance
          FROM articles
          ORDER BY distance ASC
          LIMIT 2;
        `,
        [queryVec],
      )

      expect(nearest.rows[0]?.title).toBe('Postgres WASM Guide')
      expect(nearest.rows[1]?.title).toBe('AI Embeddings in SQL')

      const fuzzy = await db.query<{ title: string; sim: number }>(
        `
          SELECT title, similarity(title, $1) AS sim
          FROM articles
          WHERE similarity(title, $1) > 0.2
          ORDER BY sim DESC;
        `,
        ['Postgress WASM'],
      )
      expect(fuzzy.rows[0]?.title).toBe('Postgres WASM Guide')
    } finally {
      await db.close()
    }
  })

  test('5. LISTEN/NOTIFY, clone() for isolated tests, and filesystem persistence', async () => {
    const tempDir = mkdtempSync(join(tmpdir(), 'pglite-disk-'))
    try {
      const persisted = await PGlite.create(tempDir)
      await persisted.exec(`
        CREATE TABLE settings (key TEXT PRIMARY KEY, value TEXT NOT NULL);
        INSERT INTO settings (key, value) VALUES ('theme', 'light');
      `)
      await persisted.close()

      const reopened = await PGlite.create(tempDir)
      const res = await reopened.sql<{ value: string }>`
        SELECT value FROM settings WHERE key = 'theme';
      `
      expect(res.rows[0]?.value).toBe('light')

      const notifications: string[] = []
      const unlisten = await reopened.listen('job_events', (payload: string) => {
        notifications.push(payload)
      })
      await reopened.exec(`NOTIFY job_events, 'invoice_ready';`)
      await Bun.sleep(20)
      expect(notifications).toEqual(['invoice_ready'])
      await unlisten()

      const cloned = await reopened.clone()
      await cloned.sql`UPDATE settings SET value = 'dark' WHERE key = 'theme';`

      const originalVal = await reopened.sql<{ value: string }>`
        SELECT value FROM settings WHERE key = 'theme';
      `
      const clonedVal = await cloned.sql<{ value: string }>`
        SELECT value FROM settings WHERE key = 'theme';
      `
      expect(originalVal.rows[0]?.value).toBe('light')
      expect(clonedVal.rows[0]?.value).toBe('dark')

      await cloned.close()
      await reopened.close()
    } finally {
      rmSync(tempDir, { recursive: true, force: true })
    }
  })
})
{% endhighlight %}

สั่งตรวจ TypeScript และรันชุดทดสอบ:

{% highlight shell %}
bunx tsc --noEmit
bun test
{% endhighlight %}

ผลลัพธ์ที่ได้จากการรันจริง:

{% highlight text %}
bun test v1.1.42 (50eec002)

pglite.test.ts:
✓ PGlite verified examples > 1. Basic CRUD, sql tagged template, JSONB, and Transaction rollback [602.93ms]
✓ PGlite verified examples > 2. Safe dynamic query building with @electric-sql/pglite/template [397.07ms]
✓ PGlite verified examples > 3. Reactive Live Queries with @electric-sql/pglite/live [446.53ms]
✓ PGlite verified examples > 4. Vector similarity search (pgvector) & fuzzy search (pg_trgm) [396.09ms]
✓ PGlite verified examples > 5. LISTEN/NOTIFY, clone() for isolated tests, and filesystem persistence [664.46ms]

 5 pass
 0 fail
 17 expect() calls
Ran 5 tests across 1 files. [2.57s]
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้งานจริง

- **Single-Connection & In-Process**: PGlite ทำงานในโหมด Single-User ภายในโปรเซสเดียว จึงไม่เหมาะกับการแชร์ไฟล์ `dataDir` เดียวกันจากหลาย Process พร้อมกัน และไม่ควรใช้แทน Production Multi-Client Postgres Server ที่มี Traffic สูง
- **ปิด Resource ใน `finally` เสมอ**: ทุกครั้งที่สร้าง Instance ด้วย `PGlite.create()` หรือเปิด Live Query ควรเรียก `await db.close()` (หรือใช้ `await using db = await PGlite.create()`) และ `await lq.unsubscribe()` เพื่อคืนหน่วยความจำของ Emscripten WASM
- **เลือก Filesystem ให้เหมาะกับ Runtime**: ใน Bun/Node.js ใช้ `memory://` (ค่าเริ่มต้นเมื่อไม่ใส่ `dataDir`) สำหรับ Test ที่ต้องการความเร็วสูงสุด หรือส่ง Path บนดิสก์เมื่อต้องการเก็บข้อมูลถาวร ส่วนใน Browser หากต้องการแชร์ Database ข้ามหลาย Tab แนะนำใช้ Worker (`@electric-sql/pglite/worker`) ร่วมกับ `idb://` หรือ `opfs-ahp://`

## สรุป

`PGlite` (`@electric-sql/pglite`) ช่วยลบความยุ่งยากของการตั้ง PostgreSQL Server หรือ Docker สำหรับงานพัฒนา, Integration Testing และ Local-First Web Apps ไปได้มาก เพราะให้ PostgreSQL 19 ตัวจริงบน WebAssembly พร้อมฟีเจอร์ครบทั้ง `JSONB`, `Transaction`, `@electric-sql/pglite/template`, Reactive `live` queries, `pgvector`, `pg_trgm`, `LISTEN/NOTIFY` และการ `clone()` สำหรับแยก Test Case อย่างรวดเร็วในแพ็กเกจเดียว
