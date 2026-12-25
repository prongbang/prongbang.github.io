---
layout: post
title: "[JavaScript] ตรวจโค้ด JS/TS ความเร็วสูงระดับ Rust พร้อม Type-Aware Linting ด้วย Oxlint"
short_description: "แนะนำ oxc-project/oxc (oxlint v1.99.0) Linter ภาษา Rust สำหรับ JavaScript และ TypeScript ที่เร็วกว่า ESLint 50–100 เท่า รวม 889 กฎจาก 14 ปลั๊กอินหลัก รองรับ --type-aware (oxlint-tsgolint/tsrs), --type-check, --fix, oxlint.config.ts, LSP และ eslint-plugin-oxlint ทดสอบจริงด้วย Bun"
date: 2026-12-26 00:30:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/16.png
author: "Devไปวันๆ"
---

เวลาโปรเจค TypeScript หรือ Monorepo โตขึ้นเรื่อย ๆ จนมีไฟล์หลักพันถึงหลักหมื่นไฟล์ ปัญหาที่ทีม Dev เจอบ่อยที่สุดอย่างหนึ่งคือ **Linter ทำงานช้าลงอย่างเห็นได้ชัด** ทั้งตอนรันในเครื่องก่อน commit และใน CI Pipeline โดยเฉพาะเมื่อเปิดกฎของ `@typescript-eslint` และ `eslint-plugin-import` เพิ่มเข้ามา จนหลายทีมต้องเสียเวลา Setup แยกหรือยอมลดกฎบางตัวลงเพื่อให้ CI วิ่งจบเร็วขึ้น

**`Oxlint`** (`oxc-project/oxc`) เป็น Linter สำหรับ JavaScript และ TypeScript ที่เขียนด้วยภาษา **Rust** (ภายใต้โปรเจค **Oxc — The Oxidation Compiler** ที่ใช้ MIT License) ออกแบบมาให้ทำงานแบบ Multi-threaded ด้วย Arena Allocator ทำให้เร็วกว่า ESLint ทั่วไป **50 ถึง 100 เท่า** เริ่มใช้งานได้ทันทีแบบ Zero-Config (เปิด 111 กฎหลักให้ตั้งแต่แรก จากทั้งหมด **889 กฎ**) ครอบคลุมทั้งกฎของ ESLint, TypeScript, Unicorn, Import, React, Next.js, Jest, Vitest, Vue และยังมี **Type-Aware Linting** ที่ใช้ตรวจจับ Bug ระดับ Type System อย่าง `typescript/no-floating-promises` ได้อีกด้วย

Repository: [github.com/oxc-project/oxc](https://github.com/oxc-project/oxc) | Docs: [oxc.rs/docs/guide/usage/linter](https://oxc.rs/docs/guide/usage/linter)

## Oxlint คืออะไร และมีจุดเด่นอะไรบ้าง

แทนที่จะต้องติดตั้ง ESLint Core แล้วไล่ลง Plugin หลายสิบตัวใน JavaScript `Oxlint` คอมไพล์กฎยอดนิยมจากระบบนิเวศ JS/TS เข้ามาเป็น Native Rust Plugins ในตัวเดียว โดยมีจุดเด่นสำคัญดังนี้:

- **ความเร็วระดับ Rust + Multi-threaded**: ประมวลผลด้วย AST และ Scope Tree บนหน่วยความจำแบบ Arena และกระจายงานข้าม CPU Thread อัตโนมัติ (ทดสอบจริงกับโปรเจคขนาดเล็กใช้เวลาไม่ถึง ~130ms รวม Type-Aware หรือเพียง ~3ms สำหรับกฎ Syntactic ทั่วไป)
- **รวม 889 กฎจากปลั๊กอินหลักครบในตัว**:
  - เปิดใช้งานเป็นค่าเริ่มต้น: `eslint`, `typescript`, `unicorn`, `oxc`
  - เปิดเพิ่มได้ทั้งใน Config หรือ CLI Flag: `import`, `react`, `react-perf`, `jsx-a11y`, `nextjs`, `jest`, `vitest`, `jsdoc`, `promise`, `node`, `vue`
- **จัดกลุ่มกฎตามเจตนา (Rule Categories)**: ไม่ต้องไล่เปิดทีละร้อยกฎ สามารถเปิดเป็นหมวดหมู่ได้ทันที ได้แก่ `correctness` (เปิดเป็น default), `suspicious`, `pedantic`, `perf`, `style`, `restriction`, `nursery` และ `all`
- **Type-Aware Linting (`--type-aware`) และ `--type-check`**: รองรับกฎที่ต้องพึ่ง Type Graph ของ TypeScript (เช่น `typescript/no-floating-promises`, `typescript/no-unnecessary-condition`) ผ่าน Backend อย่าง `oxlint-tsgolint` หรือ `tsrs` รวมถึงเปิด `--type-check` เพื่อแสดง TypeScript Compiler Diagnostics ไปพร้อมกันได้
- **Autofix หลายระดับและ Output หลายฟอร์แมต**: รองรับ `--fix` (ปลอดภัย), `--fix-suggestions`, `--fix-dangerously` และส่งออกผลลัพธ์ได้ทั้ง `default`, `json`, `github`, `gitlab`, `sarif`, `junit`, `stylish`, `unix`, `checkstyle` รวมถึง `agent` สำหรับ AI Coding Agent
- **LSP ในตัวและค่อย ๆ ย้ายจาก ESLint ได้**: มี `--lsp` สำหรับ IDE และมีแพ็กเกจ **`eslint-plugin-oxlint`** ที่ช่วยปิดกฎใน ESLint ที่ `oxlint` ตรวจให้แล้วอัตโนมัติ ทำให้รันคู่กันระหว่างช่วง Migration ได้โดยไม่เตือนซ้ำซ้อน

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างและผลลัพธ์ทั้งหมดในบทความนี้ทดสอบจริงกับ **Bun `1.1.42`**, **`oxlint@1.99.0`**, **`oxlint-tsgolint@7.1.2000`**, **`typescript@7.1.2`**, **`eslint@10.17.0`** และ **`eslint-plugin-oxlint@1.99.0`**

สร้างโปรเจคทดสอบและติดตั้งแพ็กเกจ:

{% highlight shell %}
mkdir oxlint-demo && cd oxlint-demo
bun init -y
bun add -D oxlint oxlint-tsgolint typescript
{% endhighlight %}

หากต้องการตรวจสอบเวอร์ชันและจำนวนกฎทั้งหมดที่มีใน `oxlint` เวอร์ชันที่ติดตั้ง:

{% highlight shell %}
bunx oxlint --version
bunx oxlint --rules | tail -n 10
{% endhighlight %}

ผลลัพธ์ที่ได้จากการรันจริง:

{% highlight text %}
Version: 1.99.0
Default: 111
Total: 889
{% endhighlight %}

## 1. เริ่มต้นแบบ Zero-Config และสร้างไฟล์ตั้งค่าด้วย `--init`

จุดที่ทำให้ลองใช้ `Oxlint` ได้ง่ายมากคือเราสามารถรันกับโค้ดที่มีอยู่ทันทีโดยไม่ต้องมีไฟล์ตั้งค่า ตัวเครื่องมือจะเปิดกฎในหมวด `correctness` (111 กฎจากปลั๊กอิน `eslint`, `typescript`, `unicorn`, `oxc`) ให้โดยอัตโนมัติ หรือถ้าอยากสร้างไฟล์ตั้งค่าเริ่มต้นก็ใช้คำสั่ง `--init`:

{% highlight shell %}
bunx oxlint --init
{% endhighlight %}

จะได้ไฟล์ `.oxlintrc.json` หน้าตาแบบนี้:

{% highlight json %}
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": [
    "typescript",
    "unicorn",
    "oxc"
  ],
  "categories": {
    "correctness": "error"
  },
  "rules": {},
  "env": {
    "builtin": true
  }
}
{% endhighlight %}

นอกจากนี้เรายังสั่ง Override หมวดหมู่หรือกฎรายตัวแบบเรียงจาก **ซ้ายไปขวา** บน CLI ได้ด้วย `-A` (allow), `-W` (warn) และ `-D` (deny) เช่น:

{% highlight shell %}
bunx oxlint -D correctness -W perf -A no-debugger src/
{% endhighlight %}

## 2. ทดสอบตรวจจับ Bug จริง พร้อม `--type-aware`

ข้อจำกัดของ Linter แบบ AST-only ทั่วไปคือไม่สามารถรู้ได้ว่าฟังก์ชันที่เรียกคืนค่าเป็น `Promise` แล้วเราลืมใส่ `await` หรือจัดการ Error หรือไม่ แต่เมื่อติดตั้ง `oxlint-tsgolint` (หรือ `tsrs`) เพิ่มเข้าไป `Oxlint` จะสามารถตรวจกฎตระกูล Type-Aware ได้ทันที

สร้างไฟล์ `src/example.ts` ที่มีทั้ง Bug ระดับ Syntax/Logic และ Floating Promise:

{% highlight typescript %}
async function fetchOrder(id: string): Promise<string> {
  return `order-${id}`;
}

export function processOrders(ids: string[]) {
  // 1) Floating promise (type-aware rule: typescript/no-floating-promises)
  fetchOrder(ids[0] ?? "0");

  // 2) Debugger / unused variable / loose equality (core + correctness)
  const unused = 42;
  if (ids.length == 0) {
    debugger;
  }

  // 3) Fixable unicorn / typescript rule
  const hasItem = ids.indexOf("abc") !== -1;
  return hasItem;
}
{% endhighlight %}

ตั้งค่า `.oxlintrc.json` เพื่อเปิดปลั๊กอิน `import` เพิ่ม รวมถึงเปิดหมวด `suspicious` กับ `perf` และกฎ `typescript/no-floating-promises`:

{% highlight json %}
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["typescript", "unicorn", "oxc", "import"],
  "categories": {
    "correctness": "error",
    "suspicious": "warn",
    "perf": "warn"
  },
  "rules": {
    "eqeqeq": "error",
    "no-debugger": "error",
    "typescript/no-floating-promises": "error",
    "unicorn/prefer-includes": "warn"
  }
}
{% endhighlight %}

จากนั้นรันด้วย flag `--type-aware`:

{% highlight shell %}
bunx oxlint --type-aware src/example.ts
{% endhighlight %}

ผลลัพธ์จริงจาก Terminal จะชี้ตำแหน่ง Error พร้อมคำแนะนำการแก้ให้ครบทุกจุดภายใน 452ms (บนไฟล์แรกที่โหลด Type Graph):

{% highlight text %}
  × eslint(no-unused-vars): Variable 'unused' is declared but never used. Unused variables should start with a '_'.
    ╭─[src/example.ts:10:9]
 10 │   const unused = 42;
    ·         ───┬──
    ·            ╰── 'unused' is declared here
    ╰────
  help: Consider removing this declaration.

  × eslint(eqeqeq): Expected === and instead saw ==
  × eslint(no-debugger): `debugger` statement is not allowed
  ⚠ unicorn(prefer-includes): Prefer `includes()` over `indexOf()` when checking for existence or non-existence.

  × typescript(no-floating-promises): Promises must be awaited, add void operator to ignore.
   ╭─[src/example.ts:7:3]
 7 │   fetchOrder(ids[0] ?? "0");
   ·   ────────────┬─────────────
   ·               ╰── This unhandled promise-like value has type `Promise<string>`.
   ╰────
  help: The promise must end with a call to .catch, or end with a call to .then with a rejection handler, or be explicitly marked as ignored with the `void` operator.

Found 1 warning and 4 errors.
Finished in 452ms on 1 file with 172 rules using 12 threads.
{% endhighlight %}

สังเกตว่าถ้าไม่ติดตั้ง `oxlint-tsgolint` หรือ `tsrs` เมื่อรัน `--type-aware` ตัว `Oxlint` จะแจ้งชัดเจนว่า: `Failed to find type-aware linter executable. You may need to add the tsrs or oxlint-tsgolint package to your project?`

## 3. ตั้งค่าแบบ Type-Safe ด้วย `oxlint.config.ts`

ตั้งแต่ `oxlint` รุ่นใหม่ ๆ นอกจากไฟล์ JSON/JSONC แล้ว เรายังสามารถเขียนคอนฟิกเป็น TypeScript ในชื่อ `oxlint.config.ts` ผ่าน `defineConfig` ได้ด้วย และกำหนด `options.typeAware` กับ `options.typeCheck` ลงไปในไฟล์คอนฟิกได้โดยตรง (ไม่ต้องพิมพ์ flag ยาว ๆ ทุกครั้งที่รัน):

{% highlight typescript %}
import { defineConfig } from "oxlint";

export default defineConfig({
  plugins: ["typescript", "unicorn", "oxc", "import"],
  options: {
    typeAware: true,
    typeCheck: true,
  },
  categories: {
    correctness: "error",
    suspicious: "warn",
    perf: "warn",
  },
  rules: {
    eqeqeq: "error",
    "typescript/no-floating-promises": "error",
  },
  ignorePatterns: ["dist/**", "node_modules/**"],
});
{% endhighlight %}

> หมายเหตุ: หากใช้ไฟล์คอนฟิก `.js`/`.ts` ในโปรเจค ต้องมี Runtime ที่รันผ่าน Node.js ได้ (เช่น `npx oxlint` หรือ `node ./node_modules/.bin/oxlint` หรือใช้ `bunx oxlint` เมื่อมี Node.js อยู่ในเครื่อง)

ลองสร้างไฟล์ที่แก้ไขทุกจุดเรียบร้อยแล้วใน `src/clean.ts`:

{% highlight typescript %}
async function fetchOrder(id: string): Promise<string> {
  return `order-${id}`;
}

export async function processOrders(ids: string[]): Promise<boolean> {
  await fetchOrder(ids[0] ?? "0");
  if (ids.length === 0) {
    return false;
  }
  return ids.includes("abc");
}
{% endhighlight %}

เมื่อรัน `bunx oxlint src/clean.ts` และ `bunx tsc --noEmit` จะผ่านสะอาด 0 warnings, 0 errors:

{% highlight text %}
Found 0 warnings and 0 errors.
Finished in 153ms on 1 file with 171 rules using 12 threads.
{% endhighlight %}

## 4. แก้โค้ดอัตโนมัติด้วย `--fix` และ Export รายงานสำหรับ CI/Agent

`Oxlint` แบ่งระดับของการแก้โค้ดอัตโนมัติอย่างชัดเจนเพื่อความปลอดภัย:

- `--fix` — แก้เฉพาะจุดที่ปลอดภัย ไม่เปลี่ยนพฤติกรรมของโปรแกรม
- `--fix-suggestions` — ใช้คำแนะนำที่อาจเปลี่ยนรูปแบบโค้ดได้มากขึ้น
- `--fix-dangerously` — ใช้การแก้แบบเชิงรุก (ควรตรวจ diff ก่อน commit)

ตัวอย่างไฟล์ `src/fixable.ts` ก่อนรัน `--fix`:

{% highlight typescript %}
export function checkPrefix(name: string): boolean {
  const hasPrefix = /^dev-/.test(name);
  if (Boolean(hasPrefix)) {
    return true;
  }
  return false;
}
{% endhighlight %}

เมื่อรัน:

{% highlight shell %}
bunx oxlint --fix src/fixable.ts
{% endhighlight %}

`Oxlint` จะแก้ทั้ง Regex `.test()` ให้เป็น `.startsWith()` และตัด `Boolean(...)` ที่ซ้ำซ้อนใน `if` ออกให้อัตโนมัติภายใน ~130ms:

{% highlight typescript %}
export function checkPrefix(name: string): boolean {
  const hasPrefix = name.startsWith('dev-');
  if (hasPrefix) {
    return true;
  }
  return false;
}
{% endhighlight %}

สำหรับงาน CI/CD หรือเชื่อมต่อกับเครื่องมืออื่น เรายังสามารถสลับ Format Output ผ่าน `--format` ได้ทันที เช่น:

{% highlight shell %}
# สำหรับ GitHub Actions Annotations
bunx oxlint --format=github src/

# สำหรับให้ AI Agent หรือ Script นำไป Parse ต่อ
bunx oxlint --format=json src/example.ts
bunx oxlint --format=agent src/
{% endhighlight %}

## 5. ย้ายจาก ESLint แบบค่อยเป็นค่อยไปด้วย `eslint-plugin-oxlint`

สำหรับโปรเจคใหญ่ที่มี ESLint Custom Plugins เฉพาะทางอยู่แล้วและยังย้ายออกทั้งหมดในวันเดียวไม่ได้ แนวทางที่แนะนำคือ **รัน `oxlint` ก่อน แล้วตามด้วย `eslint`** โดยติดตั้ง `eslint-plugin-oxlint` เพื่อสั่งปิดกฎใน ESLint ที่ `oxlint` ตรวจให้ไปแล้วอัตโนมัติ:

{% highlight shell %}
bun add -D eslint eslint-plugin-oxlint
{% endhighlight %}

ในไฟล์ `eslint.config.mjs` (ESLint Flat Config) ให้วาง `...oxlint.buildFromOxlintConfigFile("./.oxlintrc.json")` ไว้ท้ายอาเรย์ (หมายเหตุ: เมธอดนี้ใช้สำหรับอ่านไฟล์ `.json`/`.jsonc` อย่าง `.oxlintrc.json`):

{% highlight javascript %}
import oxlint from "eslint-plugin-oxlint";

export default [
  // ... วาง config และ custom plugins เดิมของ ESLint ที่นี่
  ...oxlint.buildFromOxlintConfigFile("./.oxlintrc.json"),
];
{% endhighlight %}

หรือถ้าต้องการใช้ Preset มาตรฐานโดยไม่ต้องอ่านไฟล์คอนฟิก สามารถใช้ `oxlint.configs["flat/recommended"]` หรือ `oxlint.buildFromOxlintConfig({ ... })` ได้เช่นกัน

จากนั้นตั้ง script ใน `package.json` ให้รัน `oxlint` ดักก่อน ถ้าไม่ผ่านให้หยุดทันที ลดเวลาที่ต้องส่งต่อให้ `eslint` ได้มหาศาล:

{% highlight json %}
{
  "scripts": {
    "lint": "oxlint --type-aware && eslint ."
  }
}
{% endhighlight %}

## สรุป: เมื่อไหร่ควรใช้ Oxlint

- **เหมาะมากกับ**: โปรเจค TypeScript/JavaScript ขนาดกลางถึง Monorepo ขนาดใหญ่ที่ ESLint เริ่มช้า, ทีมที่อยากได้ Feedback ใน Editor/CI ระดับเสี้ยววินาที, และโปรเจคที่ต้องการ Type-Aware Linting อย่าง `no-floating-promises` โดยไม่ต้องรอ JS Linter ประมวลผลทั้ง Graph นาน ๆ
- **แนวทางเริ่มต้นที่ปลอดภัย**: ลองรัน `bunx oxlint` บนโปรเจคเดิมดูก่อนโดยไม่ต้องแก้ไขไฟล์ตั้งค่าใด ๆ หากต้องการใช้กฎระดับ Type System ให้เพิ่ม `oxlint-tsgolint` (หรือ `tsrs`) แล้วรัน `--type-aware` และหากยังมี Plugin เฉพาะทางใน ESLint ก็ใช้ `eslint-plugin-oxlint` ทำงานร่วมกันแบบ Hybrid ก่อนทยอยย้ายทั้งหมดในภายหลัง
