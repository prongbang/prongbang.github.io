---
layout: post
title: "[Rust] ทำ In-Memory Cache แบบ Concurrent และกัน Cache Stampede ด้วย Moka"
short_description: "แนะนำ moka-rs/moka ไลบรารี In-Memory Cache ประสิทธิภาพสูงสำหรับ Rust ที่ได้แรงบันดาลใจจาก Java Caffeine รองรับทั้ง sync::Cache และ future::Cache, TinyLFU + LRU, Weigher จำกัดขนาด, TTL/TTI, Per-Entry Expiry และป้องกัน Thundering Herd ด้วย try_get_with"
date: 2026-12-19 19:15:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/12.png
author: "Devไปวันๆ"
---

เวลาสร้าง Backend API, Proxy หรือ Service ที่รับ request พร้อมกันจำนวนมากใน Rust การเก็บข้อมูลที่เรียกใช้ซ้ำบ่อย ๆ ไว้ใน RAM (In-Memory Cache) ช่วยลดภาระของฐานข้อมูลและลด latency ลงได้มหาศาล แต่ถ้าเขียน `Mutex<HashMap<K, V>>` ขึ้นมาเอง เราก็มักจะติดปัญหาเรื่อง lock contention, หน่วยความจำบวมไม่มีเพดาน, การจัดการหมดอายุ (TTL/TTI) และการเกิด **Cache Stampede (Thundering Herd)** เมื่อหลาย request วิ่งเข้ามาพร้อมกันตอน cache miss

`Moka` (`moka-rs/moka`) เป็นไลบรารี In-Memory Cache แบบ Concurrent ที่รวดเร็วและครบเครื่องสำหรับ Rust โดยได้รับแรงบันดาลใจจากไลบรารี Caffeine ยอดนิยมในฝั่ง Java ออกแบบมาให้ทำงานได้ทั้งแบบ multi-threaded (`sync`) และ asynchronous (`future`) พร้อมกลไกคัดเลือกและขับไล่ข้อมูลที่ให้ hit ratio สูงใกล้เคียงอุดมคติ

Repository: [github.com/moka-rs/moka](https://github.com/moka-rs/moka)

## Moka คืออะไร และมีจุดเด่นอะไรบ้าง

`Moka` ไม่ได้เป็นแค่ HashMap ที่มี TTL แต่เป็น cache engine ที่ออกแบบมาเพื่อ workload จริงระดับ production โดยมีจุดเด่นหลักดังนี้:

- **Thread-Safe & Async-Ready**: มีทั้ง `moka::sync::Cache` (และ `sync::SegmentedCache`) สำหรับงาน multi-threaded และ `moka::future::Cache` สำหรับงาน async ร่วมกับ Tokio หรือ async runtime อื่น ๆ
- **TinyLFU Admission + LRU Eviction**: ใช้ Frequency Sketch แบบ TinyLFU กรองข้อมูลก่อนรับเข้า และใช้ LRU คัดข้อมูลเก่าออก ทำให้ hit ratio สูงกว่าการใช้ LRU ล้วนเมื่อมี traffic แบบ scan หรือ long-tail
- **จำกัดขนาดได้ทั้งจำนวน Entry และน้ำหนัก (`weigher`)**: กำหนดเพดานด้วย `max_capacity` เป็นจำนวนรายการ หรือใส่ `weigher` เพื่อคุมหน่วยความจำรวมเป็น byte ได้แม่นยำ
- **Expiration ครบทุกรูปแบบ**: รองรับทั้ง **TTL** (`time_to_live` — หมดอายุตามเวลาสร้าง/อัปเดต), **TTI** (`time_to_idle` — หมดอายุเมื่อไม่มีคนอ่าน/เขียนตามเวลาที่กำหนด) และ **Per-Entry Variable Expiration** ผ่าน trait `Expiry`
- **ป้องกัน Cache Stampede (Request Coalescing)**: เมธอด `get_with` และ `try_get_with` จะรวมคำขอที่เข้ามาพร้อมกันสำหรับ key เดียวกันให้รันตัวโหลด (loader) เพียงครั้งเดียว
- **Eviction Listener**: แจ้งเตือน callback พร้อม `RemovalCause` (`Expired`, `Explicit`, `Replaced`, `Size`) เมื่อรายการถูกลบออกจาก cache

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงบน Rust `1.93.1` กับ `moka v0.12.16` (เปิด feature `sync` และ `future`) ร่วมกับ `tokio v1.54.2`

ข้อควรสังเกตสำคัญของ `moka` เวอร์ชัน `0.12.x` คือโมดูล `moka::sync` และ `moka::future` ถูกควบคุมด้วย feature flag จึงต้องระบุทั้ง `sync` และ `future` หากต้องการใช้ทั้งสองแบบในโปรเจคเดียวกัน:

{% highlight shell %}
cargo new moka_demo && cd moka_demo
cargo add moka --features sync,future
cargo add tokio --features full
{% endhighlight %}

ไฟล์ `Cargo.toml` ที่ได้:

{% highlight toml %}
[package]
name = "moka_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
moka = { version = "0.12.16", features = ["future", "sync"] }
tokio = { version = "1.54.2", features = ["full"] }
{% endhighlight %}

## การใช้งานพื้นฐานด้วย sync::Cache

สำหรับงาน synchronous หรือการแชร์ cache ข้าม OS threads สามารถสร้าง `moka::sync::Cache` ผ่าน `Cache::builder()` ได้ทันที โดย `Cache` ใน Moka ใช้ `Arc` ภายในอยู่แล้ว การเรียก `.clone()` จึงเป็นการแชร์ cache ชุดเดียวกันด้วยต้นทุนต่ำ (ไม่ต้องครอบด้วย `Arc<Cache<...>>` ซ้ำอีกชั้น)

{% highlight rust %}
use moka::sync::Cache as SyncCache;
use std::time::Duration;

fn demo_sync_cache() {
    let cache: SyncCache<String, String> = SyncCache::builder()
        .max_capacity(10_000)
        .time_to_live(Duration::from_secs(300)) // หมดอายุหลังสร้าง/อัปเดต 5 นาที
        .time_to_idle(Duration::from_secs(60))  // หมดอายุถ้าไม่มีการอ่าน/เขียน 1 นาที
        .build();

    cache.insert("user:101".to_string(), "Alice".to_string());
    if let Some(name) = cache.get("user:101") {
        println!("[sync] hit user:101 => {name}");
    }

    cache.invalidate("user:101");
    assert!(cache.get("user:101").is_none());
}
{% endhighlight %}

## จำกัดขนาดด้วย Weigher และติดตามการลบด้วย Eviction Listener

บางครั้งการจำกัดด้วยจำนวน entry อาจไม่พอ เช่น cache ที่เก็บ payload ขนาดไม่เท่ากัน (บาง key 100 bytes บาง key 50 KB) เราสามารถกำหนด `.weigher(...)` เพื่อคำนวณน้ำหนักของแต่ละ entry และให้ `max_capacity(100)` คุมเพดานรวมเป็น bytes พร้อมผูก `.eviction_listener(...)` เพื่อดูสาเหตุของการลบได้:

{% highlight rust %}
use moka::notification::RemovalCause;
use moka::sync::Cache as SyncCache;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;

fn demo_weigher_and_listener() {
    let evicted = Arc::new(AtomicUsize::new(0));
    let evicted_clone = Arc::clone(&evicted);

    // จำกัดความจุรวมเป็น 100 bytes แทนการนับจำนวน entry
    let cache: SyncCache<String, Vec<u8>> = SyncCache::builder()
        .max_capacity(100)
        .weigher(|key: &String, value: &Vec<u8>| -> u32 {
            (key.len() + value.len()).try_into().unwrap_or(u32::MAX)
        })
        .eviction_listener(move |key, _value, cause| {
            if cause == RemovalCause::Size {
                evicted_clone.fetch_add(1, Ordering::SeqCst);
            }
            println!("[evict] key={key}, cause={cause:?}");
        })
        .build();

    cache.insert("a".to_string(), vec![1u8; 60]); // weight = 61
    cache.insert("b".to_string(), vec![2u8; 60]); // weight = 61 -> เกิน 100

    // Moka ทำการบำรุงรักษา cache แบบ deferred จึงเรียก run_pending_tasks() เมื่อต้องการประมวลผลทันที
    cache.run_pending_tasks();
    println!(
        "[weigher] weighted_size={}, evicted_for_size={}",
        cache.weighted_size(),
        evicted.load(Ordering::SeqCst)
    );
}
{% endhighlight %}

ข้อควรรู้คือ `Moka` ออกแบบการอัปเดตนโยบาย eviction แบบ deferred เพื่อลด lock contention ระหว่างอ่าน/เขียน ดังนั้นในงานทดสอบหรือตอนต้องการอ่านค่า `weighted_size()` / `entry_count()` ให้ตรงเป๊ะทันทีหลัง insert ควรเรียก `cache.run_pending_tasks()` ก่อน

## ป้องกัน Cache Stampede ด้วย future::Cache และ try_get_with

เมื่อ key ยอดนิยมหมดอายุพร้อมกับที่มี async request วิ่งเข้ามา 10 งานพร้อมกัน ถ้าใช้รูปแบบ `get()` แล้วค่อย `insert()` ธรรมดา ทั้ง 10 งานจะเห็น cache miss และยิง query ไปถล่ม Database พร้อมกันทั้งหมด

`moka::future::Cache` แก้ปัญหานี้ด้วยเมธอด `try_get_with(key, future)` ซึ่งจะทำ **Request Coalescing** ให้โดยอัตโนมัติ:

- Task แรกที่เข้ามาจะรัน async loader ส่วนอีก 9 task ที่รอ key เดียวกันจะรอผลจากตัวโหลดนั้นร่วมกัน
- หาก loader คืนค่า `Ok(value)` ระบบจะเก็บลง cache และส่งผลให้ทุก task
- หาก loader คืนค่า `Err(err)` ระบบจะ **ไม่เก็บ error ลง cache** และส่ง error (ห่อด้วย `Arc<E>`) กลับไปยัง caller เพื่อให้งานถัดไปลองใหม่ได้

{% highlight rust %}
use moka::future::Cache as AsyncCache;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::time::Duration;

async fn fetch_user_profile(user_id: u64, db_calls: &AtomicUsize) -> Result<String, &'static str> {
    db_calls.fetch_add(1, Ordering::SeqCst);
    tokio::time::sleep(Duration::from_millis(30)).await;
    if user_id == 0 {
        return Err("invalid user id");
    }
    Ok(format!("Profile#{user_id}"))
}

async fn demo_async_coalescing() {
    let cache: AsyncCache<u64, String> = AsyncCache::builder()
        .max_capacity(1_000)
        .time_to_live(Duration::from_secs(60))
        .build();

    let db_calls = Arc::new(AtomicUsize::new(0));
    let mut handles = Vec::new();

    // ยิง 10 task พร้อมกันสำหรับ key เดียวกัน -> Moka รวมคำขอให้โหลดจาก DB แค่ 1 ครั้ง
    for _ in 0..10 {
        let cache = cache.clone();
        let db_calls = Arc::clone(&db_calls);
        handles.push(tokio::spawn(async move {
            cache
                .try_get_with(42, fetch_user_profile(42, &db_calls))
                .await
        }));
    }

    for h in handles {
        let res = h.await.expect("task panicked").expect("load failed");
        assert_eq!(res, "Profile#42");
    }

    println!(
        "[async] 10 concurrent requests => db_calls={}",
        db_calls.load(Ordering::SeqCst)
    );
}
{% endhighlight %}

## กำหนดอายุหมดอายุแยกตามแต่ละ Entry ด้วย Trait Expiry

หากต้องการให้แต่ละรายการใน cache เดียวกันมีอายุต่างกัน (เช่น session ชั่วคราว 50ms กับ session ระยะยาว 10 วินาที หรืออายุตามค่า `max-age` ของ HTTP response) สามารถ implement trait `moka::Expiry<K, V>` แล้วส่งเข้า `.expire_after(...)` ได้:

{% highlight rust %}
use moka::Expiry;
use std::time::{Duration, Instant};

#[derive(Clone, Debug, PartialEq)]
struct SessionValue {
    user_id: String,
    ttl: Duration,
}

struct SessionExpiry;

impl Expiry<String, SessionValue> for SessionExpiry {
    fn expire_after_create(
        &self,
        _key: &String,
        value: &SessionValue,
        _created_at: Instant,
    ) -> Option<Duration> {
        Some(value.ttl)
    }

    fn expire_after_read(
        &self,
        _key: &String,
        _value: &SessionValue,
        _read_at: Instant,
        current_duration: Option<Duration>,
        _last_modified_at: Instant,
    ) -> Option<Duration> {
        current_duration
    }

    fn expire_after_update(
        &self,
        _key: &String,
        value: &SessionValue,
        _updated_at: Instant,
        _duration_until_expiry: Option<Duration>,
    ) -> Option<Duration> {
        Some(value.ttl)
    }
}
{% endhighlight %}

เมื่อนำทั้งหมดมารวมใน `main()` และรันด้วย `cargo run`:

{% highlight rust %}
#[tokio::main]
async fn main() {
    demo_sync_cache();
    demo_weigher_and_listener();
    demo_async_coalescing().await;

    let session_cache: SyncCache<String, SessionValue> = SyncCache::builder()
        .max_capacity(1_000)
        .expire_after(SessionExpiry)
        .build();

    session_cache.insert(
        "sess:short".to_string(),
        SessionValue {
            user_id: "u1".to_string(),
            ttl: Duration::from_millis(50),
        },
    );
    session_cache.insert(
        "sess:long".to_string(),
        SessionValue {
            user_id: "u2".to_string(),
            ttl: Duration::from_secs(10),
        },
    );
    println!(
        "[expiry] short={:?}, long={:?}",
        session_cache.get("sess:short").is_some(),
        session_cache.get("sess:long").is_some()
    );
}
{% endhighlight %}

ผลลัพธ์ที่ได้จาก `cargo run`:

{% highlight text %}
[sync] hit user:101 => Alice
[evict] key=b, cause=Size
[weigher] weighted_size=61, evicted_for_size=1
[async] 10 concurrent requests => db_calls=1
[expiry] short=true, long=true
{% endhighlight %}

สังเกตว่าเมื่อมี 10 concurrent requests วิ่งเข้ามาพร้อมกันสำหรับ key `42` ฟังก์ชัน `fetch_user_profile` ถูกเรียกจริงเพียงแค่ `1` ครั้งเท่านั้น และเมื่อใส่ `"b"` ที่ทำให้น้ำหนักเกิน 100 bytes ระบบ eviction listener รายงาน `cause=Size` พร้อมควบคุม `weighted_size` ให้ไม่เกินเพดานทันที

## เขียน Unit Test ยืนยันพฤติกรรม Cache

เราสามารถทดสอบทั้ง TTL, Weigher, Per-Entry Expiry และ Request Coalescing + Error Recovery ของ `try_get_with` ได้ครบด้วย `cargo test`:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_sync_cache_ttl_and_invalidate() {
        let cache: SyncCache<String, String> = SyncCache::builder()
            .max_capacity(100)
            .time_to_live(Duration::from_millis(60))
            .build();

        cache.insert("token".to_string(), "abc123".to_string());
        assert_eq!(cache.get("token"), Some("abc123".to_string()));

        std::thread::sleep(Duration::from_millis(90));
        assert_eq!(cache.get("token"), None);
    }

    #[test]
    fn test_weigher_bounds_total_size() {
        let cache: SyncCache<String, Vec<u8>> = SyncCache::builder()
            .max_capacity(100)
            .weigher(|k: &String, v: &Vec<u8>| -> u32 {
                (k.len() + v.len()).try_into().unwrap_or(u32::MAX)
            })
            .build();

        cache.insert("k1".to_string(), vec![0u8; 60]);
        cache.insert("k2".to_string(), vec![0u8; 60]);
        cache.run_pending_tasks();

        assert!(cache.weighted_size() <= 100);
        assert_eq!(cache.entry_count(), 1);
    }

    #[test]
    fn test_per_entry_expiry() {
        let cache: SyncCache<String, SessionValue> = SyncCache::builder()
            .max_capacity(100)
            .expire_after(SessionExpiry)
            .build();

        cache.insert(
            "short".to_string(),
            SessionValue {
                user_id: "u1".to_string(),
                ttl: Duration::from_millis(50),
            },
        );
        cache.insert(
            "long".to_string(),
            SessionValue {
                user_id: "u2".to_string(),
                ttl: Duration::from_secs(5),
            },
        );

        std::thread::sleep(Duration::from_millis(80));
        assert!(cache.get("short").is_none());
        assert!(cache.get("long").is_some());
    }

    #[tokio::test]
    async fn test_async_try_get_with_coalescing_and_error() {
        let cache: AsyncCache<u64, String> = AsyncCache::builder().max_capacity(100).build();
        let calls = Arc::new(AtomicUsize::new(0));

        // 1. ทดสอบ thundering herd: 8 concurrent tasks โหลด key เดียวกัน แต่ฟังก์ชันถูกเรียกแค่ 1 ครั้ง
        let mut tasks = Vec::new();
        for _ in 0..8 {
            let c = cache.clone();
            let cnt = Arc::clone(&calls);
            tasks.push(tokio::spawn(async move {
                c.try_get_with(7, fetch_user_profile(7, &cnt)).await
            }));
        }
        for t in tasks {
            assert_eq!(t.await.unwrap().unwrap(), "Profile#7");
        }
        assert_eq!(calls.load(Ordering::SeqCst), 1);

        // 2. ทดสอบกรณีโหลดพลาด (Err): Moka จะไม่ cache error ทำให้รอบถัดไปลองใหม่ได้
        let err = cache.try_get_with(0, fetch_user_profile(0, &calls)).await;
        assert!(err.is_err());
        assert_eq!(calls.load(Ordering::SeqCst), 2);

        let err_retry = cache.try_get_with(0, fetch_user_profile(0, &calls)).await;
        assert!(err_retry.is_err());
        assert_eq!(calls.load(Ordering::SeqCst), 3);
    }
}
{% endhighlight %}

ผลการรัน `cargo test`:

{% highlight text %}
running 4 tests
test tests::test_weigher_bounds_total_size ... ok
test tests::test_per_entry_expiry ... ok
test tests::test_sync_cache_ttl_and_invalidate ... ok
test tests::test_async_try_get_with_coalescing_and_error ... ok

test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.10s
{% endhighlight %}

## ข้อควรระวังก่อนนำไปใช้งานจริง

- **เลือกใช้ `future::Cache` กับงาน Async เสมอ**: อย่าใช้ `sync::Cache` แล้วเรียก `.get_with(...)` ที่ทำงานแบบ blocking ภายใน Tokio async task เพราะจะขวาง executor thread ให้ใช้ `moka::future::Cache` แทน
- **หลีกเลี่ยง Value ขนาดใหญ่ที่ Clone แพง**: ทุกครั้งที่ `get(&key)` คืนค่า Moka จะทำการ `.clone()` ค่าออกมา จึงควรห่อ struct ขนาดใหญ่ด้วย `Arc<T>` ก่อนเก็บเป็น Value ใน cache (`Cache<K, Arc<MyData>>`)
- **ใช้ `invalidate_entries_if` อย่างระมัดระวัง**: การลบแบบ predicate ทำงานแบบ scan และอาจมี overhead หากขนาด cache ใหญ่มาก ควรออกแบบ key ให้ลบตรงตัวด้วย `invalidate(&key)` หรือพึ่ง TTL/TTI เป็นหลัก
- **Single-Threaded หรือ Minimal Footprint**: หากไม่ต้องการ concurrency ข้าม thread หรืออยากลด binary size สามารถดูโปรเจคพี่น้อง `mini-moka` (`moka-rs/mini-moka`) จากผู้พัฒนาเดียวกันได้

## สรุป

`Moka` (`moka-rs/moka`) เป็นตัวเลือกมาตรฐานสำหรับทำ In-Memory Cache ใน Rust ที่ครบเครื่องทั้งประสิทธิภาพและความปลอดภัยของข้อมูล ได้ทั้ง TinyLFU + LRU ที่ให้ hit ratio สูง, การคุมขนาดด้วย `weigher`, การกำหนดอายุแบบยืดหยุ่นด้วย TTL/TTI/`Expiry` และจุดแข็งสำคัญอย่าง `try_get_with` ที่ช่วยป้องกันปัญหา Cache Stampede ในระบบที่มี concurrency สูงได้ทันทีโดยไม่ต้องเขียน lock management เอง
