---
layout: post
title: "[Database] เจาะลึกสถาปัตยกรรม PostgreSQL 18: Asynchronous I/O, Native UUIDv7, B-Tree Skip Scan และ Virtual Generated Columns"
short_description: "เจาะลึกการเปลี่ยนแปลงระดับแกนกลางของ PostgreSQL 18.7 พร้อมผลทดสอบจริง: สถาปัตยกรรม Asynchronous I/O (worker vs io_uring), ความต่างขนาด B-Tree Index ระหว่าง uuidv4() กับ uuidv7() (-27.7%), กลไก B-Tree Skip Scan และเงื่อนไข Cardinality, Virtual Generated Columns เป็นค่าเริ่มต้น และการอ่านค่า OLD/NEW ใน RETURNING"
date: 2027-01-02 09:05:00 +0700
categories: [database]
tags: [database, postgresql, internals, performance, architecture, indexing, sql]
cover_image: /assets/images/database/9.webp
author: "Devไปวันๆ"
---

ตลอดหลายเวอร์ชันที่ผ่านมา PostgreSQL พัฒนาความสามารถด้าน Query Planner และ Parallel Execution มาอย่างต่อเนื่อง แต่ยังมีคอขวดเชิงสถาปัตยกรรม 4 จุดที่ทีม Infrastructure และ Backend Engineer ต้องคอยหาทางอ้อมอยู่เสมอ:

1. **Synchronous Blocking Read I/O**: เมื่อ Data Page ไม่อยู่ใน `shared_buffers` ตัว Backend Process ต้องยิง OS `read()` แบบรอผลทีละ Block ทำให้เกิด I/O Wait สูงบน Cloud Block Storage (เช่น EBS หรือ NVMe ผ่าน Network) ที่ Latency ต่อรอบสูงกว่า Local Disk
2. **Random UUIDv4 B-Tree Fragmentation**: การใช้ `gen_random_uuid()` (`UUIDv4`) เป็น Primary Key ทำให้ Insert กระจายตัวแบบสุ่มทั่วทั้ง B-Tree เกิด Page Split, Write Amplification และ Index Bloat
3. **ข้อจำกัด Left-most Prefix ของ Composite B-Tree Index**: หากสร้าง Index บน `(status, created_at)` แต่ Query กรองแค่ `created_at` ตัว Planner ในรุ่นก่อนหน้ามักเมิน Index นั้นและสลับไปทำ Sequential Scan
4. **Write Penalty จาก Generated Columns**: ตั้งแต่ PostgreSQL 12 เป็นต้นมา Generated Column ถูกบังคับเป็น `STORED` เสมอ ทำให้เสียทั้งพื้นที่ Heap และ CPU/I/O ตอนเขียนทุกครั้ง แม้จะใช้คำนวณเฉพาะตอนอ่าน

**PostgreSQL 18** (ทดสอบบนเวอร์ชันล่าสุด `18.7`) เข้ามาแก้ปัญหาเชิงโครงสร้างทั้ง 4 ข้อนี้ในระดับ Engine พร้อมฟีเจอร์สำคัญอย่าง `OLD` / `NEW` ในคำสั่ง `RETURNING` บทความนี้จะเจาะลึกสถาปัตยกรรมเบื้องหลัง พร้อมผลรันจริงและข้อจำกัดที่ต้องระวังใน Production

Repository: [github.com/postgres/postgres](https://github.com/postgres/postgres) | Docs: [postgresql.org/docs/18](https://www.postgresql.org/docs/18/)

---

## 1. สถาปัตยกรรม Asynchronous I/O (AIO) ใน PostgreSQL 18

### จาก Blocking Read สู่ `ReadStream` + `io_method`

ใน PostgreSQL 17 ลงไป การอ่าน Page ที่หลุด Cache (`shared_buffers` miss) อาศัย Synchronous OS Read ร่วมกับ `posix_fadvise()` เป็นเพียงคำใบ้ให้ Kernel ช่วย Prefetch ล่วงหน้า แต่ตัว Backend Process เองยังต้องหยุดรอเมื่อถึงคิวอ่านจริง ทำให้ Kernel และ Storage Queue ไม่ถูกใช้งานเต็มประสิทธิภาพในช่วง Sequential Scan, Bitmap Heap Scan หรือ `VACUUM`

PostgreSQL 18 เปลี่ยนมาใช้ระบบ **Asynchronous I/O (AIO)** ผ่าน `ReadStream` subsystem โดยเปิดให้กำหนดกลไกผ่านพารามิเตอร์ `io_method` (ปรับได้ตอน Start Server) และตั้งค่าเริ่มต้น `effective_io_concurrency = 16` (เพิ่มจาก `1` ในรุ่นก่อน):

| `io_method` | กลไกการทำงาน | จุดเด่น | ข้อควรพิจารณา / สภาพแวดล้อม |
| --- | --- | --- | --- |
| **`worker`** (Default) | ส่งคำขอ Read I/O ไปให้ชุด Background I/O Workers (`io_workers = 3` เป็นค่าเริ่มต้น) ทำงานแบบขนาน | ใช้งานได้ทุก OS (Linux, macOS, BSD) ปลอดภัย ไม่ต้องพึ่ง Syscall เฉพาะทาง | มี Overhead จาก IPC/Shared Memory Context Switch เล็กน้อยเมื่อ IOPS สูงมาก |
| **`io_uring`** | ใช้ Linux Kernel `io_uring` Submission/Completion Ring เพื่อยิง Batch I/O โดยตรง | Latency ต่ำสุดและ Throughput สูงสุด ลด System Call Overhead บน Linux | ต้องรันบน Linux Kernel ที่รองรับ `io_uring` และ Build ที่เปิด `--with-liburing` (รวมถึงเช็ก Seccomp Policy ของ Container) |
| **`sync`** | ใช้พฤติกรรม Synchronous Blocking Read แบบดั้งเดิม (PG 17) | พฤติกรรมเหมือนเวอร์ชันเก่า สำหรับ Debug หรือ Workload ที่ต้องการเปรียบเทียบ Baseline | ไม่ได้ประโยชน์จาก AIO Prefetch ของ Sequential/Bitmap Scan และ `VACUUM` |

### การตรวจสอบค่าและติดตามสถานะด้วย `pg_aios`

บน PostgreSQL 18 สามารถเช็ก Configuration และดู In-flight AIO Handles แบบ Real-time ผ่าน System View ใหม่ชื่อ `pg_aios` ได้ทันที:

{% highlight sql %}
SELECT version();
SHOW io_method;
SHOW io_workers;
SHOW effective_io_concurrency;

-- ดูรายการ I/O handles ที่กำลังประมวลผลผ่าน AIO subsystem
SELECT * FROM pg_aios;
{% endhighlight %}

ผลลัพธ์จริงจาก Container `postgres:18-alpine` (`PostgreSQL 18.7`):

{% highlight text %}
 io_method | worker
 io_workers | 3
 effective_io_concurrency | 16
{% endhighlight %}

> **Scope ปัจจุบันของ AIO ใน PG 18:** ระบบ AIO ถูกนำมาใช้กับ **Read Operations** (Sequential Scan, Bitmap Heap Scan, `VACUUM`, `ANALYZE`) เป็นหลัก ส่วนการ Write/WAL Flush ยังคงใช้สถาปัตยกรรม Background Writer / Checkpointer / WAL Writer ตามเดิม

---

## 2. Native `uuidv7()` และ `uuid_extract_timestamp()`: จบปัญหา B-Tree Bloat

### ทำไม `UUIDv4` ถึงทำร้าย B-Tree แต่ `UUIDv7` แก้ได้

`UUIDv4` (`gen_random_uuid()` หรือ `uuidv4()` ที่เป็น Alias ใหม่ใน PG 18) สุ่มบิตเกือบทั้งหมด ทำให้ค่า Key ใหม่กระโดดไปแทรกตาม Leaf Page แบบสุ่ม ส่งผลให้หน้า Page ครึ่งว่างแตกตัวบ่อย (Page Split), Cache Hit Ratio ตก และสร้าง Full-Page Writes (FPW) ลง WAL มหาศาล

ในขณะที่ **`uuidv7()`** (ตาม RFC 9562) วาง **Unix Timestamp ระดับ Millisecond (48-bit)** ไว้ที่บิตหน้าสุด ตามด้วย Random Bits ทำให้ Key เรียงตัวตามเวลา (Monotonically Increasing) ข้อมูลใหม่จะถูก Append เข้าทางขอบขวาของ B-Tree อย่างเป็นระเบียบ และยังสามารถแกะ Timestamp กลับมาได้ด้วย `uuid_extract_timestamp()`:

{% highlight sql %}
SELECT
    uuidv7() AS id_v7,
    uuid_extract_timestamp(uuidv7()) AS extracted_ts;
{% endhighlight %}

ผลลัพธ์จริง:

{% highlight text %}
                id_v7                 |        extracted_ts        
--------------------------------------+----------------------------
 01a2d422-40cf-73d1-8c64-7242e272b1dc | 2027-01-02 02:02:24.335+00
{% endhighlight %}

### ทดสอบเปรียบเทียบขนาด Index จริง (100,000 แถว)

ทดสอบสร้างตาราง 2 ตารางที่มีโครงสร้างและข้อมูลเหมือนกันทุกประการ ต่างกันแค่ Default Primary Key ระหว่าง `uuidv4()` กับ `uuidv7()` จำนวน 100,000 แถว:

{% highlight sql %}
CREATE TABLE bench_v4 (
    id uuid DEFAULT uuidv4() PRIMARY KEY,
    payload text NOT NULL
);

CREATE TABLE bench_v7 (
    id uuid DEFAULT uuidv7() PRIMARY KEY,
    payload text NOT NULL
);

INSERT INTO bench_v4 (payload)
SELECT repeat('x', 64) FROM generate_series(1, 100000);

INSERT INTO bench_v7 (payload)
SELECT repeat('x', 64) FROM generate_series(1, 100000);

ANALYZE bench_v4;
ANALYZE bench_v7;

SELECT
    'uuidv4' AS key_type,
    pg_size_pretty(pg_relation_size('bench_v4')) AS table_size,
    pg_size_pretty(pg_relation_size('bench_v4_pkey')) AS index_size,
    pg_relation_size('bench_v4_pkey') AS index_bytes
UNION ALL
SELECT
    'uuidv7' AS key_type,
    pg_size_pretty(pg_relation_size('bench_v7')) AS table_size,
    pg_size_pretty(pg_relation_size('bench_v7_pkey')) AS index_size,
    pg_relation_size('bench_v7_pkey') AS index_bytes;
{% endhighlight %}

ผลลัพธ์จริงบน PostgreSQL 18.7:

| `key_type` | `table_size` | `index_size` | `index_bytes` | ส่วนต่างขนาด Index |
| --- | --- | --- | --- | --- |
| `uuidv4` | `11 MB` | `4296 kB` | `4,399,104` | Baseline |
| `uuidv7` | `11 MB` | `3104 kB` | `3,178,496` | **เล็กลง ~27.7%** |

แม้จำนวนแถวเท่ากันและ Heap Size เท่ากัน (`11 MB`) แต่ B-Tree Index ของ `uuidv7` ใช้พื้นที่น้อยกว่าทันที **27.7%** เพราะ Leaf Page เต็มแน่นโดยไม่เกิด Random Page Split และเมื่อตารางโตระดับสิบล้านหรือร้อยล้านแถว ผลต่างของ Working Set ใน RAM และ WAL Volume จะยิ่งชัดเจนกว่านี้มาก

---

## 3. B-Tree Skip Scan: ก้าวข้ามข้อจำกัด Left-most Prefix (และจุดที่ Planner ไม่เลือกใช้)

### กลไกการทำงาน

เมื่อมี Composite Index บน `(status, created_at)` โครงสร้าง B-Tree จะเรียงข้อมูลตาม `status` ก่อน แล้วค่อยเรียงตาม `created_at` ภายในแต่ละ `status` ในเวอร์ชันก่อนหน้า ถ้า Query เขียนว่า `WHERE created_at BETWEEN ...` โดยไม่ระบุ `status` ตัว Planner จะไม่สามารถ Seek ตรงได้

ใน PostgreSQL 18 ตัว B-Tree Access Method รองรับ **Skip Scan** โดยอัตโนมัติ (ไม่มีชื่อ Node ใหม่ใน `EXPLAIN` แต่ยังคงแสดงเป็น `Index Scan`, `Index Only Scan` หรือ `Bitmap Index Scan` พร้อมบรรทัดใหม่ **`Index Searches: N`** ใน `EXPLAIN (ANALYZE, BUFFERS)`) ซึ่งจะกระโดดหาค่า `status` ที่ไม่ซ้ำกันทีละกลุ่มแล้ว Seek ช่วง `created_at` ภายในกลุ่มนั้น

### ทดสอบจริง: Low Cardinality vs High Cardinality

สร้างตาราง `orders` จำนวน 200,000 แถว โดยมี `status` เพียง 5 ค่า (Low Cardinality) และ Query กรองเฉพาะ `created_at`:

{% highlight sql %}
CREATE TABLE orders (
    id uuid DEFAULT uuidv7() PRIMARY KEY,
    status text NOT NULL,
    created_at timestamptz NOT NULL,
    amount numeric(12,2) NOT NULL
);

INSERT INTO orders (status, created_at, amount)
SELECT
    (ARRAY['pending', 'paid', 'shipped', 'cancelled', 'refunded'])[1 + (g % 5)],
    timestamptz '2026-01-01 00:00:00+00' + (g * interval '10 seconds'),
    (g % 500) + 10.00
FROM generate_series(1, 200000) AS g;

CREATE INDEX idx_orders_status_created ON orders (status, created_at);
VACUUM ANALYZE orders;

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, created_at, amount
FROM orders
WHERE created_at BETWEEN timestamptz '2026-01-10 00:00:00+00' AND timestamptz '2026-01-10 01:00:00+00';
{% endhighlight %}

ผล `EXPLAIN (ANALYZE, BUFFERS)` จริง:

{% highlight text %}
Bitmap Heap Scan on orders  (cost=30.09..903.33 rows=350 width=36) (actual time=0.109..0.124 rows=361.00 loops=1)
  Recheck Cond: ((created_at >= '2026-01-10 00:00:00+00'::timestamp with time zone) AND (created_at <= '2026-01-10 01:00:00+00'::timestamp with time zone))
  Heap Blocks: exact=4
  Buffers: shared hit=22 read=19
  ->  Bitmap Index Scan on idx_orders_status_created  (cost=0.00..30.00 rows=350 width=0) (actual time=0.104..0.104 rows=361.00 loops=1)
        Index Cond: ((created_at >= '2026-01-10 00:00:00+00'::timestamp with time zone) AND (created_at <= '2026-01-10 01:00:00+00'::timestamp with time zone))
        Index Searches: 11
        Buffers: shared hit=18 read=19
Planning Time: 0.138 ms
Execution Time: 0.145 ms
{% endhighlight %}

สังเกตว่าแม้ Query จะไม่ได้ระบุ `status` แต่ Planner เลือกใช้ `idx_orders_status_created` ด้วย **`Index Searches: 11`** จบงานใน **`0.145 ms`**!

แต่ในทางกลับกัน เมื่อทดสอบเปลี่ยนคอลัมน์นำหน้าเป็น `tenant_id` ที่มี **50,000 ค่าที่ไม่ซ้ำกัน** (High Cardinality) บนจำนวน 200,000 แถวเท่ากัน:

{% highlight text %}
Gather  (cost=1000.00..3881.81 rows=351 width=12) (actual time=1.463..3.551 rows=361.00 loops=1)
  ->  Parallel Seq Scan on events_high_card ...
        Buffers: shared hit=1082
Execution Time: 3.566 ms
{% endhighlight %}

Planner คำนวณต้นทุนแล้วพบว่าการกระโดด Probe 50,000 ครั้งแพงกว่าการสแกนตารางตรง ๆ จึงถอยกลับไปใช้ `Parallel Seq Scan` โดยอัตโนมัติ ดังนั้น **Skip Scan เหมาะสำหรับคอลัมน์นำหน้าที่มี Cardinality ต่ำ** (เช่น `status`, `region`, `is_active`, `tenant_tier`) เท่านั้น ไม่ได้มาแทนที่การออกแบบ Index ให้ตรงตาม Access Pattern หลักของ High-Cardinality Key

---

## 4. Virtual Generated Columns (ค่าเริ่มต้นใหม่) และ `RETURNING OLD / NEW`

### 4.1 `VIRTUAL` vs `STORED` Generated Columns

ใน PostgreSQL 18 หากเขียน `GENERATED ALWAYS AS (...)` โดยไม่ระบุท้ายคำสั่ง ระบบจะสร้างเป็น **`VIRTUAL`** (`attgenerated = 'v'`) โดยอัตโนมัติ ซึ่งจะคำนวณค่าตอน `SELECT` และไม่เก็บข้อมูลลงใน Heap Page:

{% highlight sql %}
CREATE TABLE invoice_lines_virtual (
    id bigserial PRIMARY KEY,
    unit_price numeric(12,2) NOT NULL,
    qty int NOT NULL,
    line_total numeric(12,2) GENERATED ALWAYS AS (unit_price * qty)
);

CREATE TABLE invoice_lines_stored (
    id bigserial PRIMARY KEY,
    unit_price numeric(12,2) NOT NULL,
    qty int NOT NULL,
    line_total numeric(12,2) GENERATED ALWAYS AS (unit_price * qty) STORED
);
{% endhighlight %}

ผลทดสอบจริงที่ 100,000 แถว:
- **`VIRTUAL` Heap Size**: `5096 kB` (`5,218,304` bytes) — ประหยัดพื้นที่และไม่มี Write Overhead
- **`STORED` Heap Size**: `5888 kB` (`6,029,312` bytes) — ใหญ่กว่า ~13.4%

**ข้อจำกัดสำคัญที่ต้องรู้ก่อนใช้ `VIRTUAL`:**
ใน PostgreSQL 18 **ไม่สามารถสร้าง Index บน Virtual Generated Column ได้โดยตรง**:

{% highlight text %}
CREATE INDEX idx_fail ON items_virt (line_total);
-- ERROR: indexes on virtual generated columns are not supported
{% endhighlight %}

นอกจากนี้ Virtual Column ยังไม่รองรับ Unique/Primary Key, Foreign Key และ Extended Statistics ดังนั้นหากต้องการ Index ค่าที่คำนวณได้ ให้เลือกใช้อย่างใดอย่างหนึ่ง:
1. ระบุ `STORED` เฉพาะคอลัมน์ที่ต้อง Index จริง ๆ
2. คงคอลัมน์ไว้เป็น `VIRTUAL` (หรือคำนวณตอนอ่าน) แล้วสร้าง **Expression Index** แทน เช่น `CREATE INDEX idx_items_virt_expr ON items_virt ((unit_price * qty));`

### 4.2 `OLD` และ `NEW` ในคำสั่ง `RETURNING`

อีกหนึ่งฟีเจอร์ที่ช่วยลด Round-Trip และไม่ต้องเขียน Subquery/Trigger ซับซ้อนคือการอ้างอิงสถานะก่อนและหลังแก้ไขพร้อมกันได้ใน `INSERT`, `UPDATE`, `DELETE` และ `MERGE`:

{% highlight sql %}
CREATE TABLE wallet_accounts (
    account_id int PRIMARY KEY,
    balance numeric(12,2) NOT NULL
);
INSERT INTO wallet_accounts VALUES (101, 1500.00);

UPDATE wallet_accounts
SET balance = balance - 250.00
WHERE account_id = 101
RETURNING
    account_id,
    OLD.balance AS before_balance,
    NEW.balance AS after_balance,
    (NEW.balance - OLD.balance) AS delta;
{% endhighlight %}

ผลลัพธ์จริง:

{% highlight text %}
 account_id | before_balance | after_balance |  delta  
------------+----------------+---------------+---------
        101 |        1500.00 |       1250.00 | -250.00
(1 row)
{% endhighlight %}

เหมาะอย่างยิ่งสำหรับ Audit Log, Ledger Diff, Optimistic Concurrency Audit และการคำนวณ Delta ใน Atomic Statement เดียว

---

## 5. Trade-offs & Production Checklist สำหรับทีม Engineering

- **เลือก `io_method` ให้เหมาะกับ Environment**:
  - บน **Linux Bare-metal / VM Kernel ใหม่ / Cloud Kubernetes** ที่เปิด `io_uring` ได้: ทดสอบสลับจาก `worker` เป็น `io_uring` พร้อม Benchmark IOPS และตรวจสอบ Seccomp/AppArmor Profile ของ Container Runtime ว่าอนุญาต Syscall ของ `io_uring` หรือไม่ (บาง Managed Container Platform ปิด `io_uring` ไว้เป็นค่าเริ่มต้นด้วยเหตุผลด้าน Kernel Security)
  - บน **Container ที่จำกัด Syscall หรือข้ามแพลตฟอร์ม**: ใช้ค่าเริ่มต้น `io_method = worker` และปรับ `effective_io_concurrency` (`16`–`64` สำหรับ SSD/NVMe) และ `io_workers` ตามจำนวน Core และ Storage Queue Depth
- **วางแผน Migrate Primary Key เป็น `uuidv7()`**:
  - สำหรับตารางใหม่ที่ใช้ UUID ควรเปลี่ยน Default จาก `gen_random_uuid()` เป็น `uuidv7()` ทันที
  - *ข้อควรระวังด้าน Security/Privacy*: `uuidv7()` มี Timestamp 48-bit ฝังอยู่ใน 12 ตัวอักษรแรก หาก API เปิดเผย Primary Key สู่ภายนอกและไม่ต้องการให้เดาเวลาสร้าง Record หรือปริมาณ Traffic ได้ ควรแยก Surrogate Key ภายใน (`uuidv7()`) ออกจาก Public External ID หรือเข้ารหัส/Hash ก่อนส่งออก
- **ตรวจสอบ Migration Script ที่เคยใช้ Generated Column**:
  - ใน PG 18 คำสั่ง `GENERATED ALWAYS AS (...)` ที่ไม่ระบุท้ายประโยคจะกลายเป็น `VIRTUAL` อัตโนมัติ (ต่างจาก PG 12–17 ที่เป็น `STORED`) หากต้องการพฤติกรรมเดิมหรือจะสร้าง Index ทับ ควรระบุ `STORED` ให้ชัดเจนใน DDL
- **ตรวจจับ Drift ของ Composite Index ด้วย `EXPLAIN (ANALYZE, BUFFERS)`**:
  - ดูค่า **`Index Searches`** ในแผน Execution หากพบ Index ที่ `Index Searches` สูงผิดปกติบนคอลัมน์ High-Cardinality แสดงว่าขาด Index ที่ขึ้นต้นด้วยคอลัมน์ที่ใช้ Filter จริง
- **การอัปเกรดจากเวอร์ชันเก่า (`pg_upgrade`)**:
  - PostgreSQL 18 เปลี่ยนค่าเริ่มต้น Data Checksums เป็นเปิดใช้งานใน `initdb` ของคลัสเตอร์ใหม่ (ถ้า Upgrade คลัสเตอร์เดิมที่ปิด Checksums ไว้ ต้องตรวจสอบ Option `--no-data-checksums` หรือเปิด Checksums ด้วย `pg_checksums` ให้ตรงกันก่อนรัน `pg_upgrade`)

---

## สรุป

PostgreSQL 18 ไม่ได้เพิ่มแค่ฟังก์ชันอำนวยความสะดวกใน SQL แต่ปรับปรุงแกนกลางตั้งแต่ชั้น Storage I/O (`worker` / `io_uring` AIO), รูปแบบการจัดเรียง B-Tree Key (`uuidv7()` ที่ลดขนาด Index ลงได้ 27.7% ในชุดทดสอบ 100k แถว), กลไก Skip Scan สำหรับ Composite Index ไปจนถึง `VIRTUAL` Generated Columns และ `RETURNING OLD/NEW` ที่ช่วยลดทั้งภาระ Disk/WAL และจำนวน Round-Trip ของแอปพลิเคชันอย่างเป็นรูปธรรม
