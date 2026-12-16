---
layout: post
title: "[Golang] การใช้งาน sqlc แปลงคำสั่ง SQL เป็นโค้ด Go แบบ Type-Safe"
short_description: "แนะนำ sqlc เครื่องมือสร้างโค้ด Go แบบ type-safe จากไฟล์ SQL โดยตรง ลดการเขียน boilerplate และช่วยจับข้อผิดพลาดของ query ได้ตั้งแต่ก่อนรันจริง"
date: 2026-12-16 10:30:00 +0700
categories: [golang]
tags: [golang, sql]
cover_image: /assets/images/golang/22.png
author: "Devไปวันๆ"
---

เวลาพัฒนา backend ด้วย Go แล้วต้องคุยกับฐานข้อมูล หลายคนมักจะลังเลระหว่างการใช้ ORM ที่ซ่อน query ไว้ข้างหลัง กับการเขียน `database/sql` เองที่ต้องมานั่ง map column ทีละ field พร้อมเขียน boilerplate ซ้ำ ๆ

`sqlc` เข้ามาแก้ปัญหานี้ตรงกลาง คือให้เราเขียน SQL จริง ๆ ตามปกติ แล้วตัวเครื่องมือจะอ่าน schema กับ query เพื่อ generate โค้ด Go ที่เป็น type-safe ออกมาให้ใช้งานทันที

Repository: [github.com/sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc)

## sqlc คืออะไร

`sqlc` เป็น CLI tool สำหรับ generate โค้ดแบบ type-safe จากคำสั่ง SQL โดยรองรับฐานข้อมูลหลักอย่าง PostgreSQL, MySQL และ SQLite

แนวคิดการทำงานของ `sqlc` เรียบง่ายมาก

1. เขียน SQL schema (เช่น `CREATE TABLE ...`)
2. เขียน SQL query พร้อม comment annotation กำหนดชื่อฟังก์ชันและรูปแบบผลลัพธ์
3. รันคำสั่ง `sqlc generate`
4. นำโค้ด Go ที่ได้ไปเรียกใช้ในโปรเจคได้เลย

ข้อดีคือถ้าเราพิมพ์ชื่อ column ผิด หรือส่ง parameter ไม่ตรง type ตัว `sqlc` จะแจ้ง error ตั้งแต่ตอน generate หรือ compile ไม่ต้องรอให้ไปพังตอน runtime

## จุดเด่นของ sqlc

- **เขียน SQL ตรง ๆ**: ควบคุม query, join, index และ performance ได้เต็มที่เหมือนเขียน SQL ปกติ
- **Type-Safe**: สร้าง struct และ method signature ให้ตรงกับชนิดข้อมูลในตารางอัตโนมัติ
- **Zero Runtime Overhead**: โค้ดที่ generate ออกมาใช้ `database/sql` หรือ driver อย่าง `pgx` โดยตรง ไม่มี reflection หนัก ๆ
- **จับ error ได้เร็ว**: ตรวจสอบ syntax ของ SQL และความสอดคล้องกับ schema ให้ก่อนเอาไปรันจริง
- **รองรับ Transaction**: ใช้ `WithTx` เพื่อครอบการทำงานใน transaction ได้สะดวก

## การติดตั้ง

สามารถติดตั้ง `sqlc` ได้หลายวิธี เช่น ผ่าน `go install` หรือ Homebrew บน macOS

ติดตั้งผ่าน Go

{% highlight shell %}
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
{% endhighlight %}

หรือติดตั้งผ่าน Homebrew บน macOS

{% highlight shell %}
brew install sqlc
{% endhighlight %}

ตรวจสอบเวอร์ชันหลังติดตั้ง

{% highlight shell %}
sqlc version
{% endhighlight %}

## โครงสร้างโปรเจคและไฟล์ sqlc.yaml

ตัวอย่างโครงสร้างไฟล์พื้นฐานสำหรับโปรเจคที่ใช้ PostgreSQL

{% highlight text %}
.
├── go.mod
├── sqlc.yaml
├── schema.sql
├── query.sql
└── db/          # โฟลเดอร์ปลายทางสำหรับโค้ดที่ generate
{% endhighlight %}

สร้างไฟล์ `sqlc.yaml` เพื่อกำหนดตำแหน่งไฟล์ schema, query และ package ปลายทาง

{% highlight yaml %}
version: "2"
sql:
  - engine: "postgresql"
    queries: "query.sql"
    schema: "schema.sql"
    gen:
      go:
        package: "db"
        out: "db"
        sql_package: "pgx/v5"
{% endhighlight %}

หากต้องการใช้กับ `database/sql` มาตรฐานแทน `pgx/v5` สามารถตัด `sql_package` ออกได้

## เขียน Schema และ SQL Query

สร้างไฟล์ `schema.sql` สำหรับนิยามตาราง

{% highlight sql %}
CREATE TABLE authors (
  id   BIGSERIAL PRIMARY KEY,
  name TEXT      NOT NULL,
  bio  TEXT
);
{% endhighlight %}

จากนั้นสร้างไฟล์ `query.sql` โดยใส่ annotation รูปแบบ `-- name: <MethodName> :<Command>` เหนือแต่ละคำสั่ง SQL

{% highlight sql %}
-- name: GetAuthor :one
SELECT * FROM authors
WHERE id = $1 LIMIT 1;

-- name: ListAuthors :many
SELECT * FROM authors
ORDER BY name;

-- name: CreateAuthor :one
INSERT INTO authors (
  name, bio
) VALUES (
  $1, $2
)
RETURNING *;

-- name: DeleteAuthor :exec
DELETE FROM authors
WHERE id = $1;
{% endhighlight %}

ความหมายของ annotation ที่ใช้บ่อย

- `:one` คืนค่าผลลัพธ์ 1 แถว (struct + error)
- `:many` คืนค่าเป็น slice ของ struct
- `:exec` รันคำสั่งโดยไม่คืนค่า row (คืนเฉพาะ error)
- `:execrows` คืนจำนวนแถวที่ได้รับผลกระทบ

## Generate โค้ด Go และนำไปใช้งาน

รันคำสั่ง generate ที่ root ของโปรเจค

{% highlight shell %}
sqlc generate
{% endhighlight %}

`sqlc` จะสร้างไฟล์ในโฟลเดอร์ `db/` ให้ เช่น `models.go`, `db.go` และ `query.sql.go`

ตัวอย่างการเรียกใช้งานใน `main.go`

{% highlight go %}
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/pgtype"

	"your-module/db"
)

func main() {
	ctx := context.Background()

	conn, err := pgx.Connect(ctx, "postgres://user:password@localhost:5432/app?sslmode=disable")
	if err != nil {
		log.Fatal(err)
	}
	defer conn.Close(ctx)

	queries := db.New(conn)

	// สร้างข้อมูลใหม่
	insertedAuthor, err := queries.CreateAuthor(ctx, db.CreateAuthorParams{
		Name: "Devไปวันๆ",
		Bio: pgtype.Text{
			String: "เขียน Go และเล่นกับ SQL เป็นประจำ",
			Valid:  true,
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	// ดึงข้อมูลตาม ID
	fetchedAuthor, err := queries.GetAuthor(ctx, insertedAuthor.ID)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("Author: %s (ID: %d)\n", fetchedAuthor.Name, fetchedAuthor.ID)
}
{% endhighlight %}

ถ้าต้องการทำงานแบบ Transaction ก็สามารถเรียก `queries.WithTx(tx)` แล้วส่ง `db.Queries` ชุดใหม่ที่มี transaction ผูกอยู่ไปใช้งานต่อได้ทันที

## สรุป

`sqlc` เหมาะมากสำหรับทีมที่อยากเขียน SQL เองแบบเต็มรูปแบบ แต่ยังต้องการความปลอดภัยของ type checking ในภาษา Go ลดโอกาสเกิด bug จากการพิมพ์ชื่อ column ผิด หรือ map struct ไม่ตรงกับ database schema และยังช่วยลดโค้ดซ้ำ ๆ ในชั้น repository ลงได้เยอะ
