---
layout: post
title: "[React] จัดการ URL Search Params แบบ Type-Safe ใน React ด้วย nuqs"
short_description: "เจาะลึก nuqs (v2.10.3) ไลบรารี Type-Safe Search Params State Manager สำหรับ React, Next.js, React Router และ TanStack Router พร้อม Custom Parser, Debounce, urlKeys, createLoader, createSerializer และ Unit Test ด้วย NuqsTestingAdapter ทดสอบจริงด้วย Bun"
date: 2026-12-27 10:15:00 +0700
categories: [react]
tags: [react]
cover_image: /assets/images/react/8.png
author: "Devไปวันๆ"
---

เวลาพัฒนาหน้า Search, Filter, Table หรือ Pagination ใน React เรามักเก็บค่าตัวกรองไว้ใน `useState` ก่อน แล้วพออยากให้ผู้ใช้แชร์ลิงก์หน้าค้นหา กด Back/Forward ของเบราว์เซอร์ได้ หรือ Refresh แล้วค่าไม่หาย ก็ต้องมานั่งเขียนโค้ด Sync กับ `URLSearchParams` เอง ทั้งคอยแปลง `string` เป็น `number`/`boolean`/`array`, กัน Browser History API โดนยิงถี่เกินไปตอนพิมพ์ค้นหา และจัดการ Type Safety ระหว่างฝั่ง Client กับ Server

**`nuqs`** ([47ng/nuqs](https://github.com/47ng/nuqs)) คือไลบรารี **Type-Safe Search Params State Manager** สำหรับ React (MIT License) ที่ให้ประสบการณ์การใช้งานเหมือน `useState` แต่เก็บ State ไว้ใน URL Query String โดยตรง ปัจจุบันในเวอร์ชัน **v2.x (`2.10.3`)** รองรับทั้ง Next.js (App & Pages Router), React SPA (Vite/Parcel), Remix, React Router (v6/v7/v8) และ TanStack Router ผ่านระบบ Adapter

Repository: [github.com/47ng/nuqs](https://github.com/47ng/nuqs) | Docs: [nuqs.dev](https://nuqs.dev/)

## `nuqs` คืออะไร และแก้ปัญหาอะไรบ้าง

หากเทียบกับการใช้ `URLSearchParams` หรือ Router Hook ของแต่ละ Framework โดยตรง `nuqs` เข้ามาเติมเต็มช่องว่างสำคัญหลายจุด:

| ความสามารถ | `URLSearchParams` / Router Hook ทั่วไป | `nuqs` (`v2.10.3`) |
| --- | --- | --- |
| **Type Safety & Parsing** | ได้ค่าเป็น `string \| null` ต้องแปลงและเช็ค `NaN`/Edge Case เอง | มี Built-in Parsers (`parseAsInteger`, `parseAsBoolean`, `parseAsArrayOf`, `parseAsStringLiteral`, `parseAsJson`) และ `createParser` |
| **URL Cleanliness** | มักค้างค่า Default เช่น `?page=1&q=` เต็ม URL | `.withDefault(...)` + `clearOnDefault: true` (ค่าเริ่มต้น) ลบ Key ออกจาก URL ให้อัตโนมัติเมื่อกลับไปเป็นค่า Default |
| **Multi-Key Batching** | อัปเดตหลาย Key พร้อมกันอาจเกิด Race Condition หรือ History ซ้อน | `useQueryStates` อัปเดตหลาย Key พร้อมกันใน Transaction เดียว และรองรับ `urlKeys` ย่อชื่อ Key |
| **Rate Limiting (Debounce/Throttle)** | พิมพ์ใน Search Box แล้ว `history.replaceState` โดน Browser Throttle | มี `debounce(ms)` และ `throttle(ms)` ใน `limitUrlUpdates` ลดภาระ Browser History และ Server |
| **Server & Link Serialization** | ต้องประกอบ URL String เองซ้ำระหว่าง Client และ Server | ใช้ Parser ชุดเดียวกันกับ `createLoader`, `createSerializer`, `createSearchParamsCache` และ `createStandardSchemaV1` |
| **Unit Testing** | ต้อง Mock `useRouter` / `window.location` เอง | มี `NuqsTestingAdapter` และ `withNuqsTestingAdapter` จาก `nuqs/adapters/testing` ในตัว |

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างและ Unit Test ทั้งหมดในบทความนี้ทดสอบจริงด้วย **Bun `1.1.42`**, **`nuqs` `2.10.3`**, **`react` `19.3.1`**, **`@testing-library/react` `16.3.3`**, **`happy-dom` `21.0.4`** และ **`typescript` `7.1.2`** ผ่านการรัน `tsc --noEmit` และ `bun test`

เริ่มต้นสร้างโปรเจคและติดตั้งแพ็กเกจ:

{% highlight shell %}
mkdir nuqs_demo && cd nuqs_demo
bun init -y
bun add nuqs react react-dom
bun add -D @types/react @types/react-dom @testing-library/react happy-dom @happy-dom/global-registrator typescript
{% endhighlight %}

### เลือก Adapter ให้ตรงกับ Framework

`nuqs` แยกการทำงานกับ Router ออกเป็น Adapter โดยให้ครอบ `<NuqsAdapter>` ไว้ที่ Root ของแอป (ในไฟล์ `node_modules/nuqs/package.json` มี Export path พร้อมใช้ดังนี้):

| Framework / Environment | Import Path |
| --- | --- |
| **Next.js App Router** | `nuqs/adapters/next/app` |
| **Next.js Pages Router** | `nuqs/adapters/next/pages` |
| **React SPA (Vite / Parcel / CSR)** | `nuqs/adapters/react` |
| **React Router v6 / v7 / v8** | `nuqs/adapters/react-router/v6` (`v7`, `v8`) |
| **TanStack Router** | `nuqs/adapters/tanstack-router` |
| **Unit / Component Testing** | `nuqs/adapters/testing` |

ตัวอย่างการวาง `<NuqsAdapter>` ใน React SPA (เช่น `main.tsx` ของ Vite):

{% highlight tsx %}
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { NuqsAdapter } from "nuqs/adapters/react";
import { App } from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <NuqsAdapter>
      <App />
    </NuqsAdapter>
  </StrictMode>,
);
{% endhighlight %}

## 1. ออกแบบ Shared Parsers, Custom Parser และ `urlKeys`

แนวทางที่ดีที่สุดสำหรับโปรเจคจริงคือแยกไฟล์นิยาม Search Params (เช่น `src/searchParams.ts`) โดย Import Parser และ Utility จาก `nuqs/server` เพื่อให้เรียกใช้ได้ทั้งฝั่ง Client Component, Server Component, Route Loader และ Link Serializer จากแหล่งข้อมูลเดียว (Single Source of Truth)

ในตัวอย่างนี้เราจะสร้างหน้า Catalog ค้นหาสินค้าที่มีทั้ง:
- `query`: คำค้นหา (`string` ค่าเริ่มต้น `""`)
- `category`: หมวดหมู่สินค้า (`string | null`)
- `tags`: รายการแท็กแบบ Comma-separated (`string[]`)
- `inStock`: สถานะสินค้าพร้อมส่ง (`boolean`)
- `page`: เลขหน้า (`number`)
- `sort`: รูปแบบการเรียงลำดับแบบ Literal (`"newest" | "price-asc" | "price-desc"`)
- `priceRange`: **Custom Parser** แปลงข้อความรูปแบบ `"500-1500"` เป็น Object `{ min: 500, max: 1500 }` พร้อมเช็คความถูกต้อง (`min <= max`)

{% highlight ts %}
import {
  createLoader,
  createParser,
  createSearchParamsCache,
  createSerializer,
  parseAsArrayOf,
  parseAsBoolean,
  parseAsInteger,
  parseAsString,
  parseAsStringLiteral,
  type inferParserType,
  type UrlKeys,
} from "nuqs/server";

export const sortOptions = ["newest", "price-asc", "price-desc"] as const;
export type SortOption = (typeof sortOptions)[number];

export type PriceRange = { min: number; max: number };

// Custom parser สำหรับช่วงราคาในรูปแบบ "100-500"
export const parseAsPriceRange = createParser<PriceRange>({
  parse(queryValue) {
    const match = /^(\d+)-(\d+)$/.exec(queryValue.trim());
    if (!match) return null;
    const min = Number(match[1]);
    const max = Number(match[2]);
    if (!Number.isSafeInteger(min) || !Number.isSafeInteger(max) || min > max) {
      return null;
    }
    return { min, max };
  },
  serialize(value) {
    return `${value.min}-${value.max}`;
  },
  eq(a, b) {
    return a.min === b.min && a.max === b.max;
  },
});

export const catalogParsers = {
  query: parseAsString.withDefault(""),
  category: parseAsString,
  tags: parseAsArrayOf(parseAsString).withDefault([]),
  inStock: parseAsBoolean.withDefault(false),
  page: parseAsInteger.withDefault(1),
  sort: parseAsStringLiteral(sortOptions).withDefault("newest"),
  priceRange: parseAsPriceRange,
};

// ย่อชื่อ key บน URL ให้สั้นและอ่านง่าย เช่น ?q=keyboard&p=2
export const catalogUrlKeys: UrlKeys<typeof catalogParsers> = {
  query: "q",
  page: "p",
  inStock: "stock",
  priceRange: "price",
};

export type CatalogSearchParams = inferParserType<typeof catalogParsers>;

export const loadCatalogParams = createLoader(catalogParsers, {
  urlKeys: catalogUrlKeys,
});

export const serializeCatalogUrl = createSerializer(catalogParsers, {
  urlKeys: catalogUrlKeys,
});

export const catalogParamsCache = createSearchParamsCache(catalogParsers, {
  urlKeys: catalogUrlKeys,
});
{% endhighlight %}

จุดสังเกตสำคัญใน `createParser`:
- เมื่อข้อมูลเป็น Object หรือ Array ควรกำหนดฟังก์ชัน **`eq(a, b)`** ด้วยเสมอ เพื่อให้ `nuqs` เปรียบเทียบค่ากับ `defaultValue` ได้ถูกต้องเวลาทำ `clearOnDefault`
- `catalogUrlKeys` ช่วยให้ในโค้ดเราใช้ชื่อตัวแปรที่สื่อความหมาย (`filters.query`, `filters.page`, `filters.inStock`) แต่บน URL ของผู้ใช้สั้นกระชับ (`?q=...&p=2&stock=true`)

## 2. ใช้งาน `useQueryStates`, `useQueryState` และ `debounce` ใน Component

ใน Component เราสามารถใช้ `useQueryStates` เพื่ออ่านและอัปเดตหลาย Key พร้อมกัน เช่น เมื่อพิมพ์ค้นหาให้ Reset `page` กลับไปหน้า `1` ในการเรียกครั้งเดียว พร้อมใส่ `limitUrlUpdates: debounce(250)` เพื่อไม่ให้ยิงอัปเดต URL ทุกตัวอักษรที่พิมพ์:

{% highlight tsx %}
import { debounce, useQueryState, useQueryStates, parseAsBoolean } from "nuqs";
import {
  catalogParsers,
  catalogUrlKeys,
  serializeCatalogUrl,
  sortOptions,
  type SortOption,
} from "./searchParams";

export function CatalogFilters() {
  const [filters, setFilters] = useQueryStates(catalogParsers, {
    urlKeys: catalogUrlKeys,
    history: "push",
  });

  // Standalone single-key hook สำหรับ toggle มุมมองแบบ compact
  const [compactView, setCompactView] = useQueryState(
    "compact",
    parseAsBoolean.withDefault(false),
  );

  const nextPageHref = serializeCatalogUrl("/catalog", {
    ...filters,
    page: filters.page + 1,
  });

  const resetHref = serializeCatalogUrl("/catalog", {
    query: "",
    category: null,
    tags: [],
    inStock: false,
    page: 1,
    sort: "newest",
    priceRange: null,
  });

  return (
    <section aria-label="Catalog Filters">
      <input
        aria-label="Search products"
        value={filters.query}
        onChange={(e) =>
          void setFilters(
            { query: e.target.value, page: 1 },
            { limitUrlUpdates: e.target.value === "" ? undefined : debounce(250) },
          )
        }
      />

      <select
        aria-label="Sort by"
        value={filters.sort}
        onChange={(e) =>
          void setFilters({ sort: e.target.value as SortOption, page: 1 })
        }
      >
        {sortOptions.map((option) => (
          <option key={option} value={option}>
            {option}
          </option>
        ))}
      </select>

      <label>
        <input
          type="checkbox"
          aria-label="In stock only"
          checked={filters.inStock}
          onChange={(e) =>
            void setFilters({ inStock: e.target.checked, page: 1 })
          }
        />
        In stock only
      </label>

      <button
        type="button"
        onClick={() => void setFilters((prev) => ({ page: prev.page + 1 }))}
      >
        Next page ({filters.page})
      </button>

      <button
        type="button"
        onClick={() => void setCompactView((prev) => !prev)}
      >
        View: {compactView ? "compact" : "grid"}
      </button>

      <a href={nextPageHref}>Next Page Link</a>
      <a href={resetHref}>Reset Filters</a>

      <div data-testid="summary">
        {`q=${filters.query}|sort=${filters.sort}|page=${filters.page}|stock=${String(filters.inStock)}|tags=${filters.tags.join("+")}`}
      </div>
    </section>
  );
}
{% endhighlight %}

ข้อควรรู้เรื่อง UX และ History:
- **`history: "replace"` (ค่าเริ่มต้น)** เหมาะกับ Filter ทั่วไปที่ไม่อยากให้กด Back แล้วย้อนทีละคลิก ส่วน **`history: "push"`** เหมาะกับการเปลี่ยนหน้า (`page`) หรือ Tab ที่ผู้ใช้คาดหวังว่ากด Back แล้วย้อนกลับหน้าเดิมได้
- **`e.target.value === "" ? undefined : debounce(250)`** เป็นเทคนิคยอดนิยม เมื่อผู้ใช้ลบคำค้นหาจนว่างจะอัปเดต URL ทันทีโดยไม่ต้องรอ Debounce
- **`shallow: false`** (ตั้งเพิ่มได้เมื่อใช้ Next.js App Router) จะสั่งให้ Router วิ่งไป Re-render React Server Component บนเซิร์ฟเวอร์ใหม่ด้วย และส่ง `startTransition` จาก `React.useTransition()` เข้าไปเพื่อโชว์ Loading State ระหว่างรอเซิร์ฟเวอร์ตอบกลับได้

## 3. ฝั่ง Server: `createLoader` vs `createSearchParamsCache` vs `createStandardSchemaV1`

หลายคนมักสับสนว่าฝั่ง Server หรือ Non-Hook ควรใช้ตัวไหนใน `nuqs/server` ซึ่งจากการตรวจสอบซอร์สโค้ดจริงของ `nuqs@2.10.3` มีข้อแตกต่างที่ชัดเจน:

1. **`createLoader`**: แปลง Input ได้แทบทุกแบบทั้ง `URL`, `Request`, `URLSearchParams`, `string` (Query String) หรือ `Record<string, string | string[] | undefined>` และรองรับทั้ง Sync และ `Promise` (สำหรับ Next.js 15+ ที่ `searchParams` เป็น Promise) เหมาะกับ Route Loaders, API Routes, Server Actions หรือ Test
   - โหมดปกติจะ Fallback เป็น `defaultValue` (หรือ `null`) เมื่อค่าใน URL ผิดรูปแบบ
   - โหมด `{ strict: true }` จะ Throw Error ทันทีเมื่อ Parse ไม่ผ่าน
2. **`createSearchParamsCache`**: ออกแบบมาสำหรับ **React Server Components (Next.js App Router)** โดยเฉพาะ เพราะภายในเรียกใช้ `React.cache(...)` เพื่อจำค่าที่ Parse แล้วใน `page.tsx` ให้ Child Server Components เรียก `catalogParamsCache.get("page")` หรือ `.all()` ได้โดยไม่ต้องส่ง Props ลงไปหลายชั้น
   - **ข้อควรระวัง:** หากเรียก `.get()` หรือ `.all()` นอก RSC Render Context (เช่น ใน Unit Test ทั่วไป หรือ Client Runtime ที่ `React.cache` ไม่ได้ผูกกับ Request Scope) ตัว `nuqs` จะโยน Error `[nuqs] Empty search params cache... (NUQS-500)` จึงควรใช้ `createLoader` สำหรับงานนอก RSC
3. **`createStandardSchemaV1`**: สร้าง Schema ตามมาตรฐาน **Standard Schema v1** เพื่อนำไปเสียบกับ Router หรือ Validator ที่รองรับ (เช่น `validateSearch` ของ TanStack Router) โดย Input ที่ส่งให้ `validate(...)` ต้องเป็น **Object ที่ใช้ชื่อ Key ตาม `parsers`** (เช่น `{ query: "stand", page: 3 }`) ไม่ใช่ชื่อย่อ `urlKeys` เพราะภายในจะนำ Input ไป `serialize` แล้ว `load(..., { strict: true })` อีกที

## 4. เขียน Unit & Component Test ด้วย `NuqsTestingAdapter`

จุดแข็งมาก ๆ ของ `nuqs` คือมี `nuqs/testing` สำหรับทดสอบ Parser และ `nuqs/adapters/testing` สำหรับทดสอบ Component ด้วย React Testing Library โดยไม่ต้อง Mock Router ให้วุ่นวาย:

- **`NuqsTestingAdapter` / `withNuqsTestingAdapter`**: กำหนด `searchParams` ตั้งต้น, เปิด `hasMemory: true` เพื่อให้การอัปเดต State สะท้อนกลับมาเหมือน Adapter จริง และรับ `onUrlUpdate` Callback เพื่อ Assert `queryString`, `searchParams` และ `options.history`
- **`isParserBijective` / `testSerializeThenParse`**: ช่วยเช็กว่า Custom Parser แปลงไปกลับ (`serialize` <-> `parse`) ได้ค่าเดิม 100%

เตรียมไฟล์ Test Setup (`happydom.ts` และ `bunfig.toml`):

{% highlight ts %}
// happydom.ts
import { GlobalRegistrator } from "@happy-dom/global-registrator";

GlobalRegistrator.register();
{% endhighlight %}

{% highlight text %}
# bunfig.toml
[test]
preload = ["./happydom.ts"]
{% endhighlight %}

ไฟล์ทดสอบ `src/nuqs.test.tsx`:

{% highlight tsx %}
import { afterEach, describe, expect, it, mock } from "bun:test";
import { cleanup, fireEvent, render, screen, waitFor } from "@testing-library/react";
import {
  NuqsTestingAdapter,
  withNuqsTestingAdapter,
  type UrlUpdateEvent,
} from "nuqs/adapters/testing";
import { createStandardSchemaV1 } from "nuqs/server";
import { isParserBijective, testSerializeThenParse } from "nuqs/testing";
import { CatalogFilters } from "./CatalogFilters";
import {
  catalogParamsCache,
  catalogParsers,
  catalogUrlKeys,
  loadCatalogParams,
  parseAsPriceRange,
  serializeCatalogUrl,
} from "./searchParams";

afterEach(() => {
  cleanup();
});

describe("nuqs parser, loader, serializer, and cache", () => {
  it("validates custom PriceRange parser bijectivity", () => {
    expect(isParserBijective(parseAsPriceRange, "500-2500", { min: 500, max: 2500 })).toBe(true);
    expect(testSerializeThenParse(parseAsPriceRange, { min: 0, max: 999 })).toBe(true);
    expect(parseAsPriceRange.parse("900-100")).toBeNull();
    expect(parseAsPriceRange.parse("invalid")).toBeNull();
  });

  it("loads and parses search params with urlKeys and strict mode", () => {
    const parsed = loadCatalogParams(
      "?q=mechanical+keyboard&p=3&stock=true&sort=price-asc&tags=wireless,rgb&price=1500-4500",
    );
    expect(parsed).toEqual({
      query: "mechanical keyboard",
      category: null,
      tags: ["wireless", "rgb"],
      inStock: true,
      page: 3,
      sort: "price-asc",
      priceRange: { min: 1500, max: 4500 },
    });

    // กรณีค่าผิดรูปแบบในโหมดปกติจะ fallback เป็น default
    const fallback = loadCatalogParams("?p=abc&sort=unknown");
    expect(fallback.page).toBe(1);
    expect(fallback.sort).toBe("newest");

    // strict: true จะ throw เมื่อ parse ไม่ผ่าน
    expect(() => loadCatalogParams("?p=abc", { strict: true })).toThrow();
  });

  it("serializes URL cleanly with urlKeys and clearOnDefault", () => {
    const url = serializeCatalogUrl("/catalog", {
      query: "mouse",
      page: 1, // default value -> ถูกตัดออกจาก URL อัตโนมัติ
      sort: "price-desc",
      inStock: true,
      priceRange: { min: 500, max: 1500 },
    });
    expect(url).toBe("/catalog?q=mouse&stock=true&sort=price-desc&price=500-1500");

    // ลบเฉพาะบาง key โดยส่ง null
    const cleared = serializeCatalogUrl(url, { inStock: null });
    expect(cleared).toBe("/catalog?q=mouse&sort=price-desc&price=500-1500");
  });

  it("parses searchParams via createSearchParamsCache and validates via Standard Schema", async () => {
    const result = catalogParamsCache.parse({
      q: "monitor",
      p: "2",
      sort: "price-asc",
    });
    expect(result.query).toBe("monitor");
    expect(result.page).toBe(2);
    expect(result.sort).toBe("price-asc");

    // ทดสอบ createLoader จาก Request object จริง
    const fromRequest = loadCatalogParams(
      new Request("https://shop.example.com/catalog?q=oled&p=5&stock=true"),
    );
    expect(fromRequest.query).toBe("oled");
    expect(fromRequest.page).toBe(5);
    expect(fromRequest.inStock).toBe(true);

    // ทดสอบ createStandardSchemaV1 สำหรับ TanStack Router หรือ Standard Schema validator
    const schema = createStandardSchemaV1(catalogParsers, {
      urlKeys: catalogUrlKeys,
      partialOutput: true,
    });
    const validated = await schema["~standard"].validate({
      query: "stand",
      page: 3,
    });
    expect("value" in validated).toBe(true);
    if ("value" in validated) {
      expect(validated.value).toEqual({ query: "stand", page: 3 });
    }
  });
});

describe("CatalogFilters component with NuqsTestingAdapter", () => {
  it("hydrates initial state from searchParams and updates URL on interactions", async () => {
    const onUrlUpdate = mock<(event: UrlUpdateEvent) => void>(() => {});

    render(<CatalogFilters />, {
      wrapper: withNuqsTestingAdapter({
        searchParams: "?q=keycap&p=2&stock=true&tags=pbt,cherry",
        hasMemory: true,
        onUrlUpdate,
      }),
    });

    expect(screen.getByTestId("summary").textContent).toBe(
      "q=keycap|sort=newest|page=2|stock=true|tags=pbt+cherry",
    );

    // กดปุ่ม Next page -> page เปลี่ยนเป็น 3 และมี ?p=3 ใน URL
    fireEvent.click(screen.getByRole("button", { name: /Next page/i }));

    await waitFor(() => {
      expect(onUrlUpdate).toHaveBeenCalled();
      const lastCall = onUrlUpdate.mock.calls.at(-1)?.[0];
      expect(lastCall?.searchParams.get("p")).toBe("3");
      expect(lastCall?.options.history).toBe("push");
    });

    expect(screen.getByTestId("summary").textContent).toContain("page=3");
  });

  it("debounces search input updates and resets page to 1", async () => {
    const updates: UrlUpdateEvent[] = [];

    render(
      <NuqsTestingAdapter
        searchParams="?q=desk&p=4"
        hasMemory
        rateLimitFactor={1}
        onUrlUpdate={(event) => updates.push(event)}
      >
        <CatalogFilters />
      </NuqsTestingAdapter>,
    );

    const input = screen.getByLabelText("Search products");
    fireEvent.change(input, { target: { value: "ergo" } });
    fireEvent.change(input, { target: { value: "ergonomic" } });

    await waitFor(
      () => {
        expect(updates.length).toBeGreaterThan(0);
        const last = updates.at(-1)!;
        expect(last.searchParams.get("q")).toBe("ergonomic");
        expect(last.searchParams.get("p")).toBeNull(); // page=1 ถูกล้างออกด้วย clearOnDefault
      },
      { timeout: 1000 },
    );
  });
});
{% endhighlight %}

ผลการรัน Type Check และ Test จริง:

{% highlight text %}
$ bunx tsc --noEmit && bun test
bun test v1.1.42 (50eec002)

src/nuqs.test.tsx:
✓ nuqs parser, loader, serializer, and cache > validates custom PriceRange parser bijectivity [1.28ms]
✓ nuqs parser, loader, serializer, and cache > loads and parses search params with urlKeys and strict mode [0.30ms]
✓ nuqs parser, loader, serializer, and cache > serializes URL cleanly with urlKeys and clearOnDefault [0.30ms]
✓ nuqs parser, loader, serializer, and cache > parses searchParams via createSearchParamsCache and validates via Standard Schema [0.58ms]
✓ CatalogFilters component with NuqsTestingAdapter > hydrates initial state from searchParams and updates URL on interactions [22.91ms]
✓ CatalogFilters component with NuqsTestingAdapter > debounces search input updates and resets page to 1 [259.10ms]

 6 pass
 0 fail
 32 expect() calls
Ran 6 tests across 1 files. [400.00ms]
{% endhighlight %}

สังเกตใน Test สุดท้ายด้วยว่าเมื่อใช้ `NuqsTestingAdapter` ปกติค่า `rateLimitFactor` จะเป็น `0` (ไม่มี Throttle/Debounce เพื่อให้ Test รันเร็ว) ดังนั้นถ้าต้องการทดสอบการทำงานของ `debounce(...)` จริงใน Test ให้ส่ง **`rateLimitFactor={1}`** เข้าไปที่ `<NuqsTestingAdapter>`

## สรุปข้อดีและข้อควรพิจารณาก่อนใช้งาน

- **เหมาะกับ:** หน้าค้นหา, E-commerce Catalog, Dashboard Filter, Data Table (Pagination/Sort), Multi-step Wizard หรือ Tab ที่อยากให้ Bookmark และแชร์ลิงก์กลับมาเปิดหน้าเดิมได้ทันที
- **จุดแข็ง:** เบา ไม่ผูกมัดกับ Framework เดียว ใช้ Parser ชุดเดียวกันได้ทั้ง Client Hook, Server Loader, Link Serializer และ Standard Schema พร้อมเครื่องมือ Test ในตัว
- **ข้อควรระวัง:** URL มีขีดจำกัดความยาวในเบราว์เซอร์และ Server (เช่น ประมาณ 2,000 ตัวอักษรสำหรับลิงก์ที่แชร์ทั่วไป) จึงควรเก็บเฉพาะ State ที่เหมาะกับการแชร์ลิงก์ ไม่ควรเก็บ Payload ขนาดใหญ่หรือข้อมูล Sensitive (เช่น Token/PII) ลงใน URL Query String
