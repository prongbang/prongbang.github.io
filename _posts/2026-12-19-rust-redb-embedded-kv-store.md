---
layout: post
title: "[Rust] จัดเก็บข้อมูล Embedded Key-Value แบบ ACID และ Zero-Copy ด้วย redb"
short_description: "แนะนำ cberner/redb ฐานข้อมูล Embedded Key-Value ที่เขียนด้วย Pure Rust รองรับ ACID, MVCC, Copy-on-Write B+ Tree, Composite Key, Multimap, Savepoint และ InMemoryBackend สำหรับเขียน Unit Test"
date: 2026-12-19 18:40:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/11.png
author: "Devไปวันๆ"
---

เวลาสร้าง CLI, Daemon, Local Cache หรือ Edge Service ด้วย Rust หลายครั้งเราต้องการฐานข้อมูลแบบ Embedded ที่ฝังอยู่ใน binary เดียวกัน ไม่ต้องตั้ง database server แยก แต่ถ้าไปใช้ RocksDB หรือ SQLite ก็มักต้องพึ่ง C/C++ binding ซึ่งทำให้ cross-compile ยุ่งยากขึ้น

`redb` (`cberner/redb`) เป็น Embedded Key-Value Store ที่เขียนด้วย **Pure Rust 100%** โดยได้แรงบันดาลใจจาก LMDB และใช้โครงสร้าง Copy-on-Write (CoW) B+ Tree เพื่อให้ได้ทั้งความปลอดภัยระดับ ACID, การอ่านแบบ Zero-Copy และ API ที่ใช้งานคล้าย `BTreeMap` ของ Rust

Repository: [github.com/cberner/redb](https://github.com/cberner/redb)

## redb คืออะไร และมีจุดเด่นอย่างไร

`redb` ออกแบบมาเพื่อเป็น Embedded Key-Value Store ที่เชื่อถือได้ ปลอดภัย และลดภาระเรื่อง dependency ภายนอก โดยมีจุดเด่นหลักดังนี้:

- **100% Pure Rust & Zero C/C++ Dependencies**: คอมไพล์ง่าย ไม่ต้องมี `clang` หรือ CMake บนเครื่อง และรองรับ `no_std` (เมื่อมี `alloc` และ atomic CAS)
- **ACID & Crash-Safe**: ใช้ Copy-on-Write B+ Tree ทุกการเปลี่ยนแปลงจะเขียนลง page ใหม่และสลับ root แบบ atomic ตอน `commit()` ทำให้ไม่เสียหายเมื่อไฟดับหรือ process ถูก kill กลางทาง
- **MVCC (Multi-Version Concurrency Control)**: ฝั่ง Reader เปิด `begin_read()` ได้พร้อมกันหลาย thread โดยไม่บล็อก Writer และเห็นข้อมูลเป็น snapshot ที่สม่ำเสมอตลอด transaction
- **Strongly-Typed Schema**: ประกาศตารางผ่าน `TableDefinition<K, V>` หรือ `MultimapTableDefinition<K, V>` ทำให้ตรวจสอบชนิดของ Key และ Value ได้ตั้งแต่ตอน compile
- **Range Query & Composite Keys**: รองรับ key แบบ tuple เช่น `(&str, u64)` และทำ ordered range scan ได้รวดเร็วบน B+ Tree
- **Pluggable Storage Backend**: เลือกใช้ `FileBackend` สำหรับลง disk จริง หรือ `InMemoryBackend` สำหรับรันใน RAM เพื่อเขียน Unit Test

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงบน Rust `1.93.1` กับ `redb v5.0.1` ร่วมกับ `serde` และ `serde_json` สำหรับเก็บ struct เป็น JSON

เริ่มสร้างโปรเจคและติดตั้ง dependency ด้วย `cargo`:

{% highlight shell %}
cargo new redb_demo && cd redb_demo
cargo add redb
cargo add serde --features derive
cargo add serde_json
{% endhighlight %}

จะได้ `Cargo.toml` ดังนี้:

{% highlight toml %}
[package]
name = "redb_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
redb = "5.0.1"
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
{% endhighlight %}

## นิยามตารางแบบ Strongly-Typed ด้วย TableDefinition และ Multimap

ใน `redb` เราประกาศนิยามตารางเป็นค่า `const` เพื่อให้เปิดใช้งานได้จากทุก transaction อย่างปลอดภัย:

- `TableDefinition<K, V>`: ตารางแบบ 1 Key ต่อ 1 Value (รองรับทั้ง primitive, `&str`, `&[u8]` และ tuple)
- `MultimapTableDefinition<K, V>`: ตารางแบบ 1 Key ต่อหลาย Value (คล้าย `BTreeMap<K, BTreeSet<V>>`) เหมาะกับงานเก็บ tag, role หรือ index

{% highlight rust %}
use redb::{
    Database, Error, MultimapTableDefinition, ReadableDatabase, ReadableMultimapTable,
    ReadableTable, TableDefinition,
};
use serde::{Deserialize, Serialize};

const USERS_TABLE: TableDefinition<&str, &str> = TableDefinition::new("users");
const METRICS_TABLE: TableDefinition<(&str, u64), u64> = TableDefinition::new("metrics");
const USER_ROLES_TABLE: MultimapTableDefinition<&str, &str> =
    MultimapTableDefinition::new("user_roles");

#[derive(Debug, Serialize, Deserialize, PartialEq)]
struct User {
    id: String,
    name: String,
    plan: String,
}
{% endhighlight %}

สังเกตว่า `METRICS_TABLE` ใช้ composite key `(&str, u64)` เช่น `("api_requests", timestamp)` ซึ่ง `redb` จะเรียงลำดับให้ตามชื่อ metric และ timestamp อัตโนมัติ ทำให้เราค้นหาแบบช่วงเวลาด้วย `.range(...)` ได้ทันที

## เขียนและอ่านข้อมูลด้วย Write และ Read Transaction

ทุกการทำงานกับข้อมูลใน `redb` ต้องทำผ่าน transaction เสมอ:

1. **Write Transaction (`db.begin_write()`)**: เปิดตาราง, แก้ไขข้อมูล แล้วจบด้วย `write_txn.commit()?` (ถ้า drop ก่อน commit ระบบจะ rollback อัตโนมัติ)
2. **Read Transaction (`db.begin_read()`)**: อ่านข้อมูลแบบ Point Lookup (`get`), ดึงค่าทั้งหมดของ key ใน Multimap หรือทำ Range Scan (`range`)

{% highlight rust %}
fn main() -> Result<(), Error> {
    let db = Database::create("app_data.redb")?;

    // 1. Write Transaction: Insert & Update
    let write_txn = db.begin_write()?;
    {
        let mut users = write_txn.open_table(USERS_TABLE)?;
        let alice = User {
            id: "u-001".to_string(),
            name: "Alice".to_string(),
            plan: "pro".to_string(),
        };
        let alice_json = serde_json::to_string(&alice).expect("serialize user");
        users.insert(alice.id.as_str(), alice_json.as_str())?;

        let mut roles = write_txn.open_multimap_table(USER_ROLES_TABLE)?;
        roles.insert("u-001", "admin")?;
        roles.insert("u-001", "billing")?;

        let mut metrics = write_txn.open_table(METRICS_TABLE)?;
        metrics.insert(("api_requests", 1700000001), 42)?;
        metrics.insert(("api_requests", 1700000002), 85)?;
        metrics.insert(("api_requests", 1700000003), 120)?;
    }
    write_txn.commit()?;

    // 2. Read Transaction: Point Lookup, Range Scan & Multimap
    let read_txn = db.begin_read()?;
    let users = read_txn.open_table(USERS_TABLE)?;
    if let Some(guard) = users.get("u-001")? {
        let user: User = serde_json::from_str(guard.value()).expect("deserialize user");
        println!("Found user: {:?}", user);
    }

    let roles = read_txn.open_multimap_table(USER_ROLES_TABLE)?;
    let role_list: Vec<String> = roles
        .get("u-001")?
        .map(|item| item.map(|g| g.value().to_string()))
        .collect::<Result<_, _>>()?;
    println!("Roles: {:?}", role_list);

    let metrics = read_txn.open_table(METRICS_TABLE)?;
    let range = metrics.range(("api_requests", 1700000001)..=("api_requests", 1700000003))?;
    let mut total = 0u64;
    for entry in range {
        let (k, v) = entry?;
        println!("Metric {:?} = {}", k.value(), v.value());
        total += v.value();
    }
    println!("Total requests: {}", total);

    Ok(())
}
{% endhighlight %}

หมายเหตุสำคัญ: เราต้องปิด scope (`{ ... }`) ของตัวแปร `table` ที่ยืมจาก `write_txn` ให้เรียบร้อยก่อนเรียก `write_txn.commit()?` เพื่อให้ Rust borrow checker ยืนยันว่าไม่มี mutable table handle ค้างอยู่

เมื่อรันด้วย `cargo run`:

{% highlight text %}
Found user: User { id: "u-001", name: "Alice", plan: "pro" }
Roles: ["admin", "billing"]
Metric ("api_requests", 1700000001) = 42
Metric ("api_requests", 1700000002) = 85
Metric ("api_requests", 1700000003) = 120
Total requests: 247
{% endhighlight %}

## MVCC Snapshot Isolation และ Savepoint Rollback

นอกจาก transaction พื้นฐาน `redb` ยังมีฟีเจอร์ระดับ database engine ที่ช่วยให้จัดการ state ที่ซับซ้อนได้ง่ายขึ้น:

- **MVCC Snapshot Isolation**: เมื่อ `read_txn` ถูกเปิดขึ้นก่อนที่อีก `write_txn` จะ commit ตัว `read_txn` เดิมจะยังเห็นข้อมูล ณ จุดเวลาที่ตัวเองเปิดอยู่เสมอ ไม่ถูกเขียนทับกลางทาง
- **Savepoint (`ephemeral_savepoint` / `restore_savepoint`)**: ใช้บันทึก checkpoint ระหว่างทำงานใน write transaction หากขั้นตอนถัดไปเกิดข้อผิดพลาด สามารถย้อนสถานะกลับไปยัง savepoint โดยไม่ต้องยกเลิกทั้ง transaction

## เขียน Unit Test ด้วย InMemoryBackend

ข้อดีของการแยก `StorageBackend` ใน `redb` คือเวลาเขียน Unit Test เราไม่ต้องสร้างไฟล์ชั่วคราวบน disk ให้ยุ่งยาก เพียงใช้ `InMemoryBackend::new()` ผ่าน `Database::builder().create_with_backend(...)` ก็ทดสอบทุกพฤติกรรมได้ใน RAM ทันที

ตัวอย่าง Unit Test ครอบคลุมทั้ง CRUD, Range Query, Multimap + Savepoint Rollback และ MVCC Snapshot Isolation:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;
    use redb::backends::InMemoryBackend;

    fn open_in_memory() -> Result<Database, Error> {
        Ok(Database::builder().create_with_backend(InMemoryBackend::new())?)
    }

    #[test]
    fn test_crud_and_range_query() -> Result<(), Error> {
        let db = open_in_memory()?;

        let write_txn = db.begin_write()?;
        {
            let mut users = write_txn.open_table(USERS_TABLE)?;
            let bob = User {
                id: "u-002".to_string(),
                name: "Bob".to_string(),
                plan: "free".to_string(),
            };
            let json = serde_json::to_string(&bob).unwrap();
            users.insert("u-002", json.as_str())?;

            let mut metrics = write_txn.open_table(METRICS_TABLE)?;
            metrics.insert(("login", 100), 5)?;
            metrics.insert(("login", 200), 12)?;
            metrics.insert(("login", 300), 8)?;
        }
        write_txn.commit()?;

        let read_txn = db.begin_read()?;
        let users = read_txn.open_table(USERS_TABLE)?;
        let raw = users.get("u-002")?.expect("user exists");
        let loaded: User = serde_json::from_str(raw.value()).unwrap();
        assert_eq!(loaded.name, "Bob");

        let metrics = read_txn.open_table(METRICS_TABLE)?;
        let sum: u64 = metrics
            .range(("login", 100)..=("login", 250))?
            .map(|r| r.map(|(_, v)| v.value()))
            .collect::<Result<Vec<_>, _>>()?
            .into_iter()
            .sum();
        assert_eq!(sum, 17);

        Ok(())
    }

    #[test]
    fn test_multimap_and_savepoint_rollback() -> Result<(), Error> {
        let db = open_in_memory()?;

        // Initial commit
        let write_txn = db.begin_write()?;
        {
            let mut roles = write_txn.open_multimap_table(USER_ROLES_TABLE)?;
            roles.insert("u-001", "viewer")?;
        }
        write_txn.commit()?;

        // Create an ephemeral savepoint, mutate, then restore
        let mut write_txn = db.begin_write()?;
        let savepoint = write_txn.ephemeral_savepoint()?;
        {
            let mut roles = write_txn.open_multimap_table(USER_ROLES_TABLE)?;
            roles.insert("u-001", "superadmin")?;
        }
        write_txn.restore_savepoint(&savepoint)?;
        write_txn.commit()?;

        let read_txn = db.begin_read()?;
        let roles = read_txn.open_multimap_table(USER_ROLES_TABLE)?;
        let values: Vec<String> = roles
            .get("u-001")?
            .map(|r| r.map(|g| g.value().to_string()))
            .collect::<Result<_, _>>()?;
        assert_eq!(values, vec!["viewer".to_string()]);

        Ok(())
    }

    #[test]
    fn test_mvcc_snapshot_isolation() -> Result<(), Error> {
        let db = open_in_memory()?;

        let w1 = db.begin_write()?;
        {
            let mut t = w1.open_table(USERS_TABLE)?;
            t.insert("k1", "v1")?;
        }
        w1.commit()?;

        // Begin read transaction BEFORE the second write commits
        let r1 = db.begin_read()?;
        let t_r1 = r1.open_table(USERS_TABLE)?;

        let w2 = db.begin_write()?;
        {
            let mut t = w2.open_table(USERS_TABLE)?;
            t.insert("k1", "v2")?;
        }
        w2.commit()?;

        // r1 still sees snapshot "v1", while a new read sees "v2"
        assert_eq!(t_r1.get("k1")?.unwrap().value(), "v1");

        let r2 = db.begin_read()?;
        let t_r2 = r2.open_table(USERS_TABLE)?;
        assert_eq!(t_r2.get("k1")?.unwrap().value(), "v2");

        Ok(())
    }
}
{% endhighlight %}

ผลการรัน `cargo test`:

{% highlight text %}
running 3 tests
test tests::test_crud_and_range_query ... ok
test tests::test_multimap_and_savepoint_rollback ... ok
test tests::test_mvcc_snapshot_isolation ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s
{% endhighlight %}

## ข้อควรรู้ก่อนนำไปใช้งานจริง

- **Single Writer Model**: ใน `redb` สามารถเปิด `begin_write()` ได้ทีละ 1 writer (ถ้ามีหลาย thread เรียกพร้อมกัน จะรอคิวกัน) แต่ `begin_read()` สามารถทำงานพร้อมกันได้ไม่จำกัดโดยไม่บล็อกกัน เหมาะกับงานที่อ่านเยอะกว่าหรือเขียนเป็น batch
- **Batch Write ให้คุ้มค่า**: การ `commit()` แต่ละครั้งมีค่าใช้จ่ายในการ `fsync` เพื่อการันตี durability หากต้อง insert ข้อมูลจำนวนมาก ควรรวมหลายรายการไว้ใน `WriteTransaction` เดียวกัน
- **ขนาดไฟล์และการ Compaction**: เนื่องจากใช้ Copy-on-Write B+ Tree พื้นที่ที่ลบหรือแก้ไขจะถูกนำกลับมาใช้ซ้ำใน page ถัดไป และสามารถเรียก `db.compact()` เมื่อต้องการบีบอัดขนาดไฟล์ `.redb` บน disk

## สรุป

`redb` เป็นตัวเลือกที่แข็งแรงมากสำหรับโปรเจค Rust ที่ต้องการ Embedded Storage แบบ Key-Value โดยไม่ต้องพึ่งไลบรารี C/C++ ได้ทั้งความปลอดภัยแบบ ACID, MVCC Concurrent Reads, Typed Table Definition, Range Scan บน Composite Key, Multimap และ Savepoint พร้อม `InMemoryBackend` ที่ทำให้การเขียน Unit Test รวดเร็วและสะอาดมาก
