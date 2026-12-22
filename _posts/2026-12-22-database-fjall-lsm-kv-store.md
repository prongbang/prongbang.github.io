---
layout: post
title: "[Database] จัดเก็บข้อมูล Embedded Key-Value แบบ LSM-Tree ความเร็วสูงด้วย Fjall (Pure Rust)"
short_description: "แนะนำ fjall-rs/fjall 3.1.13 ฐานข้อมูล Embedded Key-Value แบบ LSM-Tree ที่เขียนด้วย Pure Safe Rust 100% รองรับ Keyspaces, Atomic WriteBatch, MVCC Snapshots, Optimistic SSI Transactions, BlobDB Key-Value Separation และ FIFO Compaction"
date: 2026-12-22 11:20:00 +0700
categories: [database]
tags: [database, rust]
cover_image: /assets/images/database/4.png
author: "Devไปวันๆ"
---

เวลาที่เราพัฒนา CLI, Daemon, Local Cache, Time-Series Buffer หรือ Backend Service ด้วย Rust แล้วต้องการฝังฐานข้อมูล Key-Value ไว้ในโปรเซสเดียว (Embedded Storage) ชื่อแรก ๆ ที่หลายคนนึกถึงมักจะเป็น **RocksDB** หรือ **SQLite** แต่ RocksDB ต้องพึ่ง C++ compiler (`clang` / CMake) ทำให้ cross-compile ลำบากและมีโอกาสเจอปัญหาฝั่ง FFI ส่วนฝั่ง Pure Rust ที่นิยมกันอย่าง `redb` ก็ใช้โครงสร้าง Copy-on-Write B+ Tree ซึ่งเหมาะกับงานที่เน้นอ่าน แต่ถ้าเป็น workload ที่ **เขียนหนัก (Write-heavy)** อย่างการเก็บ Event Log, Queue หรือ Metric Stream ตัวเลือกแบบ **LSM-Tree** จะตอบโจทย์กว่า

**`Fjall`** (`fjall-rs/fjall`) เป็น Embedded Key-Value Storage Engine แบบ **Log-Structured Merge-tree (LSM-Tree)** ที่เขียนด้วย **100% Safe Rust** (ประกาศ `#![deny(unsafe_code)]` ในระดับ crate) ออกแบบให้มี API เรียบง่ายคล้าย `BTreeMap` ของ Rust พร้อมฟีเจอร์ระดับ Production ครบครัน ทั้ง Keyspaces, Atomic WriteBatch, MVCC Snapshots, Optimistic Serializable Transactions, การแยกเก็บ Blob ขนาดใหญ่ (BlobDB) และ Background Compaction อัตโนมัติ

Repository: [github.com/fjall-rs/fjall](https://github.com/fjall-rs/fjall) | Crate: [crates.io/crates/fjall](https://crates.io/crates/fjall)

## Fjall คืออะไร และจุดเด่นที่ควรรู้

`Fjall` พัฒนาบน storage primitive ชื่อ `lsm-tree` ที่ทีมผู้สร้างแยกออกมาดูแลอย่างเป็นระบบ เพื่อให้ได้ทั้งความเร็วในการเขียนแบบ Append-only และความปลอดภัยระดับภาษา Rust โดยมีจุดเด่นสำคัญดังนี้:

- **100% Safe & Stable Rust**: ไม่มี `unsafe` code ในตัว `fjall` และไม่ต้องพึ่ง C/C++ library ภายนอก จึง cross-compile ไปยัง Linux, macOS หรือ ARM64 ได้ง่ายมาก
- **สถาปัตยกรรม LSM-Tree + LZ4 Compression**: รับการเขียนลง MemTable และ Write-Ahead Log (WAL) ก่อน flush เป็น Sorted String Tables (SSTables) แบบเรียงลำดับ พร้อมบีบอัดข้อมูลด้วย `LZ4` เป็นค่าเริ่มต้นและมี Bloom Filter ช่วยเร่งความเร็ว Point Lookup
- **Keyspaces (Column Families)**: แยกชุดข้อมูลออกเป็นหลาย `Keyspace` (เช่น `orders`, `events`, `sessions`) โดยแต่ละ Keyspace มี LSM-Tree ของตัวเอง แต่ยังแชร์ Journal กลางและทำ Atomic Batch ข้าม Keyspace ได้
- **Prefix, Range และ Reverse Iteration (`DoubleEndedIterator`)**: ค้นหาข้อมูลแบบเรียงลำดับตาม lexicographical order ได้ทั้งไปข้างหน้าและย้อนกลับด้วย `.rev()` ผ่าน `Guard` ที่อ่านเฉพาะ Key หรือ Value ตามต้องการได้
- **MVCC Snapshots & Transactions**: รองรับ `db.snapshot()` เพื่ออ่านข้อมูลย้อนเวลาแบบสม่ำเสมอ รวมถึง `OptimisticTxDatabase` (Serializable Snapshot Isolation — SSI) และ `SingleWriterTxDatabase` สำหรับงานที่ต้องการ ACID Transaction
- **BlobDB Key-Value Separation & Custom Compaction**: แยก Value ขนาดใหญ่ (เช่น payload หรือไฟล์ขนาดเกิน 1 KiB) ออกไปเก็บใน value log เพื่อลด Write Amplification ระหว่าง Compaction และเลือกใช้ `Fifo` compaction สำหรับ log ที่มี TTL หรือจำกัดขนาดดิสก์ได้

## เปรียบเทียบ Fjall (LSM-Tree) vs redb (CoW B+ Tree)

เนื่องจากในบล็อกนี้เราเคยพูดถึง `redb` ไปแล้ว หลายคนอาจสงสัยว่าควรเลือกตัวไหนดี คำตอบขึ้นอยู่กับลักษณะ Workload เป็นหลัก:

| หัวข้อ | Fjall (`fjall`) | redb (`redb`) |
| --- | --- | --- |
| **โครงสร้างจัดเก็บ** | **LSM-Tree** (MemTable + WAL + SSTables) | **Copy-on-Write B+ Tree** |
| **จุดแข็งด้าน Workload** | **Write-heavy**, Append/Log/Stream, Large Blobs | **Read-heavy**, Point Lookup และ Zero-Copy Read |
| **การแยกข้อมูล** | แยกเป็น `Keyspace` (แต่ละตัวปรับ Compaction/BlobDB แยกได้) | แยกเป็น `TableDefinition<K, V>` แบบ Strongly-Typed |
| **Transaction Model** | เลือกได้ทั้ง `Database` (Batch + Snapshot), `OptimisticTxDatabase` (SSI) และ `SingleWriterTxDatabase` | ACID WriteTransaction (Single Writer) + Concurrent Readers |
| **ค่าขนาดไฟล์และการบีบอัด** | มี **LZ4 Block Compression** และ **BlobDB** ในตัว | ไม่มี block compression ในตัว |

## ติดตั้งและเตรียมโปรเจค Rust

ตัวอย่างโค้ดและชุดทดสอบทั้งหมดในบทความนี้ทดสอบจริงกับ **Rust `1.93.1`** และ **`fjall v3.1.13`** ร่วมกับ `serde`, `serde_json` และ `tempfile`

สร้างโปรเจคใหม่และเพิ่ม dependency ด้วย `cargo`:

{% highlight shell %}
cargo new fjall_demo && cd fjall_demo
cargo add fjall@3.1.13
cargo add serde --features derive
cargo add serde_json tempfile
{% endhighlight %}

ไฟล์ `Cargo.toml` จะมี dependency ดังนี้:

{% highlight toml %}
[package]
name = "fjall_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
fjall = "3.1.13"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
tempfile = "3.27"
{% endhighlight %}

## 1. การใช้งานพื้นฐาน: `Database`, `Keyspace`, `WriteBatch` และ `Snapshot`

ใน `fjall v3` ตัวจัดการฐานข้อมูลหลักคือ `Database::builder(path).open()?` และเปิดพื้นที่จัดเก็บย่อยผ่าน `db.keyspace(name, KeyspaceCreateOptions::default)` (สังเกตว่าพารามิเตอร์ที่ 2 รับเป็นฟังก์ชัน/closure เช่น `KeyspaceCreateOptions::default` เพื่อให้ `fjall` เรียกสร้างค่า config เฉพาะเมื่อเปิด keyspace ใหม่)

ตัวอย่างนี้จำลองระบบออเดอร์ที่มี `orders` และ `events` แยกคนละ keyspace แล้วอัปเดตสถานะพร้อมบันทึก event แบบ Atomic ด้วย `db.batch()` ก่อนถ่ายภาพ `Snapshot` เพื่ออ่านค่าที่สม่ำเสมอแม้มีการเขียนใหม่เข้ามา:

{% highlight rust %}
use fjall::{Database, KeyspaceCreateOptions, PersistMode, Readable};
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize, PartialEq, Eq)]
struct Order {
    id: String,
    customer: String,
    total_thb: u64,
    status: String,
}

fn demo_basic_and_batch(dir: &std::path::Path) -> fjall::Result<()> {
    let db = Database::builder(dir).open()?;

    let orders = db.keyspace("orders", KeyspaceCreateOptions::default)?;
    let events = db.keyspace("events", KeyspaceCreateOptions::default)?;

    // 1. เขียนและอ่านข้อมูลพื้นฐาน (CRUD)
    let order = Order {
        id: "ord-001".to_string(),
        customer: "alice".to_string(),
        total_thb: 1_500,
        status: "pending".to_string(),
    };
    orders.insert("order:ord-001", serde_json::to_vec(&order).unwrap())?;

    if let Some(raw) = orders.get("order:ord-001")? {
        let loaded: Order = serde_json::from_slice(&raw).unwrap();
        println!("Loaded order: {loaded:?}");
    }

    // 2. เขียนข้าม Keyspace แบบ Atomic ด้วย WriteBatch
    let mut batch = db.batch();
    let paid = Order {
        status: "paid".to_string(),
        ..order
    };
    batch.insert(&orders, "order:ord-001", serde_json::to_vec(&paid).unwrap());
    batch.insert(
        &orders,
        "order:ord-002",
        serde_json::to_vec(&Order {
            id: "ord-002".to_string(),
            customer: "bob".to_string(),
            total_thb: 890,
            status: "paid".to_string(),
        })
        .unwrap(),
    );
    batch.insert(&events, "evt:2026-12-22:001", "order:ord-001:paid");
    batch.insert(&events, "evt:2026-12-22:002", "order:ord-002:paid");
    batch.commit()?;

    // 3. MVCC Snapshot: อ่านข้อมูล ณ จุดเวลาที่ต้องการอย่างสม่ำเสมอ
    let snapshot = db.snapshot();
    orders.insert("order:ord-003", b"draft-order")?;

    let snap_count = snapshot.prefix(&orders, "order:").count();
    let live_count = orders.prefix("order:").count();
    println!("Snapshot orders={snap_count}, Live orders={live_count}");

    // 4. ค้นหาตาม Prefix แบบย้อนกลับด้วย DoubleEndedIterator (.rev())
    for guard in events.prefix("evt:2026-12-22:").rev() {
        let (k, v) = guard.into_inner()?;
        println!(
            "Event {} => {}",
            String::from_utf8_lossy(&k),
            String::from_utf8_lossy(&v)
        );
    }

    // สั่ง fsync Journal ลง Disk เพื่อความทนทานระดับสูงสุด
    db.persist(PersistMode::SyncAll)?;
    Ok(())
}
{% endhighlight %}

ข้อสังเกตสำคัญใน `fjall v3`:
- Iterator จาก `.prefix(...)`, `.range(...)` และ `.iter()` จะคืนค่าเป็น **`Guard`** (ไม่ใช่ `(Key, Value)` ตรง ๆ) เราสามารถเรียก `guard.key()` เพื่ออ่านเฉพาะ Key หรือ `guard.into_inner()` เพื่อดึง `(UserKey, UserValue)` รวมถึง `guard.into_inner_if(predicate)` เพื่อข้ามการโหลด Value จาก BlobDB หาก Key ไม่ตรงเงื่อนไข
- การคิวรีผ่าน `Snapshot` ต้องนำเข้า trait **`fjall::Readable`** (`use fjall::Readable;`) จึงจะเรียก `snapshot.get(&keyspace, key)` หรือ `snapshot.prefix(&keyspace, prefix)` ได้

## 2. Transaction แบบ Optimistic SSI ด้วย `OptimisticTxDatabase`

หากแอปพลิเคชันมี logic แบบ **Read-Modify-Write** (เช่น หักยอดเงินในกระเป๋า หรืออัปเดตตัวนับพร้อมกันหลาย thread) และต้องการป้องกัน Lost Update อัตโนมัติ `fjall` มี **`OptimisticTxDatabase`** ที่ใช้กลไก **Serializable Snapshot Isolation (SSI)**

เมื่อ 2 transaction อ่าน key เดียวกันและพยายามแก้ไขพร้อมกัน ตัวแรกที่ `commit()` จะผ่าน ส่วนตัวที่สองจะได้รับ `Err(Conflict)` เพื่อให้แอปพลิเคชัน retry ใหม่อย่างปลอดภัย:

{% highlight rust %}
use fjall::{KeyspaceCreateOptions, OptimisticTxDatabase, Readable};

fn demo_optimistic_tx(dir: &std::path::Path) -> fjall::Result<()> {
    let db = OptimisticTxDatabase::builder(dir).open()?;
    let wallets = db.keyspace("wallets", KeyspaceCreateOptions::default)?;
    wallets.insert("wallet:alice", 1_000u64.to_be_bytes())?;

    // เปิด 2 transaction พร้อมกันโดยอ่าน key เดียวกัน
    let mut tx1 = db.write_tx()?;
    let mut tx2 = db.write_tx()?;

    let bal1 = u64::from_be_bytes(
        tx1.get(&wallets, "wallet:alice")?
            .unwrap()
            .as_ref()
            .try_into()
            .unwrap(),
    );
    let bal2 = u64::from_be_bytes(
        tx2.get(&wallets, "wallet:alice")?
            .unwrap()
            .as_ref()
            .try_into()
            .unwrap(),
    );

    tx1.insert(&wallets, "wallet:alice", (bal1 - 200).to_be_bytes());
    tx2.insert(&wallets, "wallet:alice", (bal2 - 300).to_be_bytes());

    // tx1 commit สำเร็จ, ส่วน tx2 จะตรวจพบ conflict
    assert!(tx1.commit()?.is_ok());
    assert!(tx2.commit()?.is_err());

    let final_bytes = wallets.get("wallet:alice")?.unwrap();
    let final_bal = u64::from_be_bytes(final_bytes.as_ref().try_into().unwrap());
    println!("Final Alice balance: {final_bal} THB");
    Ok(())
}
{% endhighlight %}

> ทิป: สำหรับ key ที่เป็นตัวเลขและต้องการทำ range query ตามลำดับเลข แนะนำให้แปลงเป็น **Big-Endian Bytes** (`.to_be_bytes()`) เสมอ เพื่อให้การเรียงแบบ lexicographical ตรงกับลำดับค่าตัวเลขจริง

## 3. แยกเก็บข้อมูลขนาดใหญ่ด้วย BlobDB และตั้งค่า FIFO Compaction

จุดเด่นอีกอย่างของ `fjall` คือปรับแต่งพฤติกรรมแยกตาม `Keyspace` ได้อิสระ:

1. **Key-Value Separation (`with_kv_separation`)**: เมื่อเก็บข้อมูลขนาดใหญ่ (เช่น JSON payload, embedding vector หรือไฟล์แนบ) การเก็บปนกับ Key ใน SSTable จะทำให้ตอน Compaction ต้องก๊อปปี้ข้อมูลขนาดใหญ่ซ้ำไปมา เราสามารถกำหนด `separation_threshold` (หน่วยเป็น bytes) เพื่อแยก Value ที่ใหญ่กว่าเกณฑ์ไปเก็บใน BlobDB value log แทน
2. **FIFO Compaction (`Fifo::new(max_size, ttl_seconds)`)**: เหมาะกับ Keyspace ที่เก็บ Audit Log, Cache หรือ Time-series ที่ต้องการจำกัดขนาดพื้นที่ดิสก์และล้างข้อมูลเก่าตามเวลา TTL โดยอัตโนมัติ

{% highlight rust %}
use fjall::{compaction::Fifo, Database, KeyspaceCreateOptions, KvSeparationOptions};
use std::sync::Arc;

fn demo_blob_and_fifo(dir: &std::path::Path) -> fjall::Result<()> {
    let db = Database::builder(dir).open()?;

    // แยก Value ที่ขนาด >= 1 KiB ไปเก็บใน BlobDB value log
    let blobs = db.keyspace("payloads", || {
        KeyspaceCreateOptions::default().with_kv_separation(Some(
            KvSeparationOptions::default().separation_threshold(1_024),
        ))
    })?;

    // ใช้ FIFO compaction จำกัดขนาดรวม 64 MiB และตั้ง TTL 3,600 วินาที
    let logs = db.keyspace("audit_logs", || {
        KeyspaceCreateOptions::default()
            .compaction_strategy(Arc::new(Fifo::new(64 * 1024 * 1024, Some(3_600))))
    })?;

    let big_payload = vec![b'x'; 4_096];
    blobs.insert("blob:report-1", &big_payload)?;
    logs.insert("log:0001", "service started")?;

    println!(
        "Blob size={} bytes, Log exists={}",
        blobs.get("blob:report-1")?.unwrap().len(),
        logs.contains_key("log:0001")?
    );
    Ok(())
}
{% endhighlight %}

## 4. เขียน Automated Test ยืนยันการทำงาน

เราสามารถเขียน Unit Test บน `tempfile::tempdir()` เพื่อทดสอบทั้ง Snapshot Isolation, การเกิด Conflict พร้อม Retry ใน `OptimisticTxDatabase`, Reverse Range Scan และ BlobDB ได้ทันที:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_basic_batch_and_snapshot_isolation() -> fjall::Result<()> {
        let dir = tempfile::tempdir()?;
        let db = Database::builder(dir.path()).open()?;
        let orders = db.keyspace("orders", KeyspaceCreateOptions::default)?;
        let events = db.keyspace("events", KeyspaceCreateOptions::default)?;

        let mut batch = db.batch();
        batch.insert(&orders, "order:001", "pending");
        batch.insert(&events, "evt:001", "created");
        batch.commit()?;

        let snap = db.snapshot();

        orders.insert("order:001", "paid")?;
        orders.insert("order:002", "pending")?;

        // Snapshot ยังคงเห็นข้อมูลก่อนการแก้ไขล่าสุด
        assert_eq!(snap.get(&orders, "order:001")?.as_deref(), Some(b"pending".as_slice()));
        assert!(!snap.contains_key(&orders, "order:002")?);
        assert_eq!(snap.prefix(&orders, "order:").count(), 1);

        // Keyspace หลักเห็นข้อมูลล่าสุดครบทั้ง 2 รายการ
        assert_eq!(orders.get("order:001")?.as_deref(), Some(b"paid".as_slice()));
        assert_eq!(orders.prefix("order:").count(), 2);

        // ทดสอบ Range Scan แบบย้อนกลับ
        let rev_keys: Vec<String> = orders
            .range("order:001"..="order:999")
            .rev()
            .map(|g| String::from_utf8_lossy(&g.key().unwrap()).into_owned())
            .collect();
        assert_eq!(rev_keys, vec!["order:002", "order:001"]);

        Ok(())
    }

    #[test]
    fn test_optimistic_transaction_conflict_and_retry() -> fjall::Result<()> {
        let dir = tempfile::tempdir()?;
        let db = OptimisticTxDatabase::builder(dir.path()).open()?;
        let wallets = db.keyspace("wallets", KeyspaceCreateOptions::default)?;
        wallets.insert("acc:1", 500u64.to_be_bytes())?;

        let mut tx1 = db.write_tx()?;
        let mut tx2 = db.write_tx()?;

        let v1 = u64::from_be_bytes(
            tx1.get(&wallets, "acc:1")?.unwrap().as_ref().try_into().unwrap(),
        );
        let v2 = u64::from_be_bytes(
            tx2.get(&wallets, "acc:1")?.unwrap().as_ref().try_into().unwrap(),
        );

        tx1.insert(&wallets, "acc:1", (v1 + 100).to_be_bytes());
        tx2.insert(&wallets, "acc:1", (v2 + 250).to_be_bytes());

        assert!(tx1.commit()?.is_ok());
        assert!(tx2.commit()?.is_err());

        // Retry tx2 บนสถานะล่าสุดหลัง tx1 commit แล้ว
        let mut tx2_retry = db.write_tx()?;
        let latest = u64::from_be_bytes(
            tx2_retry.get(&wallets, "acc:1")?.unwrap().as_ref().try_into().unwrap(),
        );
        tx2_retry.insert(&wallets, "acc:1", (latest + 250).to_be_bytes());
        assert!(tx2_retry.commit()?.is_ok());

        let final_val = u64::from_be_bytes(
            wallets.get("acc:1")?.unwrap().as_ref().try_into().unwrap(),
        );
        assert_eq!(final_val, 850);
        Ok(())
    }

    #[test]
    fn test_kv_separation_and_fifo_compaction() -> fjall::Result<()> {
        let dir = tempfile::tempdir()?;
        let db = Database::builder(dir.path()).open()?;

        let blobs = db.keyspace("blobs", || {
            KeyspaceCreateOptions::default().with_kv_separation(Some(
                KvSeparationOptions::default().separation_threshold(512),
            ))
        })?;
        let logs = db.keyspace("logs", || {
            KeyspaceCreateOptions::default()
                .compaction_strategy(Arc::new(Fifo::new(1024 * 1024, Some(60))))
        })?;

        let payload = vec![42u8; 2048];
        blobs.insert("item:big", &payload)?;
        logs.insert("log:1", "ok")?;

        assert_eq!(blobs.get("item:big")?.as_deref(), Some(payload.as_slice()));
        assert_eq!(logs.get("log:1")?.as_deref(), Some(b"ok".as_slice()));
        db.persist(PersistMode::SyncAll)?;
        Ok(())
    }
}
{% endhighlight %}

รันทดสอบจริงด้วย `cargo test` และ `cargo run`:

{% highlight shell %}
cargo test && cargo run
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
running 3 tests
test tests::test_optimistic_transaction_conflict_and_retry ... ok
test tests::test_basic_batch_and_snapshot_isolation ... ok
test tests::test_kv_separation_and_fifo_compaction ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.40s

Loaded order: Order { id: "ord-001", customer: "alice", total_thb: 1500, status: "pending" }
Snapshot orders=2, Live orders=3
Event evt:2026-12-22:002 => order:ord-002:paid
Event evt:2026-12-22:001 => order:ord-001:paid
Final Alice balance: 800 THB
Blob size=4096 bytes, Log exists=true
{% endhighlight %}

## สรุป

`Fjall` เป็น Embedded Key-Value Storage Engine ที่เข้ามาเติมเต็มช่องว่างของระบบนิเวศ Rust ได้อย่างลงตัวสำหรับงานที่ต้องการ **LSM-Tree ประสิทธิภาพสูง** โดยไม่ต้องแบก C++ dependency อย่าง RocksDB ด้วยสถาปัตยกรรมที่แบ่งเป็น `Keyspace`, รองรับ `WriteBatch` ข้าม keyspace แบบ atomic, `Snapshot` แบบ MVCC, `OptimisticTxDatabase` และฟีเจอร์ระดับองค์กรอย่าง `LZ4` compression, `BlobDB` และ `FIFO` compaction ทำให้เหมาะมากสำหรับใช้เป็น local storage ใน service, message queue, cache engine หรือ edge database ในภาษา Rust
