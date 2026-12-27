---
layout: post
title: "[Golang] แคชระดับ Production ความเร็วสูงด้วย Otter v2 (W-TinyLFU, Singleflight และ Async Refresh)"
short_description: "เจาะลึก github.com/maypok86/otter/v2 (v2.4.0) ไลบรารี In-Memory Cache ประสิทธิภาพสูงสำหรับภาษา Go ที่ออกแบบใหม่ด้วย Options struct, Adaptive W-TinyLFU, Hierarchical Timing Wheel TTL, Singleflight ป้องกัน Cache Stampede, Async Refresh-After-Write, Weighted Eviction, Atomic Compute และ Snapshot Persistence"
date: 2026-12-27 09:05:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/34.png
author: "Devไปวันๆ"
---

เวลาเขียนระบบ Backend ด้วยภาษา Go เพื่อลดโหลด Database หรือ Third-party API เรามักนึกถึง Redis เป็นอันดับแรก แต่ในหลายงานที่ Latency ต้องต่ำระดับ Nanosecond/Microsecond และข้อมูลอยู่ในหน่วยความจำของแต่ละ Process ได้ การมี **In-Memory Cache** ที่ปลอดภัยต่อ Concurrency สูง ๆ คือหัวใจสำคัญ ซึ่งถ้าใช้แค่ `sync.Map` หรือเขียน `map` + `sync.RWMutex` เอง เราก็จะไม่มีทั้งระบบจำกัดขนาด (Eviction), TTL, Stampede Protection หรือ Metrics และมักเจอ Lock Contention เมื่อ Goroutine วิ่งพร้อมกันจำนวนมาก

**`Otter v2`** (`github.com/maypok86/otter/v2`) เป็นไลบรารี **In-Memory Cache** ประสิทธิภาพสูงสำหรับภาษา Go (Apache-2.0 License) ที่ได้แรงบันดาลใจจาก Caffeine ของ Java โดยใน **v2** ได้ยกเครื่องสถาปัตยกรรมใหม่ทั้งหมด เปลี่ยนมาใช้ `otter.Options[K, V]` แบบเปิดเฉพาะฟีเจอร์ที่ใช้ (Zero/near-zero overhead สำหรับฟีเจอร์ที่ไม่ได้เปิด), ใช้ **Adaptive W-TinyLFU** เพื่อเพิ่ม Hit Ratio, จัดการ TTL ด้วย **Hierarchical Timing Wheel**, มี **Singleflight** ป้องกัน Cache Stampede ในตัว ไปจนถึง Async Refresh และ Snapshot ลงไฟล์

Repository: [github.com/maypok86/otter](https://github.com/maypok86/otter) | Docs: [maypok86.github.io/otter](https://maypok86.github.io/otter/user-guide/v2/getting-started/)

## Otter v2 คืออะไร และต่างจาก Cache ทั่วไปอย่างไร

ปัญหาคลาสสิกของ Cache แบบ LRU ทั่วไปคือ **Scan Resistance ต่ำ** (เช่น มี Batch Job มากวาดข้อมูลที่อ่านแค่ครั้งเดียว จนข้อมูล Hot Key ถูกเตะออกหมด) และ **Lock Contention** จาก Global Mutex ที่บล็อกทั้งอ่านและเขียนพร้อมกัน `Otter v2` แก้ปัญหาเหล่านี้ด้วยสถาปัตยกรรมเฉพาะทาง:

| ความสามารถ | `sync.Map` / Basic LRU | `Otter v2` (`maypok86/otter/v2`) |
| --- | --- | --- |
| **Eviction Policy** | ไม่มี หรือเป็น LRU พื้นฐาน | **Adaptive W-TinyLFU** วัดทั้งความถี่และความใหม่ ปรับตัวตาม Workload |
| **TTL Expiration** | มักต้องมี Goroutine กวาดทั้ง Map | **Hierarchical Timing Wheel** รองรับ `ExpiryCreating`, `ExpiryWriting`, `ExpiryAccessing` (Sliding TTL) |
| **Stampede Protection** | ต้องต่อ `singleflight` แยกเอง | Built-in coalescing ใน `Get` / `BulkGet` พร้อมแยก `otter.ErrNotFound` |
| **Stale-While-Revalidate** | ต้องเขียน Goroutine เอง | มี `RefreshCalculator` โหลดค่าใหม่เบื้องหลังทันทีโดยไม่บล็อก Request |
| **Cost / Weight Eviction** | นับได้แค่จำนวน Key | มี `MaximumWeight` + `Weigher` จำกัดหน่วยความจำตามขนาดจริง (เช่น `len(bytes)`) |
| **Observability & Snapshot** | ไม่มีในตัว | มี `stats.NewCounter()`, `OnDeletion` และ `SaveCacheToFile` / `LoadCacheFromFile` |

## ติดตั้งและเตรียมโปรเจคทดสอบ

`Otter v2` รองรับ **Go 1.24 ขึ้นไป** (ตามนโยบายรองรับ 2 Minor Versions ล่าสุดของ Go) ตัวอย่างและ Unit Test ทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`** และ **`github.com/maypok86/otter/v2 v2.4.0`** ผ่าน `go vet`, `go run .` และ `go test -v -race ./...`

เริ่มต้นสร้างโปรเจคและติดตั้งแพ็กเกจ:

{% highlight shell %}
mkdir otter_demo && cd otter_demo
go mod init otter_demo
go get github.com/maypok86/otter/v2@latest
{% endhighlight %}

## 1. เริ่มใช้งาน Cache, TTL และ `StatsRecorder`

ใน Otter v2 การสร้าง Cache ทำผ่าน `otter.New(&otter.Options[K, V]{...})` หรือ `otter.Must(...)` (Panic ทันทีหาก Config ผิด เช่น ใส่ `MaximumSize` คู่กับ `MaximumWeight` ซึ่งห้ามใช้พร้อมกัน):

- **`ExpiryWriting(d)`**: หมดอายุหลังจากถูกเขียนหรืออัปเดตล่าสุด (เหมาะกับข้อมูลที่ต้องการ Freshness ตามเวลาที่เขียน)
- **`ExpiryAccessing(d)`**: Sliding TTL ต่ออายุอัตโนมัติทุกครั้งที่มีการอ่านหรือเขียน (เหมาะกับ Session)
- **`ExpiryCreating(d)`**: หมดอายุหลังจากสร้างครั้งแรกเท่านั้น แม้มีการอัปเดตก็ไม่ยืดเวลา
- **`Expiry*Func(...)`**: กำหนด TTL แยกเป็นราย Entry ได้แบบ Dynamic

{% highlight go %}
package main

import (
	"fmt"
	"time"

	"github.com/maypok86/otter/v2"
	"github.com/maypok86/otter/v2/stats"
)

type UserProfile struct {
	ID   string
	Name string
	Tier string
}

func basicExample() {
	counter := stats.NewCounter()
	profileCache := otter.Must(&otter.Options[string, UserProfile]{
		MaximumSize:      10_000,
		ExpiryCalculator: otter.ExpiryWriting[string, UserProfile](5 * time.Minute),
		StatsRecorder:    counter,
	})

	profileCache.Set("u:1", UserProfile{ID: "u:1", Name: "Somchai", Tier: "pro"})

	if p, ok := profileCache.GetIfPresent("u:1"); ok {
		s := profileCache.Stats()
		fmt.Printf("Hit: %+v (hitRatio=%.2f)\n", p, s.HitRatio())
	}
}
{% endhighlight %}

หมายเหตุสำคัญสำหรับคนที่ย้ายมาจาก Otter v1: ใน v2 เมธอดอ่านค่าแบบไม่โหลดเพิ่มเปลี่ยนชื่อเป็น **`GetIfPresent(key)`** และถ้าต้องการอ่าน Metadata อย่างเวลาหมดอายุ (`ExpiresAt()`) หรือน้ำหนัก (`Weight`) ให้ใช้ `GetEntry(key)` หรือ `GetEntryQuietly(key)`

## 2. ป้องกัน Cache Stampede ด้วย `Get`, `BulkGet` และ `ErrNotFound`

เมื่อ Hot Key หมดอายุพร้อมกันแล้วมี 1,000 Requests ยิงเข้ามาพร้อมกัน ถ้าระบบไม่มี Coalescing ตัว Database จะโดนยิงซ้ำ 1,000 ครั้ง (Cache Stampede) ใน Otter v2 เพียงส่ง `otter.LoaderFunc` เข้าไปใน **`cache.Get(ctx, key, loader)`** ตัว Cache จะรวม Request ที่ขอ Key เดียวกันให้เรียก Loader เพียงครั้งเดียวโดยอัตโนมัติ

นอกจากนี้ยังมี **`otter.ErrNotFound`** สำหรับกรณีที่หาข้อมูลใน Database ไม่เจอ ซึ่ง Otter จะไม่นับเป็น `LoadFailures` ใน Stats และส่งต่อ Error ให้ Caller เช็คด้วย `errors.Is(err, otter.ErrNotFound)` ได้ทันที:

{% highlight go %}
var dbCalls atomic.Int32
loader := otter.LoaderFunc[string, UserProfile](func(ctx context.Context, key string) (UserProfile, error) {
	dbCalls.Add(1)
	time.Sleep(30 * time.Millisecond)
	if key == "u:missing" {
		return UserProfile{}, otter.ErrNotFound
	}
	return UserProfile{ID: key, Name: "Loaded-" + key, Tier: "free"}, nil
})

var wg sync.WaitGroup
for range 10 {
	wg.Add(1)
	go func() {
		defer wg.Done()
		_, _ = profileCache.Get(ctx, "u:42", loader)
	}()
}
wg.Wait()
fmt.Printf("Singleflight 10 concurrent Gets -> DB calls: %d\n", dbCalls.Load())
{% endhighlight %}

หากต้องดึงหลาย Key พร้อมกัน (เช่น `IN (...)` query ใน SQL) สามารถใช้ **`cache.BulkGet(ctx, keys, bulkLoader)`** โดย `BulkLoaderFunc` จะได้รับเฉพาะรายชื่อ Key ที่ **Cache Miss** เท่านั้น ไม่ต้องโหลด Key ที่มีอยู่ใน Cache ซ้ำ:

{% highlight go %}
bulkLoader := otter.BulkLoaderFunc[string, int](func(ctx context.Context, keys []string) (map[string]int, error) {
	res := make(map[string]int, len(keys))
	for _, k := range keys {
		res[k] = len(k) * 100
	}
	return res, nil
})

// หาก "a" อยู่ใน Cache แล้ว bulkLoader จะได้รับเฉพาะ ["bb", "ccc"]
values, err := intCache.BulkGet(ctx, []string{"a", "bb", "ccc"}, bulkLoader)
{% endhighlight %}

## 3. Refresh-After-Write แบบ Asynchronous ไม่บล็อก Latency

จุดเด่นที่ทำให้ `Otter v2` เหมาะกับ API Latency-sensitive มากคือ **`RefreshCalculator`** (เช่น `otter.RefreshWriting`) ซึ่งต่างจาก `ExpiryCalculator`:

- เมื่อเวลาผ่านเกณฑ์ Refresh (เช่น `3s`) แต่ยังไม่ถึงเวลา Expiry (`10s`) Request แรกที่เข้ามาจะได้ **ค่าเดิม (Stale Value) กลับไปทันที** โดยไม่ต้องรอ I/O
- พร้อมกันนั้น Otter จะสั่งเรียก `Loader.Reload` ใน Background Goroutine ให้แบบอัตโนมัติ (ถ้า Reload ล้มเหลว จะ Log และคงค่าเดิมไว้จนกว่าจะหมดอายุจริง)
- สำหรับการเขียน Unit Test สามารถส่ง `Clock` จำลองเข้าไปใน `otter.Options` เพื่อคุมเวลาได้แม่นยำโดยไม่ต้องใช้ `time.Sleep` รอ TTL จริง:

{% highlight go %}
cache := otter.Must(&otter.Options[string, string]{
	MaximumSize:       100,
	Clock:             fakeClock, // ใช้คุมเวลาใน Unit Test ได้ทันที
	ExpiryCalculator:  otter.ExpiryWriting[string, string](10 * time.Second),
	RefreshCalculator: otter.RefreshWriting[string, string](3 * time.Second),
})
{% endhighlight %}

## 4. Weighted Eviction, `OnDeletion`, Atomic `Compute` และ Snapshot

### 4.1 คุม Memory ตามขนาดจริงด้วย `MaximumWeight` + `Weigher`

กรณีเก็บ Payload ที่ขนาดไม่เท่ากัน (เช่น `[]byte` หรือ Response HTML) การจำกัดด้วยจำนวน Key (`MaximumSize`) อาจกิน RAM เกินคาด เราสามารถเปลี่ยนมาใช้ `MaximumWeight` คู่กับ `Weigher` และดักฟังเหตุการณ์ลบ/ดีดออกผ่าน **`OnDeletion`** ได้:

{% highlight go %}
blobCache := otter.Must(&otter.Options[string, []byte]{
	MaximumWeight: 100,
	Weigher: func(key string, value []byte) uint32 {
		return uint32(len(value))
	},
	OnDeletion: func(e otter.DeletionEvent[string, []byte]) {
		// e.Cause: CauseInvalidation, CauseReplacement, CauseOverflow, CauseExpiration
		fmt.Printf("deleted key=%s cause=%s wasEvicted=%v\n", e.Key, e.Cause, e.WasEvicted())
	},
})
{% endhighlight %}

### 4.2 แก้ไขค่าแบบ Atomic ด้วย `Compute` และทำ Snapshot ลงไฟล์

หากต้องการ Read-Modify-Write แบบ Atomic ต่อ Key (เช่น นับ Rate Limit หรือ Counter ต่อ Tenant) ให้ใช้ `cache.Compute` โดยคืนค่าคู่กับ `otter.ComputeOp` (`WriteOp`, `InvalidateOp`, หรือ `CancelOp`) และหากต้อง Restart Service โดยไม่อยากให้ Cache เย็น (Cold Cache) สามารถใช้ `SaveCacheToFile` / `LoadCacheFromFile` ซึ่งเขียนแบบ Atomic ผ่านไฟล์ชั่วคราวให้ทันที:

{% highlight go %}
quotaCache := otter.Must(&otter.Options[string, int]{
	MaximumSize: 1_000,
})

val, ok := quotaCache.Compute("api:tenant-1", func(old int, found bool) (int, otter.ComputeOp) {
	if !found {
		return 1, otter.WriteOp
	}
	return old + 1, otter.WriteOp
})
fmt.Printf("Compute result: val=%d ok=%v\n", val, ok)

// บันทึกและโหลด Cache Snapshot (เฉพาะ Cache ที่ใช้ Wall-clock จาก Unix epoch)
snapPath := filepath.Join(os.TempDir(), "otter_snapshot.gob")
if err := otter.SaveCacheToFile(quotaCache, snapPath); err == nil {
	restored := otter.Must(&otter.Options[string, int]{MaximumSize: 1_000})
	if err := otter.LoadCacheFromFile(restored, snapPath); err == nil {
		v, _ := restored.GetIfPresent("api:tenant-1")
		fmt.Printf("Restored from snapshot: api:tenant-1=%d\n", v)
	}
}
{% endhighlight %}

## ทดสอบด้วย Unit Test และ Race Detector

ตัวอย่างไฟล์ `main_test.go` ด้านล่างครอบคลุมการทดสอบ Singleflight, `ErrNotFound`, Refresh/Expiry ด้วย Custom `Clock`, Weighted Eviction, `Compute`, Snapshot Persistence และ `BulkGet`:

{% highlight go %}
package main

import (
	"context"
	"errors"
	"path/filepath"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"github.com/maypok86/otter/v2"
	"github.com/maypok86/otter/v2/stats"
)

type fakeClock struct {
	now atomic.Int64
}

func newFakeClock() *fakeClock {
	c := &fakeClock{}
	c.now.Store(time.Unix(1_700_000_000, 0).UnixNano())
	return c
}

func (c *fakeClock) NowNano() int64                     { return c.now.Load() }
func (c *fakeClock) Tick(d time.Duration) <-chan time.Time { return nil }
func (c *fakeClock) Advance(d time.Duration)            { c.now.Add(int64(d)) }

func TestSingleflightAndErrNotFound(t *testing.T) {
	ctx := context.Background()
	counter := stats.NewCounter()
	cache := otter.Must(&otter.Options[string, string]{
		MaximumSize:   100,
		StatsRecorder: counter,
	})

	var loads atomic.Int32
	loader := otter.LoaderFunc[string, string](func(ctx context.Context, key string) (string, error) {
		loads.Add(1)
		time.Sleep(25 * time.Millisecond)
		if key == "ghost" {
			return "", otter.ErrNotFound
		}
		return "val-" + key, nil
	})

	var wg sync.WaitGroup
	for range 20 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			got, err := cache.Get(ctx, "hot-key", loader)
			if err != nil || got != "val-hot-key" {
				t.Errorf("unexpected get: got=%q err=%v", got, err)
			}
		}()
	}
	wg.Wait()

	if loads.Load() != 1 {
		t.Fatalf("expected 1 loader invocation, got %d", loads.Load())
	}

	_, err := cache.Get(ctx, "ghost", loader)
	if !errors.Is(err, otter.ErrNotFound) {
		t.Fatalf("expected otter.ErrNotFound, got %v", err)
	}
	if cache.Stats().LoadFailures != 0 {
		t.Fatalf("ErrNotFound should not count as LoadFailure, got %d", cache.Stats().LoadFailures)
	}
}

func TestExpiryAndRefreshWithFakeClock(t *testing.T) {
	ctx := context.Background()
	clock := newFakeClock()
	doneCh := make(chan string, 1)

	cache := otter.Must(&otter.Options[string, string]{
		MaximumSize:       100,
		Clock:             clock,
		ExpiryCalculator:  otter.ExpiryWriting[string, string](10 * time.Second),
		RefreshCalculator: otter.RefreshWriting[string, string](3 * time.Second),
	})

	var version atomic.Int32
	loader := otter.LoaderFunc[string, string](func(ctx context.Context, key string) (string, error) {
		v := version.Add(1)
		val := "v" + string(rune('0'+v))
		if v == 2 {
			doneCh <- val
		}
		return val, nil
	})

	got1, err := cache.Get(ctx, "cfg", loader)
	if err != nil || got1 != "v1" {
		t.Fatalf("expected v1, got %q err=%v", got1, err)
	}

	clock.Advance(4 * time.Second)
	gotStale, err := cache.Get(ctx, "cfg", loader)
	if err != nil || gotStale != "v1" {
		t.Fatalf("expected stale v1 immediately, got %q err=%v", gotStale, err)
	}

	select {
	case refreshed := <-doneCh:
		if refreshed != "v2" {
			t.Fatalf("expected background refresh v2, got %q", refreshed)
		}
	case <-time.After(time.Second):
		t.Fatal("timed out waiting for background refresh")
	}

	clock.Advance(11 * time.Second)
	if _, ok := cache.GetIfPresent("cfg"); ok {
		t.Fatal("expected entry to expire after 10s")
	}
}

func TestWeightedEvictionAndComputeAndSnapshot(t *testing.T) {
	evictDone := make(chan struct{}, 2)

	cache := otter.Must(&otter.Options[string, string]{
		MaximumWeight: 10,
		Weigher: func(k, v string) uint32 {
			return uint32(len(v))
		},
		OnDeletion: func(e otter.DeletionEvent[string, string]) {
			if e.WasEvicted() {
				select {
				case evictDone <- struct{}{}:
				default:
				}
			}
		},
	})

	cache.Set("a", "123456")
	cache.Set("b", "123456")
	cache.CleanUp()

	select {
	case <-evictDone:
	case <-time.After(time.Second):
		t.Fatal("expected weighted eviction callback")
	}

	_, ok := cache.Compute("counter", func(old string, found bool) (string, otter.ComputeOp) {
		return "active", otter.WriteOp
	})
	if !ok {
		t.Fatal("expected Compute WriteOp to insert key")
	}

	snapFile := filepath.Join(t.TempDir(), "cache.bin")
	if err := otter.SaveCacheToFile(cache, snapFile); err != nil {
		t.Fatalf("save failed: %v", err)
	}
	restored := otter.Must(&otter.Options[string, string]{
		MaximumWeight: 10,
		Weigher:       func(k, v string) uint32 { return uint32(len(v)) },
	})
	if err := otter.LoadCacheFromFile(restored, snapFile); err != nil {
		t.Fatalf("load failed: %v", err)
	}
	if v, ok := restored.GetIfPresent("counter"); !ok || v != "active" {
		t.Fatalf("expected restored counter=active, got %q ok=%v", v, ok)
	}
}

func TestBulkGet(t *testing.T) {
	ctx := context.Background()
	cache := otter.Must(&otter.Options[string, int]{MaximumSize: 100})
	cache.Set("a", 10)

	var bulkCalls atomic.Int32
	bulkLoader := otter.BulkLoaderFunc[string, int](func(ctx context.Context, keys []string) (map[string]int, error) {
		bulkCalls.Add(1)
		res := make(map[string]int, len(keys))
		for _, k := range keys {
			res[k] = len(k) * 100
		}
		return res, nil
	})

	got, err := cache.BulkGet(ctx, []string{"a", "bb", "ccc"}, bulkLoader)
	if err != nil {
		t.Fatalf("BulkGet failed: %v", err)
	}
	if got["a"] != 10 || got["bb"] != 200 || got["ccc"] != 300 || bulkCalls.Load() != 1 {
		t.Fatalf("unexpected BulkGet result: %v calls=%d", got, bulkCalls.Load())
	}
}
{% endhighlight %}

ผลการรัน `go vet ./... && go test -v -race ./...`:

{% highlight text %}
=== RUN   TestSingleflightAndErrNotFound
--- PASS: TestSingleflightAndErrNotFound (0.06s)
=== RUN   TestExpiryAndRefreshWithFakeClock
--- PASS: TestExpiryAndRefreshWithFakeClock (0.00s)
=== RUN   TestWeightedEvictionAndComputeAndSnapshot
--- PASS: TestWeightedEvictionAndComputeAndSnapshot (0.01s)
=== RUN   TestBulkGet
--- PASS: TestBulkGet (0.00s)
PASS
ok  	otter_demo	1.437s
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้จริง

- **ห้ามเรียก Write/Invalidate ซ้อนใน Callback ที่ถือ Bucket Lock**: Callback อย่าง `Weigher`, `ExpiryCalculator`, `RefreshCalculator`, `StatsRecorder`, `OnAtomicDeletion` และ `Compute` ทำงานภายใต้ Lock ของ Hash Bucket (ซึ่งไม่รองรับ Reentrant) ห้ามเรียก `Set` หรือ `Invalidate` Key อื่นข้างในเด็ดขาด เพราะอาจเกิด Deadlock (อ่านได้เฉพาะ `GetIfPresent`, `GetEntry`, `GetEntryQuietly`)
- **ห้ามตั้ง `MaximumSize` คู่กับ `MaximumWeight`**: ต้องเลือกอย่างใดอย่างหนึ่ง และถ้าใช้ `MaximumWeight` ต้องระบุ `Weigher` ด้วยเสมอ
- **ผลกระทบของ `SaveCacheToFile`**: การบันทึก Snapshot จะถือ Exclusive Lock ของ Eviction Policy ชั่วคราวระหว่างเขียนไฟล์ และ Cache ที่จะ Save/Load ต้องใช้ Clock ที่นับจาก Unix Epoch (Default Clock)
- **Custom `Executor` ต้องไม่บล็อก**: หากกำหนด `Executor` เอง (เช่น Worker Pool แบบจำกัดขนาด) เมื่อ Pool เต็มห้ามรอคิวแบบ Block เพราะจะ Deadlock กับงาน Maintenance ของ Cache ได้ (ต้อง Fall back มารันบน Calling Goroutine แทน)

## สรุป

`Otter v2` (`github.com/maypok86/otter/v2`) ยกระดับ In-Memory Cache ในภาษา Go ให้ครบเครื่องระดับ Production ทั้ง **Adaptive W-TinyLFU**, **Hierarchical Timing Wheel**, **Singleflight Coalescing**, **Async Refresh-After-Write**, **Weighted Eviction**, **Atomic Compute** และ **Snapshot Persistence** ด้วย `Options` struct ที่เปิดใช้เฉพาะส่วนที่ต้องการโดยไม่แบก Overhead ของฟีเจอร์ที่ไม่ได้ใช้ เหมาะอย่างยิ่งสำหรับ Go Service ที่ต้องการ Latency ต่ำและ Hit Ratio สูง
