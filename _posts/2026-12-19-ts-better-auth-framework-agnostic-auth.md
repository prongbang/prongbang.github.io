---
layout: post
title: "[JavaScript] สร้างระบบ Auth แบบครบวงจรและไม่ผูกติด Vendor ด้วย Better Auth"
short_description: "แนะนำ better-auth/better-auth ไลบรารี Authentication และ Authorization สำหรับ TypeScript ที่เก็บข้อมูลในฐานข้อมูลของเราเอง รองรับ Email/Password, Bearer Token, Organization Multi-Tenancy, OpenAPI/Scalar Docs และ Auto Migration บน Bun + SQLite"
date: 2026-12-19 19:50:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/8.png
author: "Devไปวันๆ"
---

เวลาพัฒนาระบบ Authentication ในฝั่ง TypeScript เรามักต้องเลือกระหว่างสองทางที่ไม่ค่อยลงตัวนัก ทางแรกคือใช้บริการ Hosted Auth (Auth-as-a-Service) ที่เริ่มใช้งานได้ไว แต่พอผู้ใช้โตขึ้นก็เจอค่าใช้จ่ายคิดตาม MAU และข้อมูลผู้ใช้งานก็อยู่นอกฐานข้อมูลหลักของเรา ส่วนอีกทางคือเขียนระบบ Auth เองตั้งแต่ต้น ซึ่งต้องจัดการทั้งการ hash รหัสผ่าน, session lifecycle, CSRF, OAuth callback, 2FA, และระบบสิทธิ์ระดับองค์กร (multi-tenancy) ที่มีรายละเอียดความปลอดภัยซับซ้อนมาก

`Better Auth` (`better-auth/better-auth`) เป็น Open-Source Authentication และ Authorization Framework สำหรับ TypeScript (MIT License) ที่ออกแบบมาให้รันบน infrastructure ของเราเอง เก็บตาราง user/session ลงในฐานข้อมูลของเราโดยตรง และต่อยอดความสามารถผ่านระบบ Plugin ที่ได้มาตรฐานทั้งฝั่ง Server และ Client

Repository: [github.com/better-auth/better-auth](https://github.com/better-auth/better-auth) (เว็บไซต์เอกสาร: [better-auth.com](https://www.better-auth.com))

## Better Auth คืออะไร และแก้ปัญหาอะไร

หัวใจของ `Better Auth` คือการเป็น **Framework-Agnostic TypeScript Auth Engine** ที่ทำงานผ่าน Web Standard `Request` / `Response` ทำให้สามารถ mount เข้ากับ Bun, Hono, Elysia, Next.js, SvelteKit, Astro หรือ Express ได้โดยไม่ต้องเปลี่ยนโครงสร้างโปรเจคหลัก

จุดเด่นสำคัญของไลบรารีนี้ ได้แก่:

- **เป็นเจ้าของข้อมูล 100% (Full Data Ownership)**: เก็บข้อมูลผู้ใช้, session, account และ organization ลงในฐานข้อมูลของคุณเอง (PostgreSQL, MySQL, SQLite รวมถึง `bun:sqlite`, Drizzle ORM และ Prisma) ไม่มีข้อจำกัดเรื่อง MAU หรือ vendor lock-in
- **Standard Fetch Handler**: เปิด endpoint ทั้งหมดผ่านฟังก์ชัน `auth.handler(request)` เพียงจุดเดียว และตรวจ session ในฝั่ง API ด้วย `auth.api.getSession({ headers })`
- **Plugin Ecosystem ครบเครื่อง**: มี official plugins พร้อมใช้งานมากกว่า 50 ตัว ทั้ง `bearer`, `organization` (multi-tenancy/roles), `openAPI` (Scalar docs), `twoFactor`, `passkey`, `admin`, `apiKey`, `magicLink` และ `sso`
- **Type-Safe Client SDK**: มี `createAuthClient` ที่ infer type จาก plugin ที่ติดตั้งไว้โดยอัตโนมัติ เวลาเรียก `client.organization.create(...)` หรือ `client.signIn.email(...)` จะได้ autocomplete และ type checking ครบถ้วน
- **จัดการ Database Schema ได้ทั้ง CLI และ Code**: รองรับทั้ง `bunx --bun auth@latest generate / migrate` และการรัน migration ผ่านโค้ดด้วย `getMigrations(auth.options)`

## ติดตั้งและเตรียมโปรเจคบน Bun + SQLite

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Bun `1.1.42`** และ **`better-auth v1.7.31`** โดยใช้ `bun:sqlite` ที่ติดมากับ Bun จึงไม่ต้องติดตั้ง native driver เพิ่มเติม

สร้างโปรเจคและติดตั้งแพ็กเกจด้วยคำสั่ง:

{% highlight shell %}
mkdir better-auth-demo && cd better-auth-demo
bun init -y
bun add better-auth
{% endhighlight %}

ไฟล์ `package.json` ที่ได้จะมี dependency หลักดังนี้:

{% highlight json %}
{
  "name": "better-auth-demo",
  "module": "index.ts",
  "type": "module",
  "devDependencies": {
    "@types/bun": "latest"
  },
  "peerDependencies": {
    "typescript": "^5.0.0"
  },
  "dependencies": {
    "better-auth": "^1.7.31"
  }
}
{% endhighlight %}

ในงานจริงควรตั้งค่าตัวแปรสภาพแวดล้อมไว้ใน `.env` (secret ควรมีความยาวอย่างน้อย 32 ตัวอักษร):

{% highlight env %}
BETTER_AUTH_SECRET=your-super-secret-key-at-least-32-chars
BETTER_AUTH_URL=http://localhost:3000
{% endhighlight %}

## ตั้งค่า Better Auth และ Auto Migration ด้วย `getMigrations`

ในไฟล์ `src/auth.ts` เราจะสร้าง instance ของ `betterAuth` โดยส่ง `Database` จาก `bun:sqlite` เข้าไป เปิดใช้ `emailAndPassword` (กำหนดความยาวรหัสผ่านขั้นต่ำ 8 ตัวอักษร) ตั้งค่าอายุ session และเปิด 3 plugin ยอดนิยม ได้แก่:

1. `bearer()` — รองรับการส่ง token ผ่าน Header `Authorization: Bearer <token>` ควบคู่กับ Cookie ปกติ (ระบบจะคืน `set-auth-token` ใน response header หลัง sign-in/sign-up)
2. `organization()` — เพิ่มระบบองค์กร (Multi-tenant), slug และสิทธิ์สมาชิกให้อัตโนมัติ
3. `openAPI()` — สร้าง OpenAPI Schema และหน้าเอกสารโต้ตอบด้วย Scalar UI ที่ `/api/auth/reference`

พร้อมฟังก์ชัน `initAuthDatabase` ที่เรียก `getMigrations` จาก `better-auth/db/migration` เพื่อสร้างหรืออัปเดตตารางให้พร้อมทำงานทันทีตอนบูตแอปหรือตอนรัน test:

{% highlight typescript %}
// src/auth.ts
import { betterAuth } from "better-auth";
import { bearer, openAPI, organization } from "better-auth/plugins";
import { getMigrations } from "better-auth/db/migration";
import { Database } from "bun:sqlite";

export function createAuth(dbPath = "auth.sqlite") {
  const db = new Database(dbPath);

  return betterAuth({
    database: db,
    secret:
      process.env.BETTER_AUTH_SECRET ??
      "dev-secret-change-this-to-32-chars-minimum",
    baseURL: process.env.BETTER_AUTH_URL ?? "http://localhost:3000",
    emailAndPassword: {
      enabled: true,
      minPasswordLength: 8,
    },
    session: {
      expiresIn: 60 * 60 * 24 * 7, // 7 days
      updateAge: 60 * 60 * 24, // refresh every 24h
    },
    plugins: [
      bearer(),
      organization(),
      openAPI(),
    ],
  });
}

export type AppAuth = ReturnType<typeof createAuth>;

export async function initAuthDatabase(auth: AppAuth) {
  const { runMigrations } = await getMigrations(auth.options);
  await runMigrations();
}
{% endhighlight %}

## เชื่อมต่อกับ Bun Server, Protected Route และ Client SDK

ถัดมาสร้างไฟล์ `src/server.ts` เพื่อแยก HTTP handler ออกมาให้ทั้ง server จริงและ unit test เรียกใช้ตัวเดียวกันได้:

- Route ใต้ `/api/auth/*` จะส่งต่อให้ `auth.handler(request)` จัดการทั้งหมด (เช่น `/api/auth/sign-up/email`, `/api/auth/sign-in/email`, `/api/auth/organization/create`, `/api/auth/reference`)
- Route `/api/profile` จะใช้ `auth.api.getSession({ headers: request.headers })` ตรวจสอบสิทธิ์ ซึ่งรองรับทั้ง Session Cookie จากเบราว์เซอร์และ `Authorization: Bearer <token>` จาก Mobile App หรือ API Client

{% highlight typescript %}
// src/server.ts
import type { AppAuth } from "./auth";

export function createFetchHandler(auth: AppAuth) {
  return async (request: Request): Promise<Response> => {
    const url = new URL(request.url);

    // 1. ส่งทุก request ใต้ /api/auth/* ให้ Better Auth จัดการอัตโนมัติ
    if (url.pathname.startsWith("/api/auth")) {
      return auth.handler(request);
    }

    // 2. ตัวอย่าง Protected Route ที่ตรวจ Session (รองรับทั้ง Cookie และ Bearer Token)
    if (url.pathname === "/api/profile" && request.method === "GET") {
      const session = await auth.api.getSession({
        headers: request.headers,
      });

      if (!session) {
        return Response.json(
          { error: "Unauthorized" },
          { status: 401 },
        );
      }

      return Response.json({
        user: {
          id: session.user.id,
          email: session.user.email,
          name: session.user.name,
        },
        sessionId: session.session.id,
      });
    }

    return Response.json({ error: "Not Found" }, { status: 404 });
  };
}
{% endhighlight %}

ฝั่ง entrypoint `src/index.ts` ใช้สำหรับรันเซิร์ฟเวอร์จริงบน Bun:

{% highlight typescript %}
// src/index.ts
import { createAuth, initAuthDatabase } from "./auth";
import { createFetchHandler } from "./server";

const auth = createAuth("auth.sqlite");
await initAuthDatabase(auth);

const server = Bun.serve({
  port: Number(process.env.PORT ?? 3000),
  fetch: createFetchHandler(auth),
});

console.log(`Auth server listening on http://localhost:${server.port}`);
console.log(`API Reference (Scalar): http://localhost:${server.port}/api/auth/reference`);
{% endhighlight %}

และฝั่ง Client (`src/client.ts`) สามารถสร้าง Type-Safe Client พร้อม plugin `organizationClient()` เพื่อเรียกสร้างหรือจัดการองค์กรได้แบบมี type inference เต็มรูปแบบ:

{% highlight typescript %}
// src/client.ts
import { createAuthClient } from "better-auth/client";
import { organizationClient } from "better-auth/client/plugins";

export function createAppAuthClient(baseURL: string) {
  return createAuthClient({
    baseURL,
    plugins: [organizationClient()],
  });
}
{% endhighlight %}

## ทดสอบ Flow จริงด้วย `bun test`

ข้อดีของการใช้ `:memory:` SQLite กับ `Bun.serve({ port: 0 })` คือเราสามารถเขียน integration test ครบทั้ง flow ตั้งแต่การปฏิเสธ request ที่ไม่มี token, สมัครสมาชิก, ล็อกอินรับ Bearer token, เรียก `/api/profile`, สร้างองค์กรผ่าน `authClient.organization.create`, ตรวจ OpenAPI schema/Scalar UI และตรวจ validation กรณีรหัสผ่านสั้นเกินไปได้ภายในเวลาหลักร้อยมิลลิวินาที

สร้างไฟล์ `src/auth.test.ts`:

{% highlight typescript %}
// src/auth.test.ts
import { afterAll, beforeAll, describe, expect, test } from "bun:test";
import { createAuth, initAuthDatabase } from "./auth";
import { createAppAuthClient } from "./client";
import { createFetchHandler } from "./server";

describe("Better Auth + Bun SQLite integration", () => {
  const auth = createAuth(":memory:");
  let server: ReturnType<typeof Bun.serve>;
  let baseURL: string;

  beforeAll(async () => {
    await initAuthDatabase(auth);
    server = Bun.serve({
      port: 0,
      fetch: createFetchHandler(auth),
    });
    baseURL = `http://localhost:${server.port}`;
  });

  afterAll(() => {
    server.stop(true);
  });

  test("rejects unauthenticated request to /api/profile with 401", async () => {
    const res = await fetch(`${baseURL}/api/profile`);
    expect(res.status).toBe(401);
  });

  test("sign up, sign in with bearer token, access profile, and create organization", async () => {
    // 1. Sign up
    const signUpRes = await fetch(`${baseURL}/api/auth/sign-up/email`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        email: "dev@example.com",
        password: "strong-password-123",
        name: "Dev Tester",
      }),
    });
    expect(signUpRes.status).toBe(200);
    const signUpJson = await signUpRes.json() as { user: { email: string; name: string } };
    expect(signUpJson.user.email).toBe("dev@example.com");

    // 2. Sign in & capture Bearer token from set-auth-token header
    const signInRes = await fetch(`${baseURL}/api/auth/sign-in/email`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        email: "dev@example.com",
        password: "strong-password-123",
      }),
    });
    expect(signInRes.status).toBe(200);

    const token = signInRes.headers.get("set-auth-token");
    expect(token).toBeTruthy();

    // 3. Call protected endpoint using Authorization: Bearer <token>
    const profileRes = await fetch(`${baseURL}/api/profile`, {
      headers: { Authorization: `Bearer ${token}` },
    });
    expect(profileRes.status).toBe(200);
    const profile = await profileRes.json() as {
      user: { id: string; email: string; name: string };
      sessionId: string;
    };
    expect(profile.user.email).toBe("dev@example.com");
    expect(profile.user.name).toBe("Dev Tester");
    expect(profile.sessionId).toBeTruthy();

    // 4. Use typed authClient with organization plugin + Bearer header
    const client = createAppAuthClient(baseURL);
    const orgRes = await client.organization.create(
      {
        name: "Acme Engineering",
        slug: "acme-eng",
      },
      {
        headers: { Authorization: `Bearer ${token}` },
      },
    );
    expect(orgRes.error).toBeNull();
    expect(orgRes.data?.name).toBe("Acme Engineering");
    expect(orgRes.data?.slug).toBe("acme-eng");
  });

  test("serves OpenAPI schema and Scalar reference UI", async () => {
    const schemaRes = await fetch(`${baseURL}/api/auth/open-api/generate-schema`);
    expect(schemaRes.status).toBe(200);
    const schema = await schemaRes.json() as { openapi: string; paths: Record<string, unknown> };
    expect(schema.openapi).toBeDefined();
    expect(Object.keys(schema.paths).length).toBeGreaterThan(0);

    const docsRes = await fetch(`${baseURL}/api/auth/reference`);
    expect(docsRes.status).toBe(200);
    const html = await docsRes.text();
    expect(html.toLowerCase()).toContain("scalar");
  });
});

describe("Better Auth validation & error handling", () => {
  const auth = createAuth(":memory:");
  let server: ReturnType<typeof Bun.serve>;
  let baseURL: string;

  beforeAll(async () => {
    await initAuthDatabase(auth);
    server = Bun.serve({ port: 0, fetch: createFetchHandler(auth) });
    baseURL = `http://localhost:${server.port}`;
  });

  afterAll(() => {
    server.stop(true);
  });

  test("rejects password shorter than minPasswordLength (8 chars)", async () => {
    const res = await fetch(`${baseURL}/api/auth/sign-up/email`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        email: "short@example.com",
        password: "123",
        name: "Short Pass",
      }),
    });
    expect(res.status).toBe(400);
  });
});
{% endhighlight %}

รันตรวจ TypeScript และทดสอบทั้งหมดด้วย `bun test` กับ `bunx tsc --noEmit`:

{% highlight text %}
bun test v1.1.42 (50eec002)

src/auth.test.ts:
✓ Better Auth + Bun SQLite integration > rejects unauthenticated request to /api/profile with 401 [5.60ms]
✓ Better Auth + Bun SQLite integration > sign up, sign in with bearer token, access profile, and create organization [89.07ms]
✓ Better Auth + Bun SQLite integration > serves OpenAPI schema and Scalar reference UI [9.20ms]
2026-12-19T12:45:55.434Z WARN [Better Auth]: Password is too short
✓ Better Auth validation & error handling > rejects password shorter than minPasswordLength (8 chars) [3.89ms]

 4 pass
 0 fail
 18 expect() calls
Ran 4 tests across 1 files. [200.00ms]
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้จริง

- **ห้ามใช้ fallback secret บน Production**: ตัวอย่างด้านบนมี fallback string เพื่อความสะดวกในการรันทดสอบ local เท่านั้น บน production ต้องตั้งค่า `BETTER_AUTH_SECRET` แบบสุ่มที่มีความยาวอย่างน้อย 32 ตัวอักษรและไม่ commit ลง Git
- **เลือกวิธี Migration ให้ตรงกับ Adapter**: `getMigrations` ใช้ได้เฉพาะ built-in Kysely adapter (เช่น SQLite/Bun SQLite, Postgres, MySQL โดยตรง) หากโปรเจคใช้ Drizzle หรือ Prisma adapter ให้ใช้ `bunx --bun auth@latest generate` เพื่อสร้าง schema แล้ว migrate ผ่าน `drizzle-kit` หรือ `prisma migrate` แทน
- **กำหนด `trustedOrigins` เมื่อแยกโดเมน Frontend/Backend**: ถ้าหน้าเว็บกับ Auth API อยู่คนละ origin ควรระบุ `trustedOrigins` ใน config เพื่อป้องกัน CSRF และให้ส่ง cookie ข้ามโดเมนได้อย่างปลอดภัย
- **แยก `openAPI()` ตาม Environment**: หน้า `/api/auth/reference` สะดวกมากตอนพัฒนาและตรวจ endpoint แต่บน production ควรปิดหรือจำกัดสิทธิ์การเข้าถึงหากไม่ต้องการเปิดเผยโครงสร้าง API สู่สาธารณะ

## สรุป

`Better Auth` เป็นตัวเลือกที่ลงตัวมากสำหรับทีมที่ใช้ TypeScript และอยากควบคุมข้อมูลผู้ใช้งานกับฐานข้อมูลไว้กับตัวเองโดยไม่ต้องเริ่มเขียนระบบ Auth ใหม่จากศูนย์ ด้วยโครงสร้างแบบ Web Standard ทำให้ต่อเข้ากับ Bun, Hono, Elysia หรือ Next.js ได้ทันที และยังเปิดใช้ฟีเจอร์ระดับองค์กรอย่าง Bearer Token, Multi-tenant Organization และ OpenAPI Docs ได้ใน config ชุดเดียวกัน
