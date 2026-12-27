---
layout: post
title: "[AI] สร้างระบบค้นหา Full-Text, Vector และ Hybrid Search ใน TypeScript ด้วย Orama v3"
short_description: "แนะนำ oramasearch/orama (@orama/orama v3.1.18) Search Engine และ Vector Database แบบ Zero-Dependency ใน TypeScript ที่รองรับทั้ง Full-Text BM25, Typo Tolerance, Facets, Vector/Hybrid Search, การตัดคำภาษาไทยด้วย Intl.Segmenter, Pinning Rules และ Save/Load Snapshot ทดสอบจริงด้วย Bun"
date: 2026-12-27 11:20:00 +0700
categories: [ai]
tags: [ai, javascript]
cover_image: /assets/images/ai/6.png
author: "Devไปวันๆ"
---

เวลาต้องการทำระบบค้นหาข้อมูลในแอปพลิเคชัน หลายคนมักต้องเลือกระหว่าง **เขียน `.includes()` หรือ Regex แบบง่าย ๆ** ซึ่งไม่รองรับการจัดอันดับความเกี่ยวข้อง (Ranking), การสะกดคำผิด (Typo Tolerance) หรือ Semantic Search กับอีกทางคือ **ตั้ง Search Engine แยก** อย่าง Elasticsearch, Meilisearch หรือ Vector Database ซึ่งเพิ่มภาระทั้ง Infrastructure, Network Latency และค่าใช้จ่ายด้าน Server

**Orama** (`oramasearch/orama`) คือ **Full-Text, Vector และ Hybrid Search Engine** ที่เขียนด้วย TypeScript ล้วนแบบ **Zero Dependencies** (Apache-2.0 License) สามารถรันฝังตัวใน Process ของแอปได้ทันทีทั้งบน **Browser, Node.js, Bun, Deno และ Edge Runtime** โดยไม่ต้องต่อ Database ภายนอก แถมยังมีฟีเจอร์ระดับ Search Engine ครบทั้ง BM25, Typo Tolerance, Facets, Vector Similarity, Hybrid Ranking, Merchandising Pinning Rules และการ Export/Restore Snapshot

Repository: [github.com/oramasearch/orama](https://github.com/oramasearch/orama) | Docs: [docs.orama.com](https://docs.orama.com/)

## Orama คืออะไร และต่างจาก Search Engine แบบเดิมอย่างไร

Orama v3 ออกแบบให้เป็นทั้ง **In-Memory Search Engine** และ **Embedded Vector/RAG Engine** ที่ทำงานใกล้ข้อมูลหรือรันบนฝั่ง Client ได้เลยโดยไม่มี Dependency ภายนอก:

| ความสามารถ | Search Server แยก (เช่น Elasticsearch / Qdrant) | Orama v3 (`@orama/orama`) |
| --- | --- | --- |
| **Deployment & Runtime** | ต้องรัน Container/Cluster แยกและเชื่อมต่อผ่าน Network | ฝังใน Process ทันที รันได้ทั้ง **Bun, Node.js, Browser, Edge** |
| **Dependencies** | ขึ้นกับ Runtime ภายนอก / Native Binary | **Zero Dependencies** เขียนด้วย TypeScript ล้วน |
| **Search Modes** | ต้องจูน Plugin หรือ Query DSL เอง | มี **`fulltext` (BM25)**, **`vector`** และ **`hybrid`** ใน API เดียว |
| **Thai Word Segmentation** | ต้องลง Analyzer/ICU Plugin เพิ่ม | เสียบ Custom `Tokenizer` ด้วย **`Intl.Segmenter('th')`** ของ JS ได้ทันที |
| **Persistence** | จัดการ Index บน Disk ของ Cluster | **`save(db)` / `load(db, raw)`** เป็น JSON Snapshot หรือใช้ Persistence Plugin |

จุดแข็งสำคัญของ Orama คือความเบาและ Type Safety — แค่ประกาศ Schema ตอน `create()` ตัว TypeScript จะ Infer ชนิดข้อมูลของเอกสาร, Field สำหรับ `where` Filter และ `boost` ให้อัตโนมัติ

## ติดตั้งและเตรียมโปรเจคทดสอบด้วย Bun

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Bun `1.1.42`**, **`@orama/orama` `3.1.18`**, **`typescript` `7.1.2`** และ **`@types/bun` `1.5.0`** ผ่าน `tsc --noEmit` และ `bun test`

เริ่มต้นสร้างโปรเจคและติดตั้งแพ็กเกจ:

{% highlight shell %}
mkdir orama_search_demo && cd orama_search_demo
bun init -y
bun add @orama/orama
bun add -D typescript @types/bun
{% endhighlight %}

## 1. Full-Text Search (BM25), Typo Tolerance, Boost, Where และ Facets

จุดเด่นของการค้นหาแบบ Full-Text ใน Orama คือรองรับ Schema หลายประเภท (`string`, `number`, `boolean`, `enum`, `string[]`, `vector[N]`) พร้อมจัดอันดับด้วย **BM25**, ยอมรับการพิมพ์ผิดผ่าน `tolerance`, เพิ่มน้ำหนักให้บางฟิลด์ด้วย `boost`, กรองข้อมูลด้วย `where` และสรุปจำนวนหมวดหมู่ด้วย `facets` ใน Query เดียว:

{% highlight typescript %}
import { count, create, insertMultiple, search } from '@orama/orama';

const db = create({
  schema: {
    id: 'string',
    title: 'string',
    description: 'string',
    category: 'enum',
    price: 'number',
    inStock: 'boolean',
    tags: 'string[]',
  },
});

await insertMultiple(db, [
  {
    id: 'kb-1',
    title: 'Keychron Q1 Pro Mechanical Keyboard',
    description: 'Wireless aluminum QMK/VIA custom mechanical keyboard with hot-swappable switches.',
    category: 'hardware',
    price: 6500,
    inStock: true,
    tags: ['keyboard', 'wireless', 'qmk'],
  },
  {
    id: 'kb-2',
    title: 'NuPhy Air75 V2 Low-Profile Keyboard',
    description: 'Slim 75% mechanical keyboard supporting 2.4GHz and Bluetooth.',
    category: 'hardware',
    price: 4290,
    inStock: true,
    tags: ['keyboard', 'low-profile'],
  },
  {
    id: 'ms-1',
    title: 'Logitech MX Master 3S Mouse',
    description: 'Ergonomic productivity mouse with quiet clicks and MagSpeed scroll wheel.',
    category: 'accessories',
    price: 3890,
    inStock: false,
    tags: ['mouse', 'ergonomic'],
  },
  {
    id: 'bk-1',
    title: 'Designing Data-Intensive Applications',
    description: 'Deep dive into distributed systems, consensus, and storage engines.',
    category: 'books',
    price: 1450,
    inStock: true,
    tags: ['architecture', 'distributed'],
  },
]);

console.log('Total docs:', await count(db)); // 4

// ค้นหาด้วยคำที่สะกดผิด ("keybord") + boost ฟิลด์ title + กรองราคา <= 5000 + นับ facet
const result = await search(db, {
  term: 'keybord',
  properties: ['title', 'description', 'tags'],
  tolerance: 1,
  boost: { title: 2.0 },
  where: {
    inStock: true,
    price: { lte: 5000 },
  },
  facets: {
    category: { limit: 5 },
  },
});

console.log('Matched:', result.count); // 1
console.log('Top hit:', result.hits[0]?.document.id); // "kb-2"
console.log('Category facet:', result.facets?.category.values); // { hardware: 1 }
{% endhighlight %}

สังเกตว่าแม้ผู้ใช้จะพิมพ์ `"keybord"` ผิดไป 1 ตัวอักษร (`tolerance: 1`) Orama ก็ยังจับคู่กับ `"Keyboard"` ได้ และตัด `kb-1` ออกเพราะราคาเกิน `5000` เหลือเฉพาะ `kb-2` พร้อมคืนค่าสรุปใน `result.facets.category.values`

## 2. Vector Search และ Hybrid Search (BM25 + Vector)

สำหรับการค้นหาเชิงความหมาย (Semantic Search / RAG) Orama ให้เรากำหนดฟิลด์ชนิด `vector[N]` ใน Schema แล้วเลือกโหมด `mode: 'vector'` หรือ **`mode: 'hybrid'`** ที่ผสานคะแนนจากทั้ง Full-Text (BM25) และ Vector Similarity พร้อมปรับน้ำหนักผ่าน `hybridWeights` (ค่าเริ่มต้นคือ `0.5` / `0.5`):

{% highlight typescript %}
import { create, insertMultiple, search } from '@orama/orama';

const db = create({
  schema: {
    id: 'string',
    title: 'string',
    category: 'enum',
    // เวกเตอร์ 4 มิติแทนหัวข้อ [AI, Search, Database, Frontend]
    embedding: 'vector[4]',
  },
});

await insertMultiple(db, [
  {
    id: 'doc-1',
    title: 'Building RAG Pipelines with Hybrid Search',
    category: 'ai',
    embedding: [0.85, 0.52, 0.05, 0.0],
  },
  {
    id: 'doc-2',
    title: 'PostgreSQL Indexing and Query Planner',
    category: 'database',
    embedding: [0.05, 0.35, 0.93, 0.0],
  },
  {
    id: 'doc-3',
    title: 'Modern CSS Grid and React Layouts',
    category: 'frontend',
    embedding: [0.0, 0.05, 0.0, 0.99],
  },
]);

// 1) ค้นหาด้วย Vector Similarity อย่างเดียว
const vectorResult = await search(db, {
  mode: 'vector',
  vector: {
    property: 'embedding',
    value: [0.8, 0.58, 0.1, 0.0],
  },
  similarity: 0.85,
  limit: 2,
});

console.log('Vector top hit:', vectorResult.hits[0]?.document.id, vectorResult.hits[0]?.score);

// 2) Hybrid Search รวม BM25 Keyword + Vector Similarity
const hybridResult = await search(db, {
  mode: 'hybrid',
  term: 'RAG Search',
  vector: {
    property: 'embedding',
    value: [0.8, 0.58, 0.1, 0.0],
  },
  similarity: 0.7,
  hybridWeights: {
    text: 0.4,
    vector: 0.6,
  },
  limit: 3,
});

console.log('Hybrid top hit:', hybridResult.hits[0]?.document.id); // "doc-1"
{% endhighlight %}

เวลาใช้งานจริงกับโมเดล Embedding (เช่น OpenAI, Gemini, Ollama หรือ Transformers.js) แค่เปลี่ยนขนาด `vector[N]` ให้ตรงกับมิติของโมเดล (เช่น `vector[1536]` หรือ `vector[768]`) ก็สามารถนำ Vector ที่ได้มา `insert` และ `search` ร่วมกับ `where` / `facets` ได้ทันที

## 3. ตัดคำภาษาไทยอย่างแม่นยำด้วย Custom Tokenizer (`Intl.Segmenter`)

Tokenizer ค่าเริ่มต้นของ Search Engine ส่วนใหญ่มักแบ่งคำด้วยช่องว่าง (Whitespace) ซึ่งไม่เหมาะกับภาษาไทยที่เขียนติดกันยาว ๆ ใน Orama v3 เราสามารถสร้าง `Tokenizer` ที่ใช้ **`Intl.Segmenter('th', { granularity: 'word' })`** ซึ่งเป็น Web Standard API ที่มีใน Bun, Node.js และ Browser รุ่นใหม่อยู่แล้ว มาเสียบเข้ากับ `components.tokenizer` ได้โดยไม่ต้องลงไลบรารีตัดคำเพิ่ม:

{% highlight typescript %}
import { create, insertMultiple, search, type Tokenizer } from '@orama/orama';

const segmenter = new Intl.Segmenter('th', { granularity: 'word' });

const thaiTokenizer: Tokenizer = {
  language: 'thai',
  normalizationCache: new Map<string, string>(),
  tokenize(raw: string): string[] {
    if (!raw) return [];
    const tokens: string[] = [];
    for (const seg of segmenter.segment(raw.toLowerCase())) {
      if (seg.isWordLike) {
        tokens.push(seg.segment);
      }
    }
    return tokens;
  },
};

const db = create({
  schema: {
    id: 'string',
    title: 'string',
    summary: 'string',
  },
  components: {
    tokenizer: thaiTokenizer,
  },
});

await insertMultiple(db, [
  {
    id: 'th-1',
    title: 'วิธีตั้งค่าระบบค้นหาเอกสารภาษาไทยแบบออฟไลน์',
    summary: 'ใช้งาน Orama ร่วมกับ Intl.Segmenter เพื่อตัดคำภาษาไทยได้อย่างแม่นยำ',
  },
  {
    id: 'th-2',
    title: 'การปรับแต่งฐานข้อมูล PostgreSQL สำหรับงาน Production',
    summary: 'เทคนิคการสร้าง Index และจัดการ Connection Pool',
  },
]);

const res = await search(db, { term: 'ตัดคำภาษาไทย' });
console.log('Thai search hits:', res.count, res.hits[0]?.document.id); // 1 "th-1"
{% endhighlight %}

## 4. Pinning Rules (Merchandising), CRUD และ Save/Load Snapshot

นอกจากงานค้นหาทั่วไป Orama ยังมีฟีเจอร์สำหรับงาน E-commerce และ Knowledge Base อย่าง:

- **`insertPin`**: ดันเอกสารที่ต้องการขึ้นตำแหน่งบนสุด (`position: 0`) เมื่อคำค้นหาตรงเงื่อนไข (`anchoring: 'contains'` / `'is'` / `'starts_with'`)
- **`update` / `remove`**: แก้ไขหรือลบเอกสารใน Index แบบ Real-time
- **`save` / `load`**: Export Index ทั้งหมดเป็น Plain JSON Object เพื่อแคชลงไฟล์, Redis, S3 หรือ `localStorage` แล้วกู้คืนขึ้นมาค้นหาได้ทันทีโดยไม่ต้อง Re-index ใหม่:

{% highlight typescript %}
import {
  count,
  create,
  insert,
  insertPin,
  load,
  remove,
  save,
  search,
  update,
} from '@orama/orama';

const schema = {
  id: 'string',
  name: 'string',
  status: 'enum',
} as const;

const db = create({ schema });

await insert(db, { id: 'p1', name: 'Cloud Storage Basic', status: 'active' });
await insert(db, { id: 'p2', name: 'Cloud Storage Enterprise', status: 'active' });

// ดัน 'p2' ขึ้นอันดับ 0 ทันทีเมื่อคำค้นหามีคำว่า "cloud"
insertPin(db, {
  id: 'promote-enterprise',
  conditions: [{ anchoring: 'contains', pattern: 'cloud' }],
  consequence: {
    promote: [{ doc_id: 'p2', position: 0 }],
  },
});

const pinnedRes = await search(db, { term: 'cloud' });
console.log('Pinned first:', pinnedRes.hits[0]?.document.id); // "p2"

// อัปเดตเอกสารเดิม
await update(db, 'p1', {
  id: 'p1',
  name: 'Cloud Storage Pro',
  status: 'active',
});

// บันทึก Snapshot เป็น JSON แล้วโหลดกลับเข้า Instance ใหม่
const snapshotJson = JSON.stringify(save(db));
const restoredDb = create({ schema });
load(restoredDb, JSON.parse(snapshotJson));

console.log('Restored count:', await count(restoredDb)); // 2
const restoredRes = await search(restoredDb, { term: 'Pro' });
console.log('Updated doc:', restoredRes.hits[0]?.document.name); // "Cloud Storage Pro"

// ลบเอกสารออกจาก Index
await remove(restoredDb, 'p1');
console.log('Count after remove:', await count(restoredDb)); // 1
{% endhighlight %}

## ทดสอบและตรวจสอบผลลัพธ์

เมื่อนำตัวอย่างทั้ง 4 ส่วนมาเขียนเป็น Unit Test ใน `orama.test.ts` และรันตรวจสอบ TypeScript กับ Test Suite ด้วย Bun:

{% highlight shell %}
bunx tsc --noEmit && bun test
{% endhighlight %}

ผลลัพธ์จากการรันจริง:

{% highlight text %}
bun test v1.1.42 (50eec002)

orama.test.ts:
✓ Orama v3.1.18 Full-Text, Vector, Hybrid & Thai Tokenizer > 1. Full-Text Search with BM25, typo tolerance, boost, filters, and facets [8.52ms]
✓ Orama v3.1.18 Full-Text, Vector, Hybrid & Thai Tokenizer > 2. Vector Search and Hybrid Search (BM25 + Vector) [1.42ms]
✓ Orama v3.1.18 Full-Text, Vector, Hybrid & Thai Tokenizer > 3. Custom Thai Tokenizer using Intl.Segmenter [3.06ms]
✓ Orama v3.1.18 Full-Text, Vector, Hybrid & Thai Tokenizer > 4. Pinning Rules (Merchandising), CRUD, and Snapshot Serialization (save/load) [2.40ms]

 4 pass
 0 fail
 16 expect() calls
Ran 4 tests across 1 files. [89.00ms]
{% endhighlight %}

## ข้อควรระวังและ Best Practices ก่อนนำไปใช้จริง

- **ขนาดข้อมูลและ Memory**: Orama เก็บ Index ไว้ใน RAM เพื่อความเร็วระดับมิลลิวินาที จึงเหมาะมากกับชุดข้อมูลหลักพันถึงหลักแสนรายการ (เช่น Catalog สินค้า, Documentation Site, Client-side Search หรือ Knowledge Base เฉพาะ Tenant) หากข้อมูลใหญ่ระดับหลายสิบล้านรายการและมี Vector มิติสูง ควรใช้ Search/Vector Server เฉพาะทางแทน
- **มิติของ `vector[N]` ต้องตรงกันเสมอ**: จำนวนสมาชิกใน Array ของ `embedding` ตอน `insert` และตอน `search` ต้องเท่ากับ `N` ที่ประกาศใน Schema
- **`load()` ต้องสร้าง Instance ด้วย Schema เดิม**: การกู้คืนด้วย `load(restoredDb, raw)` ต้องสร้าง `restoredDb` ด้วย `create({ schema })` ที่มีโครงสร้างตรงกับตอน `save()` (และหากใช้ Custom Tokenizer อย่าง `thaiTokenizer` ต้องส่ง `components: { tokenizer }` เข้าไปด้วย)
- **รองรับ `await` ทั้ง Sync และ Async**: ใน Orama v3 ฟังก์ชัน `create`, `save`, `load` เป็น Synchronous ส่วน `insert`, `search`, `update`, `remove`, `count` คืนค่าได้ทั้งผลลัพธ์ตรงและ `Promise` (กรณีมี Async Plugin/Hook) การใช้ `await` เสมอจึงปลอดภัยที่สุด

## สรุป

**Orama v3 (`@orama/orama`)** เป็นตัวเลือกที่ลงตัวมากสำหรับงาน TypeScript/JavaScript ที่ต้องการระบบค้นหาที่ฉลาดกว่า `.filter()` แต่ไม่อยากแบกภาระดูแล Search Cluster แยก ด้วยขนาดที่เล็ก ไม่มี Dependency รองรับครบทั้ง **BM25 Full-Text, Vector Similarity, Hybrid Search, Facets, Pinning Rules**, เสียบ **Custom Thai Tokenizer (`Intl.Segmenter`)** ได้ในไม่กี่บรรทัด และ Snapshot เป็น JSON ผ่าน `save`/`load` ได้ทันที
