---
layout: post
title: "[Rust] สร้าง Full-Text Search Engine ในแอปด้วย Tantivy"
short_description: "แนะนำ quickwit-oss/tantivy ไลบรารี Full-Text Search Engine ภาษา Rust ที่ได้แรงบันดาลใจจาก Apache Lucene รองรับ BM25 Ranking, Snippet Highlighting, Range/Boolean Query และ Fast Field"
date: 2026-12-17 09:20:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/10.png
author: "Devไปวันๆ"
---

เวลาต้องการทำระบบค้นหาข้อความในแอป Rust หลายคนมักเริ่มจาก `LIKE '%keyword%'` ใน SQL หรือไล่สแกน `Vec<String>` ซึ่งพอข้อมูลเริ่มโตจะทั้งช้าและจัดอันดับความเกี่ยวข้องไม่ได้ หรือถ้าจะตั้ง Elasticsearch / OpenSearch แยก service ก็อาจจะหนักเกินไปสำหรับ CLI, Desktop app, Edge service หรือ microservice ขนาดกลาง

`Tantivy` เป็นไลบรารี Full-Text Search Engine ที่เขียนด้วย Rust ล้วน ๆ โดยได้แรงบันดาลใจมาจาก Apache Lucene ช่วยให้เราฝัง search engine ที่มี **Inverted Index**, **BM25 Relevance Scoring**, **Tokenizer**, **Range/Boolean Filter** และ **Snippet Highlighting** ลงในโปรเจค Rust ได้โดยตรง (และยังเป็นแกนหลักเบื้องหลัง search engine อย่าง Quickwit อีกด้วย)

Repository: [github.com/quickwit-oss/tantivy](https://github.com/quickwit-oss/tantivy)

## Tantivy คืออะไร

Tantivy เป็น single-node search library ที่ออกแบบโครงสร้างข้อมูลแบบ immutable segment คล้าย Lucene ทำให้ค้นหาได้เร็ว ใช้หน่วยความจำคุ้มค่า และรองรับการเขียน/อ่านแบบ concurrent

จุดเด่นสำคัญของ Tantivy:

- **BM25 Ranking เป็นค่าเริ่มต้น**: คำนวณคะแนนความเกี่ยวข้องด้วยอัลกอริทึม Okapi BM25 ให้ทันทีโดยไม่ต้องเขียนสูตรจัดอันดับเอง
- **Schema ที่ชัดเจนและยืดหยุ่น**: แยกตัวเลือกต่อ field ชัดเจน เช่น `TEXT` (tokenize และ index), `STRING` (index แบบ exact match), `STORED` (เก็บค่าจริงไว้ดึงตอนแสดงผล) และ `FAST` (เก็บแบบ columnar สำหรับ sort หรือ range filter ความเร็วสูง)
- **Composable Collectors**: ใช้ `TopDocs`, `Count` หรือผสมหลาย collector เข้าด้วยกันเป็น tuple เช่น `(TopDocs::with_limit(5).order_by_score(), Count)` เพื่อดึงทั้งผลลัพธ์และจำนวนทั้งหมดในรอบค้นหาเดียว
- **SnippetGenerator**: สร้างข้อความตัวอย่างพร้อมแท็ก highlight (`<b>...</b>`) รอบคำที่ค้นหาเจอได้ในตัว
- **ทำงานได้ทั้ง In-Memory และ Disk**: ใช้ `Index::create_in_ram` สำหรับ unit test หรือข้อมูลชั่วคราว และ `Index::create_in_dir` / `Index::open_in_dir` สำหรับเก็บถาวรบนดิสก์

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างในบทความนี้ทดสอบจริงกับ Rust `1.93.1` และ `tantivy` เวอร์ชัน `0.27.0`

สร้างโปรเจคใหม่แล้วเพิ่ม `tantivy`:

{% highlight shell %}
cargo init --name blog_verify_tantivy
cargo add tantivy
{% endhighlight %}

ไฟล์ `Cargo.toml` จะได้ dependency ดังนี้:

{% highlight toml %}
[package]
name = "blog_verify_tantivy"
version = "0.1.0"
edition = "2024"

[dependencies]
tantivy = "0.27.0"
{% endhighlight %}

## ออกแบบ Schema และ Index ข้อมูลด้วย IndexWriter

หัวใจของ Tantivy คือการกำหนด `Schema` ก่อนสร้าง `Index` เพื่อให้ตัว engine รู้ว่าแต่ละ field ควรถูก tokenize, เก็บค่าจริง หรือทำ columnar fast field หรือไม่

ตัวอย่างนี้สร้าง struct `ArticleFields` เก็บ handle ของแต่ละ field (`title`, `body`, `category`, `year`) แล้วใช้ `Index::create_in_ram` พร้อม `IndexWriter` buffer 50 MB:

{% highlight rust %}
use std::ops::Bound;
use tantivy::collector::{Count, TopDocs};
use tantivy::query::{BooleanQuery, Occur, QueryParser, RangeQuery, TermQuery};
use tantivy::schema::{
    FAST, INDEXED, IndexRecordOption, STORED, Schema, STRING, TEXT, Value,
};
use tantivy::snippet::SnippetGenerator;
use tantivy::{Index, Order, TantivyDocument, Term, doc};

struct ArticleFields {
    title: tantivy::schema::Field,
    body: tantivy::schema::Field,
    category: tantivy::schema::Field,
    year: tantivy::schema::Field,
}

fn build_article_index() -> tantivy::Result<(Index, ArticleFields)> {
    let mut schema_builder = Schema::builder();
    let title = schema_builder.add_text_field("title", TEXT | STORED);
    let body = schema_builder.add_text_field("body", TEXT | STORED);
    let category = schema_builder.add_text_field("category", STRING | STORED);
    let year = schema_builder.add_u64_field("year", INDEXED | STORED | FAST);
    let schema = schema_builder.build();

    let index = Index::create_in_ram(schema);
    let mut writer = index.writer(50_000_000)?;

    writer.add_document(doc!(
        title => "Building Fast Search Engines in Rust",
        body => "Tantivy is a full-text search engine library inspired by Apache Lucene with BM25 scoring.",
        category => "rust",
        year => 2026_u64,
    ))?;

    writer.add_document(doc!(
        title => "Async Web APIs with Axum and Tokio",
        body => "Build reliable HTTP services in Rust using type-safe extractors and tower middleware.",
        category => "rust",
        year => 2025_u64,
    ))?;

    writer.add_document(doc!(
        title => "Full-Text Search Architecture Overview",
        body => "Inverted indexes, tokenizers, and BM25 ranking power modern search engines.",
        category => "architecture",
        year => 2026_u64,
    ))?;

    writer.commit()?;

    Ok((
        index,
        ArticleFields {
            title,
            body,
            category,
            year,
        },
    ))
}
{% endhighlight %}

ข้อควรสังเกตในการออกแบบ Schema:

- **`TEXT | STORED`** ใช้กับ `title` และ `body` เพื่อให้ค้นหาแบบ full-text (ตัดคำและ lowercase) และดึงข้อความต้นฉบับกลับมาสร้าง snippet ได้
- **`STRING | STORED`** ใช้กับ `category` เพื่อเก็บเป็น token เดียวแบบ exact match (ไม่ตัดคำตามช่องว่างหรือเครื่องหมาย) เหมาะกับ tag หรือหมวดหมู่
- **`INDEXED | STORED | FAST`** ใช้กับ `year` เพื่อให้ทำ `RangeQuery` และเรียงลำดับผลลัพธ์ด้วย fast field ได้ทันที
- ข้อมูลที่ใส่ผ่าน `writer.add_document(...)` จะยังไม่ถูกมองเห็นจาก `Searcher` จนกว่าจะเรียก `writer.commit()?`

## ค้นหาด้วย QueryParser, BM25 Score และ SnippetGenerator

เมื่อ commit ข้อมูลแล้ว เราเปิด `reader` เพื่อรับ `searcher` จากนั้นใช้ `QueryParser` แปลงข้อความค้นหา เช่น `"BM25 search"` แล้วรันร่วมกับ `(TopDocs::with_limit(5).order_by_score(), Count)`:

{% highlight rust %}
fn main() -> tantivy::Result<()> {
    let (index, fields) = build_article_index()?;
    let reader = index.reader()?;
    let searcher = reader.searcher();

    // 1) Full-text query with BM25 ranking + SnippetGenerator
    let query_parser = QueryParser::for_index(&index, vec![fields.title, fields.body]);
    let text_query = query_parser.parse_query("BM25 search")?;

    let (top_docs, total_hits) = searcher.search(
        &text_query,
        &(TopDocs::with_limit(5).order_by_score(), Count),
    )?;

    let snippet_generator = SnippetGenerator::create(&searcher, &*text_query, fields.body)?;

    println!("Total hits: {total_hits}");
    for (score, doc_address) in top_docs {
        let doc: TantivyDocument = searcher.doc(doc_address)?;
        let title_text = doc
            .get_first(fields.title)
            .and_then(|v| v.as_str())
            .unwrap_or("");
        let snippet = snippet_generator.snippet_from_doc(&doc);
        println!("[{score:.4}] {title_text} -> {}", snippet.to_html());
    }
{% endhighlight %}

จุดสำคัญใน `tantivy 0.27.0` คือ `TopDocs::with_limit(n)` เป็น builder จึงต้องระบุวิธีจัดอันดับต่อท้ายเสมอ เช่น `.order_by_score()` (หรือ `.order_by_fast_field(...)`) จึงจะได้ `Collector` ที่ส่งเข้า `searcher.search(...)` ได้

## Hybrid Query: รวม Full-Text Search กับ Filter และ Sort ด้วย Fast Field

ในงานจริงเรามักต้องกรองหมวดหมู่หรือช่วงเวลาควบคู่กับการค้นหาข้อความ ซึ่งสามารถประกอบเข้าด้วยกันผ่าน `BooleanQuery`, `TermQuery` และ `RangeQuery` แล้วเรียงผลลัพธ์ด้วย fast field `year`:

{% highlight rust %}
    // 2) Hybrid query: full-text + exact category + year range filter
    let category_filter = TermQuery::new(
        Term::from_field_text(fields.category, "rust"),
        IndexRecordOption::Basic,
    );
    let year_filter = RangeQuery::new(
        Bound::Included(Term::from_field_u64(fields.year, 2026)),
        Bound::Unbounded,
    );
    let hybrid_query = BooleanQuery::new(vec![
        (Occur::Must, text_query),
        (Occur::Must, Box::new(category_filter)),
        (Occur::Must, Box::new(year_filter)),
    ]);

    let filtered_hits = searcher.search(
        &hybrid_query,
        &TopDocs::with_limit(5).order_by_fast_field::<u64>("year", Order::Desc),
    )?;
    println!("Filtered Rust 2026+ hits: {}", filtered_hits.len());

    Ok(())
}
{% endhighlight %}

เมื่อรัน `cargo run` จะได้ผลลัพธ์ที่จัดอันดับ BM25 พร้อม highlight `<b>...</b>` และผลลัพธ์หลังกรองดังนี้:

{% highlight text %}
Total hits: 2
[1.5330] Full-Text Search Architecture Overview -> Inverted indexes, tokenizers, and <b>BM25</b> ranking power modern <b>search</b> engines
[1.3441] Building Fast Search Engines in Rust -> Tantivy is a full-text <b>search</b> engine library inspired by Apache Lucene with <b>BM25</b> scoring
Filtered Rust 2026+ hits: 1
{% endhighlight %}

## เขียน Unit Test ด้วย In-Memory Index

เพราะ `Index::create_in_ram(schema)` ไม่แตะไฟล์ระบบเลย เราจึงเขียน unit test เพื่อตรวจทั้งลำดับคะแนน BM25, แท็ก snippet และเงื่อนไข `BooleanQuery` ได้อย่างรวดเร็ว:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn full_text_search_returns_bm25_ranked_results_and_snippets() -> tantivy::Result<()> {
        let (index, fields) = build_article_index()?;
        let reader = index.reader()?;
        let searcher = reader.searcher();

        let query_parser = QueryParser::for_index(&index, vec![fields.title, fields.body]);
        let query = query_parser.parse_query("BM25")?;
        let (top_docs, total) = searcher.search(
            &query,
            &(TopDocs::with_limit(10).order_by_score(), Count),
        )?;

        assert_eq!(total, 2);
        assert_eq!(top_docs.len(), 2);
        assert!(top_docs[0].0 >= top_docs[1].0);

        let snippet_gen = SnippetGenerator::create(&searcher, &*query, fields.body)?;
        let first_doc: TantivyDocument = searcher.doc(top_docs[0].1)?;
        let snippet_html = snippet_gen.snippet_from_doc(&first_doc).to_html();
        assert!(snippet_html.contains("<b>BM25</b>"));

        Ok(())
    }

    #[test]
    fn hybrid_boolean_query_filters_by_category_and_year_range() -> tantivy::Result<()> {
        let (index, fields) = build_article_index()?;
        let reader = index.reader()?;
        let searcher = reader.searcher();

        let query_parser = QueryParser::for_index(&index, vec![fields.title, fields.body]);
        let text_query = query_parser.parse_query("search")?;

        let category_filter = TermQuery::new(
            Term::from_field_text(fields.category, "rust"),
            IndexRecordOption::Basic,
        );
        let year_filter = RangeQuery::new(
            Bound::Included(Term::from_field_u64(fields.year, 2026)),
            Bound::Unbounded,
        );

        let hybrid_query = BooleanQuery::new(vec![
            (Occur::Must, text_query),
            (Occur::Must, Box::new(category_filter)),
            (Occur::Must, Box::new(year_filter)),
        ]);

        let hits = searcher.search(
            &hybrid_query,
            &TopDocs::with_limit(5).order_by_fast_field::<u64>("year", Order::Desc),
        )?;
        assert_eq!(hits.len(), 1);
        assert_eq!(hits[0].0, Some(2026));

        let doc: TantivyDocument = searcher.doc(hits[0].1)?;
        let matched_title = doc.get_first(fields.title).and_then(|v| v.as_str());
        assert_eq!(matched_title, Some("Building Fast Search Engines in Rust"));

        Ok(())
    }
}
{% endhighlight %}

ทดสอบด้วย `cargo test` และ `cargo clippy --all-targets -- -D warnings`:

{% highlight text %}
running 2 tests
test tests::hybrid_boolean_query_filters_by_category_and_year_range ... ok
test tests::full_text_search_returns_bm25_ranked_results_and_snippets ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.02s
{% endhighlight %}

## การใช้งานบน Disk จริง

เมื่อนำขึ้นใช้งานจริงแทนที่ `Index::create_in_ram(schema)` ด้วยการเก็บไฟล์ index ลงโฟลเดอร์บนดิสก์:

- สร้าง index ใหม่ในโฟลเดอร์: `Index::create_in_dir(&index_path, schema)`
- เปิด index ที่มีอยู่แล้ว: `Index::open_in_dir(&index_path)`
- ใช้ `MmapDirectory` เป็นค่าเริ่มต้น ทำให้ระบบปฏิบัติการช่วย cache segment files ผ่าน memory-mapped I/O ได้โดยอัตโนมัติ

หากต้องการรองรับภาษาไทยหรือภาษาที่ไม่มีช่องว่างคั่นคำ สามารถต่อ custom tokenizer เข้ากับ `index.tokenizers().register(...)` ผ่าน `tantivy-tokenizer-api` (เช่น ทำงานร่วมกับ dictionary-based word segmentation) ก่อนสั่ง index ได้เลย

## สรุป

`Tantivy` เหมาะมากสำหรับโปรเจค Rust ที่ต้องการความสามารถของ Full-Text Search ระดับ Lucene โดยไม่ต้องพึ่ง service ภายนอก จุดเด่นคือ **BM25 Ranking**, **Schema + Fast Field**, **Hybrid Boolean/Range Query**, **Snippet Highlighting** และ **In-Memory Testing** ที่ทำงานได้เร็วและ type-safe ตั้งแต่วินาทีแรก

ดูเอกสารเพิ่มเติมได้ที่ [docs.rs/tantivy](https://docs.rs/tantivy)
