---
layout: post
title: "[Rust] ยกระดับการทำ Structured Logging และ Async Observability ด้วย tokio-rs/tracing"
short_description: "แนะนำ tokio-rs/tracing 0.1.45 และ tracing-subscriber 0.3.24 มาตรฐานการทำ Structured Observability สำหรับภาษา Rust ที่เข้าใจ Async Span Context พร้อมตัวอย่าง #[instrument], การซ่อนข้อมูลลับด้วย skip(), Span::current().record(), .instrument() สำหรับ tokio::spawn, EnvFilter และการแยก Layer ด้วย Registry"
date: 2026-12-19 22:58:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/20.png
author: "Devไปวันๆ"
---

เวลาเขียนระบบ Backend หรือ Service ด้วยภาษา Rust บน Async Runtime อย่าง Tokio ปัญหาคลาสสิกของการใช้ `println!` หรือ `log::info!` แบบดั้งเดิมคือ **Log ของแต่ละ Request จะไหลปะปนกัน** เมื่อมีหลาย Task ทำงานสลับกันข้ามจุด `.await` ทำให้ไล่ย้อนดูไม่ออกว่า Log บรรทัดไหนเป็นของ Request ใด ใช้เวลาประมวลผลไปเท่าไร หรือตกหล่นในขั้นตอนไหน

**`tracing`** (`tokio-rs/tracing`) เป็นเฟรมเวิร์กสำหรับเก็บข้อมูลวินิจฉัยและ Observability แบบมีโครงสร้าง (**Structured, Scoped, Async-Aware Diagnostics**) สำหรับภาษา Rust (License MIT) ที่ไม่ได้มอง Log เป็นแค่ข้อความบรรทัดเดียว แต่แบ่งข้อมูลออกเป็น **Span** (ช่วงเวลาที่มีจุดเริ่มต้นและสิ้นสุด พร้อมบริบทติดตัว) และ **Event** (เหตุการณ์ที่เกิดขึ้นภายใน Span นั้น) ทำให้สามารถเชื่อมโยงการทำงานข้ามฟังก์ชันและข้าม Async Task ได้อย่างแม่นยำ

Repository: [github.com/tokio-rs/tracing](https://github.com/tokio-rs/tracing)

## ทำความเข้าใจแนวคิดหลักของ tokio-rs/tracing

จุดที่ทำให้ `tracing` กลายเป็นมาตรฐานหลักของ Rust Ecosystem (ทั้งใน Axum, Tonic, Tower และ Hyper) คือการแยกส่วนระหว่าง **ผู้สร้างข้อมูล (Instrumentation)** กับ **ผู้รับและจัดรูปแบบข้อมูล (Subscriber)**:

- **Span vs Event**:
  - **Event** คือเหตุการณ์ ณ จุดเวลาหนึ่ง เช่น `info!("Checkout completed")` คล้ายกับ Log ทั่วไปแต่แนบฟิลด์แบบ Key-Value ได้
  - **Span** คือช่วงเวลาการทำงานของงานหนึ่ง เช่น `checkout_order` หรือ `charge_gateway` ซึ่งเก็บ Metadata อย่าง `order_id`, `user_id` ไว้ตลอดอายุการทำงาน และรู้ลำดับ Parent-Child ของ Span ที่ซ้อนกัน
- **Composable Architecture (`Registry` + `Layer`)**: ตัว `tracing-subscriber` ใช้ `Registry` เป็นศูนย์กลางเก็บข้อมูล Span แล้วต่อ **Layer** เข้าไปตามต้องการ เช่น Layer สำหรับพิมพ์ JSON ลง stdout, Layer สำหรับ Console ตอน Dev, Layer กรองระดับ Log (`EnvFilter`) หรือ Layer ส่ง Trace ไปยัง OpenTelemetry
- **Async-Safe Context**: รองรับการสลับ Context อัตโนมัติเมื่อ Future ถูก Poll และหยุดรอที่ `.await` รวมถึงส่งต่อบริบทไปยัง Task ที่สร้างด้วย `tokio::spawn` ผ่าน `.instrument(...)`
- **ปลอดภัยกว่าด้วย Filtering และ Security Patch**: สามารถใช้ `skip(...)` เพื่อกันไม่ให้ Password หรือ Payment Token หลุดเข้า Log รวมถึงใน `tracing-subscriber >= 0.3.20` (ปัจจุบัน `0.3.24`) ได้อุดช่องโหว่ `CVE-2025-58160` ป้องกันการแทรก ANSI Escape Sequence จาก Input ที่ไม่น่าเชื่อถือแล้ว

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างโค้ดและชุดทดสอบทั้งหมดในบทความนี้ทดสอบจริงบน **Rust `1.93.1`** ร่วมกับ **`tracing v0.1.45`**, **`tracing-subscriber v0.3.24`** และ **`tokio v1.54.2`**:

{% highlight shell %}
cargo new tracing_demo && cd tracing_demo
cargo add tracing
cargo add tracing-subscriber --features env-filter,json,fmt,registry
cargo add tokio --features macros,rt-multi-thread,time
cargo add --dev serde_json
{% endhighlight %}

ไฟล์ `Cargo.toml` ที่ได้:

{% highlight toml %}
[package]
name = "tracing_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
tokio = { version = "1", features = ["macros", "rt-multi-thread", "time"] }
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json", "fmt", "registry"] }

[dev-dependencies]
serde_json = "1"
{% endhighlight %}

> หมายเหตุ: หากพัฒนาเฉพาะ Library (Crate ที่คนอื่นนำไปใช้ต่อ) ควรพึ่งพาแค่ `tracing` เท่านั้น ส่วน `tracing-subscriber` ให้ติดตั้งเฉพาะใน Binary หรือ Test เพื่อไม่ให้บังคับ Choice ของ Subscriber กับผู้ใช้งานปลายทาง

## 1. สร้าง Span ด้วย `#[instrument]`, ซ่อนข้อมูลลับด้วย `skip()`, และเติมค่าด้วย `.record()`

วิธีที่สะดวกที่สุดในการครอบฟังก์ชันด้วย Span คือใช้ Macro `#[instrument]` โดยปกติ Macro นี้จะดึง Parameter ทุกตัวของฟังก์ชันมาเป็นฟิลด์ใน Span ให้อัตโนมัติ แต่ในงานจริงเรามักต้องซ่อน Secret หรือ Payload ขนาดใหญ่ด้วย `skip(...)` และประกาศฟิลด์ว่างไว้ล่วงหน้าด้วย `field::Empty` เพื่อมาอัปเดตค่าทีหลังผ่าน `Span::current().record(...)`:

{% highlight rust %}
use std::fmt;
use std::time::Duration;

use tracing::{Span, field, info, instrument, warn};

#[derive(Debug, Clone)]
pub struct OrderRequest {
    pub id: String,
    pub user_id: u64,
    pub items: Vec<u32>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct CheckoutError(pub String);

impl fmt::Display for CheckoutError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.0)
    }
}

impl std::error::Error for CheckoutError {}

#[instrument(
    name = "checkout_order",
    skip(req, payment_token),
    fields(
        order_id = %req.id,
        user_id = req.user_id,
        total_thb = field::Empty,
        status = field::Empty
    ),
    err
)]
pub async fn checkout_order(req: OrderRequest, payment_token: &str) -> Result<u32, CheckoutError> {
    info!(item_count = req.items.len(), "Validating order payload");

    if payment_token.is_empty() {
        Span::current().record("status", "rejected");
        return Err(CheckoutError("missing payment token".to_string()));
    }

    let total_thb: u32 = req.items.iter().sum();
    Span::current().record("total_thb", total_thb);

    charge_gateway(&req.id, total_thb).await?;
    dispatch_receipt_task(req.id.clone()).await;

    Span::current().record("status", "confirmed");
    info!("Checkout completed");
    Ok(total_thb)
}

#[instrument(skip(order_id), fields(gateway = "promptpay"))]
async fn charge_gateway(order_id: &str, amount_thb: u32) -> Result<(), CheckoutError> {
    tokio::time::sleep(Duration::from_millis(5)).await;
    if amount_thb == 0 {
        warn!(%order_id, "Zero-amount order rejected");
        return Err(CheckoutError("amount must be greater than zero".to_string()));
    }
    info!(amount_thb, "Payment authorized");
    Ok(())
}
{% endhighlight %}

จุดสำคัญที่ควรสังเกตในตัวอย่างนี้:

1. **ต้องประกาศฟิลด์ไว้ก่อนเสมอถึงจะ `.record()` ได้**: ใน `tracing` คุณไม่สามารถเพิ่มฟิลด์ใหม่เข้าไปใน Span กลางทางได้ถ้าไม่ได้ประกาศชื่อฟิลด์นั้นไว้ใน `fields(...)` ตั้งแต่ตอนสร้าง Span ดังนั้นฟิลด์ที่จะรู้ค่าภายหลังอย่าง `total_thb` และ `status` จึงต้องประกาศเป็น `field::Empty` ไว้ก่อน
2. **Sigil `%` และ `?`**: ใน `order_id = %req.id` เครื่องหมาย `%` บอกให้ใช้ `Display` Trait ในการ format ส่วน `?` จะใช้ `Debug` Trait (เช่น `err = ?e`) หากไม่ใส่ Sigil จะใช้ `Value` ของชนิดข้อมูลนั้นโดยตรง (เหมาะกับตัวเลขหรือ `bool`)
3. **`err` Attribute บน `#[instrument(..., err)]`**: เมื่อฟังก์ชันคืนค่าเป็น `Result::Err(...)` ตัว Macro จะปล่อย Event ระดับ `ERROR` พร้อมฟิลด์ `error` ให้อัตโนมัติโดยไม่ต้องเขียน `tracing::error!` ซ้ำเอง

## 2. รักษา Trace Context ข้าม `tokio::spawn` ด้วย `.instrument()`

ข้อผิดพลาดที่พบบ่อยมากใน Async Rust คือการเรียก `tokio::spawn(async move { ... })` แล้วคาดหวังว่า Log ข้างใน Task ใหม่จะยังอยู่ใน Span ของ Request เดิม — **ความจริงคือไม่** เพราะ Task ที่ถูก Spawn ขึ้นมาจะทำงานแยกจาก Call Stack เดิม

วิธีที่ถูกต้องคือสร้าง Span แล้วแนบเข้ากับ Future ด้วยเมธอด `.instrument(span)` จาก Trait `tracing::Instrument`:

{% highlight rust %}
use tracing::{Instrument, error, info, info_span};

async fn dispatch_receipt_task(order_id: String) {
    let worker_span = info_span!("receipt_worker", %order_id);
    let handle = tokio::spawn(
        async move {
            tokio::time::sleep(Duration::from_millis(5)).await;
            info!("Email receipt queued");
        }
        .instrument(worker_span),
    );

    if let Err(err) = handle.await {
        error!(error = %err, "Receipt worker panicked");
    }
}
{% endhighlight %}

> คำเตือนสำคัญ: **ห้ามใช้ `let _enter = span.enter();` ค้างไว้ข้ามจุด `.await` เด็ดขาด** เพราะเมื่อ Task ถูก Suspend และ Thread ของ Tokio ไปรัน Task อื่นต่อ ตัว Span จะติดค้างผิด Task และสร้างข้อมูล Trace ที่เพี้ยน สำหรับ Async ให้ใช้ `#[instrument]` หรือ `.instrument(span)` บน Future เสมอ และเก็บ `.enter()` / `span.in_scope(|| ...)` ไว้ใช้เฉพาะโค้ด Synchronous เท่านั้น

## 3. ประกอบ Subscriber ด้วย `Registry`, `EnvFilter` และ JSON Layer

สำหรับ Production Service ที่ส่ง Log ไปยัง Datadog, Grafana Loki หรือ Elasticsearch การพ่น Log เป็น JSON Lines พร้อม Span Stack จะช่วยให้ค้นหาและ Aggregate ข้อมูลตาม `order_id` หรือ `user_id` ได้ทันที:

{% highlight rust %}
use tracing_subscriber::{
    EnvFilter, Registry, fmt as tracing_fmt, layer::SubscriberExt, util::SubscriberInitExt,
};

pub fn init_json_tracing() {
    let env_filter = EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| EnvFilter::new("info,tracing_demo=debug"));

    let json_layer = tracing_fmt::layer()
        .json()
        .flatten_event(true)
        .with_current_span(true)
        .with_span_list(true);

    Registry::default()
        .with(env_filter)
        .with(json_layer)
        .init();
}

#[tokio::main]
async fn main() {
    init_json_tracing();

    let req = OrderRequest {
        id: "ORD-2026-001".to_string(),
        user_id: 42,
        items: vec![250, 490],
    };

    let _ = checkout_order(req, "tok_secret_live_12345").await;
}
{% endhighlight %}

เมื่อรัน `cargo run` จะได้ JSON Lines ที่ครบทั้ง Event ปัจจุบัน, ฟิลด์ของ Span ปัจจุบัน และลำดับ `spans` ตั้งแต่ Root จนถึง Task ลูก:

{% highlight json %}
{"timestamp":"2026-12-19T15:57:45.755434Z","level":"INFO","message":"Validating order payload","item_count":2,"target":"tracing_demo","span":{"order_id":"ORD-2026-001","user_id":42,"name":"checkout_order"},"spans":[{"order_id":"ORD-2026-001","user_id":42,"name":"checkout_order"}]}
{"timestamp":"2026-12-19T15:57:45.763334Z","level":"INFO","message":"Payment authorized","amount_thb":740,"target":"tracing_demo","span":{"amount_thb":740,"gateway":"promptpay","name":"charge_gateway"},"spans":[{"order_id":"ORD-2026-001","total_thb":740,"user_id":42,"name":"checkout_order"},{"amount_thb":740,"gateway":"promptpay","name":"charge_gateway"}]}
{"timestamp":"2026-12-19T15:57:45.771275Z","level":"INFO","message":"Email receipt queued","target":"tracing_demo","span":{"order_id":"ORD-2026-001","name":"receipt_worker"},"spans":[{"order_id":"ORD-2026-001","total_thb":740,"user_id":42,"name":"checkout_order"},{"order_id":"ORD-2026-001","name":"receipt_worker"}]}
{"timestamp":"2026-12-19T15:57:45.771566Z","level":"INFO","message":"Checkout completed","target":"tracing_demo","span":{"order_id":"ORD-2026-001","status":"confirmed","total_thb":740,"user_id":42,"name":"checkout_order"},"spans":[{"order_id":"ORD-2026-001","status":"confirmed","total_thb":740,"user_id":42,"name":"checkout_order"}]}
{% endhighlight %}

สังเกตว่า `tok_secret_live_12345` ไม่ปรากฏใน Log เลยแม้แต่บรรทัดเดียว ขณะที่ `total_thb: 740` และ `status: "confirmed"` ถูกเติมเข้า `checkout_order` Span เรียบร้อย

## 4. แยกเงื่อนไขการกรองแต่ละ Layer ด้วย `Layer::with_filter()`

ในระบบจริงบ่อยครั้งเราอยากให้ Console แสดงผลระดับ `info` ขึ้นไปแบบอ่านง่าย แต่ต้องการให้ Audit Log แยกเก็บเฉพาะระดับ `warn` หรือ `error` เป็นไฟล์ JSON ซึ่ง `tracing-subscriber` รองรับ **Per-Layer Filtering** ผ่าน `.with_filter(...)` โดยแต่ละ Layer มี Filter เป็นของตัวเองไม่ตีกัน:

{% highlight rust %}
use tracing_subscriber::{EnvFilter, Layer, Registry, fmt as tracing_fmt, layer::SubscriberExt};

let console_layer = tracing_fmt::layer()
    .compact()
    .with_ansi(false)
    .with_writer(console_writer)
    .with_filter(EnvFilter::new("info"));

let audit_layer = tracing_fmt::layer()
    .json()
    .with_writer(audit_writer)
    .with_filter(EnvFilter::new("warn"));

let subscriber = Registry::default()
    .with(console_layer)
    .with(audit_layer);
{% endhighlight %}

## 5. เขียน Unit Test ตรวจสอบ Structured Log และป้องกัน Secret รั่วไหล

ข้อดีอีกอย่างของ `tracing` คือสามารถตั้ง Subscriber เฉพาะขอบเขตของ Test ผ่าน `tracing::subscriber::set_default(...)` (หรือ `with_default(...)`) ร่วมกับ Custom `MakeWriter` เพื่อตรวจจับ JSON Log ใน Memory ได้เลยโดยไม่ต้องไปตั้ง Global Subscriber ชนกับ Test อื่น:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;
    use std::io;
    use std::sync::{Arc, Mutex};
    use tracing_subscriber::fmt::MakeWriter;

    #[derive(Clone, Default)]
    struct BufferWriter(Arc<Mutex<Vec<u8>>>);

    impl BufferWriter {
        fn into_string(&self) -> String {
            let bytes = self.0.lock().unwrap();
            String::from_utf8_lossy(&bytes).into_owned()
        }
    }

    struct MutexGuardWriter(Arc<Mutex<Vec<u8>>>);

    impl io::Write for MutexGuardWriter {
        fn write(&mut self, buf: &[u8]) -> io::Result<usize> {
            self.0.lock().unwrap().extend_from_slice(buf);
            Ok(buf.len())
        }

        fn flush(&mut self) -> io::Result<()> {
            Ok(())
        }
    }

    impl<'a> MakeWriter<'a> for BufferWriter {
        type Writer = MutexGuardWriter;

        fn make_writer(&'a self) -> Self::Writer {
            MutexGuardWriter(Arc::clone(&self.0))
        }
    }

    #[tokio::test]
    async fn captures_structured_spans_and_hides_secrets() {
        let buffer = BufferWriter::default();
        let subscriber = Registry::default()
            .with(EnvFilter::new("info,tracing_demo=debug"))
            .with(
                tracing_fmt::layer()
                    .json()
                    .flatten_event(true)
                    .with_current_span(true)
                    .with_span_list(true)
                    .with_writer(buffer.clone()),
            );

        let _guard = tracing::subscriber::set_default(subscriber);

        let req = OrderRequest {
            id: "ORD-999".to_string(),
            user_id: 7,
            items: vec![300, 150],
        };

        let total = checkout_order(req, "super_secret_token_999")
            .await
            .expect("checkout should succeed");
        assert_eq!(total, 450);

        let raw_logs = buffer.into_string();
        assert!(!raw_logs.contains("super_secret_token_999"));

        let lines: Vec<serde_json::Value> = raw_logs
            .lines()
            .map(|line| serde_json::from_str(line).expect("valid json log line"))
            .collect();

        let completed = lines
            .iter()
            .find(|v| v["message"] == "Checkout completed")
            .expect("completed event present");
        assert_eq!(completed["span"]["order_id"], "ORD-999");
        assert_eq!(completed["span"]["total_thb"], 450);
        assert_eq!(completed["span"]["status"], "confirmed");

        let receipt = lines
            .iter()
            .find(|v| v["message"] == "Email receipt queued")
            .expect("receipt event present");
        assert_eq!(receipt["span"]["name"], "receipt_worker");
        assert_eq!(receipt["span"]["order_id"], "ORD-999");
    }

    #[tokio::test]
    async fn records_rejected_status_and_error_event_on_empty_token() {
        let buffer = BufferWriter::default();
        let subscriber = Registry::default()
            .with(EnvFilter::new("info"))
            .with(
                tracing_fmt::layer()
                    .json()
                    .flatten_event(true)
                    .with_current_span(true)
                    .with_writer(buffer.clone()),
            );

        let _guard = tracing::subscriber::set_default(subscriber);

        let req = OrderRequest {
            id: "ORD-400".to_string(),
            user_id: 9,
            items: vec![100],
        };

        let err = checkout_order(req, "").await.unwrap_err();
        assert_eq!(err, CheckoutError("missing payment token".to_string()));

        let raw_logs = buffer.into_string();
        let lines: Vec<serde_json::Value> = raw_logs
            .lines()
            .map(|line| serde_json::from_str(line).expect("valid json log line"))
            .collect();

        let err_event = lines
            .iter()
            .find(|v| v["level"] == "ERROR")
            .expect("instrument(err) emits ERROR event");
        assert_eq!(err_event["span"]["status"], "rejected");
        assert_eq!(err_event["error"], "missing payment token");
    }
}
{% endhighlight %}

## แนวทางปฏิบัติที่ดีในการใช้งานจริง

- **ใช้ `skip(...)` กับข้อมูลอ่อนไหวเสมอ**: Token, Password, Session Key หรือ Payload ขนาดใหญ่ควรใส่ใน `#[instrument(skip(...))]` หรือใช้ `skip_all` แล้วเลือกเปิดเฉพาะฟิลด์ที่ต้องการผ่าน `fields(...)` แทนเพื่อลดความเสี่ยงข้อมูลรั่ว
- **แยก `RUST_LOG` ตาม Crate**: ตั้งค่า `EnvFilter::try_from_default_env()` โดยกำหนด Default เป็น `"info,my_service=debug"` เพื่อเปิด Debug Log เฉพาะโค้ดของเราโดยไม่โดน Log จาก Dependency ภายนอกท่วมหน้าจอ
- **อย่าปล่อยให้ `Entered` Guard ข้าม `.await`**: ใช้ `#[instrument]` หรือ `.instrument(span)` สำหรับ Async Function และ Future ทุกตัว
- **ต่อยอดสู่ OpenTelemetry ได้ทันที**: เนื่องจากเราออกแบบผ่าน `Registry` อยู่แล้ว หากในอนาคตต้องการส่ง Distributed Trace ไปยัง Jaeger หรือ Tempo ก็เพียงเพิ่ม `tracing-opentelemetry` เข้าเป็นอีกหนึ่ง `.with(otel_layer)` โดยไม่ต้องแก้โค้ด Application หลักเลย

## สรุป

`tokio-rs/tracing` ช่วยเปลี่ยนการพิมพ์ Log แบบกระจัดกระจายใน Rust ให้กลายเป็น **Structured Observability** ที่ติดตามเส้นทาง Request ข้ามฟังก์ชันและข้าม Async Task ได้ครบถ้วน เมื่อใช้ร่วมกับ `tracing-subscriber` แบบ `Registry` + `EnvFilter` + JSON Layer ก็พร้อมนำขึ้น Production หรือต่อยอดสู่ Distributed Tracing ได้ทันทีโดยแทบไม่เพิ่มภาระให้โค้ดหลัก
