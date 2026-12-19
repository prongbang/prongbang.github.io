---
layout: post
title: "[Golang] สร้าง HTML Component แบบ Type-Safe ใน Go ด้วย a-h/templ"
short_description: "แนะนำ a-h/templ ไลบรารีสำหรับเขียน HTML Template ใน Go ที่คอมไพล์ไฟล์ .templ เป็นโค้ด Go แบบ Type-Safe 100% ใช้งานร่วมกับ net/http, HTMX, Scoped CSS, Go 1.24+ tool directive และทดสอบด้วย httptest"
date: 2026-12-19 19:00:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/24.png
author: "Devไปวันๆ"
---

เวลาพัฒนา Web Application แบบ Server-Side Rendering (SSR) ด้วยภาษา Go หลายคนมักเริ่มจาก `html/template` ใน standard library แต่พอโปรเจคเริ่มใหญ่ขึ้น ปัญหาที่เจอบ่อยคือ template ไม่ตรวจ type ตอน compile ถ้าส่งชื่อ field ผิดหรือลืมส่งข้อมูลบางตัวจะไปพังตอน runtime แถมการแยก component ย่อยและการจัดการ layout ก็ทำได้ไม่คล่องตัวนัก

`templ` (`a-h/templ`) เป็น HTML templating language และ compiler สำหรับ Go ที่เปลี่ยนไฟล์ `.templ` ให้กลายเป็นโค้ด Go (`_templ.go`) โดยตรง ทำให้ได้ **Compile-Time Type Safety**, IDE autocomplete, **Auto XSS Escaping** และประสิทธิภาพการ render ที่ไม่ต้องพึ่ง runtime reflection

Repository: [github.com/a-h/templ](https://github.com/a-h/templ)

## a-h/templ คืออะไร

แนวคิดหลักของ `templ` คือให้เราเขียน HTML markup ผสมกับ Go syntax (`if`, `else`, `for`, struct, method) ในไฟล์ `.templ` แล้วให้ CLI ของ `templ` คอมไพล์เป็นฟังก์ชัน Go ที่คืนค่า `templ.Component` ออกมาใช้งานต่อได้ทันที

จุดเด่นสำคัญของ `a-h/templ`:

- **Compile-Time Type Safety**: ทุก component คือฟังก์ชัน Go ที่มี parameter และ type ชัดเจน ถ้าแก้ชื่อ field ใน struct แล้วลืมแก้ใน template ตัว Go compiler จะฟ้องทันที
- **Zero Runtime Reflection**: โค้ดที่สร้างเป็น `*_templ.go` ใช้ buffer pool (`templruntime.GetBuffer`) เขียน HTML string ลง `io.Writer` โดยตรง ไม่เสีย overhead จาก reflection แบบ `html/template`
- **Auto XSS Escaping ในตัว**: ค่าที่แทรกด้วย `{ expr }` จะถูก escape HTML อัตโนมัติ ป้องกัน Cross-Site Scripting ตั้งแต่ระดับ template
- **Component Composition ด้วย `{ children... }`**: สร้าง Layout หลักที่รับ child component เข้ามาซ้อนกันได้สะดวกทั้งในไฟล์ `.templ` และจากโค้ด Go ผ่าน `templ.WithChildren`
- **รองรับ CSS Component และ `templ.KV`**: เขียนบล็อก `css` แยกตาม component พร้อมเสิร์ฟผ่าน `templ.NewCSSHandler` และสลับ CSS class ตามเงื่อนไขด้วย `templ.KV("done", task.Done)`
- **เข้ากันได้ดีกับ `net/http` และ HTMX**: แปลง `templ.Component` เป็น `http.Handler` ได้ทันทีผ่าน `templ.Handler(...)` และสลับส่งทั้งหน้าหรือส่งเฉพาะ HTML fragment สำหรับ HTMX ได้อย่างเป็นธรรมชาติ

## ติดตั้งและเตรียมโปรเจค (รองรับ Go `tool` directive)

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ Go `1.26.4` และ `github.com/a-h/templ` เวอร์ชัน `v0.3.1118`

ตั้งแต่ Go 1.24 เป็นต้นมา เราสามารถผูก `templ` CLI ไว้ใน `go.mod` ด้วย `go get -tool` เพื่อให้ทุกคนในทีมใช้ CLI เวอร์ชันเดียวกันโดยไม่ต้อง `go install` แยก:

{% highlight shell %}
mkdir templ-demo && cd templ-demo
go mod init templ-demo
go get github.com/a-h/templ@latest
go get -tool github.com/a-h/templ/cmd/templ@latest
{% endhighlight %}

ตรวจสอบเวอร์ชันของ `templ` CLI ผ่าน `go tool`:

{% highlight shell %}
go tool templ version
# v0.3.1118
{% endhighlight %}

ใน `go.mod` จะมีทั้ง dependency ของไลบรารีและ `tool` directive ของ CLI ครบในไฟล์เดียว:

{% highlight text %}
module templ-demo

require (
	github.com/a-h/templ v0.3.1118 // indirect
)

tool github.com/a-h/templ/cmd/templ
{% endhighlight %}

## สร้าง Component, Layout และ Scoped CSS ใน `components.templ`

สร้างไฟล์ `components.templ` เพื่อประกาศ `Task` struct, CSS component `badgeDone()`, `Layout` ที่รับ `children...`, `TaskList` สำหรับ render รายการ (ใช้เป็น HTMX partial ได้ด้วย) และหน้า `HomePage` กับ `NotFoundPage`:

{% highlight go %}
package main

import "fmt"

type Task struct {
	ID    int
	Title string
	Done  bool
}

css badgeDone() {
	background-color: #dcfce7;
	color: #166534;
	padding: 2px 8px;
	border-radius: 9999px;
	font-size: 12px;
}

templ Layout(title string) {
	<!DOCTYPE html>
	<html lang="th">
		<head>
			<meta charset="UTF-8"/>
			<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
			<title>{ title }</title>
			<link rel="stylesheet" href="/styles.css"/>
		</head>
		<body>
			<main class="container">
				{ children... }
			</main>
		</body>
	</html>
}

templ TaskList(tasks []Task) {
	<ul id="task-list">
		if len(tasks) == 0 {
			<li class="empty">ยังไม่มีรายการงาน</li>
		} else {
			for _, task := range tasks {
				<li class={ "task-item", templ.KV("done", task.Done) } data-id={ fmt.Sprintf("%d", task.ID) }>
					<span>{ task.Title }</span>
					if task.Done {
						<span class={ badgeDone() }>เสร็จแล้ว</span>
					} else {
						<span class="badge-pending">รอดำเนินการ</span>
					}
				</li>
			}
		}
	</ul>
}

templ HomePage(tasks []Task) {
	@Layout("Task Tracker — templ Demo") {
		<h1>รายการงาน</h1>
		@TaskList(tasks)
	}
}

templ NotFoundPage() {
	@Layout("404 — ไม่พบหน้า") {
		<h1>404 Not Found</h1>
		<p>ไม่พบหน้าที่ต้องการ</p>
	}
}
{% endhighlight %}

จากนั้นสั่ง generate โค้ด Go ด้วยคำสั่ง:

{% highlight shell %}
go tool templ generate
{% endhighlight %}

จะได้ไฟล์ `components_templ.go` ที่สร้างฟังก์ชัน Go เช่น `Layout(title string) templ.Component`, `TaskList(tasks []Task) templ.Component` และ `badgeDone() templ.CSSClass` พร้อมใช้งานทันที

## เชื่อมต่อกับ `net/http` และรองรับ HTMX Partial

สร้างไฟล์ `main.go` โดยใช้ `http.NewServeMux()` ของ Go ร่วมกับ `templ.Handler` และ `templ.NewCSSHandler` สังเกตว่าระบบ route ของ Go 1.22+ ที่ระบุ HTTP method (เช่น `GET /`) ควรระบุ method ให้สอดคล้องกันใน route อื่นอย่าง `GET /styles.css` และ `GET /404` เพื่อไม่ให้ pattern ชนกัน:

{% highlight go %}
package main

import (
	"log"
	"net/http"
	"strings"
	"sync"

	"github.com/a-h/templ"
)

type TaskStore struct {
	mu     sync.RWMutex
	tasks  []Task
	nextID int
}

func NewTaskStore(initial []Task) *TaskStore {
	tasks := make([]Task, len(initial))
	copy(tasks, initial)
	return &TaskStore{
		tasks:  tasks,
		nextID: len(initial) + 1,
	}
}

func (s *TaskStore) List() []Task {
	s.mu.RLock()
	defer s.mu.RUnlock()
	out := make([]Task, len(s.tasks))
	copy(out, s.tasks)
	return out
}

func (s *TaskStore) Add(title string) Task {
	s.mu.Lock()
	defer s.mu.Unlock()
	t := Task{
		ID:    s.nextID,
		Title: title,
		Done:  false,
	}
	s.nextID++
	s.tasks = append(s.tasks, t)
	return t
}

func newMux(store *TaskStore) *http.ServeMux {
	mux := http.NewServeMux()

	mux.Handle("GET /styles.css", templ.NewCSSHandler(badgeDone()))
	mux.Handle("GET /404", templ.Handler(NotFoundPage(), templ.WithStatus(http.StatusNotFound)))

	mux.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
		if r.URL.Path != "/" {
			templ.Handler(NotFoundPage(), templ.WithStatus(http.StatusNotFound)).ServeHTTP(w, r)
			return
		}
		tasks := store.List()
		if r.Header.Get("HX-Request") == "true" {
			templ.Handler(TaskList(tasks)).ServeHTTP(w, r)
			return
		}
		templ.Handler(HomePage(tasks)).ServeHTTP(w, r)
	})

	mux.HandleFunc("POST /tasks", func(w http.ResponseWriter, r *http.Request) {
		if err := r.ParseForm(); err != nil {
			http.Error(w, "invalid form", http.StatusBadRequest)
			return
		}
		title := strings.TrimSpace(r.FormValue("title"))
		if title == "" {
			http.Error(w, "title is required", http.StatusBadRequest)
			return
		}
		store.Add(title)
		templ.Handler(TaskList(store.List())).ServeHTTP(w, r)
	})

	return mux
}

func main() {
	store := NewTaskStore([]Task{
		{ID: 1, Title: "ติดตั้ง templ CLI", Done: true},
		{ID: 2, Title: "สร้าง Component แรก", Done: false},
	})
	log.Println("Listening on http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", newMux(store)))
}
{% endhighlight %}

จุดที่ใช้งานสะดวกมากคือ:

- `templ.NewCSSHandler(badgeDone())` สร้าง endpoint `/styles.css` ที่รวม CSS class ซึ่ง hash ชื่อ class ให้อัตโนมัติ ลดปัญหา class ชนกันข้าม component
- `templ.Handler(NotFoundPage(), templ.WithStatus(http.StatusNotFound))` กำหนด status code `404` ได้ในบรรทัดเดียว
- เมื่อ request มี header `HX-Request: true` หรือเป็นการ `POST /tasks` สามารถตอบกลับเฉพาะ `TaskList(...)` ที่เป็น `<ul id="task-list">` ได้ทันทีโดยไม่ต้อง render `Layout` ซ้ำ

## ทดสอบ HTML Output และ Handler ด้วย `httptest`

ข้อดีอีกอย่างของ `templ` คือ component สามารถ render ลง `bytes.Buffer` หรือทดสอบผ่าน `httptest.NewRecorder()` ได้ตรง ๆ ใน `main_test.go`:

{% highlight go %}
package main

import (
	"bytes"
	"context"
	"net/http"
	"net/http/httptest"
	"net/url"
	"strings"
	"testing"
)

func TestHomePageFullAndEscaping(t *testing.T) {
	store := NewTaskStore([]Task{
		{ID: 1, Title: "เขียนบทความ templ", Done: true},
		{ID: 2, Title: "<script>alert('xss')</script>", Done: false},
	})
	mux := newMux(store)

	req := httptest.NewRequest(http.MethodGet, "/", nil)
	rec := httptest.NewRecorder()
	mux.ServeHTTP(rec, req)

	if rec.Code != http.StatusOK {
		t.Fatalf("expected 200, got %d", rec.Code)
	}
	body := rec.Body.String()
	if !strings.Contains(body, "<!doctype html>") {
		t.Fatalf("expected doctype in full page, got: %s", body)
	}
	if !strings.Contains(body, "เขียนบทความ templ") {
		t.Fatalf("expected task title in body")
	}
	if strings.Contains(body, "<script>alert") {
		t.Fatalf("expected XSS payload to be escaped, got: %s", body)
	}
	if !strings.Contains(body, "&lt;script&gt;") {
		t.Fatalf("expected escaped script tag in body, got: %s", body)
	}
	if !strings.Contains(body, `class="task-item done"`) {
		t.Fatalf("expected templ.KV to apply done class, got: %s", body)
	}
}

func TestHTMXPartialAndCreateTask(t *testing.T) {
	store := NewTaskStore([]Task{
		{ID: 1, Title: "เริ่มต้นโปรเจค", Done: false},
	})
	mux := newMux(store)

	form := url.Values{}
	form.Set("title", "ทดสอบ go test")
	postReq := httptest.NewRequest(http.MethodPost, "/tasks", strings.NewReader(form.Encode()))
	postReq.Header.Set("Content-Type", "application/x-www-form-urlencoded")
	postRec := httptest.NewRecorder()
	mux.ServeHTTP(postRec, postReq)

	if postRec.Code != http.StatusOK {
		t.Fatalf("expected 200, got %d", postRec.Code)
	}
	postBody := postRec.Body.String()
	if strings.Contains(postBody, "<html") {
		t.Fatalf("expected fragment only without <html>, got: %s", postBody)
	}
	if !strings.Contains(postBody, "ทดสอบ go test") {
		t.Fatalf("expected newly added task in partial HTML, got: %s", postBody)
	}

	hxReq := httptest.NewRequest(http.MethodGet, "/", nil)
	hxReq.Header.Set("HX-Request", "true")
	hxRec := httptest.NewRecorder()
	mux.ServeHTTP(hxRec, hxReq)
	if strings.Contains(hxRec.Body.String(), "<html") {
		t.Fatalf("expected partial HTML when HX-Request=true")
	}
}

func TestCSSAndNotFoundHandlers(t *testing.T) {
	store := NewTaskStore(nil)
	mux := newMux(store)

	cssReq := httptest.NewRequest(http.MethodGet, "/styles.css", nil)
	cssRec := httptest.NewRecorder()
	mux.ServeHTTP(cssRec, cssReq)
	if cssRec.Code != http.StatusOK {
		t.Fatalf("expected 200 for /styles.css, got %d", cssRec.Code)
	}
	if !strings.Contains(cssRec.Body.String(), "#dcfce7") {
		t.Fatalf("expected generated CSS rules, got: %s", cssRec.Body.String())
	}

	nfReq := httptest.NewRequest(http.MethodGet, "/missing", nil)
	nfRec := httptest.NewRecorder()
	mux.ServeHTTP(nfRec, nfReq)
	if nfRec.Code != http.StatusNotFound {
		t.Fatalf("expected 404, got %d", nfRec.Code)
	}

	var buf bytes.Buffer
	if err := TaskList(nil).Render(context.Background(), &buf); err != nil {
		t.Fatalf("render failed: %v", err)
	}
	if !strings.Contains(buf.String(), "ยังไม่มีรายการงาน") {
		t.Fatalf("expected empty state message, got: %s", buf.String())
	}
}
{% endhighlight %}

รันคำสั่งตรวจสอบและทดสอบทั้งหมด:

{% highlight shell %}
go tool templ generate
go vet ./...
go test -v ./...
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
=== RUN   TestHomePageFullAndEscaping
--- PASS: TestHomePageFullAndEscaping (0.00s)
=== RUN   TestHTMXPartialAndCreateTask
--- PASS: TestHTMXPartialAndCreateTask (0.00s)
=== RUN   TestCSSAndNotFoundHandlers
--- PASS: TestCSSAndNotFoundHandlers (0.00s)
PASS
ok  	templ-demo	0.365s
{% endhighlight %}

## ข้อควรรู้ก่อนนำ `templ` ไปใช้จริง

- **ต้องรัน `templ generate` ก่อน build**: ทุกครั้งที่แก้ไขไฟล์ `.templ` ต้องอัปเดต `*_templ.go` ก่อนรัน `go build` หรือ `go test` (ระหว่างพัฒนาสามารถใช้ `go tool templ generate --watch` ช่วยสร้างไฟล์อัตโนมัติพร้อม hot reload proxy ได้)
- **เช็คเรื่อง IDE / LSP**: แนะนำติดตั้ง extension ของ `templ` ใน VS Code หรือ Neovim เพื่อให้ได้ syntax highlighting, formatting (`templ fmt`) และ autocomplete ของ Go code ภายใน `.templ`
- **ถ้าใช้ Tailwind CSS**: สำหรับโปรเจคที่มี UI ซับซ้อน การใช้ Tailwind CLI คู่กับ `templ` มักคล่องตัวกว่าการเขียน `css` block ในทุก component ส่วน `css` block เหมาะกับ style เฉพาะจุดหรือ library component ที่อยากแพ็ก CSS ติดไปในตัว

## สรุป

`a-h/templ` เป็นเครื่องมือที่ช่วยให้การเขียน HTML ใน Go สนุกและปลอดภัยขึ้นมาก ด้วยการคอมไพล์ component เป็นโค้ด Go แท้ ๆ ที่เช็ค type ได้ตั้งแต่ build time, ป้องกัน XSS อัตโนมัติ, แยกส่วน layout และ partial สำหรับ HTMX ได้สะอาด และทำงานร่วมกับ `net/http` กับ `httptest` ได้โดยไม่ต้องเปลี่ยนโครงสร้างโปรเจค Go เดิมเลย
