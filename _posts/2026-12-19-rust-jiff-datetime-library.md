---
layout: post
title: "[Rust] จัดการวันเวลาและ Time Zone แบบไม่พลาดท่าด้วย Jiff"
short_description: "แนะนำ BurntSushi/jiff เวอร์ชัน 1.1.1 ไลบรารีจัดการวันเวลาใน Rust ที่ได้แรงบันดาลใจจาก TC39 Temporal รองรับ IANA Time Zone, การคำนวณข้าม DST อย่างปลอดภัย, การแก้ปัญหา Gap & Fold, Friendly Span และ Serde"
date: 2026-12-19 19:40:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/14.png
author: "Devไปวันๆ"
---

การจัดการวันและเวลา (Date & Time) ในระบบ Production มักเต็มไปด้วยกับดักที่มองไม่เห็น ไม่ว่าจะเป็นการบวก "1 วัน" ข้ามช่วง **Daylight Saving Time (DST)** ที่วันนั้นอาจมี 23 หรือ 25 ชั่วโมง, การแปลงเวลาท้องถิ่นที่หายไป (Gap) หรือเกิดซ้ำสองรอบ (Fold), ไปจนถึงการสลับกันระหว่าง UTC Instant กับเวลาบนปฏิทิน (Civil Time) จนเกิดบั๊กเวลาคลาดเคลื่อนข้ามโซน

`Jiff` (`BurntSushi/jiff`) คือไลบรารี DateTime ยุคใหม่สำหรับภาษา Rust ที่พัฒนาโดย Andrew Gallant (BurntSushi ผู้สร้าง `ripgrep` และ `regex`) โดยได้แรงบันดาลใจจากมาตรฐาน **TC39 Temporal** ของ JavaScript เป้าหมายหลักของ Jiff คือการออกแบบ API ให้ผู้ใช้ตกอยู่ใน **"Pit of Success"** — นั่นคือเขียนแบบที่ถนัดที่สุดแล้วผลลัพธ์จะถูกต้องตามหลัก Time Zone และ DST โดยอัตโนมัติ

Repository: [github.com/BurntSushi/jiff](https://github.com/BurntSushi/jiff)

## Jiff คืออะไร และมีแนวคิด "DateTime Onion" อย่างไร

ตั้งแต่ Jiff ก้าวเข้าสู่เวอร์ชัน **1.x** (`1.1.1`) API หลักมีความเสถียรเต็มรูปแบบ โดยแบ่งชนิดข้อมูลออกเป็นชั้น ๆ อย่างชัดเจน (ผู้พัฒนาเรียกว่า **DateTime Onion**) เพื่อไม่ให้เราเผลอเอาเวลาคนละความหมายมาปะปนกัน:

| Type | ความหมาย | จุดเด่นและกรณีใช้งาน |
| --- | --- | --- |
| `Timestamp` | จุดเวลาสัมบูรณ์บนแกน UTC (ความละเอียดระดับ nanosecond) | เก็บ Unix timestamp, log event, เทียบลำดับเหตุการณ์ |
| `ZonedDateTime` | `Timestamp` + `civil::DateTime` + IANA `TimeZone` | เวลาของผู้ใช้จริง เช่น `2026-12-19T19:30:00+07:00[Asia/Bangkok]` |
| `civil::DateTime` | วันที่และเวลาบนปฏิทินที่ **ไม่มี** Time Zone | นัดหมายล่วงหน้าในปฏิทินท้องถิ่น, วันเกิด, เวลาเปิด-ปิดร้าน |
| `Span` | ระยะเวลาที่รวมทั้งหน่วยปฏิทินและนาฬิกา (ปี, เดือน, วัน, ชม.) | บวกลบข้าม DST โดยรักษาวินัยเวลาท้องถิ่น (เช่น `1.day()`) |
| `SignedDuration` | ระยะเวลาสัมบูรณ์แบบมีเครื่องหมาย (คล้าย `std::time::Duration`) | วัด elapsed time จริงระดับวินาที/นาโนวินาที (เช่น 24 ชม. เป๊ะ) |

จุดเด่นสำคัญของ Jiff v1.1 ได้แก่:

- **เชื่อม IANA Time Zone Database อัตโนมัติ**: ดึงฐานข้อมูลโซนเวลาจากระบบปฏิบัติการ และฝังชุดข้อมูลสำรองไว้ในตัวสำหรับแพลตฟอร์มที่ไม่มี tzdb
- **DST-Aware Arithmetic**: แยก `Span` ออกจาก `SignedDuration` อย่างชัดเจน การบวก `1.day()` บน `ZonedDateTime` จะคำนึงถึงวันที่สั้น 23 ชม. หรือยาว 25 ชม. ให้อัตโนมัติ
- **Lossless Parsing & Formatting (RFC 9557)**: รูปแบบมาตรฐานอย่าง `2026-12-19T19:30:00+07:00[Asia/Bangkok]` เก็บทั้ง offset และชื่อ IANA Time Zone ทำให้แปลงไปกลับไม่เสียข้อมูล
- **Friendly Duration Format**: รองรับทั้ง ISO 8601 (`P2DT6H`) และข้อความที่คนอ่านง่าย (`"2 hours, 30 minutes"`)
- **Opt-in Serde & `no_std`**: เปิด feature `serde` เพื่อ serialize/deserialize JSON หรือ Unix timestamp ได้ทันที และรองรับ embedded ด้วย `jiff-static`

> **ข้อควรสังเกตสำหรับผู้ที่เคยลอง Jiff v0.x**: ใน Jiff `1.0+` มีการเปลี่ยนชื่อ type หลักจาก `Zoned` เป็น **`ZonedDateTime`** เพื่อให้สื่อความหมายชัดเจนและสอดคล้องกับมาตรฐาน Temporal มากขึ้น

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงบน Rust `1.93.1` กับ **`jiff v1.1.1`** (เปิด feature `serde`), `serde v1.0.230` และ `serde_json v1.0.157`

{% highlight shell %}
cargo new jiff_demo && cd jiff_demo
cargo add jiff --features serde
cargo add serde --features derive
cargo add serde_json
{% endhighlight %}

ไฟล์ `Cargo.toml` ที่ได้จะมีลักษณะดังนี้:

{% highlight toml %}
[package]
name = "jiff_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
jiff = { version = "1.1.1", features = ["serde"] }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
{% endhighlight %}

## การแปลง Time Zone และสร้างเวลาจาก Civil DateTime

งานพื้นฐานที่พบบ่อยที่สุดคือการรับ `Timestamp` แบบ UTC (เช่น จาก database หรือ API) แล้วแปลงเป็นเวลาท้องถิ่นด้วย `.in_tz(...)` รวมถึงการสร้าง `ZonedDateTime` จากวันที่บนปฏิทินด้วย `civil::date`:

{% highlight rust %}
use jiff::{Timestamp, Unit, ZonedDateTime, civil::date};

fn main() -> Result<(), jiff::Error> {
    // 1. Parse RFC 3339 Timestamp (UTC) แล้วแปลงเป็นโซน Asia/Bangkok และ America/New_York
    let instant: Timestamp = "2026-12-19T12:30:00Z".parse()?;
    let bkk = instant.in_tz("Asia/Bangkok")?;
    let nyc = bkk.in_tz("America/New_York")?;

    println!("UTC     : {instant}");
    // 2026-12-19T12:30:00Z
    println!("Bangkok : {bkk}");
    // 2026-12-19T19:30:00+07:00[Asia/Bangkok]
    println!("New York: {nyc}");
    // 2026-12-19T07:30:00-05:00[America/New_York]

    // 2. สร้างเวลาปัจจุบันในโซนของเครื่อง พร้อมปัดเศษให้เหลือระดับวินาที
    let rounded = ZonedDateTime::now().round(Unit::Second)?;
    println!("Now     : {rounded}");

    // 3. สร้างจาก Civil Date & Time แล้วผูกกับ Time Zone
    let meeting = date(2026, 12, 25).at(10, 0, 0, 0).in_tz("Asia/Bangkok")?;
    assert_eq!(meeting.offset().seconds(), 7 * 3600);

    Ok(())
}
{% endhighlight %}

ข้อดีของการใช้ `civil::date(y, m, d)` คือเขียนกระชับเมื่อรู้ค่าแน่นอน (แต่หากรับ input จากผู้ใช้ที่ไม่แน่นอน แนะนำให้ใช้ `civil::Date::new(...)` ซึ่งคืนค่าเป็น `Result` แทนการ panic)

## การคำนวณแบบ DST-Aware: `Span` vs `SignedDuration`

จุดที่ทำให้หลายระบบเกิดบั๊กคือการสมมติว่า "1 วัน = 24 ชั่วโมงเสมอ" ตัวอย่างเช่น ในโซน `America/New_York` วันที่ `2026-03-08` จะมีการปรับนาฬิกาเดินหน้า (Spring Forward) จาก `02:00` ไป `03:00` ทำให้วันนั้นมีเวลาจริงเพียง **23 ชั่วโมง**

Jiff แยกพฤติกรรมนี้อย่างชัดเจนผ่าน `Span` (trait `ToSpan`) กับ `SignedDuration`:

{% highlight rust %}
use jiff::{SignedDuration, ToSpan, civil::date};

fn dst_arithmetic_demo() -> Result<(), jiff::Error> {
    let before_dst = date(2026, 3, 8).at(0, 30, 0, 0).in_tz("America/New_York")?;

    // บวก 1 calendar day -> รักษาเวลาท้องถิ่น 00:30 ของวันถัดไป (ใช้เวลาจริง 23 ชม.)
    let plus_one_day = before_dst.checked_add(1.day())?;
    assert_eq!(
        plus_one_day.to_string(),
        "2026-03-09T00:30:00-04:00[America/New_York]"
    );

    // บวก 24 ชั่วโมงสัมบูรณ์ -> ข้ามไปที่ 01:30 เพราะวันนั้นหายไป 1 ชั่วโมง
    let plus_24h = before_dst.checked_add(SignedDuration::from_hours(24))?;
    assert_eq!(
        plus_24h.to_string(),
        "2026-03-09T01:30:00-04:00[America/New_York]"
    );

    // ลบ ZonedDateTime เพื่อดูระยะห่างที่แท้จริง
    let elapsed = plus_one_day - before_dst;
    assert_eq!(format!("{elapsed:#}"), "23h");

    Ok(())
}
{% endhighlight %}

สังเกตว่า `format!("{elapsed:#}")` จะพิมพ์ในรูปแบบ friendly format (`23h`) ส่วน `{elapsed}` ปกติจะพิมพ์ในรูปแบบ ISO 8601 (`PT23H`)

## จัดการเวลาที่คลุมเครือ (Gap และ Fold) อย่างปลอดภัย

เมื่อแปลง Civil Time ไปเป็น `ZonedDateTime` ในโซนที่มี DST จะเกิดปัญหา 2 กรณีได้แก่:
1. **Gap (เวลาที่ไม่มีจริง)**: ช่วงปรับนาฬิกาเดินหน้า เช่น `2026-03-08 02:30` ใน `America/New_York` ไม่เคยเกิดขึ้นจริง
2. **Fold (เวลาที่เกิดซ้ำ 2 รอบ)**: ช่วงปรับนาฬิกาถอยหลัง เช่น `2026-11-01 01:30` ใน `America/New_York` เกิดขึ้นทั้งตอน `-04:00` และ `-05:00`

โดยค่าเริ่มต้น Jiff ใช้กลยุทธ์ `tz::Disambiguation::Compatible` (มาตรฐานเดียวกับ Temporal) เพื่อไม่ให้โปรแกรมล่มกลางทาง และสามารถเปลี่ยนกลยุทธ์ผ่าน `TimeZone::to_ambiguous_zoned_datetime` ได้หากต้องการเข้มงวดระดับ error:

{% highlight rust %}
use jiff::civil::date;

fn ambiguity_demo() -> Result<(), jiff::Error> {
    // Gap: 02:30 ไม่มีจริง -> เลื่อนไปหลัง Gap เป็น 03:30-04:00
    let gap = date(2026, 3, 8).at(2, 30, 0, 0).in_tz("America/New_York")?;
    assert_eq!(gap.to_string(), "2026-03-08T03:30:00-04:00[America/New_York]");

    // Fold: 01:30 เกิดซ้ำ 2 ครั้ง -> เลือกช่วงแรกก่อนเปลี่ยน offset (-04:00)
    let fold = date(2026, 11, 1).at(1, 30, 0, 0).in_tz("America/New_York")?;
    assert_eq!(fold.to_string(), "2026-11-01T01:30:00-04:00[America/New_York]");

    Ok(())
}
{% endhighlight %}

## Parse และ Round `Span` (ISO 8601 + Friendly Format)

จุดที่ต่างจากไลบรารีอื่นอย่างชัดเจนคือ `Span` ใน Jiff **จงใจไม่ implement `PartialEq` และ `Eq` โดยตรง** เพราะในโลกความจริงเราไม่สามารถตัดสินได้ว่า `1 month` เท่ากับ `30 days` หรือไม่ หากไม่รู้ว่าเทียบจากเดือนไหน (เช่น กุมภาพันธ์มี 28 วัน แต่มีนาคมมี 31 วัน) ดังนั้นเมื่อต้องการเทียบค่าทีละฟิลด์ต้องเรียก `.fieldwise()` หรือใช้ `SpanRound` พร้อมระบุ `.relative(...)` ดังนี้:

{% highlight rust %}
use jiff::{Span, SpanRound, ToSpan, Unit, civil::date};

fn span_demo() -> Result<(), jiff::Error> {
    // Parse ได้ทั้งรูปแบบข้อความที่คนอ่านง่ายและ ISO 8601
    let friendly: Span = "2 hours, 30 minutes".parse()?;
    let iso: Span = "PT2H30M".parse()?;
    assert_eq!(friendly.fieldwise(), iso.fieldwise());

    // ปัดเศษ Span โดยอ้างอิงวันเริ่มต้น 2026-02-01 (กุมภาพันธ์มี 28 วัน)
    let span = 1.month().days(1).hours(1);
    let rounded = span.round(
        SpanRound::new()
            .largest(Unit::Day)
            .smallest(Unit::Day)
            .relative(date(2026, 2, 1)),
    )?;

    // 28 วัน + 1 วัน = 29 วัน (1 ชั่วโมงถูกปัดลง)
    assert_eq!(format!("{rounded:#}"), "29d");
    Ok(())
}
{% endhighlight %}

## การ Format/Parse ด้วย `strftime`, `strptime` และ `rfc2822`

สำหรับงานที่ต้องคุยกับระบบเดิมหรือ format ที่กำหนดเอง Jiff มี `strftime`/`strptime` ให้ใช้ครบทุก type และแนะนำให้ใช้ specifier `%Q` สำหรับ IANA Time Zone ID แทนตัวย่อ `%Z` (เพราะตัวย่ออย่าง `CST` กำกวมระหว่าง Central, Cuba และ China Standard Time):

{% highlight rust %}
use jiff::{ZonedDateTime, fmt::rfc2822};

fn formatting_demo() -> Result<(), jiff::Error> {
    let parsed = ZonedDateTime::strptime(
        "%Y-%m-%d %H:%M %Q",
        "2026-12-19 19:30 Asia/Bangkok",
    )?;
    assert_eq!(
        parsed.to_string(),
        "2026-12-19T19:30:00+07:00[Asia/Bangkok]"
    );

    let formatted = parsed.strftime("%d %b %Y %H:%M (%Q)").to_string();
    assert_eq!(formatted, "19 Dec 2026 19:30 (Asia/Bangkok)");

    // รองรับ RFC 2822 สำหรับ Email / HTTP Header เก่า
    let mail_dt = rfc2822::parse("Sat, 19 Dec 2026 12:30:00 +0000")?;
    let bkk_mail = mail_dt.in_tz("Asia/Bangkok")?;
    assert_eq!(rfc2822::to_string(&bkk_mail)?, "Sat, 19 Dec 2026 19:30:00 +0700");

    Ok(())
}
{% endhighlight %}

## ใช้งานร่วมกับ Serde (JSON และ Unix Timestamp)

เมื่อเปิด feature `serde` Type ของ Jiff ทั้ง `ZonedDateTime`, `Timestamp`, `civil::DateTime` และ `Span` จะ serialize/deserialize ได้ทันที และหาก API ภายนอกส่ง `Timestamp` มาเป็นตัวเลข Unix seconds ก็สามารถสลับใช้ helper ใน `jiff::fmt::serde::timestamp::second::required` ผ่าน `#[serde(with = "...")]` ได้โดยไม่ต้องเขียน custom serializer เอง:

{% highlight rust %}
use jiff::{Span, Timestamp, ToSpan, ZonedDateTime, civil::date};
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct DeploymentEvent {
    service: String,
    scheduled_at: ZonedDateTime,
    #[serde(with = "jiff::fmt::serde::timestamp::second::required")]
    created_unix: Timestamp,
    ttl: Span,
}

fn serde_demo() -> Result<(), Box<dyn std::error::Error>> {
    let event = DeploymentEvent {
        service: "billing-api".to_string(),
        scheduled_at: date(2026, 12, 20).at(9, 0, 0, 0).in_tz("Asia/Bangkok")?,
        created_unix: Timestamp::from_second(1_797_683_400)?,
        ttl: 2.days().hours(6),
    };

    let json = serde_json::to_string_pretty(&event)?;
    println!("{json}");

    let decoded: DeploymentEvent = serde_json::from_str(&json)?;
    assert_eq!(decoded.scheduled_at, event.scheduled_at);
    assert_eq!(decoded.ttl.fieldwise(), event.ttl.fieldwise());
    Ok(())
}
{% endhighlight %}

ผลลัพธ์ JSON ที่ได้จะออกมาเป็นระเบียบและอ่านเข้าใจง่ายทั้งคนและเครื่อง:

{% highlight json %}
{
  "service": "billing-api",
  "scheduled_at": "2026-12-20T09:00:00+07:00[Asia/Bangkok]",
  "created_unix": 1797683400,
  "ttl": "P2DT6H"
}
{% endhighlight %}

## ควรใช้ Jiff เมื่อไหร่ (เทียบกับ `chrono` และ `time`)

- **เลือก `jiff` เมื่อ**: ต้องการระบบจัดการ Time Zone ระดับ IANA, คำนวณปฏิทินข้าม DST ที่แม่นยำ, API ที่ช่วยป้องกันความผิดพลาดตั้งแต่ระดับ type design, หรือกำลังเริ่มโปรเจค Rust ใหม่ที่ต้องการฟีเจอร์ครบใน crate เดียว (ยังมี companion crates อย่าง `jiff-sqlx`, `jiff-diesel`, และ `jiff-icu` ให้ต่อยอดด้วย)
- **ข้อจำกัดที่ควรรู้**: Jiff รองรับเฉพาะ proleptic Gregorian calendar โดยตรง (หากต้องใช้ปฏิทินอื่นหรือ localization ภาษาท้องถิ่นต้องต่อยอดด้วย `jiff-icu`) และไม่เก็บ leap seconds (วินาทีที่ `60` จะถูกปรับเป็น `59` อัตโนมัติ)

## สรุป

`BurntSushi/jiff` ยกระดับการเขียนโค้ดจัดการวันเวลาใน Rust จากที่ต้องคอยระวัง offset และ DST ด้วยตัวเอง มาเป็นการใช้ type ที่สะท้อนความหมายจริงของเวลา ทั้ง `Timestamp`, `ZonedDateTime`, `civil::DateTime` และ `Span` ทำให้โค้ดอ่านง่าย ปลอดภัย และลดบั๊กด้าน Time Zone ในระบบ Production ได้อย่างชัดเจน
