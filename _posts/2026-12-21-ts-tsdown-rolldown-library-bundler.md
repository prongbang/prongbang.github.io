---
layout: post
title: "[JavaScript] Bundle ไลบรารี TypeScript ความเร็วสูงด้วย tsdown (Rolldown + Oxc)"
short_description: "แนะนำ rolldown-rs/tsdown ไลบรารี Bundler สำหรับ TypeScript/JavaScript ที่ขับเคลื่อนด้วย Rolldown และ Oxc รองรับ Dual-Format ESM/CJS, สร้างไฟล์ .d.ts อัตโนมัติ, Auto package.json exports, Unbundle mode และ Programmatic build() API"
date: 2026-12-21 09:05:00 +0700
categories: [javascript]
tags: [javascript]
cover_image: /assets/images/javascript/13.png
author: "Devไปวันๆ"
---

เวลาพัฒนาไลบรารีหรือแพ็กเกจ TypeScript เพื่อเผยแพร่ลง npm หรือใช้ภายใน Monorepo หลายคนมักคุ้นเคยกับ `tsup` ที่สร้างบน `esbuild` แต่ปัญหาที่เจอบ่อยเมื่อโปรเจคโตขึ้นคือขั้นตอนการสร้างไฟล์ Declaration (`.d.ts`) ยังต้องพึ่ง TypeScript Compiler (`tsc`) ทำให้ build ช้าลงมาก แถมยังต้องมานั่งเขียน `exports`, `main`, `module`, `types` ใน `package.json` เองทุกครั้งที่เพิ่ม subpath entrypoint ใหม่

**`tsdown`** (`rolldown-rs/tsdown`) เป็น Library Bundler ยุคใหม่ที่ออกแบบมาให้ใช้งานง่ายแบบ Zero-Config ในสไตล์เดียวกับ `tsup` แต่เปลี่ยนแกนหลักมาใช้ **Rolldown** (Bundler ภาษา Rust ที่เข้ากันได้กับ Rollup API) ร่วมกับ **Oxc** สำหรับประมวลผล TypeScript และสร้างไฟล์ `.d.ts` ความเร็วสูง พร้อมฟีเจอร์สำคัญอย่างการสร้าง `package.json` `exports` อัตโนมัติ, Unbundle mode และตรวจสอบแพ็กเกจก่อนเผยแพร่

Repository: [github.com/rolldown-rs/tsdown](https://github.com/rolldown-rs/tsdown)

## tsdown คืออะไร และมีจุดเด่นอะไรบ้าง

`tsdown` ออกแบบมาเพื่อแก้จุดคอขวดของการทำ TypeScript Library Bundling โดยเฉพาะ มีจุดเด่นหลักดังนี้:

- **ขับเคลื่อนด้วย Rolldown + Oxc (Rust-Powered)**: รวมความเร็วของการ Bundle จาก Rolldown เข้ากับการ Transform และ Emit ไฟล์ `.d.ts` ด้วย Oxc ผ่าน `rolldown-plugin-dts`
- **รองรับ `isolatedDeclarations` อัตโนมัติ**: เมื่อเปิด `"isolatedDeclarations": true` ใน `tsconfig.json` ตัว `tsdown` จะเลือกใช้ Oxc ในการสร้างไฟล์ `.d.ts` โดยตรง ทำให้สร้าง Type Definitions ได้เร็วขึ้นมากโดยไม่ต้องรัน full type-checking graph
- **Dual-Format & Multi-Entry ในตัว**: คอมไพล์ออกเป็นทั้ง `esm` (`.mjs`), `cjs` (`.cjs`), `iife` หรือ `umd` พร้อม `.d.mts` / `.d.cts` และ `.map` ได้ในคำสั่งเดียว
- **Auto `package.json` Exports (`exports: true`)**: สร้างและอัปเดต field `exports`, `main`, `module` และ `types` ใน `package.json` ให้ตรงกับทุก entrypoint โดยอัตโนมัติ ลดโอกาสเขียน path ผิด
- **Unbundle Mode (`--unbundle`)**: คงโครงสร้างไฟล์แบบ 1-ต่อ-1 ตามซอร์สโค้ดต้นฉบับ เหมาะกับแพ็กเกจขนาดใหญ่หรือ backend library ที่อยากให้ tree-shaking ฝั่ง consumer ทำงานได้เต็มที่
- **Quality Checks & Programmatic API**: มีตัวเลือก `--publint`, `--attw`, `--unused` สำหรับตรวจความสมบูรณ์ของแพ็กเกจ และเรียกใช้ผ่านฟังก์ชัน `build()` ในสคริปต์ JavaScript/TypeScript ได้โดยตรง (รองรับ `write: false` สำหรับอ่าน output ใน memory)

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **`tsdown@0.23.11`** (ขับเคลื่อนด้วย `rolldown v1.5.1`), `typescript@7.1.2`, `Node.js v26.12.1` และ `Bun v1.1.42`

เริ่มต้นสร้างโปรเจคและติดตั้ง dependency:

{% highlight shell %}
mkdir slugkit-demo && cd slugkit-demo
bun init -y
bun add -d tsdown typescript @types/bun
{% endhighlight %}

เตรียม `package.json`:

{% highlight json %}
{
  "name": "slugkit-demo",
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "build": "tsdown",
    "typecheck": "tsc --noEmit",
    "test": "bun test"
  },
  "devDependencies": {
    "@types/bun": "^1.5.0",
    "tsdown": "^0.23.11",
    "typescript": "^7.1.2"
  }
}
{% endhighlight %}

กำหนด `tsconfig.json` โดยเปิด `isolatedDeclarations: true` เพื่อใช้ประโยชน์จากการสร้าง `.d.ts` ความเร็วสูง:

{% highlight json %}
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ESNext"],
    "types": ["bun"],
    "strict": true,
    "isolatedDeclarations": true,
    "declaration": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src", "test", "scripts", "tsdown.config.ts"]
}
{% endhighlight %}

## สร้างซอร์สโค้ดแบบ Multi-Entry

ลองสร้างไลบรารีตัวอย่างที่มี 2 entrypoint คือ `src/index.ts` (สำหรับจัดการข้อความและ slug) และ `src/format.ts` (สำหรับจัดรูปแบบขนาดไฟล์และเวลา) โดยกำหนด type annotation ของฟังก์ชันและ export ให้ชัดเจนตามกฎ `isolatedDeclarations`:

สร้างไฟล์ `src/index.ts`:

{% highlight typescript %}
export interface SlugOptions {
  separator?: string;
  maxLength?: number;
}

export function slugify(input: string, options: SlugOptions = {}): string {
  const separator = options.separator ?? "-";
  const normalized = input
    .trim()
    .toLowerCase()
    .normalize("NFKD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/[^a-z0-9]+/g, separator)
    .replace(new RegExp(`^\\${separator}+|\\${separator}+$`, "g"), "");

  if (options.maxLength && normalized.length > options.maxLength) {
    return normalized
      .slice(0, options.maxLength)
      .replace(new RegExp(`\\${separator}+$`, "g"), "");
  }

  return normalized;
}

export function truncate(text: string, maxLength: number, suffix: string = "..."): string {
  if (text.length <= maxLength) {
    return text;
  }
  const cut = Math.max(0, maxLength - suffix.length);
  return `${text.slice(0, cut)}${suffix}`;
}
{% endhighlight %}

สร้างไฟล์ `src/format.ts` สำหรับเป็น subpath entrypoint `./format`:

{% highlight typescript %}
export type ByteUnit = "B" | "KB" | "MB" | "GB";

export function formatBytes(bytes: number, decimals: number = 2): string {
  if (bytes <= 0) return "0 B";
  const units: ByteUnit[] = ["B", "KB", "MB", "GB"];
  const index = Math.min(
    Math.floor(Math.log(bytes) / Math.log(1024)),
    units.length - 1,
  );
  const value = bytes / 1024 ** index;
  return `${value.toFixed(index === 0 ? 0 : decimals)} ${units[index]}`;
}

export function formatDuration(ms: number): string {
  if (ms < 1000) return `${Math.round(ms)}ms`;
  const seconds = ms / 1000;
  if (seconds < 60) return `${seconds.toFixed(2)}s`;
  const minutes = Math.floor(seconds / 60);
  const rem = Math.round(seconds % 60);
  return `${minutes}m ${rem}s`;
}
{% endhighlight %}

## ตั้งค่า `tsdown.config.ts` และ Auto `exports`

สร้างไฟล์ `tsdown.config.ts` เพื่อกำหนดให้ build ทั้ง `esm` และ `cjs`, สร้าง `.d.ts` อัตโนมัติ, เปิด `sourcemap`, และให้ `tsdown` เขียน `exports` ลงใน `package.json` ให้อัตโนมัติ

> ข้อควรระวัง: หากใน `tsconfig.json` เปิด `isolatedDeclarations: true` และรวมไฟล์ `tsdown.config.ts` ไว้ใน `include` ด้วย ควรประกาศตัวแปร `const config: UserConfig = defineConfig(...)` ก่อน `export default config;` เพื่อให้ `tsc --noEmit` ผ่านโดยไม่ติด error `TS9037`

{% highlight typescript %}
import { defineConfig, type UserConfig } from "tsdown";

const config: UserConfig = defineConfig({
  entry: {
    index: "src/index.ts",
    format: "src/format.ts",
  },
  format: ["esm", "cjs"],
  dts: true,
  exports: true,
  clean: true,
  sourcemap: true,
  treeshake: true,
});

export default config;
{% endhighlight %}

ลองรัน build และ typecheck:

{% highlight shell %}
bun run build
bun run typecheck
{% endhighlight %}

ผลลัพธ์จากการรัน `bun run build`:

{% highlight text %}
$ tsdown
ℹ tsdown v0.23.11 powered by rolldown v1.5.1
ℹ config file: /private/tmp/blog-verify-tsdown/tsdown.config.ts
ℹ entry: src/index.ts, src/format.ts
ℹ tsconfig: tsconfig.json
ℹ Build start
ℹ [CJS] dist/index.cjs       0.84 kB │ gzip: 0.45 kB
ℹ [CJS] dist/format.cjs      0.73 kB │ gzip: 0.42 kB
ℹ [CJS] dist/index.cjs.map   1.60 kB │ gzip: 0.72 kB
ℹ [CJS] dist/format.cjs.map  1.38 kB │ gzip: 0.67 kB
ℹ [CJS] 4 files, total: 4.56 kB
ℹ [CJS] dist/index.d.cts   0.25 kB │ gzip: 0.16 kB
ℹ [CJS] dist/format.d.cts  0.19 kB │ gzip: 0.13 kB
ℹ [CJS] 2 files, total: 0.43 kB
✔ Build complete in 30ms
ℹ [ESM] dist/index.mjs       0.74 kB │ gzip: 0.39 kB
ℹ [ESM] dist/format.mjs      0.63 kB │ gzip: 0.36 kB
ℹ [ESM] dist/index.mjs.map   1.60 kB │ gzip: 0.71 kB
ℹ [ESM] dist/format.mjs.map  1.38 kB │ gzip: 0.67 kB
ℹ [ESM] dist/index.d.mts     0.25 kB │ gzip: 0.16 kB
ℹ [ESM] dist/format.d.mts    0.19 kB │ gzip: 0.13 kB
ℹ [ESM] 6 files, total: 4.78 kB
✔ Build complete in 31ms
{% endhighlight %}

ใช้เวลารวมเพียง ~30ms ต่อ format และจะได้ไฟล์ `.d.mts` หน้าตาสะอาดพร้อมใช้งานทันที:

{% highlight typescript %}
export interface SlugOptions {
  separator?: string;
  maxLength?: number;
}
export declare function slugify(input: string, options?: SlugOptions): string;
export declare function truncate(text: string, maxLength: number, suffix?: string): string;
{% endhighlight %}

นอกจากนี้ `exports: true` จะอัปเดต `package.json` ให้อัตโนมัติทั้ง `main`, `module`, `types` และ `exports` สำหรับทุก entrypoint:

{% highlight json %}
{
  "main": "./dist/index.cjs",
  "module": "./dist/index.mjs",
  "types": "./dist/index.d.cts",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs"
    },
    "./format": {
      "import": "./dist/format.mjs",
      "require": "./dist/format.cjs"
    },
    "./package.json": "./package.json"
  }
}
{% endhighlight %}

## Unbundle Mode และ Programmatic API

### 1. โหมด Unbundle (`--unbundle`)

ถ้าไม่ต้องการรวมโค้ดทุกไฟล์เข้าเป็น bundle ก้อนเดียว แต่แค่อยาก transpile เป็น `.mjs` + `.d.mts` ตามโครงสร้างโมดูลเดิม สามารถใช้ flag `--unbundle` ได้ทันที:

{% highlight shell %}
bunx tsdown src/index.ts src/format.ts --unbundle --dts -d dist-unbundle --no-config
{% endhighlight %}

จะได้ผลลัพธ์แยกตามแต่ละไฟล์ใน `dist-unbundle/` (`index.mjs`, `index.d.mts`, `format.mjs`, `format.d.mts`) ภายในเวลา 25ms

### 2. เรียกใช้ผ่าน Programmatic `build()` API

หากต้องการฝัง `tsdown` เข้าไปใน build pipeline หรือตรวจสอบขนาด chunk ใน memory โดยไม่เขียนลง disk (`write: false`) สามารถสร้างสคริปต์ `scripts/inspect-build.ts` แล้วรันด้วย Node.js ได้เลย:

{% highlight typescript %}
import { build } from "tsdown";

const handle = await build({
  config: false,
  entry: ["src/index.ts"],
  format: ["esm"],
  dts: true,
  write: false,
  clean: false,
  logLevel: "silent",
});

for (const bundle of handle.bundles) {
  for (const chunk of bundle.chunks) {
    const size =
      chunk.type === "chunk"
        ? Buffer.byteLength(chunk.code, "utf8")
        : Buffer.byteLength(chunk.source, "utf8");
    console.log(`${chunk.fileName}: ${size} bytes (${chunk.type})`);
  }
}
{% endhighlight %}

รันด้วย `node scripts/inspect-build.ts` จะได้ผลลัพธ์:

{% highlight text %}
index.d.mts: 247 bytes (chunk)
index.mjs: 706 bytes (chunk)
{% endhighlight %}

## ทดสอบ Output ทั้ง ESM และ CJS ด้วย `bun test`

สร้างไฟล์ `test/bundle.test.ts` เพื่อตรวจสอบว่าผลลัพธ์ที่ build ออกมาใน `dist/` ใช้งานได้จริงทั้งฝั่ง `import` (ESM) และ `require` (CJS):

{% highlight typescript %}
import { describe, expect, test } from "bun:test";
import { createRequire } from "node:module";
import { slugify, truncate } from "../dist/index.mjs";
import { formatBytes, formatDuration } from "../dist/format.mjs";

const require = createRequire(import.meta.url);
const cjsIndex = require("../dist/index.cjs");
const cjsFormat = require("../dist/format.cjs");

describe("tsdown dual-format output", () => {
  test("ESM entrypoints work as expected", () => {
    expect(slugify("Hello, tsdown & Rolldown!")).toBe("hello-tsdown-rolldown");
    expect(slugify("TypeScript Library Bundler", { maxLength: 16 })).toBe(
      "typescript-libra",
    );
    expect(truncate("Bundling with Rolldown and Oxc", 15)).toBe("Bundling wit...");
    expect(formatBytes(1536)).toBe("1.50 KB");
    expect(formatDuration(1250)).toBe("1.25s");
  });

  test("CJS entrypoints match ESM behavior", () => {
    expect(cjsIndex.slugify("Fast CJS Build")).toBe("fast-cjs-build");
    expect(cjsFormat.formatBytes(1048576)).toBe("1.00 MB");
  });
});
{% endhighlight %}

รันทดสอบด้วย `bun test`:

{% highlight text %}
bun test v1.1.42 (50eec002)

test/bundle.test.ts:
✓ tsdown dual-format output > ESM entrypoints work as expected [0.54ms]
✓ tsdown dual-format output > CJS entrypoints match ESM behavior [0.02ms]

 2 pass
 0 fail
 7 expect() calls
Ran 2 tests across 1 files. [6.00ms]
{% endhighlight %}

## สรุป

`tsdown` เป็นตัวเลือกที่ลงตัวมากสำหรับการพัฒนา TypeScript Library ในปัจจุบัน เพราะได้ความเร็วระดับ Rust จาก **Rolldown** และ **Oxc** โดยยังคงความเรียบง่ายในการตั้งค่าแบบเดียวกับ `tsup` แถมยังช่วยลดงานจุกจิกอย่างการสร้าง `.d.ts`, การจัดการ `package.json` `exports` สำหรับหลาย entrypoint รวมถึงมี Unbundle mode และ Programmatic API ให้ใช้งานครบจบในเครื่องมือเดียว
