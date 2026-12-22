---
layout: post
title: "[Golang] ระบบ Background Job Queue แบบ Transactional ในภาษา Go ด้วย River (PostgreSQL & SQLite)"
short_description: "แนะนำ riverqueue/river ไลบรารี Background Job Queue สำหรับภาษา Go ที่ทำงานแบบ Transactional ร่วมกับ PostgreSQL และ SQLite ได้ในฐานข้อมูลเดียว รองรับ InsertTx, Unique Jobs, Periodic Jobs, Priority Queues, JobCancel และ Subscribe Events"
date: 2026-12-22 09:05:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/31.png
author: "Devไปวันๆ"
---

เวลาสร้างระบบ Backend ที่ต้องส่งงานไปทำเบื้องหลัง (Background Job) เช่น ส่งอีเมลใบเสร็จ สร้างรายงาน PDF หรือยิง Webhook ปัญหาคลาสสิกที่เจอบ่อยเมื่อแยก Queue ไปไว้บน Redis หรือ Message Broker อื่น ๆ คือ **Dual-Write Problem**: ถ้าเราบันทึกข้อมูลลง Database สำเร็จ แต่จังหวะส่งงานเข้า Redis เกิด error งานก็จะหายไป หรือกลับกัน ถ้าส่งเข้า Queue ก่อนแล้ว Database Transaction เกิด Rollback ตัว Worker ก็อาจหยิบงานไปทำทั้งที่ข้อมูลจริงยังไม่ถูกบันทึก

**`River`** (`riverqueue/river`) เป็นไลบรารี Background Job Queue ประสิทธิภาพสูงสำหรับภาษา Go ที่ออกแบบมาเพื่อแก้ปัญหานี้โดยเฉพาะ ด้วยการเก็บคิวงานไว้ใน **PostgreSQL** (หรือ **SQLite**) ตัวเดียวกับฐานข้อมูลหลักของแอปพลิเคชัน ทำให้สามารถ Enqueue งานด้วย `InsertTx` ภายใน Database Transaction เดียวกับการบันทึกข้อมูลธุรกิจได้แบบ Atomic 100%

Repository: [github.com/riverqueue/river](https://github.com/riverqueue/river)

## River คืออะไร และจุดเด่นที่น่าสนใจ

`River` พัฒนาขึ้นในภาษา Go โดยออกแบบ API ให้ใช้งานร่วมกับ Go Generics และระบบ Type Safety ได้อย่างลงตัว มีจุดเด่นสำคัญดังนี้:

- **Transactional Enqueueing (`InsertTx`)**: สั่งแทรกงานเข้าคิวภายใน Database Transaction เดียวกับ business query (`*sql.Tx` หรือ `pgx.Tx`) ถ้า transaction rollback งานจะไม่ถูกสร้าง และ Worker จะมองไม่เห็นงานจนกว่า transaction จะ commit สำเร็จ
- **รองรับทั้ง PostgreSQL และ SQLite**: ใช้งานได้ทั้ง `riverpgxv5` สำหรับ Production บน PostgreSQL และ `riversqlite` สำหรับ SQLite (เช่น แอปแบบ single-binary, edge service หรือ integration test ที่ไม่ต้องการรัน Postgres)
- **Auto Schema Migration (`rivermigrate`)**: มีแพ็กเกจจัดการ Migration ในตัว สามารถสั่งสร้างและอัปเกรดตารางคิวของ River ได้ทันทีจากโค้ด Go หรือผ่าน River CLI
- **Type-Safe `JobArgs` และ `Worker` ด้วย Generics**: แยกโครงสร้างข้อมูล (`JobArgs`) ออกจากตัวประมวลผล (`Worker`) ชัดเจน ไม่ต้อง parse `map[string]any` เอง พร้อมกำหนด `Queue`, `Priority`, `MaxAttempts`, `Timeout` และ `ScheduledAt` ได้
- **Unique Jobs (`UniqueOpts` & `river:"unique"`)**: ป้องกันการสร้างงานซ้ำในระดับฐานข้อมูล กำหนด uniqueness ตาม `Kind`, `Queue`, `ByArgs`, `ByPeriod` หรือระบุเฉพาะฟิลด์ด้วย struct tag `river:"unique"`
- **Retries, `JobSnooze`, `JobCancel` และ Periodic Jobs**: รองรับ exponential backoff retry อัตโนมัติ เลื่อนเวลางานชั่วคราวด้วย `river.JobSnooze(d)` ยกเลิกงานทันทีโดยไม่ retry ด้วย `river.JobCancel(err)` รวมถึงรันงานตามรอบเวลา (`NewPeriodicJob`) และดักฟัง Event แบบ real-time ด้วย `Subscribe`
- **Polyglot & River UI**: มี client ข้ามภาษา (Go, TypeScript/JS, Ruby, Java, Rust) ที่คุยผ่านฐานข้อมูลเดียวกันได้ และมี Dashboard Web UI (`riverui`) สำหรับดูสถานะและ retry งาน

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`**, **`github.com/riverqueue/river v0.51.3`**, **`github.com/riverqueue/river/riverdriver/riversqlite v0.51.3`** และ Pure-Go SQLite Driver **`modernc.org/sqlite v1.64.0`** (รันทดสอบได้ทันทีโดยไม่ต้องติดตั้ง Docker หรือ PostgreSQL แยก)

เริ่มต้นสร้าง Go module และติดตั้ง dependency:

{% highlight shell %}
mkdir riverdemo && cd riverdemo
go mod init riverdemo
go get github.com/riverqueue/river@latest
go get github.com/riverqueue/river/riverdriver/riversqlite@latest
go get modernc.org/sqlite@latest
{% endhighlight %}

## 1. ออกแบบ Job Arguments และ Worker แบบ Type-Safe

ใน River งานแต่ละประเภทจะประกอบด้วย 2 ส่วนคือ:

1. **`JobArgs` struct**: กำหนดชื่อชนิดงานผ่านเมธอด `Kind() string` และสามารถ implement `InsertOpts() river.InsertOpts` เพื่อตั้งค่า default ของคิว ลำดับความสำคัญ จำนวนครั้งที่ retry และเงื่อนไข uniqueness
2. **`Worker` struct**: embed `river.WorkerDefaults[T]` และ implement เมธอด `Work(ctx, job)` รวมถึงกำหนด `Timeout` ต่อ job ได้

สังเกต tag ``river:"unique"`` ที่ฟิลด์ `OrderID` ใน `OrderReceiptArgs`: เมื่อเปิด `UniqueOpts{ByArgs: true}` ตัว River จะคำนวณ hash เฉพาะฟิลด์ที่ติด tag `river:"unique"` เท่านั้น ทำให้แม้ `UserEmail` จะต่างกัน แต่ถ้า `OrderID` เดียวกันยังอยู่ในสถานะ active/completed ในระบบก็จะไม่สร้างงานซ้ำ

นอกจากนี้เรายังเพิ่ม `HealthCheckWorker` สำหรับสาธิตงานที่รันเป็นรอบเวลา (`PeriodicJobs`) ไว้ในไฟล์ `main.go` ด้วย:

{% highlight go %}
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"log"
	"sync/atomic"
	"time"

	"github.com/riverqueue/river"
	"github.com/riverqueue/river/riverdriver/riversqlite"
	"github.com/riverqueue/river/rivermigrate"
	_ "modernc.org/sqlite"
)

// OrderReceiptArgs defines the payload for sending an order receipt email.
type OrderReceiptArgs struct {
	OrderID   string `json:"order_id" river:"unique"`
	UserEmail string `json:"user_email"`
	AmountTHB int    `json:"amount_thb"`
}

func (OrderReceiptArgs) Kind() string { return "order_receipt" }

func (OrderReceiptArgs) InsertOpts() river.InsertOpts {
	return river.InsertOpts{
		Queue:       "notifications",
		Priority:    1,
		MaxAttempts: 3,
		UniqueOpts: river.UniqueOpts{
			ByArgs: true,
		},
	}
}

type OrderReceiptWorker struct {
	river.WorkerDefaults[OrderReceiptArgs]
	Processed *atomic.Int64
}

func (w *OrderReceiptWorker) Timeout(*river.Job[OrderReceiptArgs]) time.Duration {
	return 10 * time.Second
}

func (w *OrderReceiptWorker) Work(ctx context.Context, job *river.Job[OrderReceiptArgs]) error {
	if job.Args.AmountTHB <= 0 {
		// Invalid amount should not be retried.
		return river.JobCancel(errors.New("amount must be positive"))
	}
	if w.Processed != nil {
		w.Processed.Add(1)
	}
	fmt.Printf("[Worker] ส่งใบเสร็จออเดอร์ %s ไปที่ %s (ยอด %d บาท, attempt=%d)\n",
		job.Args.OrderID, job.Args.UserEmail, job.Args.AmountTHB, job.Attempt)
	return nil
}

// HealthCheckArgs defines a periodic maintenance job.
type HealthCheckArgs struct{}

func (HealthCheckArgs) Kind() string { return "health_check" }

type HealthCheckWorker struct {
	river.WorkerDefaults[HealthCheckArgs]
	Runs *atomic.Int64
}

func (w *HealthCheckWorker) Work(ctx context.Context, job *river.Job[HealthCheckArgs]) error {
	if w.Runs != nil {
		w.Runs.Add(1)
	}
	fmt.Printf("[Periodic] ตรวจสุขภาพคิวสำเร็จ (job_id=%d)\n", job.ID)
	return nil
}
{% endhighlight %}

> หมายเหตุ: หากต้องการเลื่อนเวลางานไปทำภายหลังโดยไม่นับเป็น attempt ที่ล้มเหลว (เช่น rate limit จาก API ภายนอก) สามารถคืนค่า `river.JobSnooze(30 * time.Second)` แทน error ทั่วไปได้

## 2. เตรียม SQLite และรัน Migration ด้วย `rivermigrate`

ก่อนเริ่มใช้งาน `river.Client` ต้องมีตารางของ River อยู่ในฐานข้อมูลก่อน ซึ่งเราสามารถเรียก `rivermigrate.New(...)` เพื่อรัน migration ตอนแอปสตาร์ทได้เลย

จุดสำคัญสำหรับ SQLite คือ:

1. ตั้ง `dbPool.SetMaxOpenConns(1)` เพื่อป้องกันปัญหา lock contention (`SQLITE_BUSY`) เมื่อหลาย goroutine เขียนพร้อมกัน
2. ใส่ pragma `_pragma=busy_timeout(5000)&_pragma=foreign_keys(1)` ไว้ใน DSN เพื่อให้นำไปใช้กับ connection ทุกตัวที่เปิดขึ้น

{% highlight go %}
func openAndMigrateDB(ctx context.Context, dsn string) (*sql.DB, error) {
	dbPool, err := sql.Open("sqlite", dsn)
	if err != nil {
		return nil, err
	}
	// SQLite handles concurrent writes safely with max 1 open connection.
	dbPool.SetMaxOpenConns(1)

	migrator, err := rivermigrate.New(riversqlite.New(dbPool), nil)
	if err != nil {
		dbPool.Close()
		return nil, err
	}
	if _, err := migrator.Migrate(ctx, rivermigrate.DirectionUp, nil); err != nil {
		dbPool.Close()
		return nil, err
	}

	_, err = dbPool.ExecContext(ctx, `
		CREATE TABLE IF NOT EXISTS orders (
			id TEXT PRIMARY KEY,
			user_email TEXT NOT NULL,
			amount_thb INTEGER NOT NULL
		)
	`)
	if err != nil {
		dbPool.Close()
		return nil, err
	}

	return dbPool, nil
}
{% endhighlight %}

(หากสลับไปใช้ PostgreSQL บน Production เพียงเปลี่ยน driver เป็น `riverpgxv5.New(pgxPool)` จากแพ็กเกจ `github.com/riverqueue/river/riverdriver/riverpgxv5` โดยไม่ต้องตั้ง `MaxOpenConns(1)`)

## 3. Enqueue งานแบบ Transactional ด้วย `InsertTx`

หัวใจของ River คือการเรียก `riverClient.InsertTx(ctx, tx, args, opts)` โดยส่ง `*sql.Tx` (หรือ `pgx.Tx`) ตัวเดียวกับที่เราใช้บันทึกตาราง `orders`:

{% highlight go %}
func createOrderWithReceiptJob(
	ctx context.Context,
	dbPool *sql.DB,
	riverClient *river.Client[*sql.Tx],
	orderID, email string,
	amountTHB int,
	forceRollback bool,
) (bool, error) {
	tx, err := dbPool.BeginTx(ctx, nil)
	if err != nil {
		return false, err
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx,
		`INSERT INTO orders (id, user_email, amount_thb) VALUES (?, ?, ?)`,
		orderID, email, amountTHB,
	); err != nil {
		return false, err
	}

	res, err := riverClient.InsertTx(ctx, tx, OrderReceiptArgs{
		OrderID:   orderID,
		UserEmail: email,
		AmountTHB: amountTHB,
	}, nil)
	if err != nil {
		return false, err
	}

	if forceRollback {
		return false, errors.New("simulated business error: rollback order and job")
	}

	if err := tx.Commit(); err != nil {
		return false, err
	}
	return res.UniqueSkippedAsDuplicate, nil
}
{% endhighlight %}

จะเห็นว่าถ้าเกิด error ระหว่างทางแล้ว `tx.Rollback()` ทำงาน ทั้งแถวใน `orders` และแถวในตารางคิวของ River จะถูกยกเลิกไปพร้อมกัน และ `res.UniqueSkippedAsDuplicate` จะบอกให้รู้ทันทีถ้างานนี้ถูกข้ามเพราะซ้ำกับ Unique key ที่มีอยู่แล้ว

## 4. ตั้งค่า Client, Periodic Jobs และติดตามผลด้วย `Subscribe`

ใน `main()` เราลงทะเบียน Worker ทั้งหมดเข้า `river.NewWorkers()` กำหนดจำนวน worker แยกตามชื่อคิว (`notifications` และ `default`) ตั้งค่า `PeriodicJobs` ให้ทำงานตอนเริ่มระบบ (`RunOnStart: true`) และใช้ `riverClient.Subscribe(...)` เพื่อรอรับ Event เมื่อ job ทำงานเสร็จ:

{% highlight go %}
func main() {
	ctx := context.Background()

	dsn := "file:river_demo.sqlite3?_pragma=busy_timeout(5000)&_pragma=foreign_keys(1)"
	dbPool, err := openAndMigrateDB(ctx, dsn)
	if err != nil {
		log.Fatalf("init db failed: %v", err)
	}
	defer dbPool.Close()

	var processed atomic.Int64
	var periodicRuns atomic.Int64

	workers := river.NewWorkers()
	river.AddWorker(workers, &OrderReceiptWorker{Processed: &processed})
	river.AddWorker(workers, &HealthCheckWorker{Runs: &periodicRuns})

	riverClient, err := river.NewClient(riversqlite.New(dbPool), &river.Config{
		Queues: map[string]river.QueueConfig{
			river.QueueDefault: {MaxWorkers: 2},
			"notifications":    {MaxWorkers: 5},
		},
		Workers: workers,
		PeriodicJobs: []*river.PeriodicJob{
			river.NewPeriodicJob(
				river.PeriodicInterval(10*time.Minute),
				func() (river.JobArgs, *river.InsertOpts) {
					return HealthCheckArgs{}, nil
				},
				&river.PeriodicJobOpts{RunOnStart: true},
			),
		},
	})
	if err != nil {
		log.Fatalf("create river client failed: %v", err)
	}

	subscribeChan, cancelSub := riverClient.Subscribe(river.EventKindJobCompleted, river.EventKindJobFailed)
	defer cancelSub()

	if err := riverClient.Start(ctx); err != nil {
		log.Fatalf("start river client failed: %v", err)
	}
	defer riverClient.Stop(ctx)

	orderID := fmt.Sprintf("ORD-%d", time.Now().UnixNano())
	skipped, err := createOrderWithReceiptJob(ctx, dbPool, riverClient, orderID, "dev@example.com", 590, false)
	if err != nil {
		log.Fatalf("create order failed: %v", err)
	}
	fmt.Printf("สร้างออเดอร์ %s สำเร็จ (duplicate=%v)\n", orderID, skipped)

	// Wait for 2 completed events (receipt + periodic health check).
	completed := 0
	timeout := time.After(5 * time.Second)
	for completed < 2 {
		select {
		case ev := <-subscribeChan:
			fmt.Printf("[Event] kind=%s job_kind=%s state=%s\n", ev.Kind, ev.Job.Kind, ev.Job.State)
			completed++
		case <-timeout:
			log.Fatalf("timed out waiting for jobs")
		}
	}
}
{% endhighlight %}

## 5. เขียน Unit Test ยืนยัน Rollback, Unique และ JobCancel

ลองสร้างไฟล์ `main_test.go` เพื่อพิสูจน์ 4 พฤติกรรมหลักแบบอัตโนมัติ:

1. เมื่อ transaction rollback ทั้ง `orders` และ `river_job` ต้องมีจำนวนเป็น `0`
2. เมื่อ commit แล้ว worker ต้องทำงานจริง
3. เมื่อแทรกงานซ้ำด้วย `OrderID` เดิม `UniqueSkippedAsDuplicate` ต้องเป็น `true` และงานถูกประมวลผลเพียง `1` ครั้ง
4. เมื่อยอดเงินติดลบ `river.JobCancel` ต้องเปลี่ยนสถานะเป็น `cancelled` ทันทีโดยไม่ retry

{% highlight go %}
package main

import (
	"context"
	"path/filepath"
	"sync/atomic"
	"testing"
	"time"

	"github.com/riverqueue/river"
	"github.com/riverqueue/river/riverdriver/riversqlite"
	"github.com/riverqueue/river/rivertype"
)

func TestTransactionalEnqueueAndUnique(t *testing.T) {
	ctx := context.Background()
	dbPath := filepath.Join(t.TempDir(), "test.sqlite3")
	dsn := "file:" + dbPath + "?_pragma=busy_timeout(5000)&_pragma=foreign_keys(1)"

	dbPool, err := openAndMigrateDB(ctx, dsn)
	if err != nil {
		t.Fatalf("openAndMigrateDB: %v", err)
	}
	defer dbPool.Close()

	var processed atomic.Int64
	workers := river.NewWorkers()
	river.AddWorker(workers, &OrderReceiptWorker{Processed: &processed})

	riverClient, err := river.NewClient(riversqlite.New(dbPool), &river.Config{
		Queues: map[string]river.QueueConfig{
			"notifications": {MaxWorkers: 2},
		},
		Workers: workers,
	})
	if err != nil {
		t.Fatalf("NewClient: %v", err)
	}

	sub, cancel := riverClient.Subscribe(river.EventKindJobCompleted, river.EventKindJobCancelled)
	defer cancel()

	if err := riverClient.Start(ctx); err != nil {
		t.Fatalf("Start: %v", err)
	}
	defer riverClient.Stop(ctx)

	// 1. Rollback must not insert either order row or River job.
	_, err = createOrderWithReceiptJob(ctx, dbPool, riverClient, "ORD-ROLLBACK", "fail@example.com", 100, true)
	if err == nil {
		t.Fatal("expected rollback error")
	}

	var orderCount int
	if err := dbPool.QueryRowContext(ctx, `SELECT COUNT(*) FROM orders WHERE id = 'ORD-ROLLBACK'`).Scan(&orderCount); err != nil {
		t.Fatal(err)
	}
	if orderCount != 0 {
		t.Fatalf("expected 0 rolled back orders, got %d", orderCount)
	}

	jobs, err := riverClient.JobList(ctx, river.NewJobListParams().Kinds("order_receipt"))
	if err != nil {
		t.Fatal(err)
	}
	if len(jobs.Jobs) != 0 {
		t.Fatalf("expected 0 jobs after rollback, got %d", len(jobs.Jobs))
	}

	// 2. Commit inserts both order and job, and executes once.
	dup, err := createOrderWithReceiptJob(ctx, dbPool, riverClient, "ORD-1001", "user@example.com", 590, false)
	if err != nil {
		t.Fatalf("commit order: %v", err)
	}
	if dup {
		t.Fatal("first insert should not be duplicate")
	}

	// 3. Duplicate OrderID with same unique key is skipped cleanly.
	tx, err := dbPool.BeginTx(ctx, nil)
	if err != nil {
		t.Fatal(err)
	}
	defer tx.Rollback()
	dupRes, err := riverClient.InsertTx(ctx, tx, OrderReceiptArgs{
		OrderID:   "ORD-1001",
		UserEmail: "different@example.com",
		AmountTHB: 590,
	}, nil)
	if err != nil {
		t.Fatalf("duplicate InsertTx: %v", err)
	}
	if !dupRes.UniqueSkippedAsDuplicate {
		t.Fatal("expected duplicate job with same OrderID to be skipped")
	}
	if err := tx.Commit(); err != nil {
		t.Fatal(err)
	}

	select {
	case ev := <-sub:
		if ev.Kind != river.EventKindJobCompleted {
			t.Fatalf("expected completed event, got %s", ev.Kind)
		}
	case <-time.After(5 * time.Second):
		t.Fatal("timed out waiting for order_receipt job")
	}

	if got := processed.Load(); got != 1 {
		t.Fatalf("expected processed=1, got %d", got)
	}

	// 4. Invalid amount triggers JobCancel without retry.
	_, err = riverClient.Insert(ctx, OrderReceiptArgs{
		OrderID:   "ORD-CANCEL",
		UserEmail: "bad@example.com",
		AmountTHB: -10,
	}, nil)
	if err != nil {
		t.Fatal(err)
	}

	select {
	case ev := <-sub:
		if ev.Kind != river.EventKindJobCancelled || ev.Job.State != rivertype.JobStateCancelled {
			t.Fatalf("expected cancelled job, got kind=%s state=%s", ev.Kind, ev.Job.State)
		}
	case <-time.After(5 * time.Second):
		t.Fatal("timed out waiting for cancelled job")
	}
}
{% endhighlight %}

รันทดสอบด้วยคำสั่ง:

{% highlight shell %}
go test -v ./... && go run .
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
=== RUN   TestTransactionalEnqueueAndUnique
[Worker] ส่งใบเสร็จออเดอร์ ORD-1001 ไปที่ user@example.com (ยอด 590 บาท, attempt=1)
--- PASS: TestTransactionalEnqueueAndUnique (1.32s)
PASS
ok  	riverdemo	1.789s
สร้างออเดอร์ ORD-1797904934060320000 สำเร็จ (duplicate=false)
[Worker] ส่งใบเสร็จออเดอร์ ORD-1797904934060320000 ไปที่ dev@example.com (ยอด 590 บาท, attempt=1)
[Event] kind=job_completed job_kind=order_receipt state=completed
[Periodic] ตรวจสุขภาพคิวสำเร็จ (job_id=2)
[Event] kind=job_completed job_kind=health_check state=completed
{% endhighlight %}

## ข้อแนะนำเมื่อนำไปใช้ใน Production

- **ใช้ PostgreSQL (`riverpgxv5`) สำหรับระบบที่มี throughput สูง**: PostgreSQL รองรับ `LISTEN/NOTIFY` ทำให้ River หยิบงานได้แทบจะทันทีโดยไม่ต้อง poll ถี่ และรองรับ concurrency จากหลาย worker node พร้อมกันผ่าน `SKIP LOCKED`
- **ทำ Graceful Shutdown เสมอ**: เรียก `riverClient.Stop(ctx)` เมื่อรับสัญญาณ `SIGINT`/`SIGTERM` เพื่อให้ worker ที่กำลังทำงานอยู่เคลียร์งานให้จบก่อนปิดโปรเซส (หรือคืน `river.JobSnooze(0)` กรณีงานยาวถูก interrupt)
- **เปิดใช้ River UI (`riverui`)**: หากต้องการหน้าเว็บสำหรับดูคิว ค้นหางานที่ failed และกด retry ด้วยมือ สามารถต่อ `riverui` เข้ากับฐานข้อมูลเดียวกันได้ทันทีโดยไม่ต้องแก้โค้ด worker
- **ใช้ Test Isolation ได้ง่าย**: ด้วย `riversqlite` ร่วมกับ `t.TempDir()` หรือ `rivertest` เราสามารถทดสอบ transactional job flow ใน CI ได้เร็วและเสถียรโดยไม่ต้องพึ่ง external service

## สรุป

`River` เป็นตัวเลือกที่ลงตัวมากสำหรับ Go backend ที่ต้องการความน่าเชื่อถือระดับ ACID Transaction ในการส่งต่อ Background Job โดยไม่ต้องดูแลโครงสร้างพื้นฐานอย่าง Redis เพิ่มเติม โค้ดอ่านง่ายด้วย Go Generics มีฟีเจอร์ครบตั้งแต่ Deduplication (`UniqueOpts`), Retry, `JobCancel`, `PeriodicJobs` ไปจนถึง `Subscribe` events ใครที่กำลังวางสถาปัตยกรรมระบบ Queue ใน Go ที่ใช้ PostgreSQL หรือ SQLite อยู่แล้ว แนะนำให้ลองนำไปใช้งานดูครับ
