---
layout: post
title: "[JavaScript] รวม Formatter, Type-Aware Linter และ GritQL Plugin ในตัวเดียวด้วย Biome v2"
short_description: "แนะนำ biomejs/biome เวอร์ชัน 2 Toolchain สำหรับโปรเจค JavaScript และ TypeScript ที่เขียนด้วย Rust รวม Formatter, Linter, Type-Aware Rules แบบไม่ต้องใช้ tsc, Assist จัดเรียง import และ GritQL Plugin ไว้ในเครื่องมือเดียว"
date: 2026-12-19 19:30:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/7.png
author: "Devไปวันๆ"
---

เวลาเริ่มต้นโปรเจค JavaScript หรือ TypeScript ใหม่ สิ่งที่ทีมมักต้องตั้งค่าซ้ำ ๆ คือการจับคู่ **Prettier** (จัดรูปแบบโค้ด), **ESLint** (ตรวจจับโค้ดที่เสี่ยงบั๊ก), **typescript-eslint** (ตรวจ rule ที่ต้องอาศัย type information) และ plugin เสริมสำหรับจัดเรียง `import` ปัญหาที่ตามมาบ่อยคือ config ชนกันระหว่าง Formatter กับ Linter ต้องคอยอัปเดต dependency หลายสิบตัว และเวลาโปรเจคโตขึ้นการรัน lint ก็ช้าลงอย่างเห็นได้ชัด

`Biome` (`biomejs/biome`) คือ Toolchain สำหรับเว็บโปรเจคยุคใหม่ที่เขียนด้วยภาษา **Rust** ออกแบบมาเพื่อรวม **Formatter**, **Linter** และ **Code Assist** ไว้ในไบนารีเดียวโดยไม่ต้องลง plugin แยก และตั้งแต่ Biome v2 เป็นต้นมายังเพิ่ม **Type-Aware Linting** (เช่น จับ floating promise โดยไม่ต้องพึ่ง `tsc`), **Domains**, และ **GritQL Plugins** สำหรับเขียน custom lint rule ของทีมเองได้อย่างรวดเร็ว

Repository: [github.com/biomejs/biome](https://github.com/biomejs/biome)

## Biome v2 คืออะไร และมีจุดเด่นอะไรบ้าง

`Biome` พัฒนามาเพื่อเป็น All-in-One Toolchain ที่ทำงานบน AST ตัวเดียวของโปรเจค ทำให้ทั้งการ format และ lint อ่านไฟล์เพียงครั้งเดียว (single pass) โดยมีจุดเด่นสำคัญดังนี้:

- **รวม Formatter + Linter + Assist ในตัวเดียว**: ควบคุมทุกอย่างผ่านไฟล์ `biome.json` (หรือ `biome.jsonc`) ไฟล์เดียว ไม่ต้องคอยลง `eslint-config-prettier` เพื่อปิดกฎที่ตีกัน
- **Prettier-Compatible Formatter**: รูปแบบการจัดหน้าโค้ดใกล้เคียง Prettier ประมาณ 97% พร้อมความเร็วระดับ Rust ที่ตรวจและจัดรูปทั้งโปรเจคได้ในระดับมิลลิวินาที
- **Type-Aware Linting โดยไม่ต้องใช้ `tsc`**: Biome v2 มีระบบ type inference engine ในตัว ทำให้เปิดใช้งาน rule ที่ต้องรู้ Type อย่าง `nursery/noFloatingPromises` ผ่าน `domains.types` ได้โดยไม่ต้องติดตั้งแพ็กเกจ `typescript` เพิ่มเพื่อรัน linter
- **Domains สำหรับจัดกลุ่มกฎตาม Stack**: เช่น `types` (type-aware resolution) และ `project` (cross-file analysis เช่น `noImportCycles`) รวมถึง domain ของ framework ต่าง ๆ ทำให้เปิดใช้กฎที่เหมาะกับโปรเจคได้เป็นสัดส่วน
- **Assist Actions**: จัดการงานปรับปรุงโค้ดที่ไม่ใช่ error โดยตรง เช่น `organizeImports` สำหรับจัดเรียง `import` อัตโนมัติ
- **GritQL Plugins**: เขียน custom rule เฉพาะขององค์กรด้วยภาษา `.grit` แล้วโหลดผ่าน array `plugins` ใน `biome.json` ได้ทันที

## ติดตั้งและสร้างไฟล์ Config ด้วย `biome init`

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Bun `1.1.42`** และ **`@biomejs/biome@2.6.11`**

สร้างโปรเจคและติดตั้ง `@biomejs/biome` แบบปักหมุดเวอร์ชันด้วย `-E` (`--save-exact`) ตามคำแนะนำของ Biome:

{% highlight shell %}
mkdir biome-demo && cd biome-demo
bun init -y
bun add -D -E @biomejs/biome
bunx biome init
{% endhighlight %}

คำสั่ง `bunx biome init` จะสร้างไฟล์ `biome.json` เริ่มต้นมาให้ทันที โดยมีโครงสร้างหลักสำหรับ formatter, linter (`preset: "recommended"`), VCS integration และ `assist.actions.source.organizeImports`

## ตั้งค่า Type-Aware Rules, Assist และ GritQL Plugin

ในตัวอย่างนี้เราจะต่อยอด `biome.json` ให้ใช้งานฟีเจอร์สำคัญของ Biome v2 ครบชุด ได้แก่:
1. เปิด `domains` สำหรับ `types` และ `project` พร้อมเปิดกฎ `nursery/noFloatingPromises` เป็น `error` เพื่อตรวจหา `Promise` ที่ถูกลืม `await` หรือ `.catch()`
2. เปิด `assist.actions.source.organizeImports` เพื่อเรียง `import` ให้เป็นระเบียบอัตโนมัติ
3. สร้าง GritQL Plugin ไฟล์ `plugins/no-console-log.grit` เพื่อเตือนเมื่อมีการทิ้ง `console.log(...)` ไว้ในโค้ด

สร้างไฟล์ `plugins/no-console-log.grit`:

{% highlight text %}
`console.log($args)` where {
	register_diagnostic(
		span = $args,
		message = "Avoid `console.log` in production code; use structured logger instead.",
		severity = "warn"
	)
}
{% endhighlight %}

จากนั้นอัปเดตไฟล์ `biome.json`:

{% highlight json %}
{
  "$schema": "https://biomejs.dev/schemas/2.6.11/schema.json",
  "vcs": {
    "enabled": true,
    "clientKind": "git",
    "useIgnoreFile": true
  },
  "files": {
    "includes": ["src/**/*.ts"]
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "linter": {
    "enabled": true,
    "domains": {
      "types": "recommended",
      "project": "recommended"
    },
    "rules": {
      "preset": "recommended",
      "nursery": {
        "noFloatingPromises": "error"
      }
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "double"
    }
  },
  "assist": {
    "enabled": true,
    "actions": {
      "source": {
        "organizeImports": "on"
      }
    }
  },
  "plugins": ["./plugins/no-console-log.grit"]
}
{% endhighlight %}

## ทดลองให้ Biome ตรวจจับบั๊กและปัญหาสไตล์

ลองสร้างไฟล์ `src/bad.ts` ที่มีปัญหาครบทั้ง 4 แบบ ได้แก่:
- เรียงลำดับ `import` สลับกัน (`node:path` มาก่อน `node:fs/promises`)
- ใช้ชนิดข้อมูล `any` (`lint/suspicious/noExplicitAny`)
- ทิ้ง `console.log` ไว้ในโค้ด (ตรวจจับโดย GritQL plugin)
- เรียกฟังก์ชัน async `saveAuditLog(payload)` โดยลืม `await` (`lint/nursery/noFloatingPromises`)

{% highlight typescript %}
import { join } from "node:path";
import { readFile } from "node:fs/promises";

async function saveAuditLog(entry: any): Promise<void> {
  await readFile(join(process.cwd(), "package.json"), "utf8");
  console.log("saved", entry);
}

export function triggerAudit(payload: unknown) {
  saveAuditLog(payload);
}
{% endhighlight %}

รันตรวจสอบด้วยคำสั่ง:

{% highlight shell %}
bunx biome check src/bad.ts
{% endhighlight %}

ผลลัพธ์จาก Biome จะระบุตำแหน่ง, สาเหตุ และคำแนะนำชัดเจนในเวลาเพียงไม่กี่มิลลิวินาที:

{% highlight text %}
src/bad.ts:4:36 lint/suspicious/noExplicitAny ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ! Unexpected any. Specify a different type.

src/bad.ts:6:15 plugin ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ! Avoid `console.log` in production code; use structured logger instead.

src/bad.ts:1:1 assist/source/organizeImports  FIXABLE  ━━━━━━━━━━━━━━━━━━━━━━━━━

  × Sort these imports.

src/bad.ts:10:3 lint/nursery/noFloatingPromises ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  × A "floating" Promise was found, meaning it is not properly handled and could lead to ignored errors or unexpected behavior.

Checked 1 file in 5ms. No fixes applied.
Found 2 errors.
Found 2 warnings.
{% endhighlight %}

จะเห็นว่าทั้ง **Type-Aware Rule** (`noFloatingPromises`), **Built-in Linter** (`noExplicitAny`), **Custom GritQL Plugin**, และ **Assist** (`organizeImports`) ทำงานร่วมกันในคำสั่ง `biome check` เพียงคำสั่งเดียว

## แก้ไขโค้ดให้สะอาด ตรวจผ่าน `biome ci` และรัน Unit Test

ต่อไปลองเขียนโค้ดที่ปลอดภัยจริงใน `src/audit.ts` โดยกำหนด interface `AuditEntry` แทน `any`, `await` Promise อย่างถูกต้อง, และเอา `console.log` ออก:

{% highlight typescript %}
import { readFile } from "node:fs/promises";
import { join } from "node:path";

export interface AuditEntry {
  action: string;
  actor: string;
}

export async function formatAuditRecord(
  entry: AuditEntry,
  packageJsonDir: string,
): Promise<string> {
  const raw = await readFile(join(packageJsonDir, "package.json"), "utf8");
  const pkg = JSON.parse(raw) as { name?: string };
  const appName = pkg.name ?? "unknown-app";
  return `[${appName}] ${entry.actor}: ${entry.action}`;
}

export async function triggerAudit(entry: AuditEntry, packageJsonDir: string): Promise<string> {
  return await formatAuditRecord(entry, packageJsonDir);
}
{% endhighlight %}

พร้อมเขียน unit test ใน `src/audit.test.ts`:

{% highlight typescript %}
import { describe, expect, it } from "bun:test";
import { resolve } from "node:path";
import { triggerAudit } from "./audit";

describe("triggerAudit", () => {
  it("formats audit record cleanly without floating promises", async () => {
    const projectRoot = resolve(import.meta.dir, "..");
    const record = await triggerAudit(
      { action: "biome.ci.passed", actor: "ci-runner" },
      projectRoot,
    );
    expect(record).toContain("ci-runner: biome.ci.passed");
  });
});
{% endhighlight %}

สำหรับ workflow ประจำวันและบน CI Pipeline สามารถใช้ 2 คำสั่งนี้คู่กัน:
- **`bunx biome check --write src/`**: จัดรูปแบบไฟล์, เรียง `import` และแก้ safe fix อัตโนมัติระหว่างพัฒนา
- **`bunx biome ci src/`**: ตรวจสอบ Formatter, Linter และ Assist แบบ read-only โดยไม่แก้ไฟล์ เหมาะสำหรับรันใน GitHub Actions

{% highlight shell %}
bunx biome check --write src/ && bunx biome ci src/ && bun test
{% endhighlight %}

ผลลัพธ์ที่ได้หลังรันจริง:

{% highlight text %}
Checked 2 files in 8ms. Fixed 1 file.
Checked 2 files in 4ms. No fixes applied.
bun test v1.1.42 (50eec002)

src/audit.test.ts:
✓ triggerAudit > formats audit record cleanly without floating promises [1.11ms]

 1 pass
 0 fail
 1 expect() calls
Ran 1 tests across 1 files. [9.00ms]
{% endhighlight %}

## ย้ายจาก ESLint และ Prettier มายัง Biome

หากโปรเจคเดิมใช้ ESLint หรือ Prettier อยู่แล้ว ไม่จำเป็นต้องไล่เขียน `biome.json` ใหม่ตั้งแต่ศูนย์ เพราะ Biome มีคำสั่ง migrate มาให้พร้อมใช้งาน:

{% highlight shell %}
bunx biome migrate prettier --write
bunx biome migrate eslint --write
{% endhighlight %}

โดยคำสั่ง `biome migrate` จะอ่านไฟล์ config เดิมแล้วแปลง rule และ option ที่เทียบเคียงกันได้มาใส่ใน `biome.json` ให้โดยอัตโนมัติ

## สรุป

`Biome` เป็นตัวเลือกที่คุ้มค่ามากสำหรับทีมพัฒนา JavaScript และ TypeScript ที่ต้องการลดความซับซ้อนของเครื่องมือฝั่ง Dev Tooling จากเดิมที่ต้องดูแลทั้ง Prettier, ESLint และ plugin หลายตัวให้เหลือเพียง `biome.json` ไฟล์เดียว การมาของ **Type-Aware Linting** ใน Biome v2 อย่าง `noFloatingPromises` ที่ไม่ต้องพึ่ง `tsc`, ระบบ **Domains**, **Assist** จัดเรียง `import`, และ **GritQL Plugins** ทำให้ทั้งความเร็วในเครื่องนักพัฒนาและบน CI เร็วขึ้นอย่างชัดเจนโดยไม่เสียมาตรฐานคุณภาพโค้ด
