---
layout: post
title: "[Rust] ทำ Reflection และ Serialization ด้วยข้อมูล Shape เดียวจบด้วย facet"
short_description: "แนะนำ facet-rs/facet ไลบรารี Compile-Time Reflection สำหรับภาษา Rust (ทดสอบกับ v0.50.0-rc.7) ที่สร้าง &'static Shape ด้วย unsynn แทนการขยาย macro ซ้ำซ้อน รองรับ facet-json (JSON/JSONC), facet-toml, facet-pretty พร้อมซ่อนค่า #[facet(sensitive)] อัตโนมัติ และ Safe Reflection ผ่าน Peek, Poke และ Partial"
date: 2026-12-26 17:45:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/21.png
author: "Devไปวันๆ"
---

เวลาเขียนภาษา Rust งานอย่างการแปลงข้อมูลไปเป็น JSON/TOML, การ Print ค่าออกมาดูแบบสวยงาม, การตรวจ Diff หรือการ Inspect โครงสร้างข้อมูลตอน Runtime มักต้องพึ่ง Proc Macro แยกกันคนละตัว เช่น `serde` สำหรับ Serialize/Deserialize, `Debug` สำหรับ Print หรือไลบรารีแยกสำหรับ Schema และ Diff ซึ่งเบื้องหลังต้องดึง `syn` มา Parse โค้ดและขยาย Macro (Monomorphization) ซ้ำ ๆ สำหรับทุก Type จนทำให้เวลา Compile ของโปรเจคโตขึ้นเรื่อย ๆ

**`facet`** (`facet-rs/facet`) เป็นระบบนิเวศ Reflection สำหรับภาษา Rust (Dual-licensed แบบ MIT / Apache-2.0) ที่เปลี่ยนแนวคิดจากการ "Generate โค้ดเฉพาะทางซ้ำ ๆ" มาเป็นการสร้าง Metadata เชิงโครงสร้างแบบ Static เพียงชุดเดียวที่เรียกว่า **`&'static Shape`** ตั้งแต่ตอน Compile ผ่าน Macro น้ำหนักเบาที่เขียนบน `unsynn` แล้วให้ Crate อื่น ๆ ทั้ง `facet-json`, `facet-toml`, `facet-pretty` และ `facet-reflect` มาใช้งาน `Shape` ชุดเดียวกันนี้ร่วมกัน

Repository: [github.com/facet-rs/facet](https://github.com/facet-rs/facet) | Docs: [facet.rs](https://facet.rs)

## facet คืออะไร และต่างจาก Serde อย่างไร

หัวใจของ `facet` คือ Trait ชื่อ `Facet` ที่เมื่อเราแปะ `#[derive(Facet)]` ลงบน `struct` หรือ `enum` ตัว Macro จะสร้าง associated constant ชื่อ `SHAPE: &'static Shape` เก็บข้อมูลทั้งหมดของ Type นั้นไว้ตั้งแต่ตอน Compile ได้แก่:

- **Memory Layout & Offset**: ขนาด Type, Alignment และ Byte Offset ของแต่ละ Field (`offset_of`)
- **Metadata & Attributes**: ชื่อ Field, ชื่อ Wire format (`rename` / `rename_all`), `default`, `sensitive`, `skip_serializing_if` รวมถึง **Doc Comments (`/// ...`)** ของทั้ง Struct และ Field
- **VTable ที่ปลอดภัย**: ตัวชี้ฟังก์ชันสำหรับ Drop, Clone, Debug, Display, PartialEq และ Invariants ของ Type นั้น

เมื่อเปรียบเทียบแนวคิดหลักกับ `serde`:

| ประเด็น | Serde | Facet |
| --- | --- | --- |
| **กลไกการทำงาน** | Generate trait `Serialize`/`Deserialize` แยกตาม Type (Monomorphization) | สร้าง `&'static Shape` เดียวต่อ Type แล้วให้ Format crate อ่านผ่าน Reflection |
| **Proc Macro Backend** | ใช้ `syn` เป็นหลัก | ใช้ `unsynn` ที่เบากว่าเพื่อลด Compile-time overhead |
| **Runtime Reflection** | ไม่มี (รู้แค่ตอนขยาย Macro) | มี `facet-reflect` (`Peek`, `Poke`, `Partial`) อ่าน/สร้าง/แก้ไขค่าที่ Runtime อย่างปลอดภัย |
| **Doc Comment & Layout** | ไม่เก็บไว้ใน Runtime | เก็บ `doc`, `offset`, `Shape` ไว้ครบ ดึงมาสร้าง Schema หรือ Pretty Shape ได้ทันที |
| **Sensitive Redaction** | ต้องเขียน Custom `Debug` / `Serialize` เอง | แปะ `#[facet(sensitive)]` แล้ว `facet-pretty` ซ่อนค่าให้ทันที |

## สถาปัตยกรรม Crates ในระบบนิเวศ facet

ตัว `facet` แบ่งหน้าที่ออกเป็น Crate ย่อยที่เลือกหยิบเฉพาะตัวที่ใช้ได้:

- **`facet`**: Crate หลักที่ Re-export `Facet` trait, `Shape`, `Type`, `UserType` และ `#[derive(Facet)]`
- **`facet-json` / `facet-toml`**: ตัวแปลงข้อมูล (รองรับ JSON, **JSONC** ที่มี comment และ Borrowed zero-copy parsing)
- **`facet-pretty`**: แสดงผล Struct แบบอ่านง่าย มีสีใน Terminal พร้อม Mask ฟิลด์ที่ติด `#[facet(sensitive)]` และมี `format_shape()` สำหรับพิมพ์หน้าตา Type ออกมาจาก `Shape`
- **`facet-reflect`**: เครื่องมือจัดการ Reflection ที่ Runtime อย่างปลอดภัย ประกอบด้วย **`Peek`** (อ่าน), **`Poke`** (แก้ไขเฉพาะ Type ที่เป็น POD) และ **`Partial`** (ประกอบสร้างค่าใหม่ทีละ Field)

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างและ Unit Test ทั้งหมดในบทความนี้ทดสอบจริงกับ **`rustc 1.100.1`** และ **`facet` เวอร์ชัน `0.50.0-rc.7`** (หมายเหตุ: `facet` v0.50.0-rc.7 ระบุ `rust-version = "1.92"` ขึ้นไป)

สร้างโปรเจค Rust ใหม่และเพิ่ม dependencies:

{% highlight shell %}
cargo new facet-demo && cd facet-demo
cargo add facet@0.50.0-rc.7 facet-json@0.50.0-rc.7 facet-pretty@0.50.0-rc.7 facet-reflect@0.50.0-rc.7
cargo add facet-toml@0.50.0-rc.7 --features serialize
{% endhighlight %}

ไฟล์ `Cargo.toml` จะมีหน้าตาดังนี้ (สำหรับ `facet-toml` ต้องเปิด feature `serialize` หากต้องการแปลง Struct กลับเป็นสตริง TOML):

{% highlight toml %}
[package]
name = "facet-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
facet = "0.50.0-rc.7"
facet-json = "0.50.0-rc.7"
facet-pretty = "0.50.0-rc.7"
facet-reflect = "0.50.0-rc.7"
facet-toml = { version = "0.50.0-rc.7", features = ["serialize"] }
{% endhighlight %}

## 1. Derive `Facet` ครั้งเดียว รองรับทั้ง JSONC และ TOML

เริ่มจากประกาศ `ServiceConfig` โดยติด `#[derive(Facet)]` เพียงตัวเดียว พร้อมใช้งาน Attribute ต่าง ๆ ทั้งการแปลงชื่อเป็น camelCase, ค่าเริ่มต้นเมื่อฟิลด์หาย, การติดธงข้อมูลลับ และการข้ามฟิลด์ที่เป็น `None`:

{% highlight rust %}
use facet::{Facet, Type, UserType};
use facet_pretty::{FacetPretty, format_shape};
use facet_reflect::{Partial, Peek, Poke};

/// Application service configuration with reflection metadata.
#[derive(Facet, Debug, PartialEq)]
#[facet(rename_all = "camelCase")]
struct ServiceConfig {
    /// Name of the microservice
    service_name: String,

    /// HTTP listening port
    #[facet(default = 8080)]
    port: u16,

    /// Upstream API token (redacted by facet-pretty)
    #[facet(sensitive)]
    api_token: String,

    /// Optional webhook URL for alerts
    #[facet(skip_serializing_if = Option::is_none)]
    webhook_url: Option<String>,
}
{% endhighlight %}

ข้อดีของ `facet-json` คือมีฟังก์ชัน `from_str_jsonc` ที่อ่านไฟล์ Config แบบ JSON ที่มี Comment (`//` หรือ `/* ... */`) ได้ในตัว และนำ Struct ตัวเดิมไปแปลงเป็นทั้ง JSON และ TOML ได้ทันที:

{% highlight rust %}
let jsonc_input = r#"
{
    // serviceName uses camelCase via #[facet(rename_all = "camelCase")]
    "serviceName": "payment-gateway",
    "apiToken": "sk_live_super_secret_999"
    /* port omitted -> uses #[facet(default = 8080)] */
}
"#;

let config: ServiceConfig = facet_json::from_str_jsonc(jsonc_input)?;
println!("port={}, webhook={:?}", config.port, config.webhook_url);

let json_out = facet_json::to_string_pretty(&config)?;
let toml_out = facet_toml::to_string(&config)?;
println!("{json_out}");
println!("{toml_out}");

let from_toml: ServiceConfig = facet_toml::from_str(&toml_out)?;
assert_eq!(config, from_toml);
{% endhighlight %}

ผลลัพธ์ที่ได้จากการรันจริง:

{% highlight text %}
=== 1. JSONC Deserialized ===
port=8080, webhook=None

=== 2. JSON Output ===
{
  "serviceName": "payment-gateway",
  "port": 8080,
  "apiToken": "sk_live_super_secret_999"
}

=== 3. TOML Output ===
serviceName = "payment-gateway"
port = 8080
apiToken = "sk_live_super_secret_999"
{% endhighlight %}

สังเกตว่า `port` ถูกเติมค่า `8080` อัตโนมัติจาก `#[facet(default = 8080)]` และ `webhook_url` ที่เป็น `None` ถูกตัดออกจากทั้ง JSON และ TOML ตาม `#[facet(skip_serializing_if = Option::is_none)]` โดยไม่ต้องมี Trait แยกของแต่ละ Format

## 2. Pretty-Print พร้อมซ่อนค่า Sensitive ด้วย `facet-pretty`

เวลา Debug ในระบบจริง เรามักเผลอ Log โครงสร้าง Config ที่มี Token หรือ API Key ออกมาด้วย `println!("{:?}", config)` แต่ถ้าใช้ `FacetPretty` จาก `facet-pretty` เพียงเรียก `.pretty()` ฟิลด์ที่ติด `#[facet(sensitive)]` จะถูกแทนที่ด้วย `[REDACTED]` ให้อัตโนมัติ:

{% highlight rust %}
println!("{}", config.pretty());
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
ServiceConfig {
  service_name: "payment-gateway",
  port: 8080,
  api_token: [REDACTED],
}
{% endhighlight %}

## 3. อ่าน Metadata, Field Offset และ Doc Comment จาก `SHAPE`

เพราะ `T::SHAPE` เก็บโครงสร้าง Type ไว้ครบ เราสามารถเขียนฟังก์ชัน Generic `inspect_shape::<T>()` เพื่อตรวจสอบขนาด Memory, Byte Offset ที่ Rust Compiler จัดเรียงใหม่ให้ (Alignment), ชื่อ Wire format, สถานะ `sensitive` และ Doc Comment ของทุก Field ได้ตอน Runtime:

{% highlight rust %}
fn inspect_shape<T: for<'a> Facet<'a>>() {
    let shape = T::SHAPE;
    println!(
        "Type: {} (size={} bytes)",
        shape.type_identifier,
        shape.layout.sized_layout().map(|l| l.size()).unwrap_or(0)
    );

    if let Type::User(UserType::Struct(st)) = shape.ty {
        for field in st.fields {
            let doc = field.doc.first().map(|s| s.trim()).unwrap_or("-");
            let sensitive = field.is_sensitive();
            println!(
                "  - field `{}` (wire: `{}`), type: {}, offset: {}, sensitive: {}, doc: \"{}\"",
                field.name,
                field.rename.unwrap_or(field.name),
                field.shape(),
                field.offset,
                sensitive,
                doc
            );
        }
    }
}
{% endhighlight %}

นอกจากนี้ `facet_pretty::format_shape(ServiceConfig::SHAPE)` ยังสามารถเรนเดอร์โครงสร้าง Type พร้อม Doc Comment กลับออกมาเป็นนิยาม Rust ได้ทันที:

{% highlight text %}
Type: ServiceConfig (size=80 bytes)
  - field `service_name` (wire: `serviceName`), type: String, offset: 0, sensitive: false, doc: "Name of the microservice"
  - field `port` (wire: `port`), type: u16, offset: 72, sensitive: false, doc: "HTTP listening port"
  - field `api_token` (wire: `apiToken`), type: String, offset: 24, sensitive: true, doc: "Upstream API token (redacted by facet-pretty)"
  - field `webhook_url` (wire: `webhookUrl`), type: Option<String>, offset: 48, sensitive: false, doc: "Optional webhook URL for alerts"

Formatted Shape:
/// Application service configuration with reflection metadata.
#[derive(Facet)]
struct ServiceConfig {
    /// Name of the microservice
    service_name: String,

    /// HTTP listening port
    port: u16,

    /// Upstream API token (redacted by facet-pretty)
    api_token: String,

    /// Optional webhook URL for alerts
    webhook_url: Option<String>,
}
{% endhighlight %}

สังเกตตรง `offset` จะเห็นเลยว่า `port` (`u16`) ถูก Rust compiler ย้ายไปวางที่ byte offset `72` แทนที่จะเรียงต่อจาก `service_name` (`offset: 0`) ซึ่ง `facet` อ่านตำแหน่งจริงใน Memory ออกมาได้ถูกต้อง 100%

## 4. Safe Runtime Reflection ด้วย `Peek`, `Poke` และ `Partial`

`facet-reflect` มีเครื่องมือ 3 ตัวหลักสำหรับการเข้าถึงและสร้างค่าแบบ Dynamic โดยไม่ต้องเขียน `unsafe` เอง:

1. **`Peek`**: อ่านค่า Field ตามชื่อแบบ Read-only
2. **`Poke`**: แก้ไขค่า Field ตามชื่อใน Memory โดย **บังคับความปลอดภัยว่า Struct ต้องติด `#[facet(pod)]` (Plain Old Data)** เท่านั้น หากพยายามใช้ `Poke` แก้ไข Struct ทั่วไปที่อาจมี Invariant ซ่อนอยู่ `Poke` จะคืน `Err(NotPod)` ทันที
3. **`Partial`**: จองและประกอบสร้าง Struct ขึ้นมาใหม่ทีละ Field ผ่าน API แบบ Dynamic แล้วค่อย `.build()?.materialize::<T>()`

ตัวอย่างการใช้งานกับ `RuntimeMetrics` ที่ติด `#[facet(pod)]`:

{% highlight rust %}
/// Runtime metrics state marked as POD for safe mutation via Poke.
#[derive(Facet, Debug, PartialEq)]
#[facet(pod)]
struct RuntimeMetrics {
    active_workers: u32,
    healthy: bool,
    latency_ms: f64,
}

// 1) Peek: อ่าน field แบบ dynamic จาก struct ใด ๆ
let peek = Peek::new(&config).into_struct()?;
let service_name = peek.field_by_name("service_name")?.as_str().unwrap();
println!("Peeked service_name = {service_name}");

// 2) Poke: แก้ไขค่า field ตามชื่อบน #[facet(pod)] struct
let mut metrics = RuntimeMetrics {
    active_workers: 4,
    healthy: true,
    latency_ms: 12.5,
};
{
    let mut poke = Poke::new(&mut metrics).into_struct()?;
    poke.field_by_name("active_workers")?.set(16u32)?;
    poke.field_by_name("latency_ms")?.set(4.2f64)?;
}
println!("Poked metrics = {metrics:?}");

// 3) Partial: ประกอบสร้าง struct ใหม่แบบ dynamic แล้ว materialize
let dynamic_metrics = Partial::alloc::<RuntimeMetrics>()?
    .set_field("active_workers", 8u32)?
    .set_field("healthy", true)?
    .set_field("latency_ms", 9.1f64)?
    .build()?
    .materialize::<RuntimeMetrics>()?;
println!("Dynamic Partial metrics = {dynamic_metrics:?}");
{% endhighlight %}

ผลลัพธ์ที่ได้จากการรันจริง:

{% highlight text %}
Peeked service_name = payment-gateway
Poked metrics = RuntimeMetrics { active_workers: 16, healthy: true, latency_ms: 4.2 }
Dynamic Partial metrics = RuntimeMetrics { active_workers: 8, healthy: true, latency_ms: 9.1 }
{% endhighlight %}

## 5. Unit Tests ยืนยันพฤติกรรมทั้งหมด

สามารถเขียน Unit Test ตรวจสอบทั้ง JSONC/TOML Roundtrip, การซ่อนค่า `sensitive` ใน `facet-pretty`, การปฏิเสธ `Poke` บน Non-POD Struct และการสร้างค่าด้วย `Partial`:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_jsonc_and_toml_roundtrip() {
        let jsonc = r#"{
            // comment allowed
            "serviceName": "auth-api",
            "apiToken": "secret-xyz"
        }"#;
        let cfg: ServiceConfig = facet_json::from_str_jsonc(jsonc).unwrap();
        assert_eq!(cfg.port, 8080);
        assert_eq!(cfg.webhook_url, None);

        let toml_str = facet_toml::to_string(&cfg).unwrap();
        let parsed: ServiceConfig = facet_toml::from_str(&toml_str).unwrap();
        assert_eq!(cfg, parsed);
    }

    #[test]
    fn test_pretty_redacts_sensitive() {
        let cfg = ServiceConfig {
            service_name: "billing".into(),
            port: 3000,
            api_token: "my-secret-key".into(),
            webhook_url: None,
        };
        let output = format!("{}", cfg.pretty());
        assert!(!output.contains("my-secret-key"));
    }

    #[test]
    fn test_peek_poke_and_partial() {
        let mut metrics = RuntimeMetrics {
            active_workers: 2,
            healthy: false,
            latency_ms: 50.0,
        };
        let mut poke = Poke::new(&mut metrics).into_struct().unwrap();
        poke.field_by_name("healthy").unwrap().set(true).unwrap();
        assert!(metrics.healthy);

        // Non-POD struct must refuse Poke mutation
        let mut cfg = ServiceConfig {
            service_name: "svc".into(),
            port: 8080,
            api_token: "tok".into(),
            webhook_url: None,
        };
        let mut non_pod = Poke::new(&mut cfg).into_struct().unwrap();
        assert!(non_pod.set_field(1, 9090u16).is_err());

        let built = Partial::alloc::<RuntimeMetrics>()
            .unwrap()
            .set_field("active_workers", 10u32)
            .unwrap()
            .set_field("healthy", true)
            .unwrap()
            .set_field("latency_ms", 3.5f64)
            .unwrap()
            .build()
            .unwrap()
            .materialize::<RuntimeMetrics>()
            .unwrap();
        assert_eq!(built.active_workers, 10);
    }
}
{% endhighlight %}

ผลการรัน `cargo test`:

{% highlight text %}
running 3 tests
test tests::test_pretty_redacts_sensitive ... ok
test tests::test_peek_poke_and_partial ... ok
test tests::test_jsonc_and_toml_roundtrip ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
{% endhighlight %}

## ข้อควรระวังก่อนนำไปใช้จริง

- **สถานะเวอร์ชัน (Pre-1.0 / RC)**: ระบบนิเวศ `facet` พัฒนาเร็วมาก (เช่น `0.50.0-rc.7`) จึงควร Pin เวอร์ชันใน `Cargo.toml` ให้ตรงกันทุก Crate ในตระกูล `facet-*` และเช็ค Changelog ก่อนอัปเกรด
- **เวอร์ชันของ Format & Utility Crate**: บาง Crate เสริมอย่าง `facet-diff` บน crates.io อาจยังอัปเดตตามหลังเวอร์ชันหลัก (เช่นอยู่ที่ `0.43.2`) ดังนั้นควรตรวจความเข้ากันได้ของเวอร์ชันก่อนนำมาใช้งานร่วมกัน
- **Minimum Supported Rust Version**: เวอร์ชัน `0.50.0-rc.7` ต้องการ Rust `1.92` ขึ้นไป
- **ข้อจำกัดของ `Poke`**: การแก้ไขค่าแบบ Dynamic ผ่าน `Poke` ทำได้เฉพาะ Primitive หรือ Struct ที่ประกาศ `#[facet(pod)]` เพื่อป้องกันการทำลาย Memory/Type Invariant

## สรุป

`facet` (`facet-rs/facet`) นำแนวคิด **Static Shape + Safe Reflection** มาแก้ปัญหาคลาสสิกของ Rust ได้อย่างน่าสนใจมาก เพียง Derive `Facet` ครั้งเดียวก็ได้ทั้งการ Serialize/Deserialize หลาย Format (`facet-json`, `facet-toml`), การ Print ค่าอย่างปลอดภัยจากข้อมูลลับ (`facet-pretty`), การอ่าน Metadata และ Doc Comment จาก `SHAPE` ไปจนถึงการอ่านและประกอบค่าที่ Runtime ผ่าน `Peek`, `Poke` และ `Partial` เหมาะอย่างยิ่งสำหรับโปรเจคที่ต้องการลด Proc-Macro bloat หรือสร้างเครื่องมืออย่าง Config loader, CLI, Inspector และ Code generator บน Rust
