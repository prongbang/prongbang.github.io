---
layout: post
title: "[Rust] เขียน Snapshot Testing อย่างมืออาชีพใน Rust ด้วย insta"
short_description: "แนะนำ mitsuhiko/insta เวอร์ชัน 1.49.0 ไลบรารี Snapshot Testing สำหรับ Rust ที่รองรับทั้ง Inline Snapshot, ไฟล์ .snap, JSON/YAML/Debug, Dynamic Redactions, Regex Filters, Globbing และ cargo-insta review"
date: 2026-12-19 20:00:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/15.png
author: "Devไปวันๆ"
---

เวลาเขียน Unit Test หรือ Integration Test ใน Rust สำหรับฟังก์ชันที่คืนค่าเป็นโครงสร้างซับซ้อน เช่น JSON API Response, รายงานข้อความยาว ๆ, HTML/SQL ที่ render ออกมา หรือ AST การมานั่งเขียน `assert_eq!` ทีละ field มักทำให้โค้ดเทสต์ยาว เทอะทะ และแก้ยากทุกครั้งที่หน้าตาผลลัพธ์เปลี่ยนไปแม้เพียงเล็กน้อย

`insta` (`mitsuhiko/insta`) คือไลบรารี **Snapshot Testing** (หรือ Approval Testing) ยอดนิยมสำหรับภาษา Rust ที่พัฒนาโดย Armin Ronacher (ผู้สร้าง Flask และผู้ก่อตั้ง Sentry) แนวคิดหลักคือแทนที่จะเขียนค่าคาดหวังด้วยมือทั้งหมด ให้ระบบบันทึกผลลัพธ์ที่ถูกต้องครั้งแรกเก็บเป็น **Snapshot** (ทั้งแบบไฟล์ `.snap` หรือแบบ **Inline** ในไฟล์เทสต์) แล้วให้ `insta` เปรียบเทียบ diff ให้เห็นแบบชัดเจนทุกครั้งที่โค้ดเปลี่ยน

Repository: [github.com/mitsuhiko/insta](https://github.com/mitsuhiko/insta) · Docs: [insta.rs](https://insta.rs) · License: Apache-2.0

## insta คืออะไร และมีจุดเด่นอะไรบ้าง

`insta` ออกแบบมาให้เข้ากับ workflow ของ Rust และ Cargo โดยตรง พร้อมฟีเจอร์สำคัญที่แก้ปัญหาจริงเวลาทำ Snapshot Test:

- **รองรับหลายรูปแบบการ Assert**: มีครบทั้ง `assert_snapshot!` (ข้อความทั่วไป), `assert_debug_snapshot!` (ใช้ `Debug`), และรูปแบบที่ serialize ผ่าน `serde` อย่าง `assert_json_snapshot!`, `assert_yaml_snapshot!`, `assert_toml_snapshot!`, `assert_ron_snapshot!`, `assert_csv_snapshot!`
- **เลือกเก็บได้ทั้ง External `.snap` และ Inline `@"..."`**: จะแยกไฟล์ไว้ในโฟลเดอร์ `snapshots/` หรือฝังค่าอ้างอิงไว้ในโค้ดเทสต์ตรง ๆ ก็ได้
- **Redactions สำหรับข้อมูลที่เปลี่ยนตลอดเวลา**: ปิดบังหรือแทนที่ค่าที่สุ่ม/เปลี่ยนตามเวลา เช่น `Uuid::new_v4()` หรือ `timestamp` ด้วย selector อย่าง `".invoice_id" => "[uuid]"` หรือ `".audit_logs[].trace_id"` รวมถึงเขียน `dynamic_redaction` เพื่อตรวจรูปแบบค่าก่อนแทนที่ได้ด้วย
- **Settings & Filters แบบ Scoped**: ใช้ `insta::Settings` เพื่อเปิด `set_sort_maps(true)` ให้เรียงคีย์ `HashMap` อัตโนมัติ หรือเพิ่ม regex filter เฉพาะบล็อกเทสต์โดยไม่กระทบเทสต์อื่น
- **Data-Driven Testing ด้วย `insta::glob!`**: วนอ่านไฟล์ fixture ทั้งโฟลเดอร์มารันเทสต์และสร้าง snapshot แยกตามชื่อไฟล์ input อัตโนมัติ
- **เครื่องมือ `cargo-insta` Interactive Review**: มี CLI คู่หูสำหรับดู diff แบบสี, กดยอมรับ (`accept`) หรือปฏิเสธ (`reject`) ทีละรายการ และลบ snapshot ที่ไม่ใช้แล้ว

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงด้วย **Rust `1.93.1`** และ **`insta 1.49.0`** (ร่วมกับ `serde 1.0.230`, `serde_json 1.0.157`, `uuid 1.29.3`)

เพิ่ม `insta` ไว้ใน `[dev-dependencies]` ของ `Cargo.toml` พร้อมเปิด feature flags ที่ต้องการ (เช่น `yaml`, `json`, `redactions`, `glob`, `filters`):

{% highlight toml %}
[package]
name = "insta_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
uuid = { version = "1.29.3", features = ["serde", "v4"] }

[dev-dependencies]
insta = { version = "1.49.0", features = ["yaml", "json", "redactions", "glob", "filters"] }
{% endhighlight %}

หากต้องการใช้คำสั่ง `cargo insta review` หรือใช้งาน Inline Snapshot แบบอัปเดตอัตโนมัติ แนะนำให้ติดตั้ง `cargo-insta` เพิ่มเติม:

{% highlight shell %}
cargo install cargo-insta
# หรือติดตั้งแบบ prebuilt binary (macOS / Linux)
curl -LsSf https://insta.rs/install.sh | sh
{% endhighlight %}

## โค้ดตัวอย่างระบบคำนวณใบเสร็จ (Domain Logic)

สมมติเรามีโมดูลสร้างใบแจ้งหนี้ (`generate_invoice`) และเรนเดอร์ใบเสร็จข้อความ (`render_receipt`) ซึ่งภายในมีการสร้าง `Uuid::new_v4()` แบบสุ่มทุกครั้งที่เรียกใช้งาน:

{% highlight rust %}
use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Debug, Serialize, Deserialize)]
pub struct OrderItem {
    pub sku: String,
    pub price: u64,
    pub qty: u64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct OrderInput {
    pub order_id: String,
    pub items: Vec<OrderItem>,
    pub coupon: Option<String>,
}

#[derive(Debug, Serialize)]
pub struct Invoice {
    pub invoice_id: Uuid,
    pub order_id: String,
    pub subtotal: u64,
    pub discount: u64,
    pub total: u64,
    pub issued_at: String,
    pub audit_logs: Vec<AuditLog>,
}

#[derive(Debug, Serialize)]
pub struct AuditLog {
    pub step: String,
    pub trace_id: Uuid,
}

pub fn generate_invoice(input: &OrderInput) -> Invoice {
    let subtotal: u64 = input.items.iter().map(|i| i.price * i.qty).sum();
    let discount = match input.coupon.as_deref() {
        Some("SAVE10") => subtotal / 10,
        _ => 0,
    };
    let total = subtotal.saturating_sub(discount);

    Invoice {
        invoice_id: Uuid::new_v4(),
        order_id: input.order_id.clone(),
        subtotal,
        discount,
        total,
        issued_at: "2026-12-19T12:00:00Z".to_string(),
        audit_logs: vec![
            AuditLog {
                step: "calculated".to_string(),
                trace_id: Uuid::new_v4(),
            },
            AuditLog {
                step: "finalized".to_string(),
                trace_id: Uuid::new_v4(),
            },
        ],
    }
}

pub fn render_receipt(invoice: &Invoice) -> String {
    format!(
        "=== RECEIPT {} ===\nSubtotal: {} THB\nDiscount: -{} THB\nTotal:    {} THB",
        invoice.order_id, invoice.subtotal, invoice.discount, invoice.total
    )
}
{% endhighlight %}

## 1. Inline Snapshot สำหรับข้อความและผลลัพธ์ขนาดกะทัดรัด

ถ้าไม่อยากสร้างไฟล์ `.snap` แยกออกมา สามารถใช้ **Inline Snapshot** โดยใส่ `@r"..."` ต่อท้ายใน macro `insta::assert_snapshot!` ได้เลย ข้อดีคือคนอ่านโค้ดเทสต์เห็นผลลัพธ์ที่คาดหวังได้ทันทีในไฟล์เดียว:

{% highlight rust %}
#[test]
fn test_render_receipt_inline() {
    let input = OrderInput {
        order_id: "ORD-2026-01".to_string(),
        items: vec![
            OrderItem { sku: "KB-01".to_string(), price: 1200, qty: 1 },
            OrderItem { sku: "MS-02".to_string(), price: 400, qty: 2 },
        ],
        coupon: Some("SAVE10".to_string()),
    };

    let invoice = generate_invoice(&input);
    let receipt = render_receipt(&invoice);

    insta::assert_snapshot!(receipt, @r"
    === RECEIPT ORD-2026-01 ===
    Subtotal: 2000 THB
    Discount: -200 THB
    Total:    1800 THB
    ");
}
{% endhighlight %}

ตอนเริ่มต้นเขียนเทสต์ใหม่ เราสามารถใส่แค่ `@""` แล้วรัน `cargo insta test --review` (หรือ `INSTA_UPDATE=always`) เพื่อให้ `cargo-insta` เติมข้อความลงในไฟล์ `.rs` ให้อัตโนมัติ

## 2. YAML / JSON Snapshot พร้อม Redactions จัดการค่าสุ่ม

ในโลกจริง โครงสร้างข้อมูลมักมี UUID หรือ Timestamp ที่เปลี่ยนใหม่ทุกรอบที่รัน หากนำไปเทียบ snapshot ตรง ๆ เทสต์จะพังทุกครั้ง การเปิด feature `redactions` ช่วยให้เราระบุ path selector เพื่อแทนค่าเหล่านี้ก่อนเทียบ snapshot:

{% highlight rust %}
#[test]
fn test_invoice_yaml_with_redactions() {
    let input = OrderInput {
        order_id: "ORD-900".to_string(),
        items: vec![OrderItem {
            sku: "SSD-1TB".to_string(),
            price: 3000,
            qty: 1,
        }],
        coupon: Some("SAVE10".to_string()),
    };

    let invoice = generate_invoice(&input);

    insta::assert_yaml_snapshot!(invoice, {
        ".invoice_id" => "[uuid]",
        ".issued_at" => "[timestamp]",
        ".audit_logs[].trace_id" => "[trace_id]",
    }, @r#"
    invoice_id: "[uuid]"
    order_id: ORD-900
    subtotal: 3000
    discount: 300
    total: 2700
    issued_at: "[timestamp]"
    audit_logs:
      - step: calculated
        trace_id: "[trace_id]"
      - step: finalized
        trace_id: "[trace_id]"
    "#);
}
{% endhighlight %}

Selector ที่ใช้บ่อยใน `insta`:

| Selector | ความหมาย |
| --- | --- |
| `".invoice_id"` | เลือก field ระดับบนชื่อ `invoice_id` |
| `".audit_logs[].trace_id"` | เลือก `trace_id` ของทุก element ใน array `audit_logs` |
| `".items[0].price"` | เลือกเฉพาะ element ลำดับที่ 0 |
| `".**"` | เลือกแบบ recursive ทุกระดับ (มักใช้คู่กับ `insta::sorted_redaction()` เมื่อต้องการเรียงลำดับ `HashMap`/`HashSet`) |

ถ้าอยาก **ตรวจสอบความถูกต้องของค่าจริงก่อน redact** เช่น ยืนยันว่า `invoice_id` เป็น UUID v4 ที่ parse ได้จริงก่อนแทนที่ด้วย `"[valid-uuid]"` สามารถใช้ `insta::dynamic_redaction` ร่วมกับ `assert_json_snapshot!` ได้:

{% highlight rust %}
#[test]
fn test_invoice_json_snapshot() {
    let input = OrderInput {
        order_id: "ORD-JSON-1".to_string(),
        items: vec![OrderItem {
            sku: "CPU-X".to_string(),
            price: 5000,
            qty: 1,
        }],
        coupon: None,
    };

    let invoice = generate_invoice(&input);

    insta::assert_json_snapshot!(invoice, {
        ".invoice_id" => insta::dynamic_redaction(|value, _path| {
            assert!(value.as_str().is_some_and(|s| Uuid::parse_str(s).is_ok()));
            "[valid-uuid]"
        }),
        ".audit_logs[].trace_id" => "[trace_id]",
    }, @r#"
    {
      "invoice_id": "[valid-uuid]",
      "order_id": "ORD-JSON-1",
      "subtotal": 5000,
      "discount": 0,
      "total": 5000,
      "issued_at": "2026-12-19T12:00:00Z",
      "audit_logs": [
        {
          "step": "calculated",
          "trace_id": "[trace_id]"
        },
        {
          "step": "finalized",
          "trace_id": "[trace_id]"
        }
      ]
    }
    "#);
}
{% endhighlight %}

## 3. ควบคุมพฤติกรรมด้วย Settings และ Regex Filters

`HashMap` ใน Rust มีลำดับการ serialize แบบสุ่มในแต่ละรอบการรัน นอกจากนี้บางครั้งเราอยากใช้ regex แทนที่ข้อความหลัง serialize เสร็จแล้ว (เช่น masking `req_98a7bc12` ใน log หรือ map) เราสามารถตั้งค่าเฉพาะขอบเขตเทสต์นั้นผ่าน `insta::Settings` แล้วเรียก `.bind(|| { ... })`:

{% highlight rust %}
use std::collections::HashMap;

#[test]
fn test_settings_filters_and_sorted_maps() {
    let mut metadata = HashMap::new();
    metadata.insert("region", "ap-southeast-1");
    metadata.insert("request_id", "req_98a7bc12");
    metadata.insert("env", "production");

    let mut settings = insta::Settings::clone_current();
    settings.set_sort_maps(true);
    settings.add_filter(r"req_[a-z0-9]+", "[request_id]");
    settings.bind(|| {
        insta::assert_yaml_snapshot!(metadata, @r"
        env: production
        region: ap-southeast-1
        request_id: [request_id]
        ");
    });
}
{% endhighlight %}

> **ข้อสังเกตที่ควรรู้:** `redactions` ทำงานในระดับโครงสร้างข้อมูล **ก่อน** YAML/JSON serializer จึงครอบเครื่องหมายคำพูดให้ค่าอย่าง `"[uuid]"` อัตโนมัติ ส่วน `settings.add_filter(...)` ทำงานกับ **ข้อความที่ serialize เสร็จแล้ว** ดังนั้นใน YAML ที่เดิมไม่ใส่ quote ให้ `req_98a7bc12` ผลลัพธ์หลัง filter จึงได้ `request_id: [request_id]` แบบไม่มี quote

## 4. รันเทสต์แบบ Data-Driven ด้วย `insta::glob!`

เมื่อมีชุดไฟล์ทดสอบหลายเคสอยู่ในโฟลเดอร์ `fixtures/` เช่น `fixtures/order_discount.json` และ `fixtures/order_standard.json` เราไม่จำเป็นต้อง copy-paste ฟังก์ชันเทสต์หลายอัน สามารถใช้ `insta::glob!` วนรันทุกไฟล์ได้ในเทสต์เดียว

ข้อควรระวังสำหรับ `insta 1.49` คือถ้าต้องถอย path ออกไปโฟลเดอร์แม่ (`../fixtures`) รูปแบบ 2-argument จะไม่รองรับการ traversal ให้ใช้รูปแบบ **3-argument** (`glob!(base_dir, pattern, callback)`) แทน:

{% highlight rust %}
use std::fs;

#[test]
fn test_glob_fixtures() {
    insta::glob!("../fixtures", "*.json", |path| {
        let raw = fs::read_to_string(path).unwrap();
        let input: OrderInput = serde_json::from_str(&raw).unwrap();
        let invoice = generate_invoice(&input);

        insta::assert_json_snapshot!(invoice, {
            ".invoice_id" => "[uuid]",
            ".audit_logs[].trace_id" => "[trace_id]",
        });
    });
}
{% endhighlight %}

เมื่อรันอัปเดต snapshot (`INSTA_UPDATE=always cargo test` หรือ `cargo insta test --review`) ระบบจะสร้างไฟล์ `.snap` แยกตามชื่อ fixture ใน `src/snapshots/` เช่น:

- `src/snapshots/insta_demo__tests__glob_fixtures@order_discount.json.snap`
- `src/snapshots/insta_demo__tests__glob_fixtures@order_standard.json.snap`

ตัวอย่างเนื้อหาภายในไฟล์ `.snap` ที่สร้างขึ้นจริง:

{% highlight text %}
---
source: src/lib.rs
expression: invoice
input_file: fixtures/order_discount.json
---
{
  "invoice_id": "[uuid]",
  "order_id": "ORD-1001",
  "subtotal": 900,
  "discount": 90,
  "total": 810,
  "issued_at": "2026-12-19T12:00:00Z",
  "audit_logs": [
    {
      "step": "calculated",
      "trace_id": "[trace_id]"
    },
    {
      "step": "finalized",
      "trace_id": "[trace_id]"
    }
  ]
}
{% endhighlight %}

## 5. Workflow การ Review และใช้งานบน CI

การคุม snapshot ให้ปลอดภัยบนเครื่องนักพัฒนาและระบบ CI ทำได้ง่ายด้วยตัวแปรสภาพแวดล้อม `INSTA_UPDATE` และคำสั่ง `cargo-insta`:

| คำสั่ง / Environment | พฤติกรรม | เหมาะกับ |
| --- | --- | --- |
| `cargo insta test` | รันเทสต์ทั้งหมดต่อเนื่องโดยไม่หยุดตั้งแต่ไฟล์แรกที่ fail และเก็บ `.snap.new` ไว้ | ตรวจภาพรวมทั้งโปรเจค |
| `cargo insta review` | เปิดหน้าจอโต้ตอบดู diff ทีละจุด กด accept / reject / skip | คัดกรองก่อน commit |
| `cargo insta test --delete-unreferenced-snapshots` | ลบไฟล์ `.snap` เก่าที่ไม่มีเทสต์เรียกใช้แล้ว | ทำความสะอาด repo |
| `INSTA_UPDATE=always cargo test` | เขียนทับ snapshot ใหม่ทั้งหมดทันที | สร้าง snapshot ชุดใหญ่ครั้งแรก |
| `INSTA_UPDATE=no cargo test` | ห้ามสร้างไฟล์ `.snap.new` และ fail ทันทีเมื่อไม่ตรง | รันบน CI (หรือค่า default เมื่อพบ `CI=true`) |

บนเครื่องทดสอบของเราหลังจากจัดทำ snapshot ครบทุกเคสแล้ว เมื่อรัน `cargo test` ตามปกติ จะได้ผลลัพธ์ผ่านครบทั้งหมดทั้ง 5 เทสต์อย่างรวดเร็ว (ใช้เวลาราว 0.01 วินาทีสำหรับ unit tests):

{% highlight text %}
running 5 tests
test tests::test_invoice_yaml_with_redactions ... ok
test tests::test_settings_filters_and_sorted_maps ... ok
test tests::test_render_receipt_inline ... ok
test tests::test_invoice_json_snapshot ... ok
test tests::test_glob_fixtures ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s
{% endhighlight %}

## สรุป: เมื่อไรควรใช้ insta

- **เหมาะมากเมื่อ**: ทดสอบ JSON/YAML API payload, CLI/TUI output, code generator, SQL/HTML template หรือชุดข้อมูล fixture จำนวนหลายสิบเคสที่เปลี่ยน schema บ่อยและต้องการดู diff ชัดเจนก่อนอนุมัติ
- **ข้อควรระวัง**: Snapshot Test ไม่ได้มาแทนที่ Property-based Test หรือ Assertion เฉพาะจุดทั้งหมด อย่ากด accept snapshot โดยไม่อ่าน diff เพราะอาจเผลอบันทึกพฤติกรรมที่ผิดพลาดไว้เป็นค่าอ้างอิงใหม่ได้ — ควรใช้คู่กับ `dynamic_redaction` หรือ assertion เฉพาะจุดสำหรับ invariant สำคัญทางธุรกิจเสมอ
