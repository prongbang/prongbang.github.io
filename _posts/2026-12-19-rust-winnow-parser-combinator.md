---
layout: post
title: "[Rust] เขียน Parser แบบ Zero-Copy ที่เร็วและอ่านง่ายด้วย winnow"
short_description: "แนะนำ winnow-rs/winnow ไลบรารี Parser Combinator ยุคใหม่สำหรับภาษา Rust (ต่อยอดจาก nom) ที่ใช้ &mut Stream, seq!, dispatch!, ModalResult, cut_err และ StrContext สำหรับแปลงข้อความและ Binary Protocol แบบ Zero-Copy"
date: 2026-12-19 20:21:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/18.png
author: "Devไปวันๆ"
---

เวลาต้องเขียนตัวแปลงข้อมูล (Parser) ในภาษา Rust เช่น แกะ Log Format เฉพาะทาง, ไฟล์ Config, Query DSL หรือ Binary Protocol บน Network นักพัฒนาหลายคนมักจะนึกถึง 2 ทางเลือกหลัก: ถ้าไม่ใช้ Regular Expression (`regex`) ซึ่งเริ่มดูแลยากเมื่อโครงสร้างซ้อนกันหลายชั้น ก็ไปเขียน Parser Generator หรือเขียน state machine ด้วยมือซึ่งใช้เวลาค่อนข้างเยอะ

**`winnow`** (`winnow-rs/winnow`) เป็นไลบรารี **Parser Combinator** สมัยใหม่สำหรับภาษา Rust ที่ต่อยอดแนวคิดมาจาก `nom` โดยปรับ API ให้เขียนได้กระชับขึ้น อ่านง่ายแบบ Declarative ผสม Imperative ได้อย่างเป็นธรรมชาติ ทำงานแบบ **Zero-Copy** (อ้างอิง slice จาก input เดิมโดยไม่จำเป็นต้อง allocate string ใหม่) และถูกนำไปใช้งานจริงในโปรเจคใหญ่ของระบบนิเวศ Rust เช่น `toml` และ Cargo

Repository: [github.com/winnow-rs/winnow](https://github.com/winnow-rs/winnow)

## winnow คืออะไร และต่างจาก Parser Combinator แบบเดิมอย่างไร

จุดเด่นที่ทำให้ `winnow` เขียนสนุกและเหมาะกับโค้ด Rust ยุคใหม่มีหลายเรื่องด้วยกัน:

- **ใช้ `&mut Stream` แทนการคืน Tuple `(remaining, output)`**: ในอดีต parser combinator มักต้องรับ `input` แล้วคืน `(rest, value)` ทุกฟังก์ชัน แต่ `winnow` ส่ง `input: &mut &str` หรือ `input: &mut &[u8]` เพื่อเลื่อน cursor ของ stream ไปข้างหน้าโดยตรง ทำให้เขียน parser ซ้อนกันได้สะอาดตาและคืนแค่ `ModalResult<T>`
- **Declarative Macros (`seq!`, `dispatch!`)**: ช่วยประกอบ struct จากหลายส่วนได้ทันทีด้วย `seq!` และเลือกเส้นทางตาม prefix/token แบบ O(1) คล้าย `match` ด้วย `dispatch!`
- **Zero-Copy ทั้ง Text และ Binary**: รองรับทั้ง `&str` และ `&[u8]` (รวมถึง binary helpers อย่าง `be_u8`, `be_u16`, `length_take`) โดยสามารถ borrow `&'a str` หรือ `&'a [u8]` ออกมาจาก buffer ต้นทางได้ตรง ๆ
- **แยก Error แบบ `Backtrack` กับ `Cut` ผ่าน `ModalResult`**: เมื่อใช้ `alt((...))` เพื่อลองหลายรูปแบบ หากเจอจุดที่ยืนยันโครงสร้างแล้วสามารถสั่ง `cut_err(...)` เพื่อหยุด backtrack และชี้ตำแหน่ง error ได้แม่นยำขึ้น
- **Error Diagnostics ด้วย `StrContext`**: แนบ label และข้อความ `Expected` เข้าไปใน combinator ได้เลย ทำให้สร้าง error message ที่มี caret (`^`) ชี้ตำแหน่งที่ผิดพร้อมคำอธิบายให้ผู้ใช้

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **`rustc 1.93.1`** (`edition = "2024"`) และ **`winnow v1.0.5`** (MIT License)

สร้างโปรเจค Rust และเพิ่ม crate `winnow`:

{% highlight shell %}
cargo new winnow_demo && cd winnow_demo
cargo add winnow
{% endhighlight %}

ไฟล์ `Cargo.toml` ที่ได้:

{% highlight toml %}
[package]
name = "winnow_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
winnow = "1.0.5"
{% endhighlight %}

โดยค่าเริ่มต้น `winnow` จะเปิด feature `parser`, `ascii`, `binary`, `alloc` และ `std` มาให้ครบ (และมี feature เสริมอย่าง `simd` สำหรับเร่งความเร็วผ่าน `memchr` หรือ `debug` สำหรับ trace การทำงานของ parser)

## 1. สร้าง Struct Parser แบบ Declarative ด้วย `seq!` และ `FromStr`

เริ่มจากตัวอย่างคลาสสิกอย่างการแปลง Hex Color (`#RRGGBB`) ให้กลายเป็น `Color` struct โดยใช้ `seq!` macro ของ `winnow` ซึ่งช่วย map ช่องแต่ละส่วนเข้า field ของ struct ได้ตรง ๆ และใช้ `_: '#'` เพื่ออ่านแล้วทิ้งตัวอักษรนำหน้า

{% highlight rust %}
use std::str::FromStr;

use winnow::combinator::seq;
use winnow::error::{StrContext, StrContextValue};
use winnow::prelude::*;
use winnow::token::take_while;
use winnow::ModalResult;

#[derive(Debug, Eq, PartialEq)]
pub struct Color {
    pub red: u8,
    pub green: u8,
    pub blue: u8,
}

impl FromStr for Color {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        hex_color.parse(s).map_err(|e| e.to_string())
    }
}

pub fn hex_color(input: &mut &str) -> ModalResult<Color> {
    seq!(Color {
        _: '#',
        red: hex_primary,
        green: hex_primary,
        blue: hex_primary,
    })
    .parse_next(input)
}

fn hex_primary(input: &mut &str) -> ModalResult<u8> {
    take_while(2, |c: char| c.is_ascii_hexdigit())
        .try_map(|s| u8::from_str_radix(s, 16))
        .context(StrContext::Label("hex byte"))
        .context(StrContext::Expected(StrContextValue::Description(
            "2 hex digits (00-FF)",
        )))
        .parse_next(input)
}
{% endhighlight %}

สังเกตข้อแตกต่างระหว่าง 2 เมธอดหลักของ trait `Parser`:

- **`.parse_next(input)`**: ใช้เวลาเรียก combinator ย่อยภายใน parser เพื่อรับ `&mut Stream` และเลื่อนตำแหน่ง input ไปเรื่อย ๆ
- **`.parse(s)`**: ใช้ที่จุดเริ่มต้น (entry point) เช่นใน `FromStr` โดยตัว `winnow` จะตรวจให้อัตโนมัติว่าต้องอ่านจนสุด input (`eof`) หากมีอักขระส่วนเกินเหลืออยู่ก็จะคืน `ParseError` พร้อมตำแหน่งที่อ่านค้างอยู่

เมื่อลองส่งค่าผิดรูปแบบอย่าง `"#2F80ZZ".parse::<Color>()` ข้อความ error ที่ `winnow` จัดรูปแบบให้จาก `StrContext` จะชี้ตำแหน่งชัดเจนแบบนี้:

{% highlight text %}
#2F80ZZ
     ^
invalid hex byte
expected 2 hex digits (00-FF)
{% endhighlight %}

## 2. แกะ Structured Log แบบ Zero-Copy ด้วย `dispatch!` และ `separated`

งานที่เจอบ่อยในระบบ Backend และ CLI คือการ parse บรรทัด log หรือ key-value string จำนวนมากต่อวินาที ถ้าเราออกแบบ `LogEntry<'a>` ให้เก็บ slice `&'a str` ที่อ้างอิงกลับไปยัง input ต้นฉบับโดยตรง ก็จะประหยัด memory allocation ไปได้มาก

ตัวอย่างนี้เราจะ parse บรรทัดรูปแบบ:

{% highlight text %}
[WARN] req=4092 method=POST path="/api/v1/orders" status=429
{% endhighlight %}

โดยใช้ `dispatch!` จับ `[INFO]`, `[WARN]`, `[ERROR]` และใช้ `separated` + `separated_pair` จับคู่ `key=value` ที่รองรับทั้งค่าแบบมีเครื่องหมายคำพูด (`"..."`) และไม่มีเครื่องหมายคำพูด:

{% highlight rust %}
use std::collections::BTreeMap;

use winnow::ascii::{dec_uint, space1, till_line_ending};
use winnow::combinator::{
    alt, delimited, dispatch, empty, fail, separated, separated_pair, seq,
};
use winnow::error::{StrContext, StrContextValue};
use winnow::prelude::*;
use winnow::token::{literal, take_while};
use winnow::ModalResult;

#[derive(Debug, Clone, Eq, PartialEq)]
pub enum LogLevel {
    Info,
    Warn,
    Error,
}

#[derive(Debug, Eq, PartialEq)]
pub struct LogEntry<'a> {
    pub level: LogLevel,
    pub request_id: u64,
    pub fields: BTreeMap<&'a str, &'a str>,
}

fn parse_level(input: &mut &str) -> ModalResult<LogLevel> {
    delimited(
        '[',
        dispatch! {take_while(1.., |c: char| c.is_ascii_alphabetic());
            "INFO" => empty.value(LogLevel::Info),
            "WARN" => empty.value(LogLevel::Warn),
            "ERROR" => empty.value(LogLevel::Error),
            _ => fail::<_, LogLevel, _>,
        },
        ']',
    )
    .context(StrContext::Label("log level"))
    .context(StrContext::Expected(StrContextValue::StringLiteral("INFO")))
    .context(StrContext::Expected(StrContextValue::StringLiteral("WARN")))
    .context(StrContext::Expected(StrContextValue::StringLiteral("ERROR")))
    .parse_next(input)
}

fn parse_ident<'a>(input: &mut &'a str) -> ModalResult<&'a str> {
    take_while(1.., |c: char| c.is_ascii_alphanumeric() || c == '_').parse_next(input)
}

fn parse_value<'a>(input: &mut &'a str) -> ModalResult<&'a str> {
    alt((
        delimited('"', take_while(0.., |c| c != '"'), '"'),
        take_while(1.., |c: char| !c.is_ascii_whitespace()),
    ))
    .parse_next(input)
}

fn opt_line_end(input: &mut &str) -> ModalResult<()> {
    let _ = till_line_ending.parse_next(input)?;
    Ok(())
}

pub fn parse_log_line<'a>(input: &mut &'a str) -> ModalResult<LogEntry<'a>> {
    seq!(LogEntry {
        level: parse_level,
        _: (space1, literal("req=")),
        request_id: dec_uint,
        _: space1,
        fields: separated(1.., separated_pair(parse_ident, '=', parse_value), space1)
            .map(|pairs: Vec<(&'a str, &'a str)>| pairs.into_iter().collect()),
        _: opt_line_end,
    })
    .parse_next(input)
}
{% endhighlight %}

ข้อควรรู้เล็กน้อยสำหรับ `.value(...)`: ค่าที่ส่งเข้าไปใน `.value(val)` จำเป็นต้อง implement `Clone` (เช่นใส่ `#[derive(Clone)]` บน `LogLevel`) เพื่อให้ combinator คืนค่าซ้ำได้เมื่อ parser branch นั้นทำงาน

## 3. แกะ Binary Protocol Frame (`&[u8]`) แบบ Zero-Copy

นอกจากข้อความ (`&str`) แล้ว `winnow` ยังใช้ได้ดีมากกับข้อมูลไบนารี (`&[u8]`) โดยเปลี่ยน signature จาก `&mut &str` เป็น `&mut &[u8]` แล้วเรียกใช้ combinator ใน `winnow::binary`

สมมติว่าเรามี Packet Format ขนาดกะทัดรัดที่มีโครงสร้าง `[Magic: "WN"][Version: u8][Flags: u8][Length: u16 Big-Endian][Payload: Length bytes]`:

{% highlight rust %}
use winnow::binary::{be_u16, be_u8, length_take};
use winnow::combinator::seq;
use winnow::prelude::*;
use winnow::token::literal;
use winnow::ModalResult;

#[derive(Debug, Eq, PartialEq)]
pub struct PacketFrame<'a> {
    pub version: u8,
    pub flags: u8,
    pub payload: &'a [u8],
}

pub fn parse_packet<'a>(input: &mut &'a [u8]) -> ModalResult<PacketFrame<'a>> {
    seq!(PacketFrame {
        _: literal(&b"WN"[..]),
        version: be_u8,
        flags: be_u8,
        payload: length_take(be_u16),
    })
    .parse_next(input)
}
{% endhighlight %}

`length_take(be_u16)` จะอ่านความยาว 2 byte แบบ Big-Endian ออกมาก่อน แล้วตัด slice `&'a [u8]` ความยาวตามนั้นส่งให้ `payload` ทันทีโดยไม่ก๊อปปี้ byte array ใหม่ ถ้าระบุ length เกินจำนวน byte ที่มีอยู่จริง parser จะคืน error ให้โดยอัตโนมัติ

## 4. ควบคุมการ Backtrack ด้วย `cut_err` และ `preceded`

เหตุผลที่ `winnow` ใช้ `ModalResult<T>` (alias ของ `Result<T, ErrMode<ContextError>>`) แทน `Result` ธรรมดา เพราะใน parser แบบ `alt((...))` เรามี error 2 ระดับ:

1. **Backtrack Error**: แค่ไม่ตรงกับ branch นี้ ให้ย้อน cursor กลับแล้วไปลอง branch ถัดไป
2. **Cut Error (`cut_err`)**: ยืนยันแล้วว่าเข้าสู่ syntax นี้แน่นอน (เช่น เจอ `[` เปิด array แล้ว) หากข้างในผิดพลาด เช่น `[1, oops]` ให้หยุดทันทีและรายงาน error ณ จุดที่ผิดจริง แทนที่จะย้อนกลับไปบอกแค่ว่าไม่ตรงกับ branch อื่น

{% highlight rust %}
use winnow::ascii::dec_uint;
use winnow::combinator::{alt, cut_err, delimited, separated};
use winnow::prelude::*;
use winnow::token::literal;
use winnow::ModalResult;

#[derive(Debug, Clone, Eq, PartialEq)]
pub enum Value {
    Bool(bool),
    Array(Vec<u32>),
}

pub fn parse_value_node(input: &mut &str) -> ModalResult<Value> {
    alt((
        literal("true").value(Value::Bool(true)),
        literal("false").value(Value::Bool(false)),
        // เมื่อเจอ '[' แล้ว แปลว่าเข้าโหมด Array แน่นอน จึงใช้ cut_err เพื่อไม่ให้ถอยไปลอง branch อื่น
        delimited(
            '[',
            cut_err(separated(0.., dec_uint::<_, u32, _>, (',', ' '))),
            cut_err(']'),
        )
        .map(Value::Array),
    ))
    .parse_next(input)
}
{% endhighlight %}

## 5. แนะนำฟังก์ชัน Parser ที่แยก `ModalResult` ออกจาก `Result<T, String>`

เวลาเรียก `preceded` หรือ `dec_uint` ร่วมกับ `.parse(input)` โดยตรงในฟังก์ชันที่คืน `Result<T, String>` คอมไพเลอร์อาจต้องการ type annotation ของ error type เพราะ `winnow` รองรับ error type หลายแบบ แนวทางที่สะอาดที่สุดคือแยก parser function ที่คืน `ModalResult<T>` ออกมา แล้วค่อยเรียก `.parse(input).map_err(|e| e.to_string())` ที่ wrapper:

{% highlight rust %}
use winnow::ascii::{dec_uint, space1};
use winnow::combinator::preceded;
use winnow::error::{StrContext, StrContextValue};
use winnow::prelude::*;
use winnow::ModalResult;

pub fn port_setting(input: &mut &str) -> ModalResult<u16> {
    preceded(
        ("port", space1, '=', space1),
        dec_uint
            .context(StrContext::Label("port number"))
            .context(StrContext::Expected(StrContextValue::Description(
                "integer 0..=65535",
            ))),
    )
    .parse_next(input)
}

pub fn parse_port_setting(input: &str) -> Result<u16, String> {
    port_setting.parse(input).map_err(|e| e.to_string())
}
{% endhighlight %}

## สรุปการทดสอบจริง

เมื่อรวมตัวอย่างทั้งหมดเข้าด้วยกันและเขียน unit tests ครอบคลุมทั้ง Hex Color, Zero-Copy Log Line, Binary Frame, Port Setting Error และ `cut_err` Array แล้วรัน `cargo test` และ `cargo run`:

{% highlight text %}
running 5 tests
test tests::test_cut_err_array ... ok
test tests::test_hex_color ... ok
test tests::test_zero_copy_log_line ... ok
test tests::test_port_setting_error ... ok
test tests::test_binary_packet ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
{% endhighlight %}

ถ้าโปรเจค Rust ของคุณต้องแกะข้อความที่มีโครงสร้างเฉพาะทาง, CLI input, DSL หรือ Binary Packet และอยากได้โค้ดที่อ่านง่ายกว่า Regex แต่ยืดหยุ่นและเร็วเทียบเท่าการเขียน parser ด้วยมือ `winnow` เป็นตัวเลือกที่คุ้มค่ามากครับ
