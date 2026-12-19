---
layout: post
title: "[Rust] สร้าง REST API พร้อม OpenAPI 3.1 และ Scalar UI แบบ Compile-Time ด้วย utoipa"
short_description: "แนะนำ juhaku/utoipa เวอร์ชัน 6.0.0 ไลบรารีสร้าง OpenAPI 3.1 Specification แบบ Code-First สำหรับ Rust ที่คอมไพล์ Schema จาก Macro พร้อม utoipa-axum OpenApiRouter, Bearer Auth SecurityAddon และ Scalar UI"
date: 2026-12-19 20:05:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/16.png
author: "Devไปวันๆ"
---

เวลาพัฒนา REST API ด้วย Rust (เช่นใช้ **Axum**, Actix-web หรือ Rocket) ปัญหาคลาสสิกที่ทีมพัฒนามักเจอคือ **โค้ด API กับเอกสาร OpenAPI/Swagger มักไม่ตรงกัน** พอเพิ่ม field ใหม่ใน `struct` แก้ query parameter หรือย้าย path ใน router แล้วลืมอัปเดตไฟล์ `openapi.yaml` ฝั่ง Frontend หรือทีมอื่นที่ดึงสเปกไป generate client ก็จะได้ข้อมูลที่ล้าสมัยทันที

`utoipa` (`juhaku/utoipa`) คือไลบรารีสร้าง **OpenAPI 3.1** แบบ **Code-First** ที่ทำงานตอน **Compile-Time** ผ่าน Procedural Macros โดยไม่ต้องพึ่ง runtime reflection ช่วยให้ `struct`, `enum`, handler และ route ของ Axum กลายเป็นแหล่งความจริงเพียงหนึ่งเดียว (Single Source of Truth) ทั้งในฝั่งโค้ดและเอกสาร API

Repository: [github.com/juhaku/utoipa](https://github.com/juhaku/utoipa) · Docs: [docs.rs/utoipa](https://docs.rs/utoipa) · License: Apache-2.0 / MIT

## utoipa คืออะไร และมีจุดเด่นอะไรบ้าง

`utoipa` ออกแบบมาให้แยกส่วน core ออกจากการผูกกับ web framework และ UI viewer เพื่อให้เลือกเปิดใช้เฉพาะส่วนที่โปรเจคต้องการจริง ๆ:

- **Compile-Time Macros ไม่กิน Overhead ตอนรัน**: ใช้ `#[derive(ToSchema)]`, `#[derive(IntoParams)]`, `#[utoipa::path]` และ `#[derive(OpenApi)]` เพื่อสร้างโครงสร้าง OpenAPI ตั้งแต่ตอนคอมไพล์
- **รองรับ OpenAPI 3.1.0 เต็มรูปแบบ**: ทั้ง JSON Schema 2020-12, `RefOr<T>` สำหรับอ้างอิง schema ซ้ำ, generic types, `Option<T>`, `enum` และ validation constraints เช่น `min_length`, `minimum`, `maximum`, `example`
- **ผูก Route กับ Spec เป็นจุดเดียวด้วย `utoipa-axum`**: ใช้ `OpenApiRouter` และมาโคร `routes!(...)` เพื่อลงทะเบียน Axum handler พร้อมดึง path และ schema เข้า OpenAPI อัตโนมัติ ลดปัญหาลืมเพิ่ม handler ใน `#[openapi(paths(...))]` และแก้ปัญหา path prefix เวลา `.nest("/api", ...)`
- **ปรับแต่ง Security และ Metadata ได้ผ่าน `Modify`**: สามารถเขียน `SecurityAddon` เพื่อใส่ Bearer JWT, API Key หรือ OAuth2 ลงใน `components.securitySchemes` ได้ตรงตามโครงสร้างจริง
- **เลือกใช้ UI Viewer ได้หลากหลาย**: มี crate เสริมอย่าง `utoipa-scalar` (Scalar UI), `utoipa-swagger-ui` (Swagger UI), `utoipa-redoc` และ `utoipa-rapidoc` ที่ `.merge(...)` เข้ากับ `axum::Router` ได้ทันที

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงด้วย **Rust `1.93.1`** (edition `2024`) ร่วมกับแพ็กเกจหลัก:

- `utoipa 6.0.0` (เปิด feature `axum_extras` สำหรับ `axum::extract::Path` และ `Query`)
- `utoipa-axum 0.3.0`
- `utoipa-scalar 0.4.0` (เปิด feature `axum`)
- `axum 0.8` และ `tokio 1.54.2`

สร้างโปรเจคและเพิ่ม dependencies ด้วยคำสั่ง:

{% highlight shell %}
cargo new utoipa_demo && cd utoipa_demo
cargo add axum@0.8 serde --features serde/derive serde_json tokio --features tokio/full
cargo add utoipa --features utoipa/axum_extras utoipa-axum utoipa-scalar --features utoipa-scalar/axum
cargo add --dev tower --features tower/util http-body-util
{% endhighlight %}

ไฟล์ `Cargo.toml` ที่ได้จะมีหน้าตาดังนี้:

{% highlight toml %}
[package]
name = "utoipa_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = "0.8"
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
tokio = { version = "1.54.2", features = ["full"] }
utoipa = { version = "6.0.0", features = ["axum_extras"] }
utoipa-axum = "0.3.0"
utoipa-scalar = { version = "0.4.0", features = ["axum"] }

[dev-dependencies]
http-body-util = "0.1.5"
tower = { version = "0.5.3", features = ["util"] }
{% endhighlight %}

## นิยาม Schema และ Query Parameters ด้วย `ToSchema` และ `IntoParams`

เริ่มจากการประกาศโมเดลข้อมูล `Task`, `TaskStatus`, `CreateTaskRequest`, `ErrorResponse` รวมถึง query parameter `TaskFilter` โดยใส่ `#[derive(ToSchema)]` และ `#[derive(IntoParams)]` ลงบน struct ที่มีอยู่แล้ว:

- `#[schema(example = ..., min_length = 3)]` ช่วยกำหนดตัวอย่างข้อมูลและข้อจำกัดใน JSON Schema เพื่อให้หน้าเอกสารแสดง payload ตัวอย่างพร้อมลองยิงได้ทันที
- `#[into_params(parameter_in = Query)]` บอก `utoipa` ว่าทุก field ใน `TaskFilter` เป็น query parameter และสามารถใส่ doc comment (`/// ...`) ให้กลายเป็นคำอธิบาย parameter ใน OpenAPI ได้เลย

{% highlight rust %}
use std::sync::{Arc, Mutex};

use axum::{
    Json, Router,
    extract::{Path, Query, State},
    http::StatusCode,
    response::IntoResponse,
    routing::get,
};
use serde::{Deserialize, Serialize};
use utoipa::{
    IntoParams, Modify, OpenApi, ToSchema,
    openapi::security::{HttpAuthScheme, HttpBuilder, SecurityScheme},
};
use utoipa_axum::{router::OpenApiRouter, routes};
use utoipa_scalar::{Scalar, Servable};

#[derive(Clone, Default)]
struct AppState {
    tasks: Arc<Mutex<Vec<Task>>>,
    next_id: Arc<Mutex<u64>>,
}

#[derive(Clone, Serialize, Deserialize, ToSchema, PartialEq, Eq, Debug)]
#[serde(rename_all = "snake_case")]
enum TaskStatus {
    Todo,
    InProgress,
    Done,
}

#[derive(Clone, Serialize, Deserialize, ToSchema, Debug)]
struct Task {
    #[schema(example = 1)]
    id: u64,
    #[schema(example = "เขียนสเปก OpenAPI ด้วย utoipa")]
    title: String,
    status: TaskStatus,
    #[schema(example = "รองรับ Axum 0.8 และ Scalar UI")]
    note: Option<String>,
}

#[derive(Deserialize, ToSchema)]
struct CreateTaskRequest {
    #[schema(min_length = 3, example = "เพิ่ม Healthcheck Endpoint")]
    title: String,
    #[schema(example = "ตรวจสอบสถานะการเชื่อมต่อฐานข้อมูล")]
    note: Option<String>,
}

#[derive(Serialize, Deserialize, ToSchema)]
struct ErrorResponse {
    #[schema(example = "task not found")]
    error: String,
}

#[derive(Deserialize, IntoParams)]
#[into_params(parameter_in = Query)]
struct TaskFilter {
    /// กรองรายการตามสถานะ (todo, in_progress, done)
    status: Option<TaskStatus>,
    /// จำกัดจำนวนรายการที่ส่งกลับ
    #[param(minimum = 1, maximum = 100)]
    limit: Option<usize>,
}
{% endhighlight %}

## เพิ่ม Bearer JWT Security และกำหนด OpenAPI Metadata

สำหรับ API ที่มีการยืนยันตัวตนด้วย Bearer Token เราสามารถ implement trait `utoipa::Modify` เพื่อแทรก `SecurityScheme` เข้าไปใน `openapi.components` จากนั้นส่ง `&SecurityAddon` เข้าไปใน `modifiers(&SecurityAddon)` ของ `#[derive(OpenApi)]`:

{% highlight rust %}
struct SecurityAddon;

impl Modify for SecurityAddon {
    fn modify(&self, openapi: &mut utoipa::openapi::OpenApi) {
        if let Some(components) = openapi.components.as_mut() {
            components.add_security_scheme(
                "bearer_auth",
                SecurityScheme::Http(
                    HttpBuilder::new()
                        .scheme(HttpAuthScheme::Bearer)
                        .bearer_format("JWT")
                        .build(),
                ),
            );
        }
    }
}

#[derive(OpenApi)]
#[openapi(
    info(
        title = "Task Service API",
        version = "1.0.0",
        description = "ตัวอย่าง REST API ด้วย Axum และ utoipa (OpenAPI 3.1)"
    ),
    modifiers(&SecurityAddon),
    tags(
        (name = "tasks", description = "จัดการรายการงาน (Tasks)")
    )
)]
struct ApiDoc;
{% endhighlight %}

สังเกตว่าใน `#[openapi(...)]` เราไม่จำเป็นต้องเขียนรายการ `paths(...)` และ `components(schemas(...))` เองทั้งหมด เพราะ `OpenApiRouter` จาก `utoipa-axum` จะเก็บ path และ schema ที่อ้างอิงจาก handler ที่ลงทะเบียนไว้ให้อัตโนมัติ

## เขียน Axum Handlers พร้อม `#[utoipa::path]`

แต่ละ handler ของ Axum จะถูกกำกับด้วย `#[utoipa::path(...)]` เพื่อระบุ HTTP method, path, tag, parameters, request body, security requirement และ response status codes ที่เป็นไปได้:

{% highlight rust %}
#[utoipa::path(
    get,
    path = "/tasks",
    tag = "tasks",
    params(TaskFilter),
    responses(
        (status = 200, description = "ดึงรายการงานสำเร็จ", body = [Task])
    )
)]
async fn list_tasks(
    State(state): State<AppState>,
    Query(filter): Query<TaskFilter>,
) -> Json<Vec<Task>> {
    let tasks = state.tasks.lock().unwrap();
    let filtered = tasks
        .iter()
        .filter(|t| filter.status.as_ref().is_none_or(|s| &t.status == s))
        .take(filter.limit.unwrap_or(usize::MAX))
        .cloned()
        .collect();
    Json(filtered)
}

#[utoipa::path(
    post,
    path = "/tasks",
    tag = "tasks",
    request_body = CreateTaskRequest,
    security(
        ("bearer_auth" = [])
    ),
    responses(
        (status = 201, description = "สร้างงานใหม่สำเร็จ", body = Task),
        (status = 400, description = "ข้อมูลไม่ถูกต้อง", body = ErrorResponse)
    )
)]
async fn create_task(
    State(state): State<AppState>,
    Json(payload): Json<CreateTaskRequest>,
) -> impl IntoResponse {
    if payload.title.trim().len() < 3 {
        return (
            StatusCode::BAD_REQUEST,
            Json(ErrorResponse {
                error: "title must be at least 3 characters".to_string(),
            }),
        )
            .into_response();
    }

    let mut next_id = state.next_id.lock().unwrap();
    *next_id += 1;
    let task = Task {
        id: *next_id,
        title: payload.title,
        status: TaskStatus::Todo,
        note: payload.note,
    };

    state.tasks.lock().unwrap().push(task.clone());
    (StatusCode::CREATED, Json(task)).into_response()
}

#[utoipa::path(
    get,
    path = "/tasks/{id}",
    tag = "tasks",
    params(
        ("id" = u64, Path, description = "รหัสของงาน")
    ),
    responses(
        (status = 200, description = "พบข้อมูลงาน", body = Task),
        (status = 404, description = "ไม่พบงานที่ระบุ", body = ErrorResponse)
    )
)]
async fn get_task(
    State(state): State<AppState>,
    Path(id): Path<u64>,
) -> impl IntoResponse {
    let tasks = state.tasks.lock().unwrap();
    match tasks.iter().find(|t| t.id == id) {
        Some(task) => (StatusCode::OK, Json(task.clone())).into_response(),
        None => (
            StatusCode::NOT_FOUND,
            Json(ErrorResponse {
                error: format!("task {id} not found"),
            }),
        )
            .into_response(),
    }
}
{% endhighlight %}

## รวม Route และเสิร์ฟ Scalar UI ด้วย `OpenApiRouter`

จุดเด่นของ `utoipa-axum` คือเมื่อเราสร้าง `OpenApiRouter` แล้ว `.nest("/api", task_router)` ก่อนเรียก `.split_for_parts()` ตัว `api_doc` ที่ได้จะนำ prefix `/api` ไปต่อหน้า `/tasks` และ `/tasks/{id}` ให้เป็น `/api/tasks` และ `/api/tasks/{id}` โดยอัตโนมัติ ตรงกับ routing ของ Axum 100%

จากนั้นเราก็เสิร์ฟ JSON spec ที่ `/api-docs/openapi.json` และรวมหน้าเอกสาร **Scalar UI** ที่ `/docs`:

{% highlight rust %}
fn build_app(state: AppState) -> (Router, utoipa::openapi::OpenApi) {
    let task_router = OpenApiRouter::new()
        .routes(routes!(list_tasks, create_task))
        .routes(routes!(get_task));

    let (api_router, api_doc) = OpenApiRouter::with_openapi(ApiDoc::openapi())
        .nest("/api", task_router)
        .split_for_parts();

    let spec_doc = api_doc.clone();
    let app = api_router
        .route(
            "/api-docs/openapi.json",
            get(move || {
                let doc = spec_doc.clone();
                async move { Json(doc) }
            }),
        )
        .merge(Scalar::with_url("/docs", api_doc.clone()))
        .with_state(state);

    (app, api_doc)
}

#[tokio::main]
async fn main() {
    let (app, _api) = build_app(AppState::default());
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .expect("bind port 3000");
    println!("Listening on http://127.0.0.1:3000/docs");
    axum::serve(listener, app).await.expect("serve axum");
}
{% endhighlight %}

หมายเหตุ: หากในโปรเจคต้องการใช้ Swagger UI แทน Scalar สามารถเปลี่ยนมาใช้ crate `utoipa-swagger-ui` (เวอร์ชัน `10.x` สำหรับ `utoipa 6`) ได้ในรูปแบบเดียวกัน

## เขียน Test ตรวจสอบทั้ง OpenAPI Spec และ Endpoint

ข้อดีอีกอย่างของการแยกฟังก์ชัน `build_app` ออกมาคือเราสามารถใช้ `tower::ServiceExt::oneshot` ยิงทดสอบทั้ง `/api-docs/openapi.json`, หน้า `/docs` และ CRUD endpoints ได้โดยไม่ต้องเปิดพอร์ต TCP จริง:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;
    use axum::body::Body;
    use axum::http::Request;
    use http_body_util::BodyExt;
    use tower::ServiceExt;

    #[tokio::test]
    async fn openapi_spec_contains_paths_and_security() {
        let (app, api_doc) = build_app(AppState::default());

        // 1. ตรวจสอบจาก struct โดยตรง
        let json = api_doc.to_pretty_json().expect("serialize openapi");
        assert!(json.contains("\"/api/tasks\""));
        assert!(json.contains("\"/api/tasks/{id}\""));
        assert!(json.contains("\"bearer_auth\""));

        // 2. ตรวจสอบผ่าน HTTP endpoint /api-docs/openapi.json
        let res = app
            .clone()
            .oneshot(
                Request::builder()
                    .uri("/api-docs/openapi.json")
                    .body(Body::empty())
                    .unwrap(),
            )
            .await
            .unwrap();
        assert_eq!(res.status(), StatusCode::OK);

        let body = res.into_body().collect().await.unwrap().to_bytes();
        let parsed: serde_json::Value = serde_json::from_slice(&body).unwrap();
        assert_eq!(parsed["openapi"], "3.1.0");
        assert_eq!(parsed["info"]["title"], "Task Service API");
        assert!(parsed["components"]["schemas"]["Task"].is_object());
        assert!(parsed["components"]["securitySchemes"]["bearer_auth"].is_object());

        // 3. ตรวจสอบหน้า Scalar UI
        let docs_res = app
            .oneshot(
                Request::builder()
                    .uri("/docs")
                    .body(Body::empty())
                    .unwrap(),
            )
            .await
            .unwrap();
        assert_eq!(docs_res.status(), StatusCode::OK);
    }

    #[tokio::test]
    async fn task_crud_endpoints_work() {
        let (app, _) = build_app(AppState::default());

        let create_res = app
            .clone()
            .oneshot(
                Request::builder()
                    .method("POST")
                    .uri("/api/tasks")
                    .header("content-type", "application/json")
                    .body(Body::from(
                        r#"{"title":"ทดสอบ utoipa","note":"สร้างจาก unit test"}"#,
                    ))
                    .unwrap(),
            )
            .await
            .unwrap();
        assert_eq!(create_res.status(), StatusCode::CREATED);

        let list_res = app
            .clone()
            .oneshot(
                Request::builder()
                    .uri("/api/tasks?status=todo&limit=10")
                    .body(Body::empty())
                    .unwrap(),
            )
            .await
            .unwrap();
        assert_eq!(list_res.status(), StatusCode::OK);
        let list_body = list_res.into_body().collect().await.unwrap().to_bytes();
        let tasks: Vec<Task> = serde_json::from_slice(&list_body).unwrap();
        assert_eq!(tasks.len(), 1);
        assert_eq!(tasks[0].id, 1);
        assert_eq!(tasks[0].title, "ทดสอบ utoipa");

        let missing_res = app
            .oneshot(
                Request::builder()
                    .uri("/api/tasks/999")
                    .body(Body::empty())
                    .unwrap(),
            )
            .await
            .unwrap();
        assert_eq!(missing_res.status(), StatusCode::NOT_FOUND);
    }
}
{% endhighlight %}

รันตรวจสอบด้วย `cargo clippy` และ `cargo test`:

{% highlight text %}
$ cargo clippy --all-targets -- -D warnings && cargo test
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4.92s
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.05s
     Running unittests src/main.rs

running 2 tests
test tests::task_crud_endpoints_work ... ok
test tests::openapi_spec_contains_paths_and_security ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้จริง

- **จับคู่เวอร์ชันให้ตรงกัน**: `utoipa 6.x` (MSRV Rust 1.88+) ออกแบบมาให้ใช้คู่กับ `utoipa-axum 0.3.x` และ `utoipa-scalar 0.4.x` (หรือ `utoipa-swagger-ui 10.x`) หากใช้ `utoipa 5.x` ต้องลดเวอร์ชันของ crate เสริมตามให้สอดคล้องกัน
- **แยก `OpenApi` struct ไป Export ไฟล์ JSON ใน CI ได้**: สามารถเรียก `ApiDoc` (หรือฟังก์ชันสร้าง `OpenApiRouter`) จาก CLI subcommand หรือ test เพื่อเขียนไฟล์ `openapi.json` ส่งต่อให้เครื่องมืออย่าง `openapi-typescript` หรือ `orval` สร้าง client SDK ได้โดยไม่ต้องรัน server
- **ปิดหน้า Docs ใน Production เมื่อจำเป็น**: สำหรับ API ภายในหรือระบบที่ต้องการซ่อน schema จากสาธารณะ ควรเปิด `.merge(Scalar::with_url(...))` เฉพาะเมื่อตั้งค่า environment flag หรือวางไว้หลัง authentication middleware

## สรุป

`utoipa` เป็นเครื่องมือที่ช่วยให้การทำเอกสาร OpenAPI 3.1 ใน Rust ไม่ใช่ภาระที่ต้องคอยตามแก้แยกจากโค้ดอีกต่อไป เมื่อใช้คู่กับ `utoipa-axum` และ `utoipa-scalar` เราจะได้ทั้ง Axum router, Type-Safe Schema, Security definition และหน้า Interactive API Docs ที่ตรงกับโค้ดจริงเสมอ ใครที่กำลังสร้าง Web API ด้วย Rust ลองหยิบไปใช้งานในโปรเจคถัดไปดูครับ
