---
layout: post
title: "[Rust] ทำ Retry และ Exponential Backoff แบบ Native ด้วย Xuanwo/backon"
short_description: "แนะนำ Xuanwo/backon 1.7.1 ไลบรารีจัดการ Retry และ Backoff สำหรับภาษา Rust ที่ใช้งานได้ทั้ง Async (Retryable) และ Sync (BlockingRetryable) รองรับ Exponential/Fibonacci/Constant Backoff, Jitter, Total Delay Budget, .when(), .adjust() สำหรับ Retry-After และ RetryableWithContext"
date: 2026-12-19 21:35:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/19.png
author: "Devไปวันๆ"
---

เวลาพัฒนา Service หรือ CLI ด้วยภาษา Rust ที่ต้องคุยกับระบบภายนอกอย่าง REST API, Database, Object Storage หรือ Message Broker ปัญหาที่เจอเป็นประจำคือความผิดพลาดชั่วคราว (Transient Error) เช่น connection reset, timeout หรือ HTTP `429 Too Many Requests` / `503 Service Unavailable` ซึ่งการเขียน `loop` พร้อม `sleep` เองในทุกจุดที่เรียกใช้งานมักทำให้โค้ดรก ซ้ำซ้อน และลืมใส่ **Jitter** หรือ **Total Delay Budget** จนเกิด Thundering Herd ยิงถล่มปลายทางซ้ำพร้อมกัน

**`backon`** (`Xuanwo/backon`) เป็นไลบรารีจัดการ Retry และ Backoff สำหรับภาษา Rust (License Apache-2.0) ที่ออกแบบ API ให้เรียก `.retry(...)` ต่อท้ายฟังก์ชันหรือ Closure ได้เหมือนเป็นฟีเจอร์ติดมากับภาษา รองรับทั้งงาน **Async** และ **Sync (Blocking)** ไม่ผูกติดกับ Async Runtime ใดตายตัว และมี Extension Trait สำหรับการส่ง Mutable Context ข้ามการ Retry ได้อย่างปลอดภัยโดยไม่ติดปัญหา Borrow Checker

Repository: [github.com/Xuanwo/backon](https://github.com/Xuanwo/backon)

## backon คืออะไร และมีจุดเด่นอะไรบ้าง

แนวคิดหลักของ `backon` คือแยก **นโยบายการหน่วงเวลา (`BackoffBuilder`)** ออกจาก **กลไกการรันซ้ำ (`Retryable` / `BlockingRetryable`)** ทำให้สามารถสลับกลยุทธ์ Backoff หรือ Runtime Sleeper ได้โดยไม่ต้องแก้ Logic หลัก:

- **เขียน Retry แบบ Fluent Chain**: เพียงนำเข้า `Retryable` (สำหรับ Async) หรือ `BlockingRetryable` (สำหรับ Sync) ก็เรียก `.retry(builder).when(...).notify(...).await` หรือ `.call()` ได้ทันที
- **Backoff 3 รูปแบบพร้อม `const fn` Builder**:
  - `ExponentialBuilder`: เพิ่มเวลาหน่วงแบบทวีคูณ (ค่าเริ่มต้น `factor: 2.0`, `min_delay: 1s`, `max_delay: 60s`, `max_times: 3`)
  - `FibonacciBuilder`: เพิ่มเวลาหน่วงตามลำดับ Fibonacci (เช่น 1s, 1s, 2s, 3s, 5s...)
  - `ConstantBuilder`: หน่วงเวลาคงที่ทุกครั้ง (เหมาะกับงานรอ lock หรือ polling สั้น ๆ)
- **ป้องกัน Thundering Herd ด้วย Jitter & Budget**: เปิดสุ่มช่วงหน่วงด้วย `.with_jitter()` (และกำหนด `.with_jitter_seed(seed)` เพื่อให้ผลลัพธ์ทำซ้ำได้ใน Test) พร้อมจำกัดเวลารอสะสมทั้งหมดด้วย `.with_total_delay(Some(...))`
- **คัดกรอง Error และปรับเวลาหน่วงแบบ Dynamic**: ใช้ `.when(|err| ...)` เพื่อลองใหม่เฉพาะ Transient Error (ไม่เสียเวลารอลองใหม่กับ `400 Bad Request`) และใช้ `.adjust(|err, dur| ...)` เพื่อเชื่อฟังค่า `Retry-After` จากปลายทาง
- **จัดการ Mutable State ข้ามการ Retry ด้วย `RetryableWithContext`**: แก้ปัญหาคลาสสิกใน Rust เวลา Closure ต้องถือ `&mut Client` แล้ว Rust ไม่อนุญาตให้ยืมซ้ำข้ามการเรียก `FnMut() -> Future`
- **Runtime-Agnostic & `no_std` Ready**: ในโหมด default เปิด `std`, `std-blocking-sleep`, `tokio-sleep` และ `gloo-timers-sleep` (Wasm) มาให้ และสามารถเปลี่ยนไปใช้ `embassy-sleep`, `futures-timer-sleep` หรือส่งฟังก์ชัน `.sleep(...)` เข้าไปเองได้

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงบน **Rust `1.93.1`** ร่วมกับ **`backon v1.7.1`** (requires Rust 1.85+) และ **`tokio v1.54.2`**:

{% highlight shell %}
cargo new backon_demo && cd backon_demo
cargo add backon
cargo add tokio --features full
{% endhighlight %}

ไฟล์ `Cargo.toml` ที่ได้:

{% highlight toml %}
[package]
name = "backon_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
backon = "1.7.1"
tokio = { version = "1.54.2", features = ["full"] }
{% endhighlight %}

> หมายเหตุ: หากไม่ต้องการดึง `tokio-sleep` (เช่น ใช้ร่วมกับ `smol`, `embassy` หรือเขียนเฉพาะ Sync CLI) สามารถปิด default features แล้วเปิดเฉพาะ feature ที่ต้องการ เช่น `backon = { version = "1.7.1", default-features = false, features = ["std", "std-blocking-sleep"] }` ได้ทันที

## 1. ออกแบบ Error Type และ `ExponentialBuilder` แบบ `const`

จุดเริ่มต้นที่ดีของระบบ Retry คือการแยกแยะให้ชัดเจนว่า Error แบบไหน **ควรลองใหม่ (Retryable)** และ Error แบบไหน **ควรหยุดทันที (Non-Retryable)** เช่น Validation Error หรือ `400 Bad Request`:

{% highlight rust %}
use std::fmt;
use std::time::Duration;

use backon::ExponentialBuilder;

#[derive(Debug, Clone, PartialEq, Eq)]
enum ApiError {
    RateLimited { retry_after: Duration },
    Transient(String),
    BadRequest(String),
}

impl fmt::Display for ApiError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ApiError::RateLimited { retry_after } => {
                write!(f, "429 Too Many Requests (retry after {:?})", retry_after)
            }
            ApiError::Transient(msg) => write!(f, "Transient error: {}", msg),
            ApiError::BadRequest(msg) => write!(f, "400 Bad Request: {}", msg),
        }
    }
}

impl std::error::Error for ApiError {}

impl ApiError {
    fn is_retryable(&self) -> bool {
        matches!(self, ApiError::RateLimited { .. } | ApiError::Transient(_))
    }
}

// Builder method ส่วนใหญ่เป็น const fn จึงประกาศเป็นค่าคงที่ระดับโมดูลได้
const DEFAULT_API_BACKOFF: ExponentialBuilder = ExponentialBuilder::new()
    .with_min_delay(Duration::from_millis(200))
    .with_max_delay(Duration::from_secs(10))
    .with_factor(2.0)
    .with_max_times(4)
    .with_jitter();
{% endhighlight %}

ข้อดีของการประกาศ `DEFAULT_API_BACKOFF` เป็น `const` คือไม่มีการจัดสรรหน่วยความจำตอนรันไทม์ และทุกครั้งที่ส่งเข้าไปใน `.retry(...)` ตัว Builder จะสร้าง Backoff Iterator ชุดใหม่ให้แต่ละการเรียกอย่างอิสระ

## 2. Async Retry พร้อม `.when()`, `.adjust()` และ `.notify()`

เมื่อปลายทางตอบกลับเป็น `429 Too Many Requests` พร้อมระบุเวลาที่ต้องรอ (`retry_after`) เราสามารถใช้ `.adjust(|err, dur| ...)` เข้ามาแทรกเพื่อใช้เวลาที่เซิร์ฟเวอร์แนะนำแทนเวลาที่ Backoff คำนวณไว้ได้ ส่วน Error ชั่วคราวอื่น ๆ ก็ให้กลับไปใช้ `dur` เดิมจาก `ExponentialBuilder`:

{% highlight rust %}
use std::sync::atomic::{AtomicUsize, Ordering};
use backon::{ExponentialBuilder, Retryable};

async fn fetch_with_rate_limit(counter: &AtomicUsize) -> Result<String, ApiError> {
    let n = counter.fetch_add(1, Ordering::SeqCst) + 1;
    match n {
        1 => Err(ApiError::RateLimited {
            retry_after: Duration::from_millis(15),
        }),
        2 => Err(ApiError::Transient(format!("503 service unavailable (#{})", n))),
        _ => Ok(format!("payload from attempt {}", n)),
    }
}

async fn run_async_retry() -> Result<String, ApiError> {
    let counter = AtomicUsize::new(0);

    let backoff = ExponentialBuilder::default()
        .with_min_delay(Duration::from_millis(5))
        .with_max_delay(Duration::from_millis(50))
        .with_factor(2.0)
        .with_max_times(4)
        .with_jitter()
        .with_jitter_seed(42);

    let body = (|| fetch_with_rate_limit(&counter))
        .retry(backoff)
        .when(|e| e.is_retryable())
        .adjust(|err, dur| match err {
            ApiError::RateLimited { retry_after } => Some(*retry_after),
            _ => dur,
        })
        .notify(|err, dur| {
            println!("[notify] retrying after {:?} due to: {}", dur, err);
        })
        .await?;

    Ok(body)
}
{% endhighlight %}

ลำดับการทำงานของ Chain ด้านบนคือ:

1. **`.when(|e| e.is_retryable())`**: ตรวจ Error ก่อนตัดสินใจรอ หากคืนค่า `false` จะคืน `Err` กลับทันทีโดยไม่หน่วงเวลา
2. **`.adjust(|err, dur| ...)`**: รับ Error และ `Option<Duration>` ที่คำนวณจาก Backoff หากคืนค่า `Some(custom_dur)` จะใช้ค่านั้นแทน แต่ถ้าคืน `None` จะหยุดการ Retry ทันทีแม้ยังไม่ครบ `max_times`
3. **`.notify(|err, dur| ...)`**: Callback ก่อนเข้าสู่ `sleep` จริง เหมาะสำหรับยิง Log, Metric หรือ Tracing Span

## 3. ส่ง Mutable State ข้ามการ Retry ด้วย `RetryableWithContext`

ปัญหาที่พบบ่อยใน Rust เมื่อเขียน Async Retry คือฟังก์ชันที่ต้องการเรียกซ้ำต้องรับ `&mut self` (เช่น HTTP Client ที่อัปเดต Token หรือนับสถิติในตัว หรือ Connection ที่ต้อง Reconnect) ซึ่ง Closure ปกติไม่สามารถส่ง `&mut client` เข้าไปใน `FnMut() -> impl Future` ได้เพราะติดข้อจำกัดเรื่อง Lifetime

`backon` แก้ปัญหานี้ด้วย Extension Trait **`RetryableWithContext`** โดยให้ Closure รับ Ownership ของ `Context` เข้าไปทำงาน แล้วคืนกลับมาเป็น `(Context, Result<T, E>)`:

{% highlight rust %}
use backon::{ExponentialBuilder, RetryableWithContext};

struct MockClient {
    attempts: usize,
}

impl MockClient {
    fn new() -> Self {
        Self { attempts: 0 }
    }

    async fn call_endpoint(&mut self) -> Result<String, ApiError> {
        self.attempts += 1;
        if self.attempts < 3 {
            Err(ApiError::Transient(format!("connection reset #{}", self.attempts)))
        } else {
            Ok(format!("ok on attempt {}", self.attempts))
        }
    }
}

async fn run_context_retry() -> Result<String, ApiError> {
    let client = MockClient::new();

    let (client, body) = (|mut c: MockClient| async move {
        let res = c.call_endpoint().await;
        (c, res)
    })
    .retry(
        ExponentialBuilder::default()
            .with_min_delay(Duration::from_millis(5))
            .with_max_times(4),
    )
    .context(client)
    .when(|e| e.is_retryable())
    .notify(|err, dur| {
        println!("[context] retrying after {:?}: {}", dur, err);
    })
    .await;

    println!("total attempts recorded in client: {}", client.attempts);
    body
}
{% endhighlight %}

เมื่อจบการ Retry ตัว `.await` จะคืนค่ากลับมาเป็น Tuple `(client, Result<T, E>)` เสมอ ทำให้เราได้ทั้งผลลัพธ์และ `client` ตัวเดิมกลับคืนมาใช้งานต่อได้ทันทีโดยไม่ต้องพึ่ง `Arc<Mutex<...>>`

> หมายเหตุ: ใน `backon v1.7.1` ตัว `RetryWithContext` รองรับ `.sleep()`, `.context()`, `.when()` และ `.notify()` (ยังไม่มี `.adjust()` เหมือน `Retry` แบบไร้ Context)

## 4. งาน Sync / Blocking ด้วย `BlockingRetryable`, `FibonacciBuilder` และ `ConstantBuilder`

สำหรับ CLI Tool, Embedded หรือโค้ด Synchronous ที่ไม่ได้รันบน Tokio ก็สามารถใช้ `BlockingRetryable` ร่วมกับ `.call()` ได้ทันที โดย `backon` จะใช้ `std::thread::sleep` ให้อัตโนมัติเมื่อเปิด feature `std-blocking-sleep`:

{% highlight rust %}
use std::sync::atomic::{AtomicUsize, Ordering};
use std::time::Duration;
use backon::{BlockingRetryable, ConstantBuilder, FibonacciBuilder};

fn read_local_lock_sync(counter: &AtomicUsize) -> Result<&'static str, &'static str> {
    let n = counter.fetch_add(1, Ordering::SeqCst) + 1;
    if n < 3 {
        Err("file lock busy")
    } else {
        Ok("lock acquired")
    }
}

fn run_sync_retries() {
    let fib_counter = AtomicUsize::new(0);
    let res1 = (|| read_local_lock_sync(&fib_counter))
        .retry(
            FibonacciBuilder::default()
                .with_min_delay(Duration::from_millis(5))
                .with_max_times(4),
        )
        .call()
        .expect("fibonacci sync retry should succeed");

    let const_counter = AtomicUsize::new(0);
    let res2 = (|| read_local_lock_sync(&const_counter))
        .retry(
            ConstantBuilder::default()
                .with_delay(Duration::from_millis(5))
                .with_max_times(3),
        )
        .call()
        .expect("constant sync retry should succeed");

    println!("fib={}, const={}", res1, res2);
}
{% endhighlight %}

## 5. จำกัดเวลารวมด้วย `with_total_delay` และเขียน Unit Test

นอกจากจำกัดจำนวนครั้งด้วย `with_max_times` แล้ว การกำหนด **`with_total_delay(Some(...))`** ยังช่วยคุม SLA ไม่ให้การ Retry รอนานเกิน Budget ที่ตั้งไว้ (เช่น HTTP Request ที่ Timeout รวมอยู่ที่ 3 วินาที):

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_non_retryable_fails_immediately() {
        let counter = AtomicUsize::new(0);
        let result = (|| async {
            counter.fetch_add(1, Ordering::SeqCst);
            Err::<String, ApiError>(ApiError::BadRequest("invalid payload".to_string()))
        })
        .retry(
            ExponentialBuilder::default()
                .with_min_delay(Duration::from_millis(5))
                .with_max_times(5),
        )
        .when(|e| e.is_retryable())
        .await;

        assert!(matches!(result, Err(ApiError::BadRequest(_))));
        assert_eq!(counter.load(Ordering::SeqCst), 1);
    }

    #[tokio::test]
    async fn test_total_delay_budget() {
        let counter = AtomicUsize::new(0);
        let result = (|| async {
            counter.fetch_add(1, Ordering::SeqCst);
            Err::<(), ApiError>(ApiError::Transient("always failing".to_string()))
        })
        .retry(
            ExponentialBuilder::default()
                .with_min_delay(Duration::from_millis(10))
                .with_max_times(10)
                .with_total_delay(Some(Duration::from_millis(25))),
        )
        .await;

        assert!(result.is_err());
        // หยุดก่อนครบ 10 ครั้งเพราะชนเพดาน total_delay = 25ms
        assert!(counter.load(Ordering::SeqCst) < 10);
    }
}
{% endhighlight %}

## เปรียบเทียบ Backoff Builders ใน `backon`

| Builder | รูปแบบการหน่วงเวลา | จุดเด่นและการตั้งค่าหลัก | เหมาะกับงานแบบไหน |
| --- | --- | --- | --- |
| `ExponentialBuilder` | ทวีคูณตาม `factor` (ค่าเริ่มต้น `2.0`) | `with_min_delay`, `with_max_delay`, `with_factor`, `with_jitter`, `with_total_delay` | ยิง External HTTP API, S3, Cloud Services |
| `FibonacciBuilder` | เพิ่มขึ้นตามลำดับ Fibonacci | ไต่ระดับนุ่มนวลกว่า Exponential ในช่วงกลาง รองรับ `with_jitter` | เชื่อมต่อ Database, Queue Worker, Network Socket |
| `ConstantBuilder` | หน่วงเวลาเท่ากันทุกครั้ง | `with_delay`, `with_max_times`, `with_jitter` | Polling สถานะสั้น ๆ, รอ File Lock ในเครื่อง |

## สรุป

`Xuanwo/backon` เป็นหนึ่งใน crate ที่ช่วยให้โค้ดส่วน Resilience ในภาษา Rust สะอาดและอ่านง่ายขึ้นมาก โดยไม่บังคับให้ผูกกับ Runtime ตัวใดตัวหนึ่ง และยังครอบคลุมความต้องการจริงใน Production ตั้งแต่การคัดกรอง Error ด้วย `.when()`, การอ่านค่า `Retry-After` ด้วย `.adjust()`, การส่ง Mutable State ผ่าน `RetryableWithContext` ไปจนถึงการคุม Budget ด้วย `with_total_delay` และ `with_jitter_seed` สำหรับการทดสอบ
