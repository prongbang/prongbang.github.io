---
layout: post
title: "[Golang] จัดตารางงาน Background ด้วย gocron v2: Cron, Singleton, Monitor และ FakeClock Test"
short_description: "แนะนำ go-co-op/gocron v2 ไลบรารี Task & Cron Scheduler ยอดนิยมสำหรับภาษา Go รองรับ Duration/Cron/Daily/OneTime Jobs, SingletonMode, EventListeners, MonitorStatus, Dynamic Update และทดสอบแบบ Deterministic ด้วย FakeClock"
date: 2026-12-23 09:05:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/32.png
author: "Devไปวันๆ"
---

ในการพัฒนา Backend Service ด้วยภาษา Go เรามักจะมีงานที่ต้องรันตามรอบเวลาเป็นประจำ (Periodic / Scheduled Tasks) เช่น ซิงก์ข้อมูลคลังสินค้าทุก 5 นาที ส่งอีเมลสรุปยอดขายตอน 18:00 น. ล้างข้อมูล temp กลางดึก หรือยิง Heartbeat เช็กสถานะระบบ หากใช้แค่ `time.Ticker` ดิบ ๆ ใน Go มักเจอปัญหาที่ต้องเขียนจัดการเองหลายจุด ทั้งการแปลง Timezone, การป้องกันไม่ให้งานรอบใหม่ซ้อนทับกับรอบเดิมที่ยังทำไม่เสร็จ, การดัก Panic, การแก้ไขตารางงานระหว่างรัน รวมถึงการทำ Graceful Shutdown

**`gocron v2`** (`go-co-op/gocron/v2`) เป็นไลบรารี In-Process Job Scheduler ยอดนิยมสำหรับภาษา Go (MIT License) ที่ออกแบบสถาปัตยกรรมใหม่ทั้งหมดในเวอร์ชัน v2 ให้ปลอดภัยต่อ Concurrency (ผ่าน Go race detector), แยก `JobDefinition` ออกจาก `Task` อย่างชัดเจน, รองรับ Timezone, Event Listeners, Metrics Monitor, Distributed Locker และทดสอบเวลาได้ทันทีด้วย `clockwork.FakeClock`

Repository: [github.com/go-co-op/gocron](https://github.com/go-co-op/gocron)

## gocron v2 คืออะไร และมีอะไรใหม่จากเดิม

`gocron v2` (`github.com/go-co-op/gocron/v2`) แตกต่างจากงานประเภท Persistent Distributed Queue อย่าง `River` หรือ `Asynq` ตรงที่ `gocron` เน้นการทำงานเป็น **In-Process Task & Cron Scheduler** ไม่ต้องพึ่งพาฐานข้อมูลภายนอกในการเก็บคิว แต่สามารถต่อ `DistributedLocker` หรือ `Elector` เพิ่มได้เมื่อรันหลาย instance:

- **Job Definitions หลากหลายและอ่านง่าย**: มีตัวช่วยสร้างตารางเวลาครบทั้ง `DurationJob`, `DurationRandomJob`, `CronJob` (รองรับแบบมีวินาทีและมาตรฐาน 5 ช่อง), `DailyJob`, `WeeklyJob`, `MonthlyJob` และ `OneTimeJob`
- **Type-Safe Task & Context Injection**: ส่งฟังก์ชันพร้อมพารามิเตอร์ผ่าน `gocron.NewTask(fn, args...)` และถ้าพารามิเตอร์ตัวแรกของฟังก์ชันเป็น `context.Context` ตัว `gocron` จะส่ง job context (ซึ่งจะถูก cancel อัตโนมัติเมื่อ `Shutdown`) เข้าไปให้ทันที
- **Concurrency & Overlap Control**: ป้องกันงานซ้อนทับด้วย `WithSingletonMode` หรือจำกัดจำนวนงานพร้อมกันทั้ง scheduler ด้วย `WithLimitConcurrentJobs` เลือกได้ทั้ง `LimitModeReschedule` (ข้ามรอบที่ชนแล้วเลื่อนไปรอบถัดไป) และ `LimitModeWait` (เข้าคิวรอ) รวมถึง `WithIntervalFromCompletion()` เพื่อเริ่มนับรอบถัดไปหลังงานเก่าจบลงจริง ๆ
- **Event Listeners & Observability (`MonitorStatus`)**: มี hook `BeforeJobRuns`, `AfterJobRuns`, `AfterJobRunsWithError` และ `AfterJobRunsWithPanic` ให้จับ error/panic ได้ครบ พร้อม interface `MonitorStatus` สำหรับส่ง metrics เข้า Prometheus/OpenTelemetry
- **Dynamic Lifecycle & Deterministic Testing**: สั่ง `Update`, `RemoveJob`, `RemoveByTags`, `RunNow`, ดู `NextRuns(n)`, ทำ `ShutdownWithContext(ctx)` และฉีด `WithClock(clockwork.NewFakeClock())` เพื่อทดสอบงานที่ตั้งเวลาไว้อีก 10 นาทีหรือข้ามวันได้ในระดับมิลลิวินาที

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`**, **`github.com/go-co-op/gocron/v2 v2.23.2`**, **`github.com/google/uuid v1.6.0`** และ **`github.com/jonboulle/clockwork v0.5.0`**

สร้าง Go module และติดตั้ง package:

{% highlight shell %}
mkdir gocron_demo && cd gocron_demo
go mod init gocron_demo
go get github.com/go-co-op/gocron/v2@latest
{% endhighlight %}

## 1. สร้าง MonitorStatus สำหรับเก็บ Metrics ของ Job

ก่อนสร้าง Scheduler เราสามารถ implement interface `gocron.MonitorStatus` เพื่อบันทึกสถานะ (`Success` / `Fail`), duration และ error ของทุกงานที่ถูกรันในที่เดียว (ใน production สามารถส่งต่อไปยัง Prometheus counter/histogram หรือ OpenTelemetry ได้):

{% highlight go %}
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"sync"
	"sync/atomic"
	"time"

	"github.com/go-co-op/gocron/v2"
	"github.com/google/uuid"
)

// JobMetricsMonitor implements gocron.MonitorStatus to track job counts and durations.
type JobMetricsMonitor struct {
	mu      sync.Mutex
	records []string
}

func (m *JobMetricsMonitor) IncrementJob(id uuid.UUID, name string, tags []string, status gocron.JobStatus) {
	m.mu.Lock()
	defer m.mu.Unlock()
	m.records = append(m.records, fmt.Sprintf("metric name=%s status=%s tags=%v", name, status, tags))
}

func (m *JobMetricsMonitor) RecordJobTiming(startTime, endTime time.Time, id uuid.UUID, name string, tags []string) {
	m.mu.Lock()
	defer m.mu.Unlock()
	m.records = append(m.records, fmt.Sprintf("timing name=%s duration=%s", name, endTime.Sub(startTime).Round(time.Millisecond)))
}

func (m *JobMetricsMonitor) RecordJobTimingWithStatus(
	startTime, endTime time.Time,
	id uuid.UUID,
	name string,
	tags []string,
	status gocron.JobStatus,
	err error,
) {
	m.mu.Lock()
	defer m.mu.Unlock()
	m.records = append(m.records, fmt.Sprintf(
		"timing_status name=%s status=%s duration=%s err=%v",
		name, status, endTime.Sub(startTime).Round(time.Millisecond), err,
	))
}

func (m *JobMetricsMonitor) Snapshot() []string {
	m.mu.Lock()
	defer m.mu.Unlock()
	out := make([]string, len(m.records))
	copy(out, m.records)
	return out
}
{% endhighlight %}

## 2. ตั้งค่า Scheduler และ Job หลากหลายรูปแบบ

ในตัวอย่าง `main()` เราตั้งค่า Timezone เป็น `Asia/Bangkok` จำกัดงานพร้อมกันสูงสุด 4 งานด้วย `LimitModeWait` ผูก `MonitorStatus` และตั้ง `WithStopTimeout(5 * time.Second)` จากนั้นสร้างงาน 4 รูปแบบ:

1. **`DurationJob` + `WithSingletonMode(gocron.LimitModeReschedule)`**: รันทุก 250ms พร้อม `WithStartImmediately()` และดักฟังทั้งกรณีสำเร็จ (`AfterJobRuns`) และกรณี error (`AfterJobRunsWithError`)
2. **`CronJob("*/1 * * * * *", true)` + `WithLimitedRuns(1)`**: ใช้ cron format แบบ 6 ช่อง (มีวินาที) และจำกัดให้ทำงานแค่ 1 ครั้ง
3. **`DailyJob` + `NewAtTimes`**: รันทุกวันเวลา 09:00:00 และ 18:00:00 ตามเวลา `Asia/Bangkok` พร้อมเช็กเวลาล่วงหน้าด้วย `dailyJob.NextRuns(2)`
4. **`OneTimeJob`**: รันครั้งเดียวทันทีตอนเปิดแอปสำหรับงานอย่าง Warm-up Cache

ระหว่างที่ Scheduler ทำงาน เรายังสามารถอัปเดตตารางงานเดิมแบบ live ด้วย `scheduler.Update(...)` ลบงานตาม tag ด้วย `scheduler.RemoveByTags(...)` และปิดระบบอย่างปลอดภัยด้วย `scheduler.ShutdownWithContext(shutdownCtx)`:

{% highlight go %}
func main() {
	bkk, err := time.LoadLocation("Asia/Bangkok")
	if err != nil {
		log.Fatal(err)
	}

	monitor := &JobMetricsMonitor{}

	scheduler, err := gocron.NewScheduler(
		gocron.WithLocation(bkk),
		gocron.WithLimitConcurrentJobs(4, gocron.LimitModeWait),
		gocron.WithMonitorStatus(monitor),
		gocron.WithStopTimeout(5*time.Second),
	)
	if err != nil {
		log.Fatal(err)
	}

	var syncRuns atomic.Int64

	// 1. DurationJob with SingletonMode (skip overlap) & Event Listeners
	syncJob, err := scheduler.NewJob(
		gocron.DurationJob(250*time.Millisecond),
		gocron.NewTask(func(ctx context.Context, source string) error {
			n := syncRuns.Add(1)
			fmt.Printf("[SyncJob] round=%d source=%s\n", n, source)
			if n == 2 {
				return errors.New("temporary upstream timeout")
			}
			select {
			case <-time.After(80 * time.Millisecond):
				return nil
			case <-ctx.Done():
				return ctx.Err()
			}
		}, "warehouse-api"),
		gocron.WithName("inventory-sync"),
		gocron.WithTags("sync", "critical"),
		gocron.WithSingletonMode(gocron.LimitModeReschedule),
		gocron.WithStartAt(gocron.WithStartImmediately()),
		gocron.WithEventListeners(
			gocron.AfterJobRuns(func(id uuid.UUID, name string) {
				fmt.Printf("[Event] %s (%s) succeeded\n", name, id.String()[:8])
			}),
			gocron.AfterJobRunsWithError(func(id uuid.UUID, name string, err error) {
				fmt.Printf("[Event] %s (%s) failed: %v\n", name, id.String()[:8], err)
			}),
		),
	)
	if err != nil {
		log.Fatal(err)
	}

	// 2. CronJob with seconds & limited runs
	_, err = scheduler.NewJob(
		gocron.CronJob("*/1 * * * * *", true),
		gocron.NewTask(func() {
			fmt.Println("[CronJob] heartbeat tick")
		}),
		gocron.WithName("heartbeat"),
		gocron.WithTags("health"),
		gocron.WithLimitedRuns(1),
	)
	if err != nil {
		log.Fatal(err)
	}

	// 3. DailyJob scheduled for 09:00 and 18:00 Asia/Bangkok
	dailyJob, err := scheduler.NewJob(
		gocron.DailyJob(1, gocron.NewAtTimes(
			gocron.NewAtTime(9, 0, 0),
			gocron.NewAtTime(18, 0, 0),
		)),
		gocron.NewTask(func(reportType string) {
			fmt.Printf("[DailyJob] generating %s report\n", reportType)
		}, "EOD-summary"),
		gocron.WithName("daily-report"),
		gocron.WithTags("reporting"),
	)
	if err != nil {
		log.Fatal(err)
	}

	// 4. OneTimeJob running immediately
	_, err = scheduler.NewJob(
		gocron.OneTimeJob(gocron.OneTimeJobStartImmediately()),
		gocron.NewTask(func() {
			fmt.Println("[OneTimeJob] cache warmed up")
		}),
		gocron.WithName("cache-warmup"),
	)
	if err != nil {
		log.Fatal(err)
	}

	scheduler.Start()

	nextRuns, err := dailyJob.NextRuns(2)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("DailyJob (%v) next 2 runs: %s, %s\n",
		dailyJob.Tags(),
		nextRuns[0].Format(time.RFC3339),
		nextRuns[1].Format(time.RFC3339),
	)

	time.Sleep(650 * time.Millisecond)

	// Dynamically update interval and remove tagged jobs
	if _, err := scheduler.Update(
		syncJob.ID(),
		gocron.DurationJob(500*time.Millisecond),
		gocron.NewTask(func(ctx context.Context, source string) error {
			fmt.Printf("[SyncJob] updated schedule source=%s\n", source)
			return nil
		}, "warehouse-api-v2"),
		gocron.WithName("inventory-sync"),
		gocron.WithTags("sync"),
	); err != nil {
		log.Fatal(err)
	}
	scheduler.RemoveByTags("health")

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	if err := scheduler.ShutdownWithContext(shutdownCtx); err != nil {
		log.Fatal(err)
	}

	fmt.Println("Monitor records:", len(monitor.Snapshot()))
}
{% endhighlight %}

## 3. เลือก LimitMode และ Singleton ให้เหมาะกับงาน

เวลาตั้ง `WithSingletonMode(...)` หรือ `WithLimitConcurrentJobs(...)` ตัว `gocron v2` มีโหมดให้เลือก 2 แบบ ซึ่งส่งผลกับพฤติกรรมของงานต่างกันชัดเจน:

| Mode | พฤติกรรมเมื่อชน Limit / งานเก่ายังไม่เสร็จ | เหมาะกับงานแบบไหน |
| --- | --- | --- |
| `gocron.LimitModeReschedule` | ข้ามรอบที่ชนแล้วเลื่อนไปรอบถัดไป ไม่ต่อคิวสะสม | งาน Poll ข้อมูล, Sync สถานะ, Heartbeat ที่ถ้ารอบเก่าช้าก็ข้ามรอบใหม่ไปได้เลย |
| `gocron.LimitModeWait` | ต่อคิวรอจนกว่า slot จะว่าง (เช็กคิวได้ผ่าน `JobsWaitingInQueue()`) | งานที่ห้ามข้ามรอบและใช้เวลาสั้นกว่าคาบเวลาเสมอ (ระวังคิวสะสมหากงานช้ากว่า interval) |

นอกจากนี้หากต้องการให้ระบบเริ่มนับเวลาหน่วงรอบถัดไป **หลังจากงานรอบก่อนหน้าจบลง** แทนการนับตามรอบเวลาคงที่ ให้ใส่ `gocron.WithIntervalFromCompletion()` เพิ่มใน `NewJob`

## 4. เขียน Unit Test แบบ Deterministic ด้วย FakeClock และ Race Detector

จุดแข็งมากของ `gocron v2` คือการออกแบบให้ฉีด `clockwork.Clock` ผ่าน `gocron.WithClock(...)` ได้ ทำให้เราสามารถทดสอบ Job ที่ตั้งเวลาไว้ทุก 10 นาที หรือทดสอบ `AfterJobRunsWithPanic` และ `LimitModeReschedule` ได้ทันทีใน `main_test.go` โดยไม่ต้องรอเวลาจริง:

{% highlight go %}
package main

import (
	"context"
	"errors"
	"sync/atomic"
	"testing"
	"time"

	"github.com/go-co-op/gocron/v2"
	"github.com/google/uuid"
	"github.com/jonboulle/clockwork"
)

func TestSchedulerWithFakeClockAndMonitor(t *testing.T) {
	fakeClock := clockwork.NewFakeClockAt(time.Date(2026, 12, 23, 8, 59, 50, 0, time.UTC))
	monitor := &JobMetricsMonitor{}

	s, err := gocron.NewScheduler(
		gocron.WithClock(fakeClock),
		gocron.WithLocation(time.UTC),
		gocron.WithMonitorStatus(monitor),
	)
	if err != nil {
		t.Fatalf("new scheduler: %v", err)
	}
	defer func() { _ = s.Shutdown() }()

	var count atomic.Int64
	doneCh := make(chan struct{}, 5)

	_, err = s.NewJob(
		gocron.DurationJob(10*time.Minute),
		gocron.NewTask(func(ctx context.Context) error {
			n := count.Add(1)
			doneCh <- struct{}{}
			if n == 2 {
				return errors.New("simulated failure")
			}
			return nil
		}),
		gocron.WithName("periodic-check"),
		gocron.WithTags("test"),
	)
	if err != nil {
		t.Fatalf("new job: %v", err)
	}

	s.Start()

	// Advance fake clock by 10m -> 1st run
	fakeClock.BlockUntilContext(t.Context(), 1)
	fakeClock.Advance(10 * time.Minute)
	select {
	case <-doneCh:
	case <-time.After(2 * time.Second):
		t.Fatal("timed out waiting for 1st job run")
	}

	// Advance fake clock by 10m -> 2nd run (returns error)
	fakeClock.Advance(10 * time.Minute)
	select {
	case <-doneCh:
	case <-time.After(2 * time.Second):
		t.Fatal("timed out waiting for 2nd job run")
	}

	if got := count.Load(); got != 2 {
		t.Fatalf("expected 2 runs, got %d", got)
	}

	// Wait briefly for monitor updates to flush
	deadline := time.Now().Add(2 * time.Second)
	for time.Now().Before(deadline) {
		if len(monitor.Snapshot()) >= 2 {
			break
		}
		time.Sleep(10 * time.Millisecond)
	}
	if recs := monitor.Snapshot(); len(recs) < 2 {
		t.Fatalf("expected at least 2 monitor records, got %d", len(recs))
	}
}

func TestPanicRecoveryAndSingletonReschedule(t *testing.T) {
	s, err := gocron.NewScheduler()
	if err != nil {
		t.Fatalf("new scheduler: %v", err)
	}
	defer func() { _ = s.Shutdown() }()

	panicRecovered := make(chan any, 1)
	started := make(chan struct{})
	release := make(chan struct{})
	var runs atomic.Int64

	// Singleton job with LimitModeReschedule skips overlapping RunNow
	job, err := s.NewJob(
		gocron.DurationJob(time.Hour),
		gocron.NewTask(func() {
			if runs.Add(1) == 1 {
				close(started)
				<-release
			}
		}),
		gocron.WithSingletonMode(gocron.LimitModeReschedule),
	)
	if err != nil {
		t.Fatalf("new singleton job: %v", err)
	}

	// Panic listener catches panicking tasks safely
	panicJob, err := s.NewJob(
		gocron.OneTimeJob(gocron.OneTimeJobStartImmediately()),
		gocron.NewTask(func() {
			panic("unexpected nil config")
		}),
		gocron.WithName("panic-job"),
		gocron.WithEventListeners(
			gocron.AfterJobRunsWithPanic(func(id uuid.UUID, name string, recoverData any) {
				panicRecovered <- recoverData
			}),
		),
	)
	if err != nil {
		t.Fatalf("new panic job: %v", err)
	}
	_ = panicJob

	s.Start()

	select {
	case got := <-panicRecovered:
		if got != "unexpected nil config" {
			t.Fatalf("unexpected panic payload: %v", got)
		}
	case <-time.After(2 * time.Second):
		t.Fatal("timed out waiting for panic recovery listener")
	}

	if err := job.RunNow(); err != nil {
		t.Fatalf("first RunNow: %v", err)
	}
	<-started

	// Triggering again while running should be rescheduled/skipped, not run concurrently
	_ = job.RunNow()
	time.Sleep(50 * time.Millisecond)
	close(release)

	if got := runs.Load(); got != 1 {
		t.Fatalf("expected 1 run due to singleton reschedule, got %d", got)
	}
}
{% endhighlight %}

รันทดสอบพร้อม Race Detector และรันโปรแกรมตัวอย่าง:

{% highlight shell %}
go test -v -race -count=1 ./... && go run .
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
=== RUN   TestSchedulerWithFakeClockAndMonitor
--- PASS: TestSchedulerWithFakeClockAndMonitor (0.00s)
=== RUN   TestPanicRecoveryAndSingletonReschedule
--- PASS: TestPanicRecoveryAndSingletonReschedule (0.05s)
PASS
ok  	gocron_demo	1.435s
DailyJob ([reporting]) next 2 runs: 2026-12-23T18:00:00+07:00, 2026-12-24T09:00:00+07:00
[OneTimeJob] cache warmed up
[SyncJob] round=1 source=warehouse-api
[Event] inventory-sync (d8678d39) succeeded
[SyncJob] round=2 source=warehouse-api
[Event] inventory-sync (d8678d39) failed: temporary upstream timeout
[CronJob] heartbeat tick
[SyncJob] round=3 source=warehouse-api
[Event] inventory-sync (d8678d39) succeeded
Monitor records: 5
{% endhighlight %}

## ข้อแนะนำเมื่อนำไปใช้ใน Production

- **ใช้ `context.Context` ใน Task เสมอสำหรับงาน I/O**: เมื่อรับ `ctx context.Context` เป็นพารามิเตอร์ตัวแรกของ `NewTask` ตัว `gocron` จะ cancel context ทันทีที่เรียก `Shutdown()` หรือ `ShutdownWithContext()` ช่วยให้ HTTP request หรือ database query หยุดทำงานตาม timeout ที่ตั้งไว้ได้สะอาด
- **กำหนด `WithStopTimeout` ให้สอดคล้องกับ Kubernetes / Systemd Termination Grace Period**: ค่า default stop timeout อยู่ที่ 10 วินาที หากงานในระบบใช้เวลานานกว่านั้นควรปรับเพิ่มหรือใช้ `ShutdownWithContext` เพื่อให้เคลียร์งานทัน
- **กรณีรันหลาย Replica ให้ต่อ `WithDistributedLocker` หรือ `WithDistributedElector`**: `gocron` ทำงานแบบ in-memory ต่อ 1 โปรเซส หาก Deploy หลาย Pod บน Kubernetes และไม่ต้องการให้งานเดียวกันรันซ้ำทุก Pod สามารถเสียบ Locker (เช่น Redis/Postgres locker) หรือ Elector เข้ากับ Scheduler ได้ทันที
- **แยก In-Process Scheduler ออกจาก Durable Job Queue**: ถ้างานต้องรับประกันการทำซ้ำแม้เซิร์ฟเวอร์ดับกลางคัน (At-Least-Once Persistence) แนะนำให้ใช้ `gocron` เป็นตัวตั้งเวลาเพื่อยิงเข้า Durable Queue อย่าง `River` หรือ `Asynq` อีกทีหนึ่ง

## สรุป

`gocron v2` (`github.com/go-co-op/gocron/v2`) เป็นตัวเลือกมาตรฐานที่สะอาด ปลอดภัย และยืดหยุ่นมากสำหรับการจัดการงานตามตารางเวลาในภาษา Go ครบตั้งแต่ `DurationJob`, `CronJob`, `DailyJob`, `OneTimeJob` การควบคุมการชนกันด้วย `SingletonMode`, ระบบ `EventListeners` และ `MonitorStatus` ไปจนถึงการทดสอบด้วย `FakeClock` โดยไม่ต้องพึ่งโครงสร้างพื้นฐานเพิ่มเติม ใครที่ยังใช้ `time.Ticker` จัดการ cron เองอยู่ แนะนำให้ลองเปลี่ยนมาใช้ `gocron v2` ดูครับ
