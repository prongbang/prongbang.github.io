---
layout: post
title: "[Rust] สร้าง Terminal UI (TUI) ด้วย Ratatui"
short_description: "แนะนำ ratatui/ratatui ไลบรารี Rust สำหรับสร้าง Terminal User Interface (TUI) พร้อมตัวอย่างการตั้งค่าโปรเจค, Event Loop, Layout และ Widget พื้นฐาน"
date: 2026-12-16 10:35:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/9.png
author: "Devไปวันๆ"
---

เวลาสร้างเครื่องมือ CLI ด้วย Rust หลายครั้งเราไม่ได้อยากแค่พิมพ์ข้อความแล้วจบ แต่อยากได้หน้าจอโต้ตอบใน Terminal แบบเต็มรูปแบบ เช่น dashboard ดู log, database client, Git UI หรือ system monitor ที่กดคีย์บอร์ดเลื่อนดูข้อมูลได้

`Ratatui` เป็นไลบรารี Rust ยอดนิยมสำหรับสร้าง Terminal User Interface (TUI) ที่ออกแบบมาให้เขียน UI เป็นรอบเฟรม (immediate-mode rendering) พร้อม widget และระบบ layout ที่ยืดหยุ่น

Repository: [github.com/ratatui/ratatui](https://github.com/ratatui/ratatui)

## Ratatui คืออะไร

Ratatui (ต่อยอดมาจาก `tui-rs`) เป็น crate สำหรับวาด UI บน terminal โดยแยกส่วนของการจัดวาง widget ออกจาก backend ที่คุยกับ terminal จริง ๆ

จุดเด่นที่ทำให้คนเลือกใช้ Ratatui

- **Immediate-mode UI**: ทุกครั้งที่วาดเฟรม เราส่ง state ปัจจุบันไป render เป็น widget ตรง ๆ ไม่ต้องจัดการ UI tree ที่ซับซ้อน
- **รองรับหลาย Backend**: ใช้ร่วมกับ `crossterm` (นิยมสุดและรองรับ cross-platform), `termion` หรือ `termwiz` ได้
- **Layout แบบ Constraint**: แบ่งพื้นที่หน้าจอด้วย `Layout` ตามเปอร์เซ็นต์, ความยาวคงที่ (`Length`) หรือพื้นที่ที่เหลือ (`Min` / `Fill`)
- **Widget พื้นฐานครบ**: มี `Block`, `Paragraph`, `List`, `Table`, `Tabs`, `Gauge`, `Chart`, `Sparkline` และรองรับ custom widget
- **Helper จัดการ Terminal**: มี `ratatui::init()` และ `ratatui::restore()` ช่วยเปิด raw mode และคืนค่า terminal ให้อัตโนมัติ

## ติดตั้งและเตรียมโปรเจค

สร้างโปรเจคใหม่ด้วย Cargo แล้วเพิ่ม `ratatui`, `crossterm` และ `color-eyre` ใน `Cargo.toml`

{% highlight toml %}
[package]
name = "ratatui-quickstart"
version = "0.1.0"
edition = "2021"

[dependencies]
ratatui = "0.30"
crossterm = "0.28"
color-eyre = "0.6"
{% endhighlight %}

## โครงสร้างพื้นฐาน: Init, Event Loop และ Restore

หัวใจของแอป TUI ด้วย Ratatui มี 3 ขั้นตอนหลักคือ

1. เตรียม terminal ด้วย `ratatui::init()`
2. วนลูปวาดเฟรม (`terminal.draw(...)`) และรอรับ event จากคีย์บอร์ด (`crossterm::event::read()`)
3. คืนค่า terminal กลับสู่สภาพปกติด้วย `ratatui::restore()` ก่อนออกจากโปรแกรมเสมอ เพื่อไม่ให้ shell เพี้ยน

{% highlight rust %}
use color_eyre::Result;
use crossterm::event::{self, Event, KeyCode};
use ratatui::{widgets::Paragraph, DefaultTerminal, Frame};

fn main() -> Result<()> {
    color_eyre::install()?;
    let terminal = ratatui::init();
    let result = run(terminal);
    ratatui::restore();
    result
}

fn run(mut terminal: DefaultTerminal) -> Result<()> {
    loop {
        terminal.draw(|frame| render(frame))?;

        if let Event::Key(key) = event::read()? {
            if let KeyCode::Char('q') = key.code {
                break;
            }
        }
    }
    Ok(())
}

fn render(frame: &mut Frame) {
    let greeting = Paragraph::new("Hello, Ratatui! Press 'q' to quit.");
    frame.render_widget(greeting, frame.area());
}
{% endhighlight %}

รันทดสอบด้วยคำสั่ง

{% highlight shell %}
cargo run
{% endhighlight %}

## แบ่ง Layout และใส่กรอบ Block

เมื่อแอปเริ่มมีหลายส่วน เช่น header, content และ footer เราใช้ `Layout::vertical` หรือ `Layout::horizontal` ร่วมกับ `Constraint` เพื่อแบ่งพื้นที่ `frame.area()` แล้วครอบข้อความด้วย `Block::bordered()`

{% highlight rust %}
use ratatui::{
    layout::{Constraint, Layout},
    widgets::{Block, Paragraph},
    Frame,
};

fn render_dashboard(frame: &mut Frame) {
    let areas = Layout::vertical([
        Constraint::Length(3),
        Constraint::Min(0),
        Constraint::Length(3),
    ])
    .split(frame.area());

    let header = Paragraph::new("System Monitor")
        .block(Block::bordered().title(" Header "));
    let body = Paragraph::new("Main content goes here...")
        .block(Block::bordered().title(" Content "));
    let footer = Paragraph::new("Press 'q' to exit")
        .block(Block::bordered().title(" Controls "));

    frame.render_widget(header, areas[0]);
    frame.render_widget(body, areas[1]);
    frame.render_widget(footer, areas[2]);
}
{% endhighlight %}

## ข้อควรระวังในการใช้งานจริง

- **ต้อง Restore Terminal ทุกกรณี**: แม้โปรแกรมจะเกิด error หรือ panic ควรแน่ใจว่า `ratatui::restore()` ถูกเรียก (หรือใช้ร่วมกับ panic hook) ไม่อย่างนั้น terminal ของผู้ใช้จะค้างอยู่ใน raw mode
- **Event Loop แบบ Non-blocking**: ตัวอย่างด้านบนใช้ `event::read()?` ซึ่งจะรอจนกว่าผู้ใช้กดปุ่ม ถ้าต้องการอัปเดตหน้าจอตามเวลาหรือ background task ให้ใช้ `event::poll(Duration::from_millis(100))?` ก่อนเรียก `event::read()?`
- **แยก State ออกจาก Render**: เก็บข้อมูลแอปไว้ใน struct เช่น `App` แล้วให้ฟังก์ชัน `render(&self, frame: &mut Frame)` อ่านค่ามาวาดอย่างเดียว จะช่วยให้เทสและดูแลโค้ดง่ายขึ้นมาก

## สรุป

ถ้าต้องการสร้างเครื่องมือบน Terminal ที่ใช้งานสนุก ตอบสนองไว และมีโครงสร้างโค้ดที่อ่านง่ายในภาษา Rust `Ratatui` เป็นตัวเลือกมาตรฐานที่เริ่มต้นได้เร็วมาก ทั้งสำหรับ CLI utility เล็ก ๆ ไปจนถึง TUI application เต็มรูปแบบ
