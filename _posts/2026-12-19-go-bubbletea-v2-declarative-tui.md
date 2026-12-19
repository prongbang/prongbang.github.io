---
layout: post
title: "[Golang] สร้าง Terminal UI แบบ Declarative ใน Go ด้วย Bubble Tea v2"
short_description: "แนะนำ charmbracelet/bubbletea v2 (charm.land/bubbletea/v2) เฟรมเวิร์กสร้าง Terminal UI ในภาษา Go ที่มาพร้อม Declarative tea.View, Cursed Renderer, tea.KeyPressMsg, Pure Lip Gloss v2 และการเขียน Unit Test ด้วย go test"
date: 2026-12-19 21:05:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/29.png
author: "Devไปวันๆ"
---

เวลาเขียน CLI Tool หรือ DevOps Dashboard ในภาษา Go แล้วอยากให้หน้าตาใช้งานง่ายกว่าแค่การพิมพ์ log ไหลลงมาเรื่อยๆ เช่น มีเมนูเลื่อนขึ้นลง, แสดงสถานะแบบเรียลไทม์, มี Progress Bar หรือรับคำสั่งคีย์บอร์ดแบบ interactive ชื่อแรกๆ ที่นักพัฒนา Go นึกถึงมักจะเป็น **Bubble Tea** จากทีม Charm

ในเวอร์ชัน **Bubble Tea v2** (`charm.land/bubbletea/v2`) ตัวเฟรมเวิร์กถูกปรับสถาปัตยกรรมครั้งใหญ่ ทั้งย้าย import path มาใช้ vanity domain `charm.land`, เปลี่ยนตัว render เป็น **Cursed Renderer** ที่ diff หน้าจอระดับ cell, ปรับ `View()` ให้คืนค่าแบบ **Declarative `tea.View`**, แยก `tea.KeyPressMsg` ให้แม่นยำขึ้น และทำงานร่วมกับ **Pure Lip Gloss v2** โดยไม่แย่งอ่าน/เขียน terminal I/O กัน

Repository: [github.com/charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea)

## Bubble Tea v2 คืออะไร และต่างจาก v1 อย่างไร

Bubble Tea ใช้แนวคิด **The Elm Architecture (TEA)** ที่แบ่งการทำงานของ Terminal UI ออกเป็น 3 ส่วนชัดเจน ได้แก่ `Model` (เก็บ state ทั้งหมด), `Update(tea.Msg)` (รับ event มาอัปเดต state และคืน `tea.Cmd` สำหรับงาน async) และ `View()` (แปลง state เป็นหน้าจอ)

สิ่งที่ Bubble Tea v2 ยกระดับจาก v1 อย่างชัดเจนมีดังนี้:

- **Vanity Import Path (`charm.land`)**: แพ็กเกจหลักย้ายมาอยู่ที่ `charm.land/bubbletea/v2` และตัวจัดสไตล์อยู่ที่ `charm.land/lipgloss/v2`
- **Declarative `View() tea.View`**: จากเดิมใน v1 ที่ `View()` คืนแค่ `string` และต้องส่ง option แบบ imperative อย่าง `tea.WithAltScreen()` หรือส่งคำสั่ง `tea.EnterAltScreen` ใน v2 เราสร้าง `v := tea.NewView(content)` แล้วตั้งค่า `v.AltScreen = true`, `v.WindowTitle`, `v.MouseMode`, `v.ProgressBar` หรือ `v.Cursor` บน struct ได้โดยตรง
- **Cursed Renderer**: เอนจิน render ใหม่แบบ cell-based diffing คล้ายแนวคิด ncurses คำนวณเฉพาะ cell ที่เปลี่ยนแปลงจริง ช่วยลดอาการหน้าจอกระพริบและลด bandwidth เวลาใช้งานผ่าน SSH
- **Progressive Keyboard (`tea.KeyPressMsg`)**: แยก message การกดปุ่ม (`tea.KeyPressMsg`) และปล่อยปุ่ม (`tea.KeyReleaseMsg`) ออกจากกันชัดเจน พร้อมรองรับ Kitty Keyboard Protocol, key modifier และการกดค้าง (`IsRepeat`)
- **Pure Lip Gloss v2**: `lipgloss/v2` ไม่แอบไป query terminal I/O ด้วยตัวเองอีกต่อไป แต่ให้ตัว runtime ของ Bubble Tea จัดการให้ทั้งหมด ลดปัญหา state ชนกันระหว่าง layout กับ event loop

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ Go `1.26.4`, `charm.land/bubbletea/v2` เวอร์ชัน `v2.4.1` และ `charm.land/lipgloss/v2` เวอร์ชัน `v2.1.1`

สร้างโปรเจคใหม่และติดตั้งแพ็กเกจ v2:

{% highlight shell %}
mkdir bubbletea-demo && cd bubbletea-demo
go mod init bubbletea-demo
go get charm.land/bubbletea/v2@latest charm.land/lipgloss/v2@latest
{% endhighlight %}

ไฟล์ `go.mod` จะอ้างอิงโมดูลหลักดังนี้:

{% highlight text %}
module bubbletea-demo

go 1.26.4

require (
	charm.land/bubbletea/v2 v2.4.1
	charm.land/lipgloss/v2 v2.1.1
)
{% endhighlight %}

## สร้าง Deploy Checklist TUI ด้วย `Model`, `Update` และ `tea.View`

ลองสร้าง TUI สำหรับตรวจเช็กความพร้อมก่อน deploy (`Deploy Checklist`) ที่สามารถ:
1. เลื่อนเคอร์เซอร์ขึ้น/ลงด้วย `↑`/`↓` หรือ `k`/`j`
2. สลับสถานะ Ready ด้วย `space` หรือ `enter`
3. กด `r` เพื่อสั่งรัน health check แบบ async ผ่าน `tea.Cmd`
4. อัปเดต Terminal Window Title และ Native Progress Bar ผ่าน `tea.View` โดยตรง

สร้างไฟล์ `main.go`:

{% highlight go %}
package main

import (
	"fmt"
	"os"
	"strings"
	"time"

	tea "charm.land/bubbletea/v2"
	"charm.land/lipgloss/v2"
)

type TaskStatus int

const (
	StatusPending TaskStatus = iota
	StatusChecking
	StatusReady
)

type DeployTask struct {
	Name    string
	Latency string
	Status  TaskStatus
}

type healthCheckMsg struct {
	index   int
	latency time.Duration
}

type Model struct {
	tasks    []DeployTask
	cursor   int
	width    int
	quitting bool
}

func NewModel() Model {
	return Model{
		tasks: []DeployTask{
			{Name: "auth-api (JWT & OAuth2)"},
			{Name: "billing-worker (Stripe Webhook)"},
			{Name: "search-index (Tantivy Sync)"},
			{Name: "cdn-purge (Edge Cache)"},
		},
		width: 60,
	}
}

func (m Model) Init() tea.Cmd {
	return nil
}

func runHealthCheckCmd(index int) tea.Cmd {
	return func() tea.Msg {
		time.Sleep(150 * time.Millisecond)
		return healthCheckMsg{
			index:   index,
			latency: 24 * time.Millisecond,
		}
	}
}
{% endhighlight %}

## การจัดการ `tea.KeyPressMsg`, `WindowSizeMsg` และ Async Command

ในเมธอด `Update(msg tea.Msg) (tea.Model, tea.Cmd)` เราแยก case ตามชนิดของ `tea.Msg` ได้อย่างตรงไปตรงมา:

- **`tea.WindowSizeMsg`**: เก็บขนาดหน้าจอเมื่อเริ่มต้นและทุกครั้งที่ผู้ใช้ปรับขนาดหน้าต่าง terminal
- **`healthCheckMsg`**: ข้อความที่คืนกลับมาจาก goroutine ของ `runHealthCheckCmd` เพื่อนำ latency มาอัปเดตสถานะของรายการนั้น
- **`tea.KeyPressMsg`**: ตรวจปุ่มที่กดผ่าน `msg.String()` โดยใน v2 ปุ่ม spacebar จะถูก normalize เป็น `"space"` อย่างชัดเจน (แทน `" "` แบบใน v1)

เพิ่มเมธอด `Update` และ `readyPercent` ต่อใน `main.go`:

{% highlight go %}
func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tea.WindowSizeMsg:
		m.width = msg.Width
		return m, nil

	case healthCheckMsg:
		if msg.index >= 0 && msg.index < len(m.tasks) {
			m.tasks[msg.index].Status = StatusReady
			m.tasks[msg.index].Latency = msg.latency.String()
		}
		return m, nil

	case tea.KeyPressMsg:
		switch msg.String() {
		case "ctrl+c", "q":
			m.quitting = true
			return m, tea.Quit
		case "up", "k":
			if m.cursor > 0 {
				m.cursor--
			}
		case "down", "j":
			if m.cursor < len(m.tasks)-1 {
				m.cursor++
			}
		case "space", "enter":
			t := &m.tasks[m.cursor]
			if t.Status == StatusReady {
				t.Status = StatusPending
				t.Latency = ""
			} else {
				t.Status = StatusReady
				t.Latency = "manual"
			}
		case "r":
			if m.tasks[m.cursor].Status != StatusChecking {
				m.tasks[m.cursor].Status = StatusChecking
				return m, runHealthCheckCmd(m.cursor)
			}
		}
	}
	return m, nil
}

func (m Model) readyPercent() int {
	if len(m.tasks) == 0 {
		return 0
	}
	done := 0
	for _, t := range m.tasks {
		if t.Status == StatusReady {
			done++
		}
	}
	return (done * 100) / len(m.tasks)
}
{% endhighlight %}

## ตกแต่งด้วย Lip Gloss v2 และตั้งค่า `tea.View` แบบ Declarative

จากนั้นกำหนดสไตล์ด้วย `charm.land/lipgloss/v2` และประกอบหน้าจอใน `View() tea.View` พร้อมเปิด `AltScreen`, ตั้ง `WindowTitle` และส่งค่า `ProgressBar` ให้ terminal ที่รองรับ (เช่น Windows Terminal หรือ Ghostty/iTerm2 ที่รองรับ OSC progress):

{% highlight go %}
var (
	headerStyle = lipgloss.NewStyle().
			Bold(true).
			Foreground(lipgloss.Color("#F8FAFC")).
			Background(lipgloss.Color("#2563EB")).
			Padding(0, 1)

	boxStyle = lipgloss.NewStyle().
			Border(lipgloss.RoundedBorder()).
			BorderForeground(lipgloss.Color("#3B82F6")).
			Padding(1, 2)

	selectedStyle = lipgloss.NewStyle().
			Bold(true).
			Foreground(lipgloss.Color("#2563EB"))

	readyStyle = lipgloss.NewStyle().
			Foreground(lipgloss.Color("#10B981"))

	checkingStyle = lipgloss.NewStyle().
			Foreground(lipgloss.Color("#F59E0B"))

	mutedStyle = lipgloss.NewStyle().
			Foreground(lipgloss.Color("#64748B"))
)

func (m Model) View() tea.View {
	if m.quitting {
		return tea.NewView("Deploy checklist closed.\n")
	}

	var b strings.Builder
	b.WriteString(headerStyle.Render("Deploy Checklist — Bubble Tea v2"))
	b.WriteString("\n\n")

	for i, task := range m.tasks {
		cursor := "  "
		name := task.Name
		if m.cursor == i {
			cursor = selectedStyle.Render("▸ ")
			name = selectedStyle.Render(task.Name)
		}

		var badge string
		switch task.Status {
		case StatusReady:
			badge = readyStyle.Render(fmt.Sprintf("[✓ READY %s]", task.Latency))
		case StatusChecking:
			badge = checkingStyle.Render("[⟳ CHECKING]")
		default:
			badge = mutedStyle.Render("[  PENDING]")
		}

		b.WriteString(fmt.Sprintf("%s%s %s\n", cursor, badge, name))
	}

	pct := m.readyPercent()
	b.WriteString("\n")
	b.WriteString(mutedStyle.Render(fmt.Sprintf("Progress: %d%% | ↑/↓: move • space: toggle • r: check • q: quit", pct)))

	v := tea.NewView(boxStyle.Render(b.String()))
	v.AltScreen = true
	v.WindowTitle = "Deploy Checklist"
	v.ProgressBar = tea.NewProgressBar(tea.ProgressBarDefault, pct)
	return v
}

func main() {
	p := tea.NewProgram(NewModel())
	if _, err := p.Run(); err != nil {
		fmt.Fprintf(os.Stderr, "error running program: %v\n", err)
		os.Exit(1)
	}
}
{% endhighlight %}

## เขียน Unit Test ทดสอบ TUI โดยไม่ต้องเปิด Terminal จริง

ข้อดีของการออกแบบตาม Elm Architecture คือ `Update` และ `View` เป็นฟังก์ชันที่ทดสอบง่ายมาก เราสามารถส่ง `tea.KeyPressMsg` เข้าไปตรงๆ เพื่อตรวจ state และฟิลด์ของ `tea.View` รวมถึงรัน `tea.NewProgram` แบบ headless ด้วย `tea.WithInput(nil)` และ `tea.WithOutput(&out)` ใน CI ได้ทันที

สร้างไฟล์ `main_test.go`:

{% highlight go %}
package main

import (
	"bytes"
	"strings"
	"testing"
	"time"

	tea "charm.land/bubbletea/v2"
)

func TestModelNavigationAndToggle(t *testing.T) {
	m := NewModel()

	if cmd := m.Init(); cmd != nil {
		t.Fatalf("expected nil init cmd, got %v", cmd)
	}

	updated, _ := m.Update(tea.KeyPressMsg{Code: 'j', Text: "j"})
	m = updated.(Model)
	if m.cursor != 1 {
		t.Fatalf("expected cursor 1, got %d", m.cursor)
	}

	updated, _ = m.Update(tea.KeyPressMsg{Code: tea.KeySpace})
	m = updated.(Model)
	if m.tasks[1].Status != StatusReady {
		t.Fatalf("expected task 1 to be StatusReady")
	}

	v := m.View()
	if !v.AltScreen {
		t.Errorf("expected AltScreen = true")
	}
	if v.WindowTitle != "Deploy Checklist" {
		t.Errorf("unexpected WindowTitle: %q", v.WindowTitle)
	}
	if v.ProgressBar == nil || v.ProgressBar.Value != 25 {
		t.Errorf("expected ProgressBar value 25, got %+v", v.ProgressBar)
	}
	if !strings.Contains(v.Content, "Progress: 25%") {
		t.Errorf("expected rendered content to include Progress: 25%%")
	}
}

func TestModelAsyncHealthCheck(t *testing.T) {
	m := NewModel()

	updated, cmd := m.Update(tea.KeyPressMsg{Code: 'r', Text: "r"})
	m = updated.(Model)
	if m.tasks[0].Status != StatusChecking {
		t.Fatalf("expected task 0 to be StatusChecking")
	}
	if cmd == nil {
		t.Fatalf("expected non-nil async health check cmd")
	}

	msg := cmd()
	updated, _ = m.Update(msg)
	m = updated.(Model)

	if m.tasks[0].Status != StatusReady {
		t.Fatalf("expected task 0 to be StatusReady after healthCheckMsg")
	}
	if m.tasks[0].Latency != (24 * time.Millisecond).String() {
		t.Fatalf("unexpected latency: %q", m.tasks[0].Latency)
	}
}

func TestProgramQuitInHeadlessMode(t *testing.T) {
	var out bytes.Buffer
	p := tea.NewProgram(
		NewModel(),
		tea.WithInput(nil),
		tea.WithOutput(&out),
		tea.WithoutSignalHandler(),
	)

	go func() {
		p.Send(tea.KeyPressMsg{Code: 'q', Text: "q"})
	}()

	finalModel, err := p.Run()
	if err != nil {
		t.Fatalf("program run failed: %v", err)
	}

	m := finalModel.(Model)
	if !m.quitting {
		t.Errorf("expected quitting = true")
	}
}
{% endhighlight %}

ทดสอบคอมไพล์และรันเทสต์ทั้งหมด:

{% highlight shell %}
go vet ./...
go build ./...
go test -v ./...
{% endhighlight %}

ผลลัพธ์จากการรัน `go test -v ./...`:

{% highlight text %}
=== RUN   TestModelNavigationAndToggle
--- PASS: TestModelNavigationAndToggle (0.00s)
=== RUN   TestModelAsyncHealthCheck
--- PASS: TestModelAsyncHealthCheck (0.15s)
=== RUN   TestProgramQuitInHeadlessMode
--- PASS: TestProgramQuitInHeadlessMode (0.00s)
PASS
ok  	bubbletea-demo	0.948s
{% endhighlight %}

## ข้อควรระวังเวลาเริ่มใช้ Bubble Tea v2

- **ใช้ `charm.land/bubbletea/v2` ไม่ปนกับ `v1`**: อย่า import `github.com/charmbracelet/bubbletea` และ `charm.land/bubbletea/v2` หรือ `lipgloss` v1 กับ v2 ปนกันในโปรแกรมเดียวกัน เพราะ signature ของ `View()` (`tea.View` vs `string`) และ `KeyPressMsg` (vs `KeyMsg`) ต่างกัน
- **หมายเหตุเมื่อใช้ `tea.WithInput(nil)`**: ตามเอกสารของ `WithInput` การส่ง `nil` จะปิดการอ่านข้อมูลจาก terminal ทำให้คำสั่งที่รอคำตอบจาก terminal (เช่น `RequestBackgroundColor`, `ReadClipboard`) ถูกข้ามไปโดยอัตโนมัติ จึงเหมาะกับโหมดทดสอบ headless หรือ pipeline ที่ไม่ต้องการรับ input จากผู้ใช้
- **อย่าทำงานหนักหรือบล็อกใน `Update()` โดยตรง**: การเรียก HTTP, อ่านไฟล์ หรือ `time.Sleep` ควรห่อเป็น `tea.Cmd` เพื่อให้ runtime รันบน goroutine แยก แล้วค่อยส่งผลลัพธ์กลับมาเป็น `tea.Msg`

## สรุป

**Bubble Tea v2** (`charm.land/bubbletea/v2`) ทำให้การสร้าง Terminal UI ใน Go สะอาดและคาดเดาได้มากขึ้น ด้วย `View() tea.View` แบบ declarative, Cursed Renderer ที่ลดการ redraw เกินจำเป็น, การจัดการคีย์บอร์ดผ่าน `tea.KeyPressMsg` และ Pure Lip Gloss v2 ที่ทำงานร่วมกับ `tea.Model` ได้อย่างไร้รอยต่อ แถมยังเขียน `go test` ทดสอบ flow ทั้งหมดได้โดยไม่ต้องพึ่ง TTY จริง

## แหล่งอ้างอิง

- [github.com/charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea)
- [pkg.go.dev/charm.land/bubbletea/v2](https://pkg.go.dev/charm.land/bubbletea/v2)
- [pkg.go.dev/charm.land/lipgloss/v2](https://pkg.go.dev/charm.land/lipgloss/v2)
