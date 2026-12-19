---
layout: post
title: "[Golang] สร้าง Dynamic Rule Engine แบบ Type-Safe และปลอดภัยด้วย expr-lang/expr"
short_description: "แนะนำ expr-lang/expr ไลบรารี Expression Language สำหรับ Go ที่คอมไพล์นิพจน์เป็น Bytecode VM พร้อม Static Type-Checking, Always Terminating, Collection Predicates, Custom Function และ Memory/AST Safeguards"
date: 2026-12-19 19:40:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/26.png
author: "Devไปวันๆ"
---

เวลาพัฒนาระบบที่ต้องมีเงื่อนไขหรือสูตรคำนวณที่ปรับเปลี่ยนได้บ่อย เช่น กฎโปรโมชัน (Promotion Engine), การตรวจสิทธิ์ (ABAC / Policy Rule), ระบบ Feature Flag หรือเงื่อนไข Routing การ hardcode `if/else` ไว้ในโค้ด Go ตลอดเวลาทำให้ทุกครั้งที่ทีม Product หรือ Admin อยากแก้เงื่อนไข ต้องแก้โค้ดแล้ว build และ deploy ใหม่ทั้งหมด

ทางเลือกยอดนิยมคือฝัง Expression Language เข้าไปในแอปพลิเคชัน แต่หลายคนกังวลเรื่องความปลอดภัย (เช่น กลัว user เขียน loop ไม่รู้จบหรือทำระบบค้าง) เรื่อง type error ที่โผล่ตอน runtime และเรื่องความเร็วของการตีความสตริงซ้ำ ๆ `expr-lang/expr` คือไลบรารี Expression Language สำหรับภาษา Go ที่ออกแบบมาเพื่อแก้ปัญหาเหล่านี้โดยเฉพาะ

Repository: [github.com/expr-lang/expr](https://github.com/expr-lang/expr)

## expr-lang/expr คืออะไร และมีจุดเด่นอะไรบ้าง

`expr` (`github.com/expr-lang/expr`) เป็นไลบรารีสำหรับ parse, type-check, compile และรันนิพจน์ (expression) แบบ dynamic บน Go โดยเน้นความปลอดภัยและประสิทธิภาพสำหรับงาน production:

- **Static Type-Checking ตั้งแต่ตอน Compile**: เมื่อส่ง `expr.Env(...)` เข้าไปตอน `expr.Compile` ระบบจะตรวจ type ของตัวแปร operator และฟังก์ชันทันที เช่น ถ้านำ `string` มาเปรียบเทียบมากกว่า (`>`) กับ `int` จะ error ตั้งแต่ขั้น compile ก่อนนำไปรันจริง
- **Bytecode VM ประสิทธิภาพสูง**: นิพจน์จะถูกคอมไพล์เป็น `*vm.Program` ไว้ล่วงหน้า จากนั้นสามารถเรียก `expr.Run(program, env)` ซ้ำ ๆ กับข้อมูลจำนวนมากได้โดยไม่ต้อง parse สตริงใหม่ทุกรอบ
- **Memory-Safe, Side-Effect-Free และ Always Terminating**: ตัวภาษาถูกออกแบบมาไม่ให้มี loop ที่รันไม่รู้จบและไม่สามารถแก้ไข global state ของแอปได้ จึงเหมาะกับการรับ rule จาก config หรือหน้า admin
- **ทำงานร่วมกับ Native Go Types ได้ตรง ๆ**: ใช้ `struct`, `map`, `slice` และ method ของ Go ได้ทันที พร้อมรองรับ struct tag `expr:"..."` สำหรับตั้งชื่อ field ที่อ่านง่ายในนิพจน์
- **Built-in Collection Predicates ครบครัน**: มี `all`, `any`, `none`, `one`, `filter`, `map`, `sum` และ `uniq` ที่เขียนสั้นกระชับด้วยตัวแปร `.` (เช่น `any(order.items, .category == "electronics")`)
- **Production Safeguards ในตัว**: กำหนดขีดจำกัดจำนวน AST node ด้วย `expr.MaxNodes(...)` ปิด built-in ที่ไม่ต้องการด้วย `expr.DisableBuiltin(...)` (เช่น ปิด `$env`) กำหนดโซนเวลาด้วย `expr.Timezone(...)` และผูก `context.Context` ผ่าน `expr.WithContext(...)` ได้

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ **Go `1.26.4`** และ **`github.com/expr-lang/expr v1.18.2`**

สร้างโปรเจคและติดตั้งแพ็กเกจด้วยคำสั่ง:

{% highlight shell %}
mkdir exprdemo && cd exprdemo
go mod init exprdemo
go get github.com/expr-lang/expr@latest
{% endhighlight %}

ไฟล์ `go.mod` ที่ได้:

{% highlight text %}
module exprdemo

go 1.26.4

require github.com/expr-lang/expr v1.18.2
{% endhighlight %}

## เริ่มต้นใช้งานด้วย `expr.Eval` และ `expr.Compile`

สำหรับการคำนวณแบบครั้งเดียวจบอย่างรวดเร็ว สามารถใช้ `expr.Eval(input, env)` ได้ทันที เช่น คำนวณราคาหลังหักส่วนลดจาก map:

{% highlight go %}
out, err := expr.Eval(`price * qty * (1 - discount)`, map[string]any{
	"price":    500.0,
	"qty":      3,
	"discount": 0.1,
})
if err != nil {
	panic(err)
}
fmt.Printf("Total after discount: %.2f\n", out) // 1350.00
{% endhighlight %}

อย่างไรก็ตาม ในระบบจริงที่ต้องรันกฎเดิมซ้ำ ๆ กับหลาย request (เช่น กฎโปรโมชันหรือ policy check) เราควรแยกเป็น 2 ขั้นตอน คือ **`expr.Compile`** เพียงครั้งเดียวตอนโหลดกฎ เพื่อเก็บเป็น `*vm.Program` แล้วค่อยเรียก **`expr.Run`** ทุกครั้งที่มีข้อมูลใหม่เข้ามา

## สร้าง Promotion Rule Engine ด้วย Struct, Method และ Custom Function

ลองจำลองระบบตรวจสิทธิ์โปรโมชันที่มี `User`, `Item` และ `Order` โดยตั้งชื่อ field สำหรับใช้ในนิพจน์ผ่าน struct tag `expr:"..."` และเปิดให้เรียก method `order.Subtotal()` ได้โดยตรง

นอกจากนี้ยังสามารถเสริมความปลอดภัยและการควบคุมพฤติกรรมตอน `expr.Compile` ได้ดังนี้:

1. `expr.Env(RuleEnv{})` — ประกาศ schema ของ environment เพื่อตรวจ type และชื่อ field ตั้งแต่ตอน compile
2. `expr.AsBool()` — บังคับว่าผลลัพธ์ของนิพจน์ต้องเป็น `bool` เท่านั้น (สำหรับงานคำนวณตัวเลขก็มี `expr.AsInt()`, `expr.AsFloat64()` ให้ใช้เช่นกัน)
3. `expr.Timezone("Asia/Bangkok")` — กำหนด timezone สำหรับฟังก์ชันวันเวลา
4. `expr.MaxNodes(100)` — จำกัดขนาด AST สูงสุดไม่เกิน 100 nodes ป้องกันนิพจน์ที่ซับซ้อนเกินไปหรือจงใจยิงให้กินหน่วยความจำ
5. `expr.DisableBuiltin("$env")` — ปิดตัวแปร built-in `$env` เพื่อไม่ให้นิพจน์เข้าถึงสภาพแวดล้อมที่ไม่จำเป็น
6. `expr.Function("hasTag", ..., new(func([]string, string) bool))` — ลงทะเบียน custom function พร้อม type signature ให้ระบบ type-check ตรวจสอบพารามิเตอร์ได้ด้วย

ไฟล์ `main.go`:

{% highlight go %}
package main

import (
	"fmt"
	"slices"
	"time"

	"github.com/expr-lang/expr"
	"github.com/expr-lang/expr/vm"
)

type User struct {
	ID   string   `expr:"id"`
	Tier string   `expr:"tier"`
	Tags []string `expr:"tags"`
}

type Item struct {
	SKU      string  `expr:"sku"`
	Category string  `expr:"category"`
	Price    float64 `expr:"price"`
	Qty      int     `expr:"qty"`
}

type Order struct {
	Items     []Item    `expr:"items"`
	CreatedAt time.Time `expr:"created_at"`
}

func (o Order) Subtotal() float64 {
	var total float64
	for _, item := range o.Items {
		total += item.Price * float64(item.Qty)
	}
	return total
}

type RuleEnv struct {
	User  User  `expr:"user"`
	Order Order `expr:"order"`
}

func compilePromotionRule(rule string) (*vm.Program, error) {
	return expr.Compile(
		rule,
		expr.Env(RuleEnv{}),
		expr.AsBool(),
		expr.Timezone("Asia/Bangkok"),
		expr.MaxNodes(100),
		expr.DisableBuiltin("$env"),
		expr.Function(
			"hasTag",
			func(params ...any) (any, error) {
				tags := params[0].([]string)
				target := params[1].(string)
				return slices.Contains(tags, target), nil
			},
			new(func([]string, string) bool),
		),
	)
}

func main() {
	// 1. ทดสอบ Quickstart พื้นฐาน
	out, err := expr.Eval(`price * qty * (1 - discount)`, map[string]any{
		"price":    500.0,
		"qty":      3,
		"discount": 0.1,
	})
	if err != nil {
		panic(err)
	}
	fmt.Printf("Total after discount: %.2f\n", out)

	// 2. คอมไพล์กฎโปรโมชันเพียงครั้งเดียว แล้วรันซ้ำกับ Order
	rule := `user.tier in ["gold", "platinum"] && hasTag(user.tags, "early-access") && order.Subtotal() >= 1000 && any(order.items, .category == "electronics")`
	program, err := compilePromotionRule(rule)
	if err != nil {
		panic(err)
	}

	env := RuleEnv{
		User: User{
			ID:   "u-101",
			Tier: "gold",
			Tags: []string{"early-access", "newsletter"},
		},
		Order: Order{
			CreatedAt: time.Now(),
			Items: []Item{
				{SKU: "KB-01", Category: "electronics", Price: 1290, Qty: 1},
				{SKU: "MP-02", Category: "accessories", Price: 290, Qty: 2},
			},
		},
	}

	matched, err := expr.Run(program, env)
	if err != nil {
		panic(err)
	}
	fmt.Printf("Promotion matched: %v (subtotal: %.2f)\n", matched, env.Order.Subtotal())

	// 3. คำนวณส่วนลดเฉพาะหมวดสินค้าด้วย filter + sum
	discountProgram, err := expr.Compile(
		`sum(filter(order.items, .category == "electronics"), .price * .qty) * 0.15`,
		expr.Env(RuleEnv{}),
		expr.AsFloat64(),
	)
	if err != nil {
		panic(err)
	}

	discount, err := expr.Run(discountProgram, env)
	if err != nil {
		panic(err)
	}
	fmt.Printf("Electronics 15%% discount: %.2f\n", discount)
}
{% endhighlight %}

เมื่อรันด้วย `go run .` จะได้ผลลัพธ์ดังนี้:

{% highlight text %}
Total after discount: 1350.00
Promotion matched: true (subtotal: 1870.00)
Electronics 15% discount: 193.50
{% endhighlight %}

สังเกตว่าในบรรทัดคำนวณส่วนลด เราสามารถใช้ `filter(order.items, .category == "electronics")` คัดเฉพาะสินค้าหมวดอิเล็กทรอนิกส์ (`KB-01` ราคา 1290 × 1) แล้วส่งเข้า `sum(..., .price * .qty)` เพื่อรวมยอดและคูณ `0.15` ได้ภายในนิพจน์บรรทัดเดียวโดยไม่ต้องเขียน `for` loop ในโค้ด Go เลย

## เขียน Unit Test ตรวจสอบ Type Mismatch และ Safeguards

อีกข้อดีของการแยกฟังก์ชัน `compilePromotionRule` ออกมาคือเราสามารถเขียน unit test ทดสอบได้ทั้งความถูกต้องของกฎ การดักจับ type error ตั้งแต่ขั้น compile และการบังคับใช้ `MaxNodes` กับ `DisableBuiltin`

สร้างไฟล์ `main_test.go`:

{% highlight go %}
package main

import (
	"strings"
	"testing"
	"time"

	"github.com/expr-lang/expr"
)

func TestCompilePromotionRule_SuccessAndReuse(t *testing.T) {
	rule := `user.tier in ["gold", "platinum"] && hasTag(user.tags, "early-access") && order.Subtotal() >= 1000 && any(order.items, .category == "electronics")`
	program, err := compilePromotionRule(rule)
	if err != nil {
		t.Fatalf("unexpected compile error: %v", err)
	}

	eligibleEnv := RuleEnv{
		User: User{ID: "u-1", Tier: "gold", Tags: []string{"early-access"}},
		Order: Order{
			CreatedAt: time.Now(),
			Items: []Item{
				{SKU: "SSD-1TB", Category: "electronics", Price: 1500, Qty: 1},
			},
		},
	}

	res, err := expr.Run(program, eligibleEnv)
	if err != nil {
		t.Fatalf("unexpected run error: %v", err)
	}
	if matched, ok := res.(bool); !ok || !matched {
		t.Fatalf("expected true, got %#v", res)
	}

	ineligibleEnv := RuleEnv{
		User: User{ID: "u-2", Tier: "silver", Tags: []string{"early-access"}},
		Order: Order{
			CreatedAt: time.Now(),
			Items: []Item{
				{SKU: "SSD-1TB", Category: "electronics", Price: 1500, Qty: 1},
			},
		},
	}

	res2, err := expr.Run(program, ineligibleEnv)
	if err != nil {
		t.Fatalf("unexpected run error: %v", err)
	}
	if matched, ok := res2.(bool); !ok || matched {
		t.Fatalf("expected false, got %#v", res2)
	}
}

func TestCompile_CatchesTypeMismatch(t *testing.T) {
	// user.tier เป็น string ไม่สามารถนำมาเปรียบเทียบแบบตัวเลขกับ 100 ได้
	_, err := compilePromotionRule(`user.tier > 100`)
	if err == nil {
		t.Fatal("expected type mismatch error at compile time, got nil")
	}
}

func TestCompile_EnforcesMaxNodesAndDisabledBuiltin(t *testing.T) {
	// 1. ทดสอบ DisableBuiltin("$env")
	_, err := compilePromotionRule(`$env != nil`)
	if err == nil {
		t.Fatal("expected error when $env builtin is disabled, got nil")
	}

	// 2. ทดสอบ MaxNodes(100) เมื่อนิพจน์ซับซ้อนเกินไป
	hugeExpr := strings.Repeat("1 + ", 120) + "1 == 0"
	_, err = compilePromotionRule(hugeExpr)
	if err == nil {
		t.Fatal("expected max nodes error, got nil")
	}
}

func TestDiscountCalculation(t *testing.T) {
	program, err := expr.Compile(
		`sum(filter(order.items, .category == "electronics"), .price * .qty) * 0.15`,
		expr.Env(RuleEnv{}),
		expr.AsFloat64(),
	)
	if err != nil {
		t.Fatalf("unexpected compile error: %v", err)
	}

	env := RuleEnv{
		Order: Order{
			Items: []Item{
				{SKU: "A1", Category: "electronics", Price: 1000, Qty: 2},
				{SKU: "B1", Category: "books", Price: 500, Qty: 1},
			},
		},
	}

	out, err := expr.Run(program, env)
	if err != nil {
		t.Fatalf("unexpected run error: %v", err)
	}
	if got := out.(float64); got != 300 {
		t.Fatalf("expected 300.0, got %v", got)
	}
}
{% endhighlight %}

รันทดสอบด้วย `go test -v ./...`:

{% highlight text %}
=== RUN   TestCompilePromotionRule_SuccessAndReuse
--- PASS: TestCompilePromotionRule_SuccessAndReuse (0.00s)
=== RUN   TestCompile_CatchesTypeMismatch
--- PASS: TestCompile_CatchesTypeMismatch (0.00s)
=== RUN   TestCompile_EnforcesMaxNodesAndDisabledBuiltin
--- PASS: TestCompile_EnforcesMaxNodesAndDisabledBuiltin (0.00s)
=== RUN   TestDiscountCalculation
--- PASS: TestDiscountCalculation (0.00s)
PASS
ok  	exprdemo	0.399s
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้จริง

- **Cache `*vm.Program` ไว้เสมอ**: หลีกเลี่ยงการเรียก `expr.Eval` หรือ `expr.Compile` ใหม่ในทุก HTTP request เพราะการ compile มีต้นทุนมากกว่าการรัน VM มาก ควร compile ตอนโหลด rule แล้วเก็บ `*vm.Program` ไว้ใน memory หรือ cache (ตัว `*vm.Program` ปลอดภัยสำหรับการใช้งานพร้อมกันข้าม goroutines)
- **Validate ตอนบันทึก Rule**: เวลา admin สร้างหรือแก้ไข rule ผ่าน API ควรเรียก `expr.Compile` เพื่อตรวจสอบ syntax, type และ `MaxNodes` ทันทีก่อนบันทึกลงฐานข้อมูล
- **จำกัดความสามารถเมื่อรับอินพุตจากผู้ใช้ภายนอก**: ใช้ `expr.DisableBuiltin` หรือ `expr.DisableAllBuiltins()` + `expr.EnableBuiltin(...)` ร่วมกับ `expr.MaxNodes(...)` เพื่อคุมขอบเขตฟังก์ชันและความซับซ้อนของนิพจน์ให้ปลอดภัยที่สุด

## สรุป

`expr-lang/expr` เป็นเครื่องมือที่ลงตัวมากสำหรับการสร้าง Rule Engine, สูตรคำนวณ หรือ Policy Evaluation ใน Go เพราะได้ทั้งความยืดหยุ่นแบบ dynamic expression ความเร็วระดับ bytecode VM และความอุ่นใจจาก Static Type-Checking กับกลไกป้องกัน infinite loop และ memory budget ในตัว ใครที่กำลังอยากแยก business rules ออกจากโค้ด Go เพื่อลดรอบการ deploy ลองหยิบไปปรับใช้กับโปรเจคของคุณดูครับ
