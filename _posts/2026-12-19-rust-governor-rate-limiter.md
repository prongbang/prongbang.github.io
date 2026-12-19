---
layout: post
title: "[Rust] ทำ Rate Limiter แบบ Lock-Free ด้วยอัลกอริทึม GCRA บน Governor"
short_description: "แนะนำ boinkor-net/governor ไลบรารี Rate Limiting ประสิทธิภาพสูงสำหรับ Rust ที่ใช้อัลกอริทึม Generic Cell Rate Algorithm (GCRA) เก็บสถานะแบบ Lock-Free ใน AtomicU64 รองรับทั้ง Direct และ Keyed Rate Limiter, Check Batch (check_n), StateInformationMiddleware, Async + Jitter และ FakeRelativeClock สำหรับ Unit Test"
date: 2026-12-19 20:15:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/17.png
author: "Devไปวันๆ"
---

เวลาออกแบบ Backend API, Gateway หรือ Worker ที่เรียกใช้ External API ภายนอก การมี **Rate Limiter** ช่วยป้องกันทั้งระบบล่มจาก traffic พุ่งสูงเกินคาด (burst) และการยิง API คู่ค้าจนโดนแบนได้เป็นอย่างดี แต่การสร้าง Rate Limiter แบบ Token Bucket หรือ Leaky Bucket ด้วย Mutex + Background Thread มักเจอปัญหาเรื่อง lock contention เมื่อมี request พร้อมกันสูง ๆ รวมถึงภาระของ thread เบื้องหลังที่ต้องคอยเติม token ตลอดเวลา

`Governor` (`boinkor-net/governor`) เป็นไลบรารี Rate Limiting สำหรับภาษา Rust ที่แก้ปัญหาเหล่านี้ด้วยการใช้อัลกอริทึม **Generic Cell Rate Algorithm (GCRA)** แทนการเปิด background timer โดยเก็บสถานะของตัวจำกัดอัตราไว้ใน `AtomicU64` เพียงตัวเดียวและอัปเดตแบบ **Lock-Free CAS** (Compare-And-Swap) จึงทำงานได้เร็ว มี memory footprint ต่ำมาก และยังรองรับทั้งงาน synchronous และ asynchronous ร่วมกับ Tokio

Repository: [github.com/boinkor-net/governor](https://github.com/boinkor-net/governor)

## Governor และ GCRA ทำงานอย่างไร

แทนที่จะสร้างถัง token แล้วเปิด thread มาเติม token ทุกวินาที อัลกอริทึม **GCRA** จะคำนวณเวลาที่คำขอถัดไปควรมาถึงในเชิงทฤษฎี (**Theoretical Arrival Time: TAT**) แล้วเปรียบเทียบกับเวลาปัจจุบันระดับนาโนวินาที:

- **Zero Background Threads & Zero Allocation**: ไม่ต้องมี background worker มาคอยรีเซ็ตหรือเติมโควต้า สถานะทั้งหมดคำนวณทันทีเมื่อมีการเรียก `check()`
- **Lock-Free State (`AtomicU64`)**: สถานะในหน่วยความจำใช้เพียง `AtomicU64` (อ้างอิงเวลาเริ่มต้นแบบ relative) จึงปลอดภัยข้าม thread และหลีกเลี่ยงการใช้ `Mutex`
- **แยก Direct กับ Keyed ชัดเจน**: ใช้ `RateLimiter::direct(quota)` สำหรับจำกัดอัตรารวมทั้งระบบ หรือ `RateLimiter::keyed(quota)` (ใช้ `DashMap` เป็นค่าเริ่มต้น) เพื่อแยกโควต้าตาม User ID, API Key หรือ IP Address
- **Quota & Burst Control ยืดหยุ่น**: กำหนดอัตราพื้นฐานผ่าน `Quota::per_second`, `Quota::per_minute`, `Quota::per_hour` หรือกำหนดช่วงเวลาเองด้วย `Quota::with_period(...)` พร้อมปรับขนาด burst ผ่าน `.allow_burst(...)`
- **Middleware & Custom Clock**: เปลี่ยนพฤติกรรมผลลัพธ์ได้ เช่น `StateInformationMiddleware` เพื่อดึงโควต้าคงเหลือไปใส่ HTTP Header (`X-RateLimit-Remaining`) และใช้ `FakeRelativeClock` เพื่อทดสอบเวลาใน Unit Test ได้แม่นยำโดยไม่ต้อง `sleep` จริง

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงบน **Rust `1.93.1`** กับ **`governor v0.10.4`** (default features เปิด `std`, `dashmap`, `jitter`, `quanta` มาให้ครบ) ร่วมกับ **`tokio v1.54.2`**

{% highlight shell %}
cargo new governor_demo && cd governor_demo
cargo add governor
cargo add tokio --features full
{% endhighlight %}

ไฟล์ `Cargo.toml` ที่ได้:

{% highlight toml %}
[package]
name = "governor_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
governor = "0.10.4"
tokio = { version = "1.54.2", features = ["full"] }
{% endhighlight %}

## 1. Direct Rate Limiter และ `NotUntil`

รูปแบบที่พบบ่อยที่สุดคือ **Direct Rate Limiter** สำหรับจำกัดอัตรารวมของทั้ง service หรือ endpoint หนึ่ง ๆ เมื่อกำหนด `Quota::per_second(2).allow_burst(3)` หมายความว่าสามารถยิงติดกันทันทีได้สูงสุด `3` requests (burst) จากนั้นจะคืนโควต้าให้ทุก ๆ `500ms` (อัตราเฉลี่ย 2 req/s)

หากถูกจำกัดสิทธิ์ `limiter.check()` จะคืน `Err(not_until)` ซึ่งเราสามารถคำนวณเวลาที่ต้องรอก่อนลองใหม่ได้ผ่าน `not_until.wait_time_from(clock.now())` เพื่อส่งกลับเป็น `Retry-After` ได้ทันที:

{% highlight rust %}
use governor::clock::{Clock, DefaultClock};
use governor::{Quota, RateLimiter};
use std::num::NonZeroU32;

fn demo_direct_and_not_until() {
    let quota = Quota::per_second(NonZeroU32::new(2).unwrap())
        .allow_burst(NonZeroU32::new(3).unwrap());
    let limiter = RateLimiter::direct(quota);
    let clock = DefaultClock::default();

    for req in 1..=5 {
        match limiter.check() {
            Ok(()) => println!("[direct] request #{req}: allowed"),
            Err(not_until) => {
                let wait = not_until.wait_time_from(clock.now());
                println!(
                    "[direct] request #{req}: rate limited (retry in {:?})",
                    wait
                );
            }
        }
    }
}
{% endhighlight %}

## 2. หักโควต้าแบบเป็นชุดด้วย `check_n`

บางงานไม่ได้มีน้ำหนักเท่ากัน `1` request = `1` token เช่น API ส่งอีเมลแบบ batch หรือ Token-based LLM Gateway ที่คิดโควต้าตามจำนวนรายการ เราสามารถใช้ `limiter.check_n(n)` เพื่อหักหลาย cell พร้อมกันได้

ข้อควรสังเกตของ `check_n` คือค่าคืนกลับจะเป็น **`Result<Result<(), NotUntil>, InsufficientCapacity>`** แบบซ้อนกัน:

- `Ok(Ok(()))` — ผ่านและหัก `n` cells สำเร็จ
- `Ok(Err(not_until))` — โควต้าขณะนี้ไม่พอ ต้องรอตาม `not_until`
- `Err(InsufficientCapacity)` — ค่า `n` ที่ขอมีขนาดใหญ่กว่า max burst ของ Quota ซึ่งไม่มีวันผ่านได้

{% highlight rust %}
fn demo_check_n_batch() {
    // โควต้า 10 tokens/วินาที และ burst สูงสุด 10 tokens
    let quota = Quota::per_second(NonZeroU32::new(10).unwrap());
    let limiter = RateLimiter::direct(quota);

    // งานเบาใช้ 3 tokens -> ผ่าน (Ok(Ok(())))
    assert!(matches!(
        limiter.check_n(NonZeroU32::new(3).unwrap()),
        Ok(Ok(()))
    ));
    // งานหนักใช้ 5 tokens -> ผ่าน (เหลือ burst 2)
    assert!(matches!(
        limiter.check_n(NonZeroU32::new(5).unwrap()),
        Ok(Ok(()))
    ));
    // งานที่ขอ 4 tokens -> เกินโควต้าที่เหลือ (2 < 4) -> Ok(Err(NotUntil))
    assert!(matches!(
        limiter.check_n(NonZeroU32::new(4).unwrap()),
        Ok(Err(_))
    ));
    // งานที่ขอ 11 tokens -> มากกว่า max burst (10) ไม่มีวันผ่าน -> Err(InsufficientCapacity)
    assert!(limiter.check_n(NonZeroU32::new(11).unwrap()).is_err());
    println!("[check_n] batch quota enforcement verified");
}
{% endhighlight %}

## 3. Keyed Rate Limiter (แยกโควต้าตาม IP / Tenant) และการจัดการ Memory

หากต้องการจำกัดอัตราแยกตามผู้ใช้แต่ละราย (เช่น `IpAddr`, `UserId` หรือ API Key) ให้ใช้ `RateLimiter::keyed(quota)` ซึ่งเบื้องหลังใช้ `DashMap` เก็บ state แยกตาม key แบบ concurrent

แต่ในระบบที่รันต่อเนื่องยาวนาน key อย่าง IP Address ของ client อาจเพิ่มขึ้นเรื่อย ๆ จนกินหน่วยความจำ `Governor` จึงมีเมธอด `retain_recent()` และ `shrink_to_fit()` สำหรับล้าง key ที่โควต้ากลับสู่สถานะว่างแล้ว (สามารถนำไปตั้ง background cleanup job เป็นระยะได้):

{% highlight rust %}
use std::net::IpAddr;

fn demo_keyed_limiter() {
    let quota = Quota::per_minute(NonZeroU32::new(2).unwrap());
    let limiter = RateLimiter::keyed(quota);

    let ip_a: IpAddr = "192.0.2.10".parse().unwrap();
    let ip_b: IpAddr = "198.51.100.20".parse().unwrap();

    // IP A ยิง 3 ครั้ง -> 2 ครั้งแรกผ่าน ครั้งที่ 3 โดนจำกัด
    assert!(limiter.check_key(&ip_a).is_ok());
    assert!(limiter.check_key(&ip_a).is_ok());
    assert!(limiter.check_key(&ip_a).is_err());

    // IP B มีโควต้าแยกของตัวเอง -> ยังผ่านได้
    assert!(limiter.check_key(&ip_b).is_ok());

    // เคลียร์ state ของ key ที่หมดอายุ/ไม่ได้ใช้งานแล้ว
    limiter.retain_recent();
    limiter.shrink_to_fit();
    println!("[keyed] active keys after cleanup: {}", limiter.len());
}
{% endhighlight %}

## 4. ดึงข้อมูล Quota คงเหลือด้วย `StateInformationMiddleware`

โดยค่าเริ่มต้น `RateLimiter` ใช้ `NoOpMiddleware` เพื่อลด overhead ให้ต่ำที่สุด (คืนแค่ `Ok(())`) แต่ถ้าต้องการสร้าง HTTP Response Header อย่าง `X-RateLimit-Limit` และ `X-RateLimit-Remaining` สามารถต่อ `.with_middleware::<StateInformationMiddleware>()` เพื่อรับ `StateSnapshot` กลับมาอ่าน `remaining_burst_capacity()` ได้ทันที:

{% highlight rust %}
use governor::middleware::StateInformationMiddleware;

fn demo_state_information_middleware() {
    let quota = Quota::per_second(NonZeroU32::new(5).unwrap())
        .allow_burst(NonZeroU32::new(3).unwrap());
    let limiter = RateLimiter::direct(quota)
        .with_middleware::<StateInformationMiddleware>();

    for req in 1..=4 {
        match limiter.check() {
            Ok(snapshot) => {
                println!(
                    "[middleware] request #{req}: allowed, remaining_burst={}",
                    snapshot.remaining_burst_capacity()
                );
            }
            Err(not_until) => {
                println!(
                    "[middleware] request #{req}: limited, max_burst={}",
                    not_until.quota().burst_size()
                );
            }
        }
    }
}
{% endhighlight %}

## 5. Async Rate Limiting และป้องกัน Thundering Herd ด้วย `Jitter`

สำหรับฝั่ง Client หรือ Worker ที่ไม่ได้ต้องการ reject ทันทีเมื่อเกินโควต้า แต่อยาก **รอคิวจนกว่าจะมี slot ว่าง** ในงาน async สามารถเรียก `.until_ready().await` หรือ `.until_key_ready(&key).await` ได้เลย

และเพื่อไม่ให้หลาย task ที่ถูกปลุกพร้อมกันวิ่งชนรอบถัดไปเป็นคลื่นเดียวกัน (Thundering Herd) แนะนำให้ใช้ `until_ready_with_jitter(Jitter::up_to(...))` เพื่อสุ่มกระจายเวลารอให้เหลื่อมกันเล็กน้อย:

{% highlight rust %}
use governor::Jitter;
use std::sync::Arc;
use std::time::Duration;

async fn demo_async_and_jitter() {
    let quota = Quota::per_second(NonZeroU32::new(20).unwrap())
        .allow_burst(NonZeroU32::new(2).unwrap());
    let limiter = Arc::new(RateLimiter::direct(quota));
    let jitter = Jitter::up_to(Duration::from_millis(15));

    let mut handles = Vec::new();
    for worker_id in 1..=4 {
        let limiter = Arc::clone(&limiter);
        handles.push(tokio::spawn(async move {
            limiter.until_ready_with_jitter(jitter).await;
            println!("[async] worker #{worker_id} acquired slot");
        }));
    }

    for h in handles {
        h.await.expect("worker panicked");
    }
}
{% endhighlight %}

เมื่อนำทุกตัวอย่างมารวมใน `main()` และรันด้วย `cargo run` จะได้ผลลัพธ์ดังนี้:

{% highlight text %}
[direct] request #1: allowed
[direct] request #2: allowed
[direct] request #3: allowed
[direct] request #4: rate limited (retry in 499.958424ms)
[direct] request #5: rate limited (retry in 499.954507ms)
[check_n] batch quota enforcement verified
[keyed] active keys after cleanup: 2
[middleware] request #1: allowed, remaining_burst=2
[middleware] request #2: allowed, remaining_burst=1
[middleware] request #3: allowed, remaining_burst=0
[middleware] request #4: limited, max_burst=3
[async] worker #1 acquired slot
[async] worker #3 acquired slot
[async] worker #4 acquired slot
[async] worker #2 acquired slot
{% endhighlight %}

## 6. เขียน Unit Test แบบ Deterministic ด้วย `FakeRelativeClock`

การทดสอบ Rate Limiter ด้วย `std::thread::sleep` มักทำให้ test ช้าและ flaky บน CI เครื่องที่โหลดหนัก `Governor` แก้จุดนี้ด้วยการเปิดให้สลับ `Clock` เป็น `FakeRelativeClock` แล้วใช้ `clock.advance(...)` เพื่อเลื่อนเวลาจำลองได้ทันทีภายในไม่กี่ไมโครวินาที:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;
    use governor::clock::FakeRelativeClock;
    use governor::middleware::NoOpMiddleware;
    use governor::state::keyed::DefaultKeyedStateStore;

    #[test]
    fn test_gcra_with_fake_clock() {
        let clock = FakeRelativeClock::default();
        // 1 request ต่อวินาที, burst = 2
        let quota = Quota::per_second(NonZeroU32::new(1).unwrap())
            .allow_burst(NonZeroU32::new(2).unwrap());
        let limiter = RateLimiter::direct_with_clock(quota, clock.clone());

        assert!(limiter.check().is_ok());
        assert!(limiter.check().is_ok());
        assert!(limiter.check().is_err());

        // เลื่อนเวลาไป 1 วินาที -> ได้คืน 1 slot
        clock.advance(Duration::from_secs(1));
        assert!(limiter.check().is_ok());
        assert!(limiter.check().is_err());
    }

    #[test]
    fn test_keyed_isolation_and_cleanup() {
        let clock = FakeRelativeClock::default();
        let quota = Quota::per_second(NonZeroU32::new(1).unwrap());
        let limiter: RateLimiter<_, _, _, NoOpMiddleware<_>> = RateLimiter::new(
            quota,
            DefaultKeyedStateStore::<&str>::default(),
            clock.clone(),
        );

        assert!(limiter.check_key(&"tenant-a").is_ok());
        assert!(limiter.check_key(&"tenant-a").is_err());
        assert!(limiter.check_key(&"tenant-b").is_ok());
        assert_eq!(limiter.len(), 2);

        // หลังผ่านช่วงเวลาที่ state หมดอายุ retain_recent() จะเก็บกวาด key เก่าออก
        clock.advance(Duration::from_secs(2));
        limiter.retain_recent();
        limiter.shrink_to_fit();
        assert_eq!(limiter.len(), 0);
    }
}
{% endhighlight %}

ผลการรัน `cargo test`:

{% highlight text %}
running 2 tests
test tests::test_gcra_with_fake_clock ... ok
test tests::test_keyed_isolation_and_cleanup ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
{% endhighlight %}

## ข้อควรระวังก่อนนำไปใช้งานจริง

- **In-Process เท่านั้น (Single Node)**: `Governor` เก็บสถานะใน RAM ของ process เดียว จึงเหมาะกับ single instance, client-side throttling หรือ per-pod protection หากต้องการ Distributed Rate Limit ร่วมกันหลาย instance ต้องใช้ Store ภายนอกอย่าง Redis ควบคู่กัน
- **อย่าลืม Cleanup สำหรับ Keyed Limiter**: หากใช้ Key ที่มี cardinality สูง (เช่น IP หรือ Session ID) ควรมี task เรียก `retain_recent()` และ `shrink_to_fit()` เป็นระยะเพื่อไม่ให้ `DashMap` โตไม่จำกัด
- **ใช้งานกับ Web Framework ได้ทันที**: หากใช้กับ Axum, Tonic, Hyper หรือ Actix-web สามารถเลือกใช้ ecosystem ที่ต่อยอดจาก `governor` โดยตรง เช่น `tower_governor` หรือ `actix-governor` เพื่อเป็น HTTP Middleware พร้อมส่ง `429 Too Many Requests` และ `Retry-After` ได้ทันที

## สรุป

`Governor` (`boinkor-net/governor`) เป็นตัวเลือกอันดับต้น ๆ สำหรับการทำ Rate Limiting ใน Rust ด้วยความเรียบง่ายของ GCRA ที่ไม่ต้องพึ่ง background thread, ความเร็วระดับ Lock-Free `AtomicU64`, API ที่ครอบคลุมตั้งแต่ `check_n`, `keyed`, `StateInformationMiddleware`, `until_ready_with_jitter` ไปจนถึง `FakeRelativeClock` ที่ช่วยให้เขียน test ได้รวดเร็วและไม่ flaky
