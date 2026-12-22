---
layout: post
title: "[Database] เขียน SQL ใน TypeScript แบบ Type-Safe เต็มรูปแบบด้วย Kysely"
short_description: "แนะนำ kysely-org/kysely 0.29.10 SQL Query Builder แบบ Type-Safe สำหรับ TypeScript ที่ไร้ Dependency ภายนอก รองรับ Schema Types, Migrator, Type-Safe Joins, $if Dynamic Filter, jsonArrayFrom/jsonObjectFrom, CTE, Upsert และ Transaction พร้อมตัวอย่างทดสอบจริงบน Bun SQLite"
date: 2026-12-22 13:00:00 +0700
categories: [database]
tags: [database, javascript]
cover_image: /assets/images/database/5.png
author: "Devไปวันๆ"
---

เวลาที่เราพัฒนา Backend ด้วย TypeScript แล้วต้องคุยกับ Relational Database (PostgreSQL, MySQL หรือ SQLite) เรามักจะเจอทางแยกระหว่าง **การเขียน Raw SQL** ที่ควบคุม Query ได้เต็มที่และเห็นภาพชัดเจนแต่ไม่มี Type Safety กับ **การใช้ ORM เต็มรูปแบบ** ที่มี Model Abstraction ซ้อนอยู่หลายชั้นจนบางครั้งเดาไม่ได้ว่า ORM แอบยิง Query อะไรออกไปบ้างหรือจะเขียน Subquery / CTE ซับซ้อนอย่างไรให้ไม่พัง

**`Kysely`** (`kysely-org/kysely`) คือ **Type-Safe SQL Query Builder สำหรับ TypeScript** ที่ออกแบบมาเพื่ออุดช่องว่างตรงกลางนี้โดยเฉพาะ มันไม่พยายามซ่อน SQL ไว้หลัง Object Graph แต่ให้เราเขียนโค้ดที่อ่านแล้วรู้ทันทีว่าเป็นคำสั่ง SQL แบบไหน พร้อมระบบ Type Inference ที่ตรวจสอบชื่อตาราง ชื่อคอลัมน์ Join Alias ไปจนถึง Return Type ของทุก Query ตั้งแต่ตอนคอมไพล์ (Compile-Time)

Repository: [github.com/kysely-org/kysely](https://github.com/kysely-org/kysely) | เอกสารทางการ: [kysely.dev](https://kysely.dev) | npm: [npmjs.com/package/kysely](https://www.npmjs.com/package/kysely)

## Kysely คืออะไร และต่างจาก ORM ทั่วไปอย่างไร

แนวคิดหลักของ `Kysely` คือ **"The type-safe SQL query builder for TypeScript"** โดยเน้นให้ API ล้อตามไวยากรณ์ SQL จริงมากที่สุด (เช่น `selectFrom`, `innerJoin`, `where`, `groupBy`, `with`, `returningAll`) และส่งคืนผลลัพธ์เป็น Plain JavaScript Object ที่คำนวณ Type ออกมาตรงตามคอลัมน์ที่เลือกจริง ๆ

| ประเด็นเปรียบเทียบ | Raw SQL | ORM ทั่วไป (เช่น Prisma / TypeORM) | Kysely (`kysely`) |
| --- | --- | --- | --- |
| **แนวคิดหลัก** | เขียน SQL string ตรง ๆ | Model / Entity Mapping + Relations | **Type-Safe SQL Query Builder** |
| **Type Safety ของคอลัมน์** | ไม่มี (ต้อง cast เอง) | มีในระดับ Model/Method | **ครบตั้งแต่ตาราง, Join, Alias จนถึง Subquery** |
| **ความคาดเดาได้ของ SQL** | 100% | บางครั้งสร้าง Query ซับซ้อนเกินคาด | **100% (มี `.compile()` ดู SQL ที่สร้างได้)** |
| **Runtime Dependencies** | ขึ้นกับ Driver | ค่อนข้างใหญ่ / อาจมี Binary Engine | **0 dependencies (Pure TypeScript)** |
| **เหมาะกับงานแบบไหน** | Script เล็ก ๆ | CRUD มาตรฐาน, ทีมที่ไม่อยากแตะ SQL | **Backend ที่จริงจังกับ SQL, Reporting, CTE, Joins** |

## จุดเด่นสำคัญของ Kysely

- **Zero Runtime Dependencies**: ตัวแพ็กเกจ `kysely` ไม่มี dependency ภายนอก จึงทำงานได้ทั้งบน Node.js, Bun, Deno, Cloudflare Workers และ Edge Runtime
- **Type Inference ระดับ SQL**: ถ้าพิมพ์ชื่อคอลัมน์ผิด เปลี่ยนชื่อตาราง หรือลืม Join ตารางก่อนเลือกคอลัมน์ TypeScript (`tsc`) จะแจ้ง Error ทันทีก่อนรันโค้ด
- **รองรับหลาย Dialect**: มี Built-in Dialect สำหรับ PostgreSQL (`pg`), MySQL (`mysql2`) และ SQLite (`better-sqlite3`) รวมถึง Community Dialect สำหรับ Bun (`kysely-bun-sqlite`), LibSQL/Turso, PGlite และ D1
- **Rich Helpers & Plugins**: มีตัวช่วยดึง Nested JSON (`jsonArrayFrom`, `jsonObjectFrom`) แยกตาม Dialect พร้อม Plugin อย่าง `ParseJSONResultsPlugin` และ `CamelCasePlugin`
- **Built-in Migrator & Schema Builder**: จัดการ Migration (`up` / `down`) และสร้างตาราง/Index แบบ Fluent API ได้ในตัวผ่าน `kysely/migration`
- **Parameterized Query โดยค่าเริ่มต้น**: ทุกค่าที่ส่งเข้า Query จะถูกแยกเป็น `$1 / ?` bindings อัตโนมัติ ลดความเสี่ยง SQL Injection

## ติดตั้งและเตรียมโปรเจค TypeScript บน Bun

ตัวอย่างโค้ดและชุดทดสอบทั้งหมดในบทความนี้ทดสอบจริงบน **Bun `1.1.42`** ร่วมกับ **`kysely@0.29.10`**, **`kysely-bun-sqlite@0.4.0`**, **`typescript@7.1.2`** และ **`@types/bun@1.5.0`** โดยใช้ `bun:sqlite` แบบ In-Memory (`:memory:`) เพื่อรันทดสอบได้ทันทีโดยไม่ต้องเปิด Database Server ภายนอก

สร้างโปรเจคและติดตั้งแพ็กเกจด้วย `bun`:

{% highlight shell %}
mkdir kysely-demo && cd kysely-demo
bun init -y
bun add kysely kysely-bun-sqlite
bun add -d typescript @types/bun
{% endhighlight %}

ตั้งค่า `tsconfig.json` โดยเปิด `"strict": true` เพื่อให้ TypeScript ตรวจ Type Inference ของ Kysely ได้เต็มประสิทธิภาพ:

{% highlight json %}
{
  "compilerOptions": {
    "lib": ["ESNext"],
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "types": ["bun"],
    "strict": true,
    "skipLibCheck": true,
    "noEmit": true
  }
}
{% endhighlight %}

## 1. ออกแบบ Schema ด้วย Generated, ColumnType และ Utility Types

สิ่งแรกที่ทำให้ Kysely แตกต่างคือการแยก Type ของคอลัมน์ออกเป็น 3 สถานะด้วย `ColumnType<SelectType, InsertType, UpdateType>` เพราะในฐานข้อมูลจริง คอลัมน์อย่าง `id` หรือ `created_at` มักมีพฤติกรรมตอน **อ่าน (SELECT)**, **เพิ่ม (INSERT)** และ **แก้ไข (UPDATE)** ไม่เหมือนกัน

สร้างไฟล์ `src/schema.ts`:

{% highlight typescript %}
import type {
  ColumnType,
  Generated,
  Insertable,
  Selectable,
  Updateable,
} from "kysely";

export interface UsersTable {
  id: Generated<number>;
  name: string;
  email: string;
  role: ColumnType<"admin" | "member", ("admin" | "member") | undefined, "admin" | "member">;
  created_at: ColumnType<string, string | undefined, never>;
}

export interface PostsTable {
  id: Generated<number>;
  author_id: number;
  title: string;
  published: ColumnType<number, number | undefined, number>;
  views: ColumnType<number, number | undefined, number>;
  created_at: ColumnType<string, string | undefined, never>;
}

export interface DatabaseSchema {
  users: UsersTable;
  posts: PostsTable;
}

export type User = Selectable<UsersTable>;
export type NewUser = Insertable<UsersTable>;
export type UserUpdate = Updateable<UsersTable>;

export type Post = Selectable<PostsTable>;
export type NewPost = Insertable<PostsTable>;
export type PostUpdate = Updateable<PostsTable>;
{% endhighlight %}

สังเกตจุดที่น่าสนใจจาก `UsersTable`:

- `Generated<number>` เป็น shortcut ของ `ColumnType<number, number | undefined, number | undefined>` ทำให้ตอน `INSERT` ไม่ต้องส่ง `id` (ฐานข้อมูลสร้างให้) แต่ตอน `SELECT` จะได้ `number` แน่นอน
- `created_at` กำหนด `UpdateType` เป็น `never` เพื่อป้องกันไม่ให้โค้ดส่วนไหนเผลออัปเดตเวลาสร้างย้อนหลัง
- `Selectable<T>`, `Insertable<T>` และ `Updateable<T>` ช่วยแปลง Interface ของตารางเป็น DTO พร้อมใช้ใน Repository ได้ทันที

## 2. ตั้งค่า Kysely Instance, ParseJSONResultsPlugin และ Migrator

ใน Kysely เวอร์ชันล่าสุด (`0.29.x`) มีข้อควรจำสำคัญอยู่ 2 จุด:

1. คลาส `Migrator` และ Type อย่าง `Migration`, `MigrationProvider` ต้อง import จาก **`"kysely/migration"`** (หาก import จาก `"kysely"` โดยตรง TypeScript จะฟ้อง `KyselyTypeError`)
2. เมื่อใช้ `jsonArrayFrom` หรือ `jsonObjectFrom` ร่วมกับ **SQLite** ผลลัพธ์จาก SQLite จะเป็น JSON String ถ้าไม่ใส่ **`ParseJSONResultsPlugin`** ค่าที่ได้ใน Runtime จะยังเป็น `string` อยู่ ดังนั้นควรใส่ `plugins: [new ParseJSONResultsPlugin()]` ไว้ตั้งแต่ตอนสร้าง `Kysely` instance

สร้างไฟล์ `src/db.ts`:

{% highlight typescript %}
import { Database } from "bun:sqlite";
import { Kysely, ParseJSONResultsPlugin, sql } from "kysely";
import { BunSqliteDialect } from "kysely-bun-sqlite";
import {
  Migrator,
  type Migration,
  type MigrationProvider,
} from "kysely/migration";
import type { DatabaseSchema } from "./schema";

export function createDb(filename = ":memory:") {
  const sqlite = new Database(filename, { create: true });
  sqlite.exec("PRAGMA foreign_keys = ON;");

  return new Kysely<DatabaseSchema>({
    dialect: new BunSqliteDialect({
      database: sqlite,
    }),
    plugins: [new ParseJSONResultsPlugin()],
  });
}

const migrations: Record<string, Migration> = {
  "001_create_users_and_posts": {
    async up(db) {
      await db.schema
        .createTable("users")
        .ifNotExists()
        .addColumn("id", "integer", (col) => col.primaryKey().autoIncrement())
        .addColumn("name", "text", (col) => col.notNull())
        .addColumn("email", "text", (col) => col.notNull().unique())
        .addColumn("role", "text", (col) => col.notNull().defaultTo("member"))
        .addColumn("created_at", "text", (col) =>
          col.notNull().defaultTo(sql`CURRENT_TIMESTAMP`)
        )
        .execute();

      await db.schema
        .createTable("posts")
        .ifNotExists()
        .addColumn("id", "integer", (col) => col.primaryKey().autoIncrement())
        .addColumn("author_id", "integer", (col) =>
          col.notNull().references("users.id").onDelete("cascade")
        )
        .addColumn("title", "text", (col) => col.notNull())
        .addColumn("published", "integer", (col) => col.notNull().defaultTo(0))
        .addColumn("views", "integer", (col) => col.notNull().defaultTo(0))
        .addColumn("created_at", "text", (col) =>
          col.notNull().defaultTo(sql`CURRENT_TIMESTAMP`)
        )
        .execute();

      await db.schema
        .createIndex("idx_posts_author_id")
        .ifNotExists()
        .on("posts")
        .column("author_id")
        .execute();
    },
    async down(db) {
      await db.schema.dropTable("posts").ifExists().execute();
      await db.schema.dropTable("users").ifExists().execute();
    },
  },
};

class InlineMigrationProvider implements MigrationProvider {
  async getMigrations(): Promise<Record<string, Migration>> {
    return migrations;
  }
}

export async function migrateToLatest(db: Kysely<DatabaseSchema>) {
  const migrator = new Migrator({
    db,
    provider: new InlineMigrationProvider(),
  });

  const { error, results } = await migrator.migrateToLatest();
  if (error) {
    throw error;
  }
  return results ?? [];
}
{% endhighlight %}

ในงานจริงฝั่ง Node/Bun ที่มีโฟลเดอร์ไฟล์ migration แยกไว้ สามารถเปลี่ยนไปใช้ `FileMigrationProvider` จาก `kysely/migration` ได้เช่นกัน ส่วน `InlineMigrationProvider` แบบด้านบนเหมาะมากกับการ bundle เป็นไฟล์เดียวหรือใช้ในชุด Test

## 3. CRUD, returningAll(), Upsert (onConflict) และ .compile()

ใน Kysely ทุก Query เป็น Immutable Builder และรองรับการคืนค่าแถวที่เพิ่งบันทึกหรือแก้ไขด้วย `.returningAll()` หรือ `.returning([...])` รวมถึงรองรับการทำ Upsert ด้วย `.onConflict(...)`

ลองดูตัวอย่าง Repository พื้นฐานใน `src/repository.ts`:

{% highlight typescript %}
import { sql, type Kysely } from "kysely";
import { jsonArrayFrom, jsonObjectFrom } from "kysely/helpers/sqlite";
import type { DatabaseSchema, NewPost, NewUser, UserUpdate } from "./schema";

export async function createUser(db: Kysely<DatabaseSchema>, input: NewUser) {
  return db
    .insertInto("users")
    .values(input)
    .returningAll()
    .executeTakeFirstOrThrow();
}

export async function createPost(db: Kysely<DatabaseSchema>, input: NewPost) {
  return db
    .insertInto("posts")
    .values(input)
    .returningAll()
    .executeTakeFirstOrThrow();
}

export async function updateUser(
  db: Kysely<DatabaseSchema>,
  id: number,
  patch: UserUpdate
) {
  return db
    .updateTable("users")
    .set(patch)
    .where("id", "=", id)
    .returningAll()
    .executeTakeFirst();
}

export async function upsertUserByEmail(
  db: Kysely<DatabaseSchema>,
  input: NewUser
) {
  return db
    .insertInto("users")
    .values(input)
    .onConflict((oc) =>
      oc.column("email").doUpdateSet({
        name: input.name,
        role: input.role ?? "member",
      })
    )
    .returningAll()
    .executeTakeFirstOrThrow();
}
{% endhighlight %}

และหากอยากตรวจสอบว่า Kysely สร้างคำสั่ง SQL จริงออกมาหน้าตาเป็นอย่างไรก่อนยิงเข้าฐานข้อมูล (เช่น ใช้สำหรับ Debug หรือทำ Query Snapshot Test) สามารถเรียก `.compile()` ได้โดยไม่รัน Query:

{% highlight typescript %}
const compiled = db
  .selectFrom("posts")
  .select(["id", "title"])
  .where("published", "=", 1)
  .where("views", ">=", 100)
  .compile();

// compiled.sql => 'select "id", "title" from "posts" where "published" = ? and "views" >= ?'
// compiled.parameters => [1, 100]
{% endhighlight %}

## 4. Type-Safe Joins, Dynamic Filtering ($if) และ Expression Builder

งานจริงมักต้องต่อเงื่อนไข `WHERE` แบบ Dynamic ตามตัวกรองที่ผู้ใช้ส่งเข้ามา (เช่น `authorId`, `publishedOnly`, `keyword`) ใน Kysely มีเมธอด `.$if(condition, transform)` สำหรับต่อเงื่อนไขเฉพาะเมื่อ `condition` เป็นจริง และมี Expression Builder (`eb`) สำหรับสร้างเงื่อนไข `OR` / `AND` ที่ซับซ้อนแบบยังคง Type-Safe ทั้งหมด

เพิ่มฟังก์ชัน `searchPosts` ลงใน `src/repository.ts`:

{% highlight typescript %}
export interface PostSearchFilter {
  authorId?: number;
  publishedOnly?: boolean;
  keyword?: string;
}

export async function searchPosts(
  db: Kysely<DatabaseSchema>,
  filter: PostSearchFilter
) {
  return db
    .selectFrom("posts")
    .innerJoin("users", "users.id", "posts.author_id")
    .select([
      "posts.id",
      "posts.title",
      "posts.published",
      "posts.views",
      "users.name as author_name",
    ])
    .$if(filter.authorId !== undefined, (qb) =>
      qb.where("posts.author_id", "=", filter.authorId!)
    )
    .$if(Boolean(filter.publishedOnly), (qb) =>
      qb.where("posts.published", "=", 1)
    )
    .$if(Boolean(filter.keyword), (qb) =>
      qb.where((eb) =>
        eb.or([
          eb("posts.title", "like", `%${filter.keyword}%`),
          eb("users.name", "like", `%${filter.keyword}%`),
        ])
      )
    )
    .orderBy("posts.views", "desc")
    .execute();
}
{% endhighlight %}

สังเกตว่า `"users.name as author_name"` จะถูก Kysely แปลงเป็น property ชื่อ `author_name: string` ใน Type ของผลลัพธ์ให้อัตโนมัติโดยไม่ต้องเขียน Interface ปลายทางซ้ำเลย

## 5. ดึงข้อมูลซ้อนชั้นแบบ Nested ด้วย jsonArrayFrom, jsonObjectFrom และ CTE

จุดที่หลายคนกังวลเวลาเปลี่ยนจาก ORM มาใช้ SQL Query Builder คือ **"เวลาจะดึง User พร้อมรายการ Post ที่ซ้อนข้างใน (1-to-Many) หรือดึง Post พร้อมข้อมูล Author (Many-to-1) ต้องมาวนลูปจัดกลุ่มเองไหม?"**

Kysely แก้ปัญหานี้ด้วย `jsonArrayFrom` และ `jsonObjectFrom` (สำหรับ SQLite นำเข้าจาก `kysely/helpers/sqlite` ส่วน Postgres/MySQL ก็มี path ของตัวเอง) โดยสร้าง Subquery ที่รวมข้อมูลเป็น JSON ใน Query เดียว ทำให้ไม่เกิดปัญหา **N+1 Query** และยังได้ Type ของ Nested Array/Object ครบถ้วน

นอกจากนี้ยังรองรับ **CTE (`WITH ...`)** ผ่าน `.with(...)` สำหรับคำนวณสถิติหรือ Aggregate ที่อ่านง่ายกว่าการซ้อน Subquery:

{% highlight typescript %}
export async function getUsersWithPublishedPosts(db: Kysely<DatabaseSchema>) {
  return db
    .selectFrom("users")
    .select((eb) => [
      "users.id",
      "users.name",
      "users.email",
      jsonArrayFrom(
        eb
          .selectFrom("posts")
          .select(["posts.id", "posts.title", "posts.views"])
          .whereRef("posts.author_id", "=", "users.id")
          .where("posts.published", "=", 1)
          .orderBy("posts.views", "desc")
      ).as("posts"),
    ])
    .orderBy("users.id", "asc")
    .execute();
}

export async function getPublishedPostsWithAuthor(db: Kysely<DatabaseSchema>) {
  return db
    .selectFrom("posts")
    .select((eb) => [
      "posts.id",
      "posts.title",
      "posts.views",
      jsonObjectFrom(
        eb
          .selectFrom("users")
          .select(["users.id", "users.name", "users.email"])
          .whereRef("users.id", "=", "posts.author_id")
      ).as("author"),
    ])
    .where("posts.published", "=", 1)
    .orderBy("posts.views", "desc")
    .execute();
}

export async function getAuthorStatsWithCte(db: Kysely<DatabaseSchema>) {
  return db
    .with("published_posts", (qb) =>
      qb
        .selectFrom("posts")
        .select(["author_id", "views"])
        .where("published", "=", 1)
    )
    .selectFrom("users")
    .leftJoin("published_posts", "published_posts.author_id", "users.id")
    .select((eb) => [
      "users.id",
      "users.name",
      eb.fn.count<number>("published_posts.views").as("post_count"),
      eb.fn
        .coalesce(eb.fn.sum<number>("published_posts.views"), sql.lit(0))
        .as("total_views"),
    ])
    .groupBy(["users.id", "users.name"])
    .orderBy("users.id", "asc")
    .execute();
}
{% endhighlight %}

## 6. Transaction และ Automatic Rollback

สำหรับการทำงานหลายตารางที่ต้องสำเร็จพร้อมกันทั้งหมด (All-or-Nothing) ให้ใช้ `db.transaction().execute(async (trx) => { ... })` โดยใช้ `trx` แทน `db` ในทุกคำสั่งย่อย หากมี Error เกิดขึ้นภายใน Callback ตัว Kysely จะสั่ง `ROLLBACK` ให้อัตโนมัติทันที

{% highlight typescript %}
export async function createUserWithWelcomePost(
  db: Kysely<DatabaseSchema>,
  userInput: NewUser,
  welcomeTitle: string
) {
  return db.transaction().execute(async (trx) => {
    const user = await trx
      .insertInto("users")
      .values(userInput)
      .returningAll()
      .executeTakeFirstOrThrow();

    const post = await trx
      .insertInto("posts")
      .values({
        author_id: user.id,
        title: welcomeTitle,
        published: 1,
        views: 1,
      })
      .returningAll()
      .executeTakeFirstOrThrow();

    return { user, post };
  });
}
{% endhighlight %}

## 7. เขียน Unit Test และรัน Type-Check

สร้างชุดทดสอบด้วย `bun:test` เพื่อตรวจสอบทั้ง Migration, CRUD, `.compile()`, Dynamic `$if`, `jsonArrayFrom` / `jsonObjectFrom`, `onConflict`, CTE และ Transaction Rollback ใน `tests/kysely.test.ts`:

{% highlight typescript %}
import { afterEach, beforeEach, describe, expect, test } from "bun:test";
import type { Kysely } from "kysely";
import { createDb, migrateToLatest } from "../src/db";
import {
  createPost,
  createUser,
  createUserWithWelcomePost,
  getAuthorStatsWithCte,
  getPublishedPostsWithAuthor,
  getUsersWithPublishedPosts,
  searchPosts,
  updateUser,
  upsertUserByEmail,
} from "../src/repository";
import type { DatabaseSchema } from "../src/schema";

describe("Kysely type-safe SQL verification", () => {
  let db: Kysely<DatabaseSchema>;

  beforeEach(async () => {
    db = createDb(":memory:");
    const results = await migrateToLatest(db);
    expect(results.length).toBe(1);
    expect(results[0]?.status).toBe("Success");
  });

  afterEach(async () => {
    await db.destroy();
  });

  test("CRUD with returningAll, updateTable, and onConflict upsert", async () => {
    const alice = await createUser(db, {
      name: "Alice",
      email: "alice@example.com",
      role: "admin",
    });
    expect(alice.id).toBe(1);
    expect(alice.role).toBe("admin");

    const updated = await updateUser(db, alice.id, { name: "Alice Updated" });
    expect(updated?.name).toBe("Alice Updated");

    const upserted = await upsertUserByEmail(db, {
      name: "Alice Upserted",
      email: "alice@example.com",
      role: "member",
    });
    expect(upserted.id).toBe(alice.id);
    expect(upserted.name).toBe("Alice Upserted");

    const deleted = await db
      .deleteFrom("users")
      .where("id", "=", alice.id)
      .returning("id")
      .executeTakeFirst();
    expect(deleted?.id).toBe(1);
  });

  test("compile() produces parameterized SQL without execution", () => {
    const query = db
      .selectFrom("posts")
      .select(["id", "title"])
      .where("published", "=", 1)
      .where("views", ">=", 100)
      .compile();

    expect(query.sql).toBe(
      'select "id", "title" from "posts" where "published" = ? and "views" >= ?'
    );
    expect(query.parameters).toEqual([1, 100]);
  });

  test("dynamic $if filters, jsonArrayFrom, jsonObjectFrom, and CTE", async () => {
    const alice = await createUser(db, { name: "Alice", email: "alice@dev.th" });
    const bob = await createUser(db, { name: "Bob", email: "bob@dev.th" });

    await createPost(db, {
      author_id: alice.id,
      title: "Kysely Intro",
      published: 1,
      views: 250,
    });
    await createPost(db, {
      author_id: alice.id,
      title: "Draft Note",
      published: 0,
      views: 10,
    });
    await createPost(db, {
      author_id: bob.id,
      title: "Type-Safe Joins",
      published: 1,
      views: 120,
    });

    const filtered = await searchPosts(db, {
      publishedOnly: true,
      keyword: "Kysely",
    });
    expect(filtered).toHaveLength(1);
    expect(filtered[0]?.author_name).toBe("Alice");

    const nestedUsers = await getUsersWithPublishedPosts(db);
    expect(nestedUsers[0]?.posts).toHaveLength(1);
    expect(nestedUsers[0]?.posts[0]?.title).toBe("Kysely Intro");

    const postsWithAuthor = await getPublishedPostsWithAuthor(db);
    expect(postsWithAuthor).toHaveLength(2);
    expect(postsWithAuthor[0]?.author?.name).toBe("Alice");

    const stats = await getAuthorStatsWithCte(db);
    expect(stats[0]?.post_count).toBe(1);
    expect(stats[0]?.total_views).toBe(250);
    expect(stats[1]?.total_views).toBe(120);
  });

  test("transaction commits on success and rolls back on error", async () => {
    const created = await createUserWithWelcomePost(
      db,
      { name: "Somchai", email: "somchai@dev.th" },
      "First Post"
    );
    expect(created.user.id).toBe(1);
    expect(created.post.author_id).toBe(1);

    await expect(
      createUserWithWelcomePost(
        db,
        { name: "Duplicate", email: "somchai@dev.th" },
        "Should Rollback"
      )
    ).rejects.toThrow();

    const users = await db.selectFrom("users").selectAll().execute();
    const posts = await db.selectFrom("posts").selectAll().execute();
    expect(users).toHaveLength(1);
    expect(posts).toHaveLength(1);
  });
});
{% endhighlight %}

รัน Type-Check และ Unit Test ด้วยคำสั่ง:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์จากการรันจริง:

{% highlight text %}
bun test v1.1.42 (50eec002)

 5 pass
 0 fail
 33 expect() calls
Ran 5 tests across 2 files. [49.00ms]
{% endhighlight %}

## สรุป: เมื่อไหร่ควรเลือกใช้ Kysely

- **เหมาะมาก** เมื่อทีมคุ้นเคยกับ SQL อยู่แล้ว ต้องการคุมหน้าตา Query และประสิทธิภาพของ Join / CTE / Subquery ได้ 100% แต่ยังอยากได้ Type Safety ระดับ Compile-Time และใช้คู่กับ Schema Generator อย่าง `kysely-codegen` (สร้าง Type จาก Postgres/MySQL/SQLite จริงอัตโนมัติ) ได้สบาย
- **อาจไม่เหมาะ** หากต้องการระบบ Auto-Migration จาก Schema File แบบ Declarative เหมือน Prisma หรือต้องการ Active Record / Entity Lifecycle Hook ครบชุดตั้งแต่แกะกล่อง
- **เคล็ดลับสำคัญ**: ถ้าใช้ `jsonArrayFrom` / `jsonObjectFrom` บน SQLite หรือ MySQL อย่าลืมติดตั้ง `ParseJSONResultsPlugin` ไว้ใน `Kysely` instance เสมอ และ import `Migrator` จาก `kysely/migration` เพื่อให้ Type Check ผ่านสะอาดทุกจุด
