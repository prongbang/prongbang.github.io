---
layout: post
title: "[JavaScript] จัดการฐานข้อมูล SQL แบบ Type-Safe และเบาสุด ๆ ด้วย Drizzle ORM บน Bun"
short_description: "แนะนำ drizzle-team/drizzle-orm ไลบรารี TypeScript ORM ที่เขียนใกล้เคียง SQL จริง ไม่มี runtime overhead ใช้งานคู่กับ bun:sqlite, Relational Queries, Transaction, Drizzle Kit Migration และทดสอบด้วย bun test"
date: 2026-12-19 09:00:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/3.png
author: "Devไปวันๆ"
---

เวลาพัฒนา Backend ด้วย TypeScript หลายคนมักต้องเลือกระหว่างสองฝั่ง คือใช้ ORM ตัวใหญ่ที่สะดวกแต่ซ่อน SQL ไว้ข้างหลังจนปรับแต่ง query ซับซ้อนลำบาก หรือเขียน raw SQL เองทั้งหมดแล้วต้องมานั่งดูแล type และ mapping ผลลัพธ์ด้วยมือทุกครั้ง

`Drizzle ORM` (`drizzle-team/drizzle-orm`) เป็น TypeScript ORM สมัยใหม่ที่ออกแบบมาบนแนวคิด **"If you know SQL, you know Drizzle"** โดยให้เราประกาศ Schema ด้วยโค้ด TypeScript แล้วเขียนคำสั่ง query ที่ถอดแบบจาก SQL จริงแบบ Type-Safe เต็มรูปแบบ ไม่มี binary engine ภายนอก และไม่มี runtime dependency

Repository: [github.com/drizzle-team/drizzle-orm](https://github.com/drizzle-team/drizzle-orm)

## Drizzle ORM คืออะไร

`Drizzle ORM` ทำหน้าที่เป็น thin layer บน driver ฐานข้อมูลที่เราใช้อยู่แล้ว ไม่ว่าจะเป็น PostgreSQL (`postgres`, `pg`, Neon), MySQL (`mysql2`), หรือ SQLite (`bun:sqlite`, `better-sqlite3`, LibSQL/Turso, Cloudflare D1)

จุดเด่นสำคัญที่ทำให้ Drizzle ได้รับความนิยมสูงในโปรเจค TypeScript ยุคใหม่:

- **Zero Dependencies & Serverless Ready**: ตัวไลบรารีเบาและไม่มี Rust/C++ binary แฝง จึงรันได้ทั้งบน Bun, Node.js, Cloudflare Workers และ Edge runtime
- **SQL-Like Query Builder**: เขียน `select()`, `innerJoin()`, `where()`, `orderBy()` ด้วยโครงสร้างเดียวกับ SQL ทำให้เดา SQL ที่ถูกสร้างออกมาได้ทันที
- **Type Inference อัตโนมัติ**: ดึง Type สำหรับ Select (`$inferSelect`) และ Insert (`$inferInsert`) จาก Table Schema ได้โดยตรง ไม่ต้องประกาศ interface ซ้ำ
- **Relational Queries API**: ดึงข้อมูลแบบ nested object (เช่น `author` พร้อมรายการ `articles`) ผ่าน `db.query.*.findMany({ with: ... })` ได้โดยไม่เกิดปัญหา N+1 query
- **Drizzle Kit สำหรับ Migration**: มี CLI `drizzle-kit` สำหรับสร้างไฟล์ `.sql` migration จากความเปลี่ยนแปลงของ schema, push schema หรือเปิด Drizzle Studio ดูข้อมูลได้ทันที

## ติดตั้งและเตรียมโปรเจคบน Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ Bun `1.1.42`, `drizzle-orm@0.45.4` และ `drizzle-kit@0.31.11` โดยใช้ SQLite driver ที่มากับ Bun (`bun:sqlite`)

เริ่มต้นสร้างโปรเจคใหม่และติดตั้ง dependency:

{% highlight shell %}
mkdir drizzle-bun-demo && cd drizzle-bun-demo
bun init -y
bun add drizzle-orm
bun add -D drizzle-kit @types/bun
{% endhighlight %}

## ประกาศ Schema และ Relations ด้วย TypeScript

สร้างไฟล์ `src/db/schema.ts` เพื่อกำหนดโครงสร้างตาราง `authors` และ `articles` พร้อมความสัมพันธ์แบบ one-to-many และสร้าง TypeScript type จาก schema โดยตรง:

{% highlight typescript %}
import { relations, sql } from "drizzle-orm";
import { integer, sqliteTable, text } from "drizzle-orm/sqlite-core";

export const authors = sqliteTable("authors", {
  id: integer("id").primaryKey({ autoIncrement: true }),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: text("created_at")
    .notNull()
    .default(sql`(CURRENT_TIMESTAMP)`),
});

export const articles = sqliteTable("articles", {
  id: integer("id").primaryKey({ autoIncrement: true }),
  title: text("title").notNull(),
  slug: text("slug").notNull().unique(),
  published: integer("published", { mode: "boolean" }).notNull().default(false),
  views: integer("views").notNull().default(0),
  authorId: integer("author_id")
    .notNull()
    .references(() => authors.id, { onDelete: "cascade" }),
});

export const authorsRelations = relations(authors, ({ many }) => ({
  articles: many(articles),
}));

export const articlesRelations = relations(articles, ({ one }) => ({
  author: one(authors, {
    fields: [articles.authorId],
    references: [authors.id],
  }),
}));

export type Author = typeof authors.$inferSelect;
export type NewAuthor = typeof authors.$inferInsert;
export type Article = typeof articles.$inferSelect;
export type NewArticle = typeof articles.$inferInsert;
{% endhighlight %}

ข้อดีของการใช้ `{ mode: "boolean" }` ใน `integer("published", { mode: "boolean" })` คือใน SQLite จะเก็บเป็น `0`/`1` ตามปกติ แต่ในฝั่ง TypeScript เราจะได้ค่าเป็น `boolean` แท้ ๆ ตั้งแต่ตอน insert จนถึงตอน query

## เชื่อมต่อ `bun:sqlite` และตั้งค่า Drizzle Kit

สร้างไฟล์ `src/db/index.ts` สำหรับเปิดการเชื่อมต่อ `bun:sqlite` พร้อมเปิด `PRAGMA foreign_keys = ON;` เพื่อให้ foreign key และ `onDelete: "cascade"` ทำงานจริงใน SQLite:

{% highlight typescript %}
import { Database } from "bun:sqlite";
import { drizzle } from "drizzle-orm/bun-sqlite";
import * as schema from "./schema";

export function createDb(filename = "app.sqlite") {
  const sqlite = new Database(filename);
  sqlite.exec("PRAGMA foreign_keys = ON;");
  return drizzle({ client: sqlite, schema });
}

export type AppDatabase = ReturnType<typeof createDb>;
{% endhighlight %}

จากนั้นสร้างไฟล์ `drizzle.config.ts` ที่ root ของโปรเจคเพื่อชี้ตำแหน่ง schema และโฟลเดอร์สำหรับเก็บไฟล์ migration:

{% highlight typescript %}
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema: "./src/db/schema.ts",
  out: "./drizzle",
  dialect: "sqlite",
  dbCredentials: {
    url: "./app.sqlite",
  },
});
{% endhighlight %}

รันคำสั่งสร้างไฟล์ SQL migration จาก schema:

{% highlight shell %}
bunx drizzle-kit generate
{% endhighlight %}

`drizzle-kit` จะสร้างไฟล์ SQL เช่น `drizzle/0000_rainy_dark_phoenix.sql` พร้อมคำสั่ง `CREATE TABLE`, `FOREIGN KEY` และ `CREATE UNIQUE INDEX` ให้เรียบร้อย:

{% highlight sql %}
CREATE TABLE `articles` (
	`id` integer PRIMARY KEY AUTOINCREMENT NOT NULL,
	`title` text NOT NULL,
	`slug` text NOT NULL,
	`published` integer DEFAULT false NOT NULL,
	`views` integer DEFAULT 0 NOT NULL,
	`author_id` integer NOT NULL,
	FOREIGN KEY (`author_id`) REFERENCES `authors`(`id`) ON UPDATE no action ON DELETE cascade
);
--> statement-breakpoint
CREATE UNIQUE INDEX `articles_slug_unique` ON `articles` (`slug`);
--> statement-breakpoint
CREATE TABLE `authors` (
	`id` integer PRIMARY KEY AUTOINCREMENT NOT NULL,
	`name` text NOT NULL,
	`email` text NOT NULL,
	`created_at` text DEFAULT (CURRENT_TIMESTAMP) NOT NULL
);
--> statement-breakpoint
CREATE UNIQUE INDEX `authors_email_unique` ON `authors` (`email`);
{% endhighlight %}

## Transaction, Prepared Statement และ Relational Queries

สร้างไฟล์ `src/repository.ts` เพื่อรวมรูปแบบการใช้งานจริงที่พบบ่อยในงาน production:

1. **Transaction (`db.transaction`)**: บันทึก `author` และ `article` พร้อมกันแบบ atomic ถ้า insert ตารางใดตารางหนึ่งพลาด จะ rollback ให้ทั้งหมด
2. **Prepared Statement (`.prepare()`)**: compile SQL query เตรียมไว้ล่วงหน้าแล้วส่งค่าผ่าน `sql.placeholder("slug")` เพื่อลด overhead เวลาเรียกซ้ำบ่อย ๆ
3. **Atomic Update ด้วย `sql` template**: เพิ่มค่า `views` ฝั่ง database โดยตรง (`views + 1`) ไม่ต้องอ่านค่าเก่ามาบวกในแอป
4. **Join และ Relational Query (`db.query`)**: เลือกใช้ได้ทั้งแบบ flat join (`innerJoin`) และแบบ nested object (`with: { articles: ... }`)

{% highlight typescript %}
import { and, desc, eq, sql } from "drizzle-orm";
import type { AppDatabase } from "./db";
import { articles, authors, type NewArticle, type NewAuthor } from "./db/schema";

export class BlogRepository {
  private findBySlugStmt;

  constructor(private readonly db: AppDatabase) {
    this.findBySlugStmt = this.db
      .select()
      .from(articles)
      .where(eq(articles.slug, sql.placeholder("slug")))
      .prepare();
  }

  createAuthorWithArticle(
    authorInput: NewAuthor,
    articleInput: Omit<NewArticle, "authorId">,
  ) {
    return this.db.transaction((tx) => {
      const [author] = tx.insert(authors).values(authorInput).returning().all();
      const [article] = tx
        .insert(articles)
        .values({ ...articleInput, authorId: author.id })
        .returning()
        .all();

      return { author, article };
    });
  }

  findArticleBySlug(slug: string) {
    return this.findBySlugStmt.get({ slug }) ?? null;
  }

  publishAndIncrementViews(articleId: number) {
    const [updated] = this.db
      .update(articles)
      .set({
        published: true,
        views: sql`${articles.views} + 1`,
      })
      .where(eq(articles.id, articleId))
      .returning()
      .all();

    return updated ?? null;
  }

  listPublishedWithAuthor() {
    return this.db
      .select({
        id: articles.id,
        title: articles.title,
        slug: articles.slug,
        views: articles.views,
        authorName: authors.name,
      })
      .from(articles)
      .innerJoin(authors, eq(articles.authorId, authors.id))
      .where(and(eq(articles.published, true)))
      .orderBy(desc(articles.views))
      .all();
  }

  listAuthorsWithArticles() {
    return this.db.query.authors.findMany({
      with: {
        articles: {
          orderBy: (table, { desc }) => [desc(table.views)],
        },
      },
    });
  }
}
{% endhighlight %}

## ทดลองรัน Migration และใช้งานจริง

สร้างไฟล์ `src/index.ts` เพื่อรัน migration จากโฟลเดอร์ `./drizzle` ลงบน `:memory:` SQLite แล้วทดสอบเรียกใช้งาน `BlogRepository`:

{% highlight typescript %}
import { migrate } from "drizzle-orm/bun-sqlite/migrator";
import { createDb } from "./db";
import { BlogRepository } from "./repository";

const db = createDb(":memory:");
migrate(db, { migrationsFolder: "./drizzle" });

const repo = new BlogRepository(db);
const { author, article } = repo.createAuthorWithArticle(
  { name: "Somchai", email: "somchai@example.com" },
  { title: "Type-Safe SQL with Drizzle", slug: "type-safe-sql-drizzle" },
);

repo.publishAndIncrementViews(article.id);
const rows = repo.listPublishedWithAuthor();
const nested = await repo.listAuthorsWithArticles();

console.log("Created:", author.name, "-> Article:", article.slug);
console.log("Published Join:", rows);
console.log("Relational Query:", JSON.stringify(nested));
{% endhighlight %}

รันด้วย `bun run src/index.ts`:

{% highlight text %}
Created: Somchai -> Article: type-safe-sql-drizzle
Published Join: [
  {
    id: 1,
    title: "Type-Safe SQL with Drizzle",
    slug: "type-safe-sql-drizzle",
    views: 1,
    authorName: "Somchai",
  }
]
Relational Query: [{"id":1,"name":"Somchai","email":"somchai@example.com","createdAt":"2026-12-19 02:06:22","articles":[{"id":1,"title":"Type-Safe SQL with Drizzle","slug":"type-safe-sql-drizzle","published":true,"views":1,"authorId":1}]}]
{% endhighlight %}

## เขียน Unit Test ด้วย `bun:test` และ `:memory:` SQLite

จุดที่สะดวกมากของการใช้ Drizzle คู่กับ `bun:sqlite` คือเราสามารถรัน test กับฐานข้อมูล SQLite จริงใน RAM (`:memory:`) ได้ในระดับมิลลิวินาที โดยใช้ `migrate()` ตัวเดียวกับ production:

{% highlight typescript %}
import { beforeEach, describe, expect, test } from "bun:test";
import { eq } from "drizzle-orm";
import { migrate } from "drizzle-orm/bun-sqlite/migrator";
import { type AppDatabase, createDb } from "./index";
import { articles, authors } from "./schema";
import { BlogRepository } from "../repository";

describe("BlogRepository with Drizzle + bun:sqlite", () => {
  let db: AppDatabase;
  let repo: BlogRepository;

  beforeEach(() => {
    db = createDb(":memory:");
    migrate(db, { migrationsFolder: "./drizzle" });
    repo = new BlogRepository(db);
  });

  test("creates author and article atomically inside transaction", () => {
    const { author, article } = repo.createAuthorWithArticle(
      { name: "Alice", email: "alice@example.com" },
      { title: "Hello Drizzle", slug: "hello-drizzle" },
    );

    expect(author.id).toBe(1);
    expect(article.authorId).toBe(author.id);
    expect(article.published).toBe(false);
  });

  test("rolls back author creation if article insert fails", () => {
    repo.createAuthorWithArticle(
      { name: "Alice", email: "alice@example.com" },
      { title: "First", slug: "unique-slug" },
    );

    expect(() =>
      repo.createAuthorWithArticle(
        { name: "Bob", email: "bob@example.com" },
        { title: "Duplicate", slug: "unique-slug" },
      ),
    ).toThrow();

    const allAuthors = db.select().from(authors).all();
    expect(allAuthors).toHaveLength(1);
  });

  test("queries with prepared statement, join, and relational API", async () => {
    const { article } = repo.createAuthorWithArticle(
      { name: "Dev", email: "dev@example.com" },
      { title: "Bun SQLite Guide", slug: "bun-sqlite-guide" },
    );

    const updated = repo.publishAndIncrementViews(article.id);
    expect(updated?.published).toBe(true);
    expect(updated?.views).toBe(1);

    const bySlug = repo.findArticleBySlug("bun-sqlite-guide");
    expect(bySlug?.title).toBe("Bun SQLite Guide");

    const joined = repo.listPublishedWithAuthor();
    expect(joined).toEqual([
      {
        id: article.id,
        title: "Bun SQLite Guide",
        slug: "bun-sqlite-guide",
        views: 1,
        authorName: "Dev",
      },
    ]);

    const relational = await repo.listAuthorsWithArticles();
    expect(relational[0].articles).toHaveLength(1);
    expect(relational[0].articles[0].slug).toBe("bun-sqlite-guide");
  });

  test("cascades delete from author to articles", () => {
    const { author } = repo.createAuthorWithArticle(
      { name: "Temp", email: "temp@example.com" },
      { title: "Temp Post", slug: "temp-post" },
    );

    db.delete(authors).where(eq(authors.id, author.id)).run();
    expect(db.select().from(articles).all()).toHaveLength(0);
  });
});
{% endhighlight %}

รันทดสอบด้วย `bun test`:

{% highlight text %}
bun test v1.1.42 (50eec002)

src/db/blog.test.ts:
✓ BlogRepository with Drizzle + bun:sqlite > creates author and article atomically inside transaction [1.24ms]
✓ BlogRepository with Drizzle + bun:sqlite > rolls back author creation if article insert fails [0.76ms]
✓ BlogRepository with Drizzle + bun:sqlite > queries with prepared statement, join, and relational API [1.85ms]
✓ BlogRepository with Drizzle + bun:sqlite > cascades delete from author to articles [0.42ms]

 4 pass
 0 fail
 12 expect() calls
Ran 4 tests across 1 files. [33.00ms]
{% endhighlight %}

## สรุป

`Drizzle ORM` เป็นตัวเลือกที่ลงตัวมากสำหรับโปรเจค TypeScript ที่ต้องการความเร็ว ความเบา และความโปร่งใสระดับ SQL โดยยังคงได้ประโยชน์ครบทั้ง type safety ตอนเขียนโค้ด, relational query ที่อ่านง่าย, transaction, prepared statement และระบบ migration จาก `drizzle-kit` โดยเฉพาะเมื่อจับคู่กับ `bun:sqlite` ที่ให้ทั้งความเร็วและประสบการณ์เขียน test แบบ in-memory ที่จบครบในไม่กี่มิลลิวินาที
