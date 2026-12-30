---
layout: post
title: "[Database] เจาะลึก Turso Database (Rust SQLite): สถาปัตยกรรม MVCC, BEGIN CONCURRENT, Async I/O และ Encryption"
short_description: "เจาะลึก Turso (tursodatabase/turso v0.8.4) Clean-Room SQLite Rewrite ด้วย Rust: ทลายคอขวด Single-Writer ด้วย MVCC (BEGIN CONCURRENT), สถาปัตยกรรม 3-Tier Storage & Async I/O (io_uring), การเข้ารหัสระดับ Page ด้วย AEAD (AEGIS-256), Pitfall ของ DropBehavior เมื่อเกิด Write-Write Conflict และความเข้ากันได้กับไฟล์ SQLite มาตรฐาน"
date: 2026-12-30 09:10:00 +0700
categories: [database]
tags: [database, rust, sqlite, turso, mvcc, architecture, encryption]
cover_image: /assets/images/database/7.webp
author: "Devไปวันๆ"
---

เวลาออกแบบระบบ Embedded Database หรือ Local-First Service ด้วย SQLite ปัญหาคลาสสิกที่ทุกทีมต้องชนเมื่อ Traffic เพิ่มขึ้นไม่ใช่เรื่องความเร็วในการอ่าน แต่คือ **Single-Writer Bottleneck**: ต่อให้เปิด **WAL Mode** (`PRAGMA journal_mode = WAL`) แล้ว SQLite แบบดั้งเดิมก็ยังอนุญาตให้มี Writer ได้เพียง **1 Transaction ต่อ 1 เวลา** เท่านั้น ถ้ามีหลาย Async Task หรือ Worker Thread พยายามเขียนข้อมูลพร้อมกัน ก็จะเกิดการต่อคิวรอ Lock หรือเด้ง `SQLITE_BUSY` ทันที

**Turso Database** (`tursodatabase/turso`, เดิมมีชื่อโค้ดเนมว่า **Limbo**, MIT License) คือโปรเจกต์ **เขียน SQLite ขึ้นมาใหม่ทั้งหมดด้วยภาษา Rust (Clean-Room Rewrite)** โดยยังคงความเข้ากันได้กับรูปแบบไฟล์ SQLite, SQL Dialect และ C API แต่เปลี่ยนโครงสร้างภายในให้เป็น **Async-First**, รองรับ **Multi-Version Concurrency Control (MVCC)** สำหรับการเขียนแบบขนานผ่าน `BEGIN CONCURRENT`, รองรับ **Linux `io_uring`**, **Change Data Capture (CDC)** และ **Page-Level AEAD Encryption** ในตัวโดยไม่ต้องพึ่ง C Extension ภายนอก

Repository: [github.com/tursodatabase/turso](https://github.com/tursodatabase/turso) | Docs: [docs.turso.tech](https://docs.turso.tech) | Crate: [crates.io/crates/turso](https://crates.io/crates/turso)

---

## 1. ทำไมต้องแยก `libSQL` ออกจาก `Turso Database` (Rust)

หลายคนมักสับสนระหว่าง `libsql` กับ `turso` เพราะมาจากทีมเดียวกัน แต่สถาปัตยกรรมต่างกันอย่างสิ้นเชิง:

| มิติเปรียบเทียบ | SQLite มาตรฐาน (C) | libSQL (`tursodatabase/libsql`) | Turso Database (`tursodatabase/turso v0.8.4`) |
| --- | --- | --- | --- |
| **ฐานโค้ด** | C (Legacy synchronous I/O) | Fork จาก SQLite (C + Rust extensions) | **Clean-room rewrite ด้วย Rust 100%** |
| **Concurrency Model** | Single-writer lock (แม้ใน WAL mode) | Single-writer (เน้น Replication/Remote) | **MVCC (`PRAGMA journal_mode = 'mvcc'`) + `BEGIN CONCURRENT`** |
| **ระดับการตรวจ Conflict** | Lock ทั้ง Database ระหว่างเขียน | Lock ทั้ง Database ระหว่างเขียน | **Row-Level Conflict Detection** (Disjoint rows เขียนพร้อมกันได้) |
| **I/O Architecture** | Blocking POSIX syscalls | Blocking POSIX + HTTP/Sync wrapper | **Async-First Engine** (`tokio` / `io_uring` บน Linux) |
| **Encryption at Rest** | ต้องซื้อ SEE หรือใช้ SQLCipher (3rd-party) | รองรับผ่าน Extension/Config | **Native AEAD** (`aegis256`, `aes256gcm`) ระดับ 4 KiB page |
| **ความพร้อมใช้งาน** | Mature ระดับอุตสาหกรรม | Production-ready (ใช้ใน Turso Cloud) | พัฒนาเร็ว (Active Beta/v0.8.x — ควรเทส Workload ก่อนใช้จริง) |

> **ข้อควรจำในการเลือกใช้**: หากต้องการความเสถียรสูงสุดสำหรับ Production วันนี้และใช้งานร่วมกับ Turso Cloud แบบเต็มรูปแบบ ให้ใช้ `libsql` แต่หากต้องการ **Multi-Writer MVCC ในระดับ Embedded Process**, Async-native Rust core หรือศึกษา Database Engine ยุคใหม่ `tursodatabase/turso` คือตัวหลักที่ทีมกำลังพัฒนา

---

## 2. สถาปัตยกรรมภายใน: 3-Tier Storage, MVCC และ Row-Level Conflict

Turso แยกโครงสร้างการจัดเก็บข้อมูลออกเป็น **3 ชั้น (3-Tier Storage Hierarchy)** เพื่อแก้คอขวดการล็อกหน้าดิสก์แบบเดิม:

1. **In-Memory MVCC Index (ชั้นบนสุด)**: Transaction ที่เปิดด้วย `BEGIN CONCURRENT` จะอ่านและเขียน Version ของ Row ลงใน MVCC Index บนหน่วยความจำพร้อมสร้าง Logical Log โดยไม่ต้องถือ Exclusive Lock ขวาง Writer รายอื่น
2. **In-Memory Page Cache (ชั้นกลาง)**: ทำหน้าที่ Buffer ข้อมูล Page ที่ดึงขึ้นมาจาก Disk
3. **Persistent Storage (ชั้นล่างสุด)**: ประกอบด้วย **WAL (Write-Ahead Log)** และไฟล์ฐานข้อมูลรูปแบบมาตรฐาน SQLite (`SQLite format 3\0`)

### หลักการทำงานของ `BEGIN CONCURRENT` และ Conflict Detection

- **Non-overlapping Writes**: ถ้า Task A แก้ไขแถว `id = 10` และ Task B แก้ไขแถว `id = 20` พร้อมกัน ทั้งคู่ทำงานขนานและ Commit สำเร็จได้โดยไม่บล็อกกัน (ต่างจากแนวคิด Page-level locking ที่อาจชนกันถ้า Row 10 กับ 20 บังเอิญอยู่ B-tree page เดียวกัน)
- **Write-Write Conflict**: ถ้า Task A และ Task B แก้ไข Row เดียวกันพร้อมกัน Engine จะตรวจจับ Conflict (ทั้งในจังหวะ Execute เมื่อเจอบรรทัดที่ถูกแก้ค้างอยู่ หรือตอน Commit เมื่อ Snapshot เปลี่ยน) แล้วคืน Error ให้ฝั่งที่ชนทำ **Rollback + Retry**

---

## 3. เตรียมโปรเจกต์ Rust และข้อควรระวังในการ Build (`turso v0.8.4`)

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Rust `1.100.1`**, **`turso = "0.8.4"`**, **`tokio = "1.55.1"`** และ **`tempfile = "3.27.0"`**

สร้างโปรเจกต์ทดสอบ:

{% highlight shell %}
mkdir turso_mvcc_demo && cd turso_mvcc_demo
cargo init --name turso_mvcc_demo
{% endhighlight %}

> **Build Pitfall บน Rust เวอร์ชันใหม่**: ใน `turso = "0.8.4"` ค่า Default Feature เปิด `"fts"` (Full-Text Search via `tantivy`) ซึ่งบน Rust `1.100.1` อาจติด Error `E0308: mismatched types` ใน `turso_core/index_method/fts/directory.rs` (`expected Global, found DynAllocator`) หากงานของคุณไม่ได้ใช้ Full-Text Search ให้ปิด Default Features และเปิดเฉพาะ `"mimalloc"` ใน `Cargo.toml`:

{% highlight toml %}
[package]
name = "turso_mvcc_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
tempfile = "3.27.0"
tokio = { version = "1.55.1", features = ["full"] }
turso = { version = "0.8.4", default-features = false, features = ["mimalloc"] }
{% endhighlight %}

---

## 4. ทดสอบจริง: Parallel Writers, Write-Write Conflict และ `DropBehavior` Pitfall

เรามาทดสอบทั้ง 4 กรณีในไฟล์ `src/main.rs` เดียวกัน:
1. **12 Concurrent Async Writers** เขียนข้อมูลคนละ Row พร้อมกันด้วย `TransactionBehavior::Concurrent`
2. **Contended Update บน Row เดียวกัน**: จงใจให้ 2 Transaction แก้ `wallets.id = 1` ซ้อนกันเพื่อดูพฤติกรรม `Write-write conflict`
3. **Page-Level AEAD Encryption (`aegis256`)**: ตรวจสอบว่าไฟล์ DB ที่เข้ารหัสไม่หลุด Header `SQLite format 3` ออกมา
4. **SQLite File Compatibility**: ตรวจสอบว่าไฟล์ DB ปกติหลัง Checkpoint สามารถเปิดอ่านด้วยคำสั่ง `sqlite3` มาตรฐานได้ทันที

### ข้อผิดพลาดที่พบบ่อยเมื่อใช้ `Transaction` คู่กับ MVCC Conflict

จากการรันจริงกับ `turso v0.8.4` พบ Pitfall สำคัญที่ควรรู้ล่วงหน้า:
- เมื่อ `tx2.execute(...)` ชน **`Error::Error("Write-write conflict")`** ตัว Engine (`turso_core`) จะยกเลิก Transaction นั้นให้อัตโนมัติ ทำให้ `tx2.is_autocommit()` กลายเป็น `true`
- หากโค้ดของคุณเรียก `tx2.rollback().await?` ต่อทันที จะเกิด Error ซ้ำว่า **`Transaction error: cannot rollback - no transaction is active`** และถ้าปล่อยให้ `tx2` หลุด Scope ไปโดยยังมี `DropBehavior::Rollback` (ค่าเริ่มต้น) ตัว `Drop` จะตั้ง `dangling_tx` บน Connection ส่งผลให้ Transaction ถัดไปบน Connection เดิมพังตามไปด้วย
- **วิธีแก้ที่ถูกต้อง**: เช็ค `if tx.is_autocommit()?` ก่อน หาก Auto-aborted ไปแล้วให้ตั้ง `tx.set_drop_behavior(DropBehavior::Ignore)` แล้ว `drop(tx)` แทนการส่ง `ROLLBACK` ซ้ำ

โค้ดเต็มใน `src/main.rs`:

{% highlight rust %}
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use tempfile::NamedTempFile;
use turso::transaction::{DropBehavior, TransactionBehavior};
use turso::{Builder, EncryptionOpts, Error, Result};

fn is_retryable(err: &Error) -> bool {
    match err {
        Error::Busy(_) | Error::BusySnapshot(_) => true,
        Error::Error(msg) => msg.to_lowercase().contains("conflict"),
        _ => false,
    }
}

/// 1) Concurrent disjoint writes with MVCC + BEGIN CONCURRENT
async fn run_disjoint_concurrent_writers() -> Result<()> {
    let tmp = NamedTempFile::new().expect("temp file");
    let db = Builder::new_local(tmp.path().to_str().unwrap())
        .build()
        .await?;

    let setup_conn = db.connect()?;
    setup_conn.pragma_update("journal_mode", "'mvcc'").await?;
    setup_conn
        .execute(
            "CREATE TABLE events (id INTEGER PRIMARY KEY, worker_id INTEGER NOT NULL, payload TEXT NOT NULL)",
            (),
        )
        .await?;

    let retries = Arc::new(AtomicUsize::new(0));
    let mut handles = Vec::new();

    for worker_id in 0..12_i64 {
        let db = db.clone();
        let retries = Arc::clone(&retries);
        handles.push(tokio::spawn(async move {
            let mut conn = db.connect()?;
            for seq in 0..5_i64 {
                let id = worker_id * 100 + seq + 1;
                loop {
                    let mut tx = conn
                        .transaction_with_behavior(TransactionBehavior::Concurrent)
                        .await?;
                    let res = tx
                        .execute(
                            "INSERT INTO events (id, worker_id, payload) VALUES (?1, ?2, ?3)",
                            (id, worker_id, format!("event-{worker_id}-{seq}")),
                        )
                        .await;
                    match res {
                        Ok(_) => match tx.commit().await {
                            Ok(()) => break,
                            Err(ref e) if is_retryable(e) => {
                                retries.fetch_add(1, Ordering::Relaxed);
                                tokio::task::yield_now().await;
                            }
                            Err(e) => return Err(e),
                        },
                        Err(ref e) if is_retryable(e) => {
                            if tx.is_autocommit()? {
                                tx.set_drop_behavior(DropBehavior::Ignore);
                                drop(tx);
                            } else {
                                let _ = tx.rollback().await;
                            }
                            retries.fetch_add(1, Ordering::Relaxed);
                            tokio::task::yield_now().await;
                        }
                        Err(e) => {
                            if tx.is_autocommit()? {
                                tx.set_drop_behavior(DropBehavior::Ignore);
                                drop(tx);
                            } else {
                                let _ = tx.rollback().await;
                            }
                            return Err(e);
                        }
                    }
                }
            }
            Ok::<_, Error>(())
        }));
    }

    for h in handles {
        h.await.expect("task join")?;
    }

    let mut rows = setup_conn.query("SELECT COUNT(*) FROM events", ()).await?;
    let count: i64 = rows.next().await?.unwrap().get(0)?;
    println!(
        "[disjoint] total rows = {count}, retries = {}",
        retries.load(Ordering::Relaxed)
    );
    assert_eq!(count, 60);
    Ok(())
}

/// 2) Contended row update: verify optimistic conflict detection & deterministic retry
async fn run_contended_ledger_updates() -> Result<()> {
    let tmp = NamedTempFile::new().expect("temp file");
    let db = Builder::new_local(tmp.path().to_str().unwrap())
        .build()
        .await?;

    let conn = db.connect()?;
    conn.pragma_update("journal_mode", "'mvcc'").await?;
    conn.execute(
        "CREATE TABLE wallets (id INTEGER PRIMARY KEY, balance INTEGER NOT NULL)",
        (),
    )
    .await?;
    conn.execute("INSERT INTO wallets (id, balance) VALUES (1, 1000)", ())
        .await?;

    let mut c1 = db.connect()?;
    let mut c2 = db.connect()?;

    let tx1 = c1
        .transaction_with_behavior(TransactionBehavior::Concurrent)
        .await?;
    let mut tx2 = c2
        .transaction_with_behavior(TransactionBehavior::Concurrent)
        .await?;

    tx1.execute("UPDATE wallets SET balance = balance - 100 WHERE id = 1", ())
        .await?;
    let tx2_exec = tx2
        .execute("UPDATE wallets SET balance = balance - 200 WHERE id = 1", ())
        .await;
    println!("[overlap] tx2 execute while tx1 uncommitted = {tx2_exec:?}");

    tx1.commit().await?;
    if tx2_exec.is_ok() {
        let second_res = tx2.commit().await;
        assert!(second_res.as_ref().is_err_and(is_retryable));
    } else {
        assert!(tx2_exec.as_ref().is_err_and(is_retryable));
        if tx2.is_autocommit()? {
            tx2.set_drop_behavior(DropBehavior::Ignore);
            drop(tx2);
        } else {
            let _ = tx2.rollback().await;
        }
    }

    let tx2_retry = c2
        .transaction_with_behavior(TransactionBehavior::Concurrent)
        .await?;
    tx2_retry
        .execute("UPDATE wallets SET balance = balance - 200 WHERE id = 1", ())
        .await?;
    tx2_retry.commit().await?;

    let mut rows = conn
        .query("SELECT balance FROM wallets WHERE id = 1", ())
        .await?;
    let balance: i64 = rows.next().await?.unwrap().get(0)?;
    println!("[overlap] final balance after retry = {balance}");
    assert_eq!(balance, 700);
    Ok(())
}

/// 3) Page-level AEAD encryption at rest (aegis256)
async fn run_encrypted_db() -> Result<()> {
    let dir = tempfile::tempdir().expect("tempdir");
    let db_path = dir.path().join("vault.db");
    let db_path_str = db_path.to_str().unwrap();

    // Production: อ่าน 64-char hex key (32 bytes) จาก KMS หรือ ENV เสมอ เช่น std::env::var("TURSO_HEX_KEY")
    let hex_key = std::env::var("TURSO_HEX_KEY")
        .unwrap_or_else(|_| "<YOUR_64_CHAR_HEX_KEY_FROM_KMS_OR_ENV>".to_string());

    {
        let db = Builder::new_local(db_path_str)
            .experimental_encryption(true)
            .with_encryption(EncryptionOpts {
                cipher: "aegis256".to_string(),
                hexkey: hex_key.clone(),
            })
            .build()
            .await?;
        let conn = db.connect()?;
        conn.execute(
            "CREATE TABLE secrets (id INTEGER PRIMARY KEY, label TEXT NOT NULL)",
            (),
        )
        .await?;
        conn.execute("INSERT INTO secrets (id, label) VALUES (1, 'api-gateway-key')", ())
            .await?;
    }

    let raw = std::fs::read(&db_path).expect("read db file");
    let has_sqlite_magic = raw.starts_with(b"SQLite format 3\0");
    println!(
        "[encryption] file_bytes={}, has_plaintext_sqlite_header={}",
        raw.len(),
        has_sqlite_magic
    );
    assert!(!has_sqlite_magic);

    let db2 = Builder::new_local(db_path_str)
        .experimental_encryption(true)
        .with_encryption(EncryptionOpts {
            cipher: "aegis256".to_string(),
            hexkey: hex_key,
        })
        .build()
        .await?;
    let conn2 = db2.connect()?;
    let mut rows = conn2.query("SELECT label FROM secrets WHERE id = 1", ()).await?;
    let label: String = rows.next().await?.unwrap().get(0)?;
    println!("[encryption] decrypted label = {label}");
    assert_eq!(label, "api-gateway-key");
    Ok(())
}

/// 4) SQLite file compatibility check
async fn run_sqlite_compat_check() -> Result<()> {
    let dir = tempfile::tempdir().expect("tempdir");
    let db_path = dir.path().join("compat.db");
    let db_path_str = db_path.to_str().unwrap();

    {
        let db = Builder::new_local(db_path_str).build().await?;
        let conn = db.connect()?;
        conn.execute("CREATE TABLE items (id INTEGER PRIMARY KEY, name TEXT NOT NULL)", ())
            .await?;
        conn.execute("INSERT INTO items (id, name) VALUES (1, 'turso-rust-engine')", ())
            .await?;
        conn.pragma_update("wal_checkpoint", "TRUNCATE").await?;
    }

    let raw = std::fs::read(&db_path).expect("read compat db");
    let has_sqlite_magic = raw.starts_with(b"SQLite format 3\0");
    println!("[compat] file_bytes={}, has_sqlite_magic={}", raw.len(), has_sqlite_magic);
    assert!(has_sqlite_magic);

    let out = std::process::Command::new("sqlite3")
        .arg(db_path_str)
        .arg("SELECT id, name FROM items;")
        .output()
        .expect("run sqlite3");
    let stdout = String::from_utf8_lossy(&out.stdout).trim().to_string();
    println!("[compat] sqlite3 output = {stdout}");
    assert_eq!(stdout, "1|turso-rust-engine");
    Ok(())
}

#[tokio::main]
async fn main() -> Result<()> {
    run_disjoint_concurrent_writers().await?;
    run_contended_ledger_updates().await?;
    run_encrypted_db().await?;
    run_sqlite_compat_check().await?;
    println!("ALL VERIFICATIONS PASSED");
    Ok(())
}
{% endhighlight %}

รันทดสอบด้วย:

{% highlight shell %}
TURSO_HEX_KEY=$(openssl rand -hex 32) cargo run --release
{% endhighlight %}

ผลลัพธ์จริงที่ได้จากการรัน:

{% highlight text %}
[disjoint] total rows = 60, retries = 0
[overlap] tx2 execute while tx1 uncommitted = Err(Error("Write-write conflict"))
[overlap] final balance after retry = 700
[encryption] file_bytes=4096, has_plaintext_sqlite_header=false
[encryption] decrypted label = api-gateway-key
[compat] file_bytes=8192, has_sqlite_magic=true
[compat] sqlite3 output = 1|turso-rust-engine
ALL VERIFICATIONS PASSED
{% endhighlight %}

---

## 5. ข้อควรระวัง, Trade-offs และ Production Checklist

ก่อนนำ Turso Rust Engine ไปใช้แทน SQLite เดิมในระบบจริง ควรประเมิน Trade-offs เหล่านี้ให้รอบด้าน:

1. **Conflict Retry Loop เป็นหน้าที่ของ Application**: เมื่อเปิด MVCC + `BEGIN CONCURRENT` งานที่มี Hot Row (เช่น Global Counter หรือ Wallet เดียวกันถูกตัดเงินถี่ ๆ) จะเกิด Conflict สูงขึ้น ต้องมี Exponential Backoff + Jitter และจำกัด Max Retries เพื่อป้องกัน Retry Storm
2. **Encryption อยู่ในระดับ Opt-in (`experimental_encryption`)**: เอกสารของ Turso ระบุชัดเจนว่า Feature นี้ยังอยู่ในสถานะ Experimental และต้องจัดการ Key Lifecycle เองทั้งหมด (Key อยู่ใน RAM เท่านั้น ไม่ถูกเขียนลงไฟล์ DB หาก Key หายข้อมูลจะกู้คืนไม่ได้)
3. **ฟีเจอร์ขั้นสูงยังแยก Feature Flag**: ความสามารถอย่าง `experimental_attach`, `experimental_materialized_views`, `experimental_vacuum`, `experimental_multiprocess_wal` ต้องเปิดผ่าน `Builder` และทดสอบเฉพาะเคสให้ครบก่อนขึ้น Production
4. **Checklist สำหรับ Production**:
   - เปิด `PRAGMA journal_mode = 'mvcc'` เฉพาะเมื่อ Workload มีการเขียนหลาย Transaction พร้อมกันบน Row ที่ไม่ซ้ำกัน
   - จัดการ Auto-abort (`tx.is_autocommit()`) + `DropBehavior::Ignore` ใน Retry Wrapper ทุกจุด
   - โหลด Hex Key จาก KMS / Vault / Secret Manager ผ่าน Environment Variable เท่านั้น ห้าม Hardcode ลง Binary หรือ Repository
   - บน Linux Server ที่ต้องการ Throughput สูง ให้ทดสอบเปิด VFS `io_uring` (`turso_core` feature `io_uring`) เทียบกับ Syscall ปกติบน Kernel เป้าหมายก่อน Deploy

---

## สรุป

**Turso Database (`tursodatabase/turso`)** แสดงให้เห็นทิศทางใหม่ของ Embedded SQL Database ยุค Rust: ยังคงรูปแบบไฟล์และ SQLite Dialect ที่ทุกคนคุ้นเคย แต่รื้อข้อจำกัดเรื่อง **Single-Writer Lock** ออกด้วย **MVCC (`BEGIN CONCURRENT`)**, ผสาน **Async-First I/O (`tokio` / `io_uring`)** และเสริม **Native Page-Level AEAD Encryption (`aegis256` / `aes256gcm`)** เข้ามาใน Core โดยตรง ทำให้เหมาะอย่างยิ่งสำหรับ Rust Microservices, Edge Workers, Local-First Apps และระบบ AI Agent ที่ต้องการทั้งความเร็วในการเขียนแบบ Concurrent และความเรียบง่ายของไฟล์ SQLite ในตัวเดียวครับ
