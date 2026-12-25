---
layout: post
title: "[Database] ทำ Hybrid Cache ทั้ง RAM และ Disk ในตัวเดียวด้วย Foyer (Pure Rust)"
short_description: "แนะนำ foyer-rs/foyer 0.22.6 ไลบรารี Hybrid In-Memory & Disk Cache ประสิทธิภาพสูงสำหรับ Rust รองรับ S3-FIFO, SIEVE, TinyLFU, BlockEngine + LZ4/Zstd Compression, WriteOnEviction, ป้องกัน Cache Stampede ด้วย get_or_fetch และการกู้คืนข้อมูลจาก Disk หลัง Restart"
date: 2026-12-25 09:05:00 +0700
categories: [database]
tags: [database, rust]
cover_image: /assets/images/database/6.png
author: "Devไปวันๆ"
---

เวลาที่เราสร้างระบบที่อ่านข้อมูลซ้ำบ่อย ๆ ด้วย Rust เช่น API Gateway, Feature Store, Query Result Cache หรือ Object/Metadata Cache เรามักใช้ In-Memory Cache อย่าง `Moka` เพื่อเก็บข้อมูลไว้ใน RAM แต่ปัญหาที่ตามมาเมื่อข้อมูลมีขนาดใหญ่ขึ้นคือ **RAM มีราคาแพงและมีจำกัด** พอข้อมูลถูก Evict ออกจาก RAM ก็ต้องยิงกลับไปโหลดจาก Database หรือ Object Storage (เช่น S3) ใหม่ทั้งหมดทุกครั้ง รวมถึงเมื่อ Service รีสตาร์ท Cache ใน RAM ก็หายเกลี้ยงทำให้เกิด Cold Start

**`Foyer`** (`foyer-rs/foyer`) เป็นไลบรารี **Hybrid In-Memory & Disk Cache** ประสิทธิภาพสูงที่เขียนด้วยภาษา Rust (Apache-2.0 License) โดยได้แรงบันดาลใจจาก CacheLib ของ Meta และ Caffeine ของ Java ออกแบบมาให้ใช้งานทั้ง RAM และ NVMe/SSD Disk ร่วมกันเป็น Cache แบบ 2 ชั้นอัตโนมัติ (Tiered Caching) ปัจจุบันถูกนำไปใช้จริงในระบบระดับ Production อย่าง **RisingWave** และ **SlateDB**

Repository: [github.com/foyer-rs/foyer](https://github.com/foyer-rs/foyer) | Crate: [crates.io/crates/foyer](https://crates.io/crates/foyer)

## Foyer คืออะไร และมีจุดเด่นอะไรบ้าง

`Foyer` ไม่ได้เป็นเพียง Key-Value Store หรือ HashMap ใน RAM ทั่วไป แต่เป็น Hybrid Cache Engine ที่ออกแบบสถาปัตยกรรมแยกเป็น 2 ส่วนทำงานประสานกัน (`foyer-memory` + `foyer-storage`):

- **Hybrid 2-Tier Cache (`HybridCache`)**: รวม In-Memory Cache และ Disk Cache ไว้ภายใต้ API เดียว เมื่อข้อมูลถูกขับออกจาก RAM ตามนโยบาย `HybridCachePolicy::WriteOnEviction` (หรือเขียนลงดิสก์ทันทีด้วย `WriteOnInsertion`) ระบบจะย้ายข้อมูลลงดิสก์ให้อัตโนมัติ และดึงกลับมาใช้งานได้ต่อทันทีเมื่อมีการเรียก `get()`
- **อัลกอริทึม Eviction ยุคใหม่แบบ Plug-and-Play**: เลือกเปลี่ยนอัลกอริทึมฝั่ง In-Memory ได้ตามลักษณะ Traffic ทั้ง **`S3-FIFO`** (`S3FifoConfig`), **`SIEVE`** (`SieveConfig`), **w-TinyLFU**, **LFU**, **LRU** และ **FIFO** พร้อม Sharding ลด Lock Contention
- **ป้องกัน Cache Stampede ด้วย `get_or_fetch()`**: เมื่อมีหลาย Concurrent Task ร้องขอ Key เดียวกันพร้อมกันตอน Cache Miss ตัว `Foyer` จะทำ **Request Coalescing** ให้ยิงไปโหลดจากต้นทางจริงเพียง 1 ครั้งแล้วแชร์ผลลัพธ์ให้ทุก Caller
- **Disk Storage Engine พร้อมการบีบอัด (`BlockEngineConfig` + `LZ4`/`Zstd`)**: จัดการพื้นที่บนดิสก์แบบ Block-based ไม่ต้องผ่าน Filesystem overhead ต่อไฟล์จำนวนมหาศาล รองรับการบีบอัด `Compression::Lz4` / `Compression::Zstd` และการกู้คืนข้อมูลหลังเปิดโปรแกรมใหม่ (`RecoverMode::Quiet` / `Strict`)
- **ใช้ RAM อย่างเดียวก็ได้ (`Cache`) หรือใช้คู่กับ Disk ก็ได้**: ถ้าต้องการเฉพาะ In-Memory Cache ก็ใช้ `CacheBuilder` ตรง ๆ และถ้าเปิดใช้ Disk Tier สามารถสลับ I/O Engine ได้ทั้ง `PsyncIoEngineConfig` (ข้ามแพลตฟอร์ม macOS/Linux) และ `UringIoEngineConfig` (io_uring บน Linux)

## เปรียบเทียบ Foyer vs Moka vs Fjall

เนื่องจากในบล็อกนี้เราเคยแนะนำทั้ง `Moka` และ `Fjall` ไปแล้ว ตารางนี้จะช่วยให้เลือกเครื่องมือได้ตรงกับงานมากขึ้น:

| หัวข้อ | Foyer (`foyer`) | Moka (`moka`) | Fjall (`fjall`) |
| --- | --- | --- | --- |
| **บทบาทหลัก** | **Hybrid Cache (RAM + Disk)** | In-Memory Concurrent Cache | Embedded KV Database (LSM-Tree) |
| **ความจุรวม** | ขยายข้าม RAM ไปยัง Disk/NVMe ได้ | จำกัดเฉพาะขนาด RAM | เก็บถาวรบน Disk เป็นหลัก |
| **Eviction Algorithms** | **S3-FIFO, SIEVE**, TinyLFU, LRU, LFU, FIFO | TinyLFU + LRU | ไม่ใช่ Cache (เก็บข้อมูลถาวรจนกว่าจะลบ) |
| **การป้องกัน Stampede** | มีในตัว (`get_or_fetch`) | มีในตัว (`get_with` / `try_get_with`) | ไม่มี (ต้องจัดการเอง) |
| **Disk Compression & Recovery** | มี (`LZ4` / `Zstd`, Block Engine) | ไม่มี Disk Tier | มี (`LZ4`, WAL + SSTables + MVCC) |

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Rust `1.100.1`** (Edition `2024`), **`foyer = "0.22.6"`** (เปิด feature `"serde"` เพื่อให้ `Serialize`/`Deserialize` struct ใช้เป็น `StorageValue` ได้ทันที), **`serde = "1.0.230"`**, **`tokio = "1.55.0"`**, **`anyhow = "1.0"`** และ **`tempfile = "3.27.0"`**

สร้างโปรเจคใหม่และตั้งค่า `Cargo.toml`:

{% highlight shell %}
mkdir foyer_demo && cd foyer_demo
cargo init --name foyer_demo
{% endhighlight %}

แก้ไขไฟล์ `Cargo.toml`:

{% highlight toml %}
[package]
name = "foyer_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0"
foyer = { version = "0.22.6", features = ["serde"] }
serde = { version = "1.0", features = ["derive"] }
tempfile = "3.27"
tokio = { version = "1.55", features = ["macros", "rt-multi-thread", "sync", "time"] }
{% endhighlight %}

## 1. ออกแบบโครงสร้างข้อมูลและสร้าง HybridCache

เมื่อเปิดใช้งาน feature `"serde"` ของ `foyer` ตัว Struct ใดก็ตามที่ derive `Serialize, Deserialize` จะ implement `foyer::Code` ให้โดยอัตโนมัติ (ใช้ `bincode` เป็นตัว encode/decode เมื่อเขียนลง Disk Tier)

ในฟังก์ชัน `open_hybrid_cache` ด้านล่าง เราจะตั้งค่า `HybridCache` ดังนี้:

1. **In-Memory Tier**: กำหนดขนาดหน่วยความจำ แบ่ง 4 shards ใช้ **`S3FifoConfig::default()`** และกำหนด **`with_weighter(...)`** เพื่อคำนวณน้ำหนักจริงตามขนาดของ Key + Struct แทนการนับแค่จำนวน Entry
2. **Policy**: ใช้ **`HybridCachePolicy::WriteOnEviction`** เพื่อให้ Entry ใหม่ถูกเขียนลง RAM อย่างรวดเร็ว และจะเขียนลง Disk เฉพาะตอนถูกขับออกจาก RAM หรือเมื่อสั่ง `close()` พร้อม **`with_flush_on_close(true)`**
3. **Disk Tier**: สร้าง `FsDeviceBuilder` กำหนดความจุสูงสุดของไฟล์ Cache บนดิสก์ ผูกเข้ากับ **`BlockEngineConfig`** (ขนาด Block `1 MiB`) ใช้ `PsyncIoEngineConfig` และเปิดการบีบอัดด้วย **`Compression::Lz4`**

สร้างไฟล์ `src/main.rs` ส่วนแรก:

{% highlight rust %}
use std::sync::{
    Arc,
    atomic::{AtomicUsize, Ordering},
};
use std::time::Duration;

use foyer::{
    BlockEngineConfig, Cache, CacheBuilder, Compression, DeviceBuilder, FsDeviceBuilder,
    HybridCache, HybridCacheBuilder, HybridCachePolicy, PsyncIoEngineConfig, RecoverMode,
    S3FifoConfig, SieveConfig,
};
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
struct ProductRecord {
    sku: String,
    title: String,
    price_thb: u64,
}

async fn open_hybrid_cache(
    dir: &std::path::Path,
    mem_bytes: usize,
    disk_bytes: usize,
) -> anyhow::Result<HybridCache<String, ProductRecord>> {
    let device = FsDeviceBuilder::new(dir)
        .with_capacity(disk_bytes)
        .build()?;

    let engine = BlockEngineConfig::new(device)
        .with_block_size(1024 * 1024); // 1 MiB blocks

    let cache = HybridCacheBuilder::new()
        .with_name("product_catalog")
        .with_policy(HybridCachePolicy::WriteOnEviction)
        .with_flush_on_close(true)
        .memory(mem_bytes)
        .with_shards(4)
        .with_eviction_config(S3FifoConfig::default())
        .with_weighter(|k: &String, v: &ProductRecord| {
            k.len() + v.sku.len() + v.title.len() + std::mem::size_of::<ProductRecord>()
        })
        .storage()
        .with_io_engine_config(PsyncIoEngineConfig::new())
        .with_compression(Compression::Lz4)
        .with_recover_mode(RecoverMode::Quiet)
        .with_engine_config(engine)
        .build()
        .await?;

    Ok(cache)
}
{% endhighlight %}

## 2. ทดลองใช้งาน Memory-Only (`SIEVE`), Evict ลง Disk, `get_or_fetch` และ Recovery

ใน `main()` เราจะสาธิต 4 สถานการณ์จริงในโปรแกรมเดียว:

1. **Memory-only `Cache` ด้วย `SieveConfig`**: เหมาะกับ Session หรือ Config ที่ไม่ต้องลงดิสก์
2. **Evict จาก RAM ลง Disk แล้วอ่านกลับมา**: เรียก `cache.memory().evict_all()` และรอ background flusher ด้วย `cache.storage().wait().await` จากนั้นเรียก `cache.get(...)` จะเห็น `entry.source()` เป็น **`Source::Disk`**
3. **ป้องกัน Cache Stampede ด้วย `get_or_fetch()`**: สั่ง `tokio::spawn` 8 task พร้อมกันเพื่อดึง Key เดียวกันที่ยังไม่มีใน Cache ตัว Counter จะนับการโหลดจาก Backend จริงแค่ **1 ครั้ง**
4. **Persistence หลัง Restart**: เรียก `cache.close().await?` เพื่อ flush ข้อมูลที่เหลือลง Disk แล้วเปิด `open_hybrid_cache(...)` ใหม่ที่ Directory เดิม ก็ยังดึงข้อมูลกลับมาได้ครบ

เพิ่มฟังก์ชัน `main()` ใน `src/main.rs`:

{% highlight rust %}
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // 1. Memory-only cache using SIEVE eviction
    let mem_cache: Cache<u64, String> = CacheBuilder::new(100)
        .with_name("session_mem")
        .with_shards(4)
        .with_eviction_config(SieveConfig::default())
        .build();

    mem_cache.insert(1, "user:alice".to_string());
    if let Some(entry) = mem_cache.get(&1) {
        println!("[Memory SIEVE] key=1 -> {}", entry.value());
    }

    // 2. Hybrid Cache (Memory S3-FIFO + Disk BlockEngine + LZ4)
    let dir = tempfile::tempdir()?;
    let cache = open_hybrid_cache(dir.path(), 64 * 1024, 16 * 1024 * 1024).await?;

    let item = ProductRecord {
        sku: "KB-MECH-01".to_string(),
        title: "Mechanical Keyboard 75%".to_string(),
        price_thb: 3290,
    };
    cache.insert("sku:KB-MECH-01".to_string(), item);

    // Force eviction from RAM -> Disk (WriteOnEviction)
    cache.memory().evict_all();
    cache.storage().wait().await;

    // Fetch again: loads transparently from disk tier and promotes back
    if let Some(entry) = cache.get(&"sku:KB-MECH-01".to_string()).await? {
        println!(
            "[Hybrid Get after RAM evict] sku={} price={} source={:?}",
            entry.value().sku,
            entry.value().price_thb,
            entry.source()
        );
    }

    // 3. Request coalescing with get_or_fetch (anti-stampede)
    let db_calls = Arc::new(AtomicUsize::new(0));
    let mut handles = Vec::new();
    for _ in 0..8 {
        let c = cache.clone();
        let calls = db_calls.clone();
        handles.push(tokio::spawn(async move {
            c.get_or_fetch(&"sku:MOUSE-99".to_string(), || async move {
                calls.fetch_add(1, Ordering::SeqCst);
                tokio::time::sleep(Duration::from_millis(30)).await;
                Ok::<_, foyer::Error>(ProductRecord {
                    sku: "MOUSE-99".to_string(),
                    title: "Wireless Ergonomic Mouse".to_string(),
                    price_thb: 1890,
                })
            })
            .await
        }));
    }

    for h in handles {
        let res = h.await??;
        assert_eq!(res.value().sku, "MOUSE-99");
    }
    println!(
        "[Coalescing] 8 concurrent callers -> backend fetch executed {} time(s)",
        db_calls.load(Ordering::SeqCst)
    );

    // Close cleanly (flushes in-memory entries to disk)
    cache.close().await?;

    // 4. Reopen from the same directory (disk persistence recovery)
    let reopened = open_hybrid_cache(dir.path(), 64 * 1024, 16 * 1024 * 1024).await?;
    if let Some(restored) = reopened.get(&"sku:MOUSE-99".to_string()).await? {
        println!(
            "[Recovered after restart] title={} price={} source={:?}",
            restored.value().title,
            restored.value().price_thb,
            restored.source()
        );
    }
    reopened.close().await?;

    Ok(())
}
{% endhighlight %}

## 3. เขียน Unit Test ตรวจสอบการทำงาน

เพิ่มโมดูล `tests` ท้ายไฟล์ `src/main.rs` เพื่อทดสอบ 3 พฤติกรรมสำคัญ ได้แก่ การ Evict ลง Disk และ Recovery หลัง Restart, การรวม Request พร้อมกัน 12 Callers ด้วย `get_or_fetch`, และการลบ Cache ทั้งใน RAM และ Disk ด้วย `remove()`:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_hybrid_evict_to_disk_and_recover() -> anyhow::Result<()> {
        let dir = tempfile::tempdir()?;
        let cache = open_hybrid_cache(dir.path(), 32 * 1024, 16 * 1024 * 1024).await?;

        let p = ProductRecord {
            sku: "MON-4K".to_string(),
            title: "27-inch 4K IPS Monitor".to_string(),
            price_thb: 12900,
        };
        cache.insert("sku:MON-4K".to_string(), p.clone());

        // Evict RAM -> triggers WriteOnEviction to disk
        cache.memory().evict_all();
        cache.storage().wait().await;

        assert!(cache.memory().get(&"sku:MON-4K".to_string()).is_none());
        let from_disk = cache
            .get(&"sku:MON-4K".to_string())
            .await?
            .expect("must exist on disk");
        assert_eq!(from_disk.value(), &p);

        cache.close().await?;

        // Re-open and verify persisted entry survives restart
        let reopened = open_hybrid_cache(dir.path(), 32 * 1024, 16 * 1024 * 1024).await?;
        let recovered = reopened
            .get(&"sku:MON-4K".to_string())
            .await?
            .expect("must recover from disk");
        assert_eq!(recovered.value(), &p);
        reopened.close().await?;
        Ok(())
    }

    #[tokio::test]
    async fn test_get_or_fetch_coalesces_concurrent_misses() -> anyhow::Result<()> {
        let dir = tempfile::tempdir()?;
        let cache = open_hybrid_cache(dir.path(), 64 * 1024, 16 * 1024 * 1024).await?;
        let fetch_count = Arc::new(AtomicUsize::new(0));

        let mut tasks = Vec::new();
        for _ in 0..12 {
            let c = cache.clone();
            let counter = fetch_count.clone();
            tasks.push(tokio::spawn(async move {
                c.get_or_fetch(&"sku:HOT-ITEM".to_string(), || async move {
                    counter.fetch_add(1, Ordering::SeqCst);
                    tokio::time::sleep(Duration::from_millis(25)).await;
                    Ok::<_, foyer::Error>(ProductRecord {
                        sku: "HOT-ITEM".to_string(),
                        title: "USB-C Dock".to_string(),
                        price_thb: 2490,
                    })
                })
                .await
            }));
        }

        for t in tasks {
            let entry = t.await??;
            assert_eq!(entry.value().price_thb, 2490);
        }

        assert_eq!(fetch_count.load(Ordering::SeqCst), 1);
        cache.close().await?;
        Ok(())
    }

    #[tokio::test]
    async fn test_remove_invalidates_memory_and_disk() -> anyhow::Result<()> {
        let dir = tempfile::tempdir()?;
        let cache = open_hybrid_cache(dir.path(), 32 * 1024, 16 * 1024 * 1024).await?;

        cache.insert(
            "sku:DEL-1".to_string(),
            ProductRecord {
                sku: "DEL-1".to_string(),
                title: "Temporary Item".to_string(),
                price_thb: 100,
            },
        );
        cache.memory().evict_all();
        cache.storage().wait().await;

        assert!(cache.contains(&"sku:DEL-1".to_string()));
        cache.remove(&"sku:DEL-1".to_string());
        cache.storage().wait().await;

        assert!(!cache.contains(&"sku:DEL-1".to_string()));
        assert!(cache.get(&"sku:DEL-1".to_string()).await?.is_none());
        cache.close().await?;
        Ok(())
    }
}
{% endhighlight %}

รันทดสอบและรันโปรแกรมตัวอย่าง:

{% highlight shell %}
cargo test && cargo run
{% endhighlight %}

ผลลัพธ์ที่ได้จริง:

{% highlight text %}
running 3 tests
test tests::test_remove_invalidates_memory_and_disk ... ok
test tests::test_hybrid_evict_to_disk_and_recover ... ok
test tests::test_get_or_fetch_coalesces_concurrent_misses ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.04s

[Memory SIEVE] key=1 -> user:alice
[Hybrid Get after RAM evict] sku=KB-MECH-01 price=3290 source=Disk
[Coalescing] 8 concurrent callers -> backend fetch executed 1 time(s)
[Recovered after restart] title=Wireless Ergonomic Mouse price=1890 source=Disk
{% endhighlight %}

## ข้อแนะนำเมื่อนำไปใช้ใน Production

- **เลือก `HybridCachePolicy` ให้เหมาะกับ Write Pattern**: ค่าเริ่มต้น `WriteOnEviction` ช่วยให้เขียนลง RAM เร็วโดยไม่เปลือง Disk I/O สำหรับข้อมูลอายุสั้น แต่ถ้าต้องการให้ทุก Entry ถูก persist ทันทีเผื่อเครื่องดับกะทันหันให้เลือก `HybridCachePolicy::WriteOnInsertion`
- **คุม Bandwidth การเขียน Disk ด้วย Admission Picker**: บนระบบที่มี Traffic สูงมาก สามารถเพิ่ม `RatedTicketPicker` (หรือ `StorageFilter`) ใน `BlockEngineConfig` เพื่อจำกัดอัตราการเขียนต่อวินาทีไม่ให้ Disk I/O อิ่มตัวจนกระทบ workload อื่น
- **เรียก `close().await` ตอน Graceful Shutdown**: หากตั้ง `with_flush_on_close(true)` การเรียก `close().await` ก่อนจบโปรเซสจะช่วย flush ข้อมูลที่ยังค้างอยู่ใน RAM ลง Block Storage ให้พร้อมกู้คืนทันทีในรอบถัดไป
- **Linux Production ใช้ `UringIoEngineConfig` ได้**: ตัวอย่างนี้ใช้ `PsyncIoEngineConfig` เพื่อรันได้ทั้ง macOS และ Linux แต่หาก deploy บน Linux kernel ใหม่ ๆ สามารถสลับไปใช้ `io_uring` เพื่อประสิทธิภาพ I/O สูงสุด

## สรุป

`Foyer` (`github.com/foyer-rs/foyer`) เป็นไลบรารี Hybrid Cache ที่ช่วยยกระดับระบบ Caching ใน Rust ให้ก้าวข้ามข้อจำกัดของ RAM เพียงอย่างเดียว ด้วยอัลกอริทึมยุคใหม่อย่าง **S3-FIFO** และ **SIEVE**, การป้องกัน Cache Stampede ด้วย **`get_or_fetch`**, และ **Block Storage Engine** ที่บีบอัดด้วย LZ4/Zstd พร้อมกู้คืนข้อมูลข้ามการรีสตาร์ทได้ครบใน Crate เดียวครับ
