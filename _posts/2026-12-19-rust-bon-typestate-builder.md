---
layout: post
title: "[Rust] สร้าง Builder และ Named Arguments แบบ Compile-Time Safe ด้วย bon"
short_description: "แนะนำ elastio/bon ไลบรารีสร้าง Typestate Builder และ Named Function Arguments สำหรับภาษา Rust ที่ตรวจความครบถ้วนของ field ตั้งแต่ตอน Compile รองรับทั้ง Struct, Function, Method ใน impl block, on(String, into), default, skip และ maybe_* setter"
date: 2026-12-19 19:25:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/13.png
author: "Devไปวันๆ"
---

ปัญหาคลาสสิกเวลาเขียนภาษา Rust คือ Rust ไม่มี **Named Function Arguments** และ **Default Parameter Values** ในตัวภาษา ทำให้ฟังก์ชันหรือ Struct ที่มีหลายพารามิเตอร์ต้องส่งค่าตามลำดับจนอ่านยาก หรือไม่ก็ต้องเขียน Builder Pattern เองทีละเมธอด ซึ่งมักเจอปัญหา 2 แบบ: ถ้าใช้ Runtime Builder ก็ไปพังเอาตอน `build()` ที่คืน `Result` ทั้งที่ควรจับได้ตั้งแต่ตอน compile แต่ถ้าเขียน Typestate Builder เองก็เต็มไปด้วย generic boilerplate ที่ดูแลยาก

`bon` (`elastio/bon`) เป็นไลบรารีรุ่นใหม่สำหรับภาษา Rust ที่สร้าง **Compile-Time Checked Typestate Builder** ให้โดยอัตโนมัติและ **Zero Runtime Cost** ใช้งานได้ทั้งกับ `struct` (`#[derive(Builder)]`), ฟังก์ชันทั่วไป (`#[builder]`) และ method ใน `impl` block (`#[bon]`) ช่วยให้เรียกฟังก์ชันแบบ Named Arguments และบังคับใส่ค่าที่จำเป็นได้ตั้งแต่ตอน Compile

Repository: [github.com/elastio/bon](https://github.com/elastio/bon)

## bon คืออะไร และดีกว่า Builder ทั่วไปอย่างไร

แนวคิดหลักของ `bon` คือการใช้ **Typestate Pattern** ที่อ่านง่ายและเป็น zero-cost abstraction เพื่อให้ Rust compiler ตรวจสถานะของแต่ละ field ในระหว่างที่เรียก method ต่อกัน:

- **Compile-Time Checked 100%**: หากลืมใส่ field ที่จำเป็น หรือพยายามเรียก setter ตัวเดิมซ้ำสองครั้ง คอมไพเลอร์จะแจ้ง error ทันที ไม่ต้องรอให้เกิด runtime panic หรือ `Result::Err` จาก `build()`
- **รองรับทั้ง Struct, Function และ Method**:
  - `#[derive(Builder)]` บน `struct` (เรียกผ่าน `Type::builder()...build()`)
  - `#[builder]` บน `fn` หรือ `async fn` เพื่อจำลอง **Named Arguments** (เรียกผ่าน `fn_name()...call()`)
  - `#[bon]` บน `impl` block ร่วมกับ `#[builder]` บน method (เรียกผ่าน `Type::method_name()...call()`)
- **จัดการ `Option<T>` และ `maybe_*` อัตโนมัติ**: field ที่เป็น `Option<T>` ไม่จำเป็นต้องเรียกก็ได้ แต่ถ้าอยากส่งค่าแบบ `Option` จากตัวแปรอื่นก็เรียก `.maybe_<field>(opt)` ได้ทันที
- **ลด boilerplate ด้วย `#[builder(on(Type, into))]`**: สั่งแปลง `impl Into<T>` แบบ global ตามชนิดข้อมูลได้ เช่น ให้ทุก `String` รับ `&str` ได้โดยไม่ต้องเขียน `#[builder(into)]` ทีละ field
- **Zero-Cost Abstraction**: Typestate generic ถูก inline และ optimize ทิ้งทั้งหมดตอน compile เหลือเพียงโครงสร้างข้อมูลปกติ

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ `rustc 1.93.1` และ `bon` เวอร์ชัน `3.11.0`

สร้างโปรเจค Rust และเพิ่ม crate `bon`:

{% highlight shell %}
cargo new bon-demo && cd bon-demo
cargo add bon
{% endhighlight %}

ไฟล์ `Cargo.toml` จะได้ dependency ดังนี้:

{% highlight toml %}
[package]
name = "bon-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
bon = "3.11.0"
{% endhighlight %}

## 1. Struct Builder พร้อม `on(String, into)`, `default` และ `skip`

ในตัวอย่างนี้เราสร้าง `HttpClientConfig` โดยใช้ `#[builder(on(String, into))]` เพื่อให้ทั้ง `base_url` และ `api_key` รับ `&str` ได้เลย พร้อมกำหนดค่าเริ่มต้นด้วย `#[builder(default = ...)]` และคำนวณ field ที่ไม่ต้องให้ผู้เรียกกรอกเองด้วย `#[builder(skip = ...)]`:

{% highlight rust %}
use bon::Builder;

#[derive(Debug, PartialEq, Builder)]
#[builder(on(String, into))]
struct HttpClientConfig {
    base_url: String,
    #[builder(default = 5000)]
    timeout_ms: u64,
    #[builder(default = 3)]
    max_retries: u8,
    api_key: Option<String>,
    #[builder(skip = format!("{base_url}/health"))]
    health_endpoint: String,
}
{% endhighlight %}

เวลาใช้งาน สามารถเรียกต่อ chain ได้เลย และหากมีตัวแปร `Option<&str>` อยู่แล้วก็ส่งเข้า `.maybe_api_key(...)` ได้ทันที:

{% highlight rust %}
let config = HttpClientConfig::builder()
    .base_url("https://api.example.com")
    .api_key("secret-token")
    .build();

let maybe_key: Option<&str> = Some("opt-key");
let cfg_from_opt = HttpClientConfig::builder()
    .base_url("https://api.example.com")
    .maybe_api_key(maybe_key)
    .build();
{% endhighlight %}

ข้อสังเกตที่สำคัญคือ `health_endpoint` ที่ติด `#[builder(skip = ...)]` สามารถอ้างถึงตัวแปร `base_url` ที่ผู้ใช้ส่งเข้ามาได้โดยตรง และถ้าผู้เรียกไม่ใส่ `.base_url(...)` โค้ดจะ **compile ไม่ผ่าน** ทันที

## 2. Function Builder จำลอง Named Arguments ใน Rust

สำหรับฟังก์ชันที่มีพารามิเตอร์หลายตัวหรือมีค่า default เราสามารถแปะ `#[builder]` เหนือ `fn` เพื่อให้ผู้เรียกส่งค่าแบบสลับลำดับและระบุชื่อพารามิเตอร์ได้ชัดเจน:

{% highlight rust %}
use bon::builder;

#[builder]
fn create_deployment(
    service: &str,
    #[builder(default = "production")] env: &str,
    #[builder(default = 2)] replicas: u16,
    canary: Option<u8>,
) -> String {
    match canary {
        Some(pct) => format!("{service} [{env}] replicas={replicas} canary={pct}%"),
        None => format!("{service} [{env}] replicas={replicas}"),
    }
}
{% endhighlight %}

ตอนเรียกใช้จะปิดท้ายด้วย `.call()` แทน `.build()`:

{% highlight rust %}
let deploy = create_deployment()
    .service("billing-api")
    .canary(10)
    .call();
// billing-api [production] replicas=2 canary=10%
{% endhighlight %}

## 3. Method Builder บน `impl` Block ด้วย `#[bon]`

หากต้องการทำ Builder ให้กับ associated function หรือ constructor method ใน `impl` block (เช่น validation ตอนสร้าง `Order`) ให้แปะ `#[bon]` บน `impl` block และ `#[builder]` บน method ที่ต้องการ:

{% highlight rust %}
use bon::bon;

#[derive(Debug, PartialEq)]
struct Order {
    id: String,
    subtotal: u64,
    discount: u64,
}

#[bon]
impl Order {
    #[builder]
    fn checkout(
        #[builder(into)] id: String,
        subtotal: u64,
        #[builder(default = 0)] discount: u64,
    ) -> Result<Self, &'static str> {
        if discount > subtotal {
            return Err("discount cannot exceed subtotal");
        }
        Ok(Self {
            id,
            subtotal,
            discount,
        })
    }

    fn payable(&self) -> u64 {
        self.subtotal - self.discount
    }
}
{% endhighlight %}

## โค้ดทดสอบฉบับเต็มและผลลัพธ์จริง

นำตัวอย่างทั้ง 3 แบบมารวมใน `src/main.rs` พร้อม Unit Tests 4 กรณีสำหรับตรวจ Struct Builder, `maybe_*` setter, Named Arguments และ Method Builder Validation:

{% highlight rust %}
use bon::{bon, builder, Builder};

#[derive(Debug, PartialEq, Builder)]
#[builder(on(String, into))]
struct HttpClientConfig {
    base_url: String,
    #[builder(default = 5000)]
    timeout_ms: u64,
    #[builder(default = 3)]
    max_retries: u8,
    api_key: Option<String>,
    #[builder(skip = format!("{base_url}/health"))]
    health_endpoint: String,
}

#[builder]
fn create_deployment(
    service: &str,
    #[builder(default = "production")] env: &str,
    #[builder(default = 2)] replicas: u16,
    canary: Option<u8>,
) -> String {
    match canary {
        Some(pct) => format!("{service} [{env}] replicas={replicas} canary={pct}%"),
        None => format!("{service} [{env}] replicas={replicas}"),
    }
}

#[derive(Debug, PartialEq)]
struct Order {
    id: String,
    subtotal: u64,
    discount: u64,
}

#[bon]
impl Order {
    #[builder]
    fn checkout(
        #[builder(into)] id: String,
        subtotal: u64,
        #[builder(default = 0)] discount: u64,
    ) -> Result<Self, &'static str> {
        if discount > subtotal {
            return Err("discount cannot exceed subtotal");
        }
        Ok(Self {
            id,
            subtotal,
            discount,
        })
    }

    fn payable(&self) -> u64 {
        self.subtotal - self.discount
    }
}

fn main() {
    let config = HttpClientConfig::builder()
        .base_url("https://api.example.com")
        .api_key("secret-token")
        .build();

    println!("Config: {:?}", config);

    let deploy = create_deployment()
        .service("billing-api")
        .canary(10)
        .call();

    println!("Deploy: {deploy}");

    let order = Order::checkout()
        .id("ORD-2026")
        .subtotal(1500)
        .discount(200)
        .call()
        .expect("valid order");

    println!("Order payable: {}", order.payable());
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_struct_builder_with_defaults_and_skip() {
        let cfg = HttpClientConfig::builder()
            .base_url("https://service.local")
            .timeout_ms(1500)
            .build();

        assert_eq!(cfg.base_url, "https://service.local");
        assert_eq!(cfg.timeout_ms, 1500);
        assert_eq!(cfg.max_retries, 3);
        assert_eq!(cfg.api_key, None);
        assert_eq!(cfg.health_endpoint, "https://service.local/health");
    }

    #[test]
    fn test_maybe_setter_for_option_fields() {
        let maybe_key: Option<&str> = Some("opt-key");
        let cfg = HttpClientConfig::builder()
            .base_url("https://api.example.com")
            .maybe_api_key(maybe_key)
            .build();

        assert_eq!(cfg.api_key.as_deref(), Some("opt-key"));
    }

    #[test]
    fn test_function_named_arguments() {
        let out = create_deployment()
            .service("auth-svc")
            .env("staging")
            .replicas(4)
            .call();

        assert_eq!(out, "auth-svc [staging] replicas=4");
    }

    #[test]
    fn test_method_builder_validation() {
        let ok = Order::checkout()
            .id("ORD-1")
            .subtotal(1000)
            .call()
            .unwrap();
        assert_eq!(ok.payable(), 1000);

        let err = Order::checkout()
            .id("ORD-2")
            .subtotal(500)
            .discount(700)
            .call();
        assert_eq!(err, Err("discount cannot exceed subtotal"));
    }
}
{% endhighlight %}

รันทดสอบและรันโปรแกรมด้วย Cargo:

{% highlight shell %}
cargo test
cargo run
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
running 4 tests
test tests::test_maybe_setter_for_option_fields ... ok
test tests::test_struct_builder_with_defaults_and_skip ... ok
test tests::test_method_builder_validation ... ok
test tests::test_function_named_arguments ... ok

test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

Config: HttpClientConfig { base_url: "https://api.example.com", timeout_ms: 5000, max_retries: 3, api_key: Some("secret-token"), health_endpoint: "https://api.example.com/health" }
Deploy: billing-api [production] replicas=2 canary=10%
Order payable: 1300
{% endhighlight %}

## สรุปและจุดที่ควรรู้

`bon` ช่วยให้การออกแบบ API และ Config Struct ใน Rust สะอาด อ่านง่าย และปลอดภัยขึ้นอย่างชัดเจน โดยไม่ต้องเสีย runtime overhead หรือเขียนโค้ดซ้ำซ้อน:

- **ใช้ `#[builder(on(String, into))]`** เพื่อลด noise เวลาประกาศ struct ที่มี `String` หลาย field
- **แยก `.build()` กับ `.call()` ให้ชัด**: Struct ใช้ `.build()` ส่วน Function และ Method ใน `impl` ใช้ `.call()` (หรือตั้งชื่อใหม่ได้ด้วย attribute)
- **เช็ก MSRV ของโปรเจค**: `bon` เวอร์ชัน `3.x` มีการอัปเดต MSRV เป็น Rust `1.88.0+` และรองรับ Rust Edition `2024` เต็มรูปแบบ จึงเหมาะมากกับโปรเจค Rust ยุคใหม่
