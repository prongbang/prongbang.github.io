---
layout: post
title: "[AI] สร้าง AI Agent, Type-Safe Tool Calling และ RAG Pipeline ในภาษา Rust ด้วย Rig"
short_description: "แนะนำ 0xPlaygrounds/rig (rig v0.47.2) เฟรมเวิร์กภาษา Rust สำหรับพัฒนาแอปพลิเคชัน LLM, AI Agent และ RAG รองรับกว่า 25+ Provider (OpenAI, Anthropic, Gemini, Ollama), #[rig_tool], Tool Trait, ExtractorBuilder, InMemoryVectorStore และทดสอบแบบ Offline ด้วย MockCompletionModel"
date: 2026-12-26 09:05:00 +0700
categories: [ai]
tags: [ai, rust]
cover_image: /assets/images/ai/5.png
author: "Devไปวันๆ"
---

เวลาพัฒนาแอปพลิเคชันสาย **LLM และ AI Agent** นักพัฒนาส่วนใหญ่มักเริ่มต้นด้วยฝั่ง Python หรือ TypeScript แต่เมื่อต้องการนำระบบไปรันบน Production ที่เน้น **Latency ต่ำ, Memory Safety, Concurrency สูง และ Deploy เป็น Single Binary ขนาดกะทัดรัด** (หรือคอมไพล์ไปรันบน WebAssembly) ภาษา **Rust** มักติดปัญหาว่าต้องเขียนโค้ดต่อ HTTP Client, แปลง Schema สำหรับ Tool Calling และจัดการ Conversation History ของแต่ละ Provider เองทั้งหมด

**`Rig`** (`0xPlaygrounds/rig`) เป็นเฟรมเวิร์กโอเพนซอร์สแบบ Modular ในภาษา **Rust** (MIT License) ที่ออกแบบมาเพื่อแก้ปัญหานี้โดยเฉพาะ โดยรวม API ของ LLM Provider มากกว่า 25 เจ้า และ Vector Store หลากหลายตัวไว้หลังอินเทอร์เฟซเดียวที่มี Type Safety ระดับ Compile-time พร้อมระบบ **Agent Orchestration, Tool Calling (`#[rig_tool]` / `Tool` trait), Structured Extraction และ RAG Pipeline** ในตัว

Repository: [github.com/0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Docs: [rig.rs/docs](https://rig.rs/docs) | Crate: [docs.rs/rig](https://docs.rs/rig)

## Rig คืออะไร และมีสถาปัตยกรรมอย่างไร

แกนหลักของ Rig แบ่งออกเป็น Crate ย่อยที่เลือกเปิดผ่าน Cargo Feature ได้อย่างยืดหยุ่น ทำให้โปรเจคคอมไพล์เฉพาะส่วนที่ใช้งานจริงเท่านั้น โดยมีจุดเด่นสำคัญดังนี้:

- **Unified Model API (รองรับ 25+ Providers)**: เชื่อมต่อ **OpenAI, Anthropic (Claude), Google Gemini, Ollama, DeepSeek, Groq, Mistral, Cohere, OpenRouter, xAI** รวมถึงส่วนเสริมอย่าง AWS Bedrock (`rig-bedrock`), Google Vertex AI (`rig-vertexai`) และโมเดลรันในเครื่องผ่าน `rig-candle` / `rig-fastembed` โดยใช้ `DynModel<Completion>` (`model.erase()`) เพื่อสลับผู้ให้บริการได้จาก Config โดยไม่ต้องรื้อโค้ด
- **Ergonomic Agent Runtime (`AgentBuilder`)**: สร้าง Agent พร้อม `preamble` (System Prompt), `dynamic_context` (ดึงบริบทจาก Vector Store อัตโนมัติ), `default_max_turns`, Streaming และ Lifecycle Hooks รวมถึง `rig-memory` สำหรับเก็บประวัติสนทนา
- **Type-Safe Tool Calling (`#[rig_tool]` และ `Tool` Trait)**: เขียนฟังก์ชัน Rust ธรรมดาแล้วติด Macro `#[rig_tool(...)]` เพื่อสร้าง JSON Schema และแปลง Argument ให้อัตโนมัติ หรือ implement `Tool` trait เองเมื่อต้องการควบคุม `ToolContext` และ Error Type แบบละเอียด
- **Structured Output (`ExtractorBuilder<T>`)**: บังคับให้ LLM คืนค่าออกมาเป็น Rust Struct ที่มี Type ชัดเจนผ่าน `serde` + `schemars` พร้อมข้อมูล Token Usage
- **Built-in RAG & Vector Search**: ใช้ `#[derive(Embed)]` คู่กับ `#[embed]` เพื่อสร้าง Vector Embedding จาก Struct ได้ทันที รองรับ `InMemoryVectorStore` ในตัว และต่อยอดไปยัง Vector DB ภายนอกอย่าง Qdrant, LanceDB และ PostgreSQL ได้ผ่าน companion crates
- **Deterministic Offline Testing (`test-utils`)**: `rig-core` มี `MockCompletionModel`, `MockTurn` และ `MockEmbeddings` มาให้ในตัว ช่วยให้เขียน `cargo test` เพื่อทดสอบ Agent Loop, การเรียก Tool และ RAG Flow ได้แบบ 100% Offline โดยไม่ต้องยิง API จริง

| องค์ประกอบ / Crate | บทบาทหลักใน Rig | ตัวอย่างการใช้งาน |
| --- | --- | --- |
| **`rig-core`** | Core primitives: Messages, Providers, `Model`, `Tool`, `Embed`, `VectorStoreIndex` | โครงสร้างพื้นฐานและ Contract กลาง |
| **`rig-agent`** | Runtime สำหรับ `AgentBuilder`, Multi-turn Tool Loop, Streaming, Hooks | สั่งงาน Agent (`agent.prompt(...).await`) |
| **`rig-derive`** | Proc-macros: `#[rig_tool]`, `#[derive(Embed)]`, `#[derive(ContextValue)]` | ลด Boilerplate ของ Tool และ Embedding |
| **`rig-reqwest`** | HTTP Transport หลัก (รองรับ `rustls` และ `native-tls`) | เชื่อมต่อ API ของ Cloud/Local LLM |
| **`rig-memory` / `rig-cassette`** | เก็บ Conversation State และ Record/Replay การเรียก LLM | Persistent chat & deterministic testing |

> หมายเหตุ: ตัว `rig` crate แบบ Default Features จะรวม `rig-cli` (Terminal Coding Agent ที่รันผ่านคำสั่ง `cargo install rig`) มาด้วย หากต้องการใช้เฉพาะ **Library** ในโปรเจค Rust แนะนำให้ตั้ง `default-features = false` และเลือกเปิดเฉพาะ `["agent", "derive", "reqwest"]` เพื่อลดขนาด Dependency และคอมไพล์ได้เร็วขึ้นมาก

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างโค้ดและการทดสอบทั้งหมดในบทความนี้ทดสอบจริงกับ **Rust `1.100.1`**, **`rig` `0.47.2`** และ **`rig-core` `0.47.2`** (เปิด `test-utils` ใน `dev-dependencies` สำหรับการทดสอบแบบ Offline)

สร้างโปรเจคใหม่และตั้งค่า `Cargo.toml`:

{% highlight shell %}
cargo new rig-demo && cd rig-demo
{% endhighlight %}

กำหนด Dependencies ในไฟล์ `Cargo.toml`:

{% highlight toml %}
[package]
name = "rig-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
rig = { version = "0.47.2", default-features = false, features = ["agent", "derive", "reqwest"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
schemars = "1"
thiserror = "2"
anyhow = "1"

[dev-dependencies]
rig-core = { version = "0.47.2", features = ["test-utils"] }
{% endhighlight %}

## 1. สลับ LLM Provider ได้อิสระด้วย `DynModel<Completion>`

หนึ่งในจุดแข็งของ `Rig` คือทุก Provider ใช้ Pattern การสร้าง `CompletionModel` ที่คล้ายกัน และสามารถเรียก `.erase()` เพื่อแปลงเป็น `DynModel<Completion>` ได้ ทำให้โค้ดส่วน Business Logic ไม่ผูกติดกับ Provider เจ้าใดเจ้าหนึ่ง:

{% highlight rust %}
use anyhow::Result;
use rig::operation::Completion;
use rig::providers::{anthropic, gemini, ollama, openai};
use rig::DynModel;

fn build_model(provider: &str) -> Result<DynModel<Completion>> {
    match provider {
        "anthropic" => Ok(anthropic::Anthropic::from_env()?
            .completion(anthropic::CLAUDE_SONNET_4_6)
            .erase()),
        "gemini" => Ok(gemini::Gemini::from_env()?
            .completion(gemini::completion::GEMINI_2_5_FLASH)
            .erase()),
        "ollama" => Ok(ollama::Ollama::new()
            .completion("qwen2.5:14b")
            .erase()),
        _ => Ok(openai::OpenAI::from_env()?
            .completion(openai::GPT_4O)
            .erase()),
    }
}
{% endhighlight %}

เมื่อได้โมเดลมาแล้ว การสร้าง Agent และส่ง Prompt ทำได้สั้นกระชับมาก:

{% highlight rust %}
use rig::prelude::*;

let agent = AgentBuilder::new(build_model("openai")?)
    .preamble("You are a concise Rust technical assistant.")
    .build();

let response = agent.prompt("Explain ownership in one sentence.").await?.output();
println!("{response}");
{% endhighlight %}

## 2. สร้าง Type-Safe Tool ด้วย `#[rig_tool]` และ `Tool` Trait

`Rig` ให้เราเลือกสร้าง Tool ได้ 2 แนวทางตามความซับซ้อนของงาน:

### 2.1 แบบรวดเร็วด้วย Macro `#[rig_tool]`

เพียงเขียนฟังก์ชัน Rust ที่คืนค่า `Result<T, E>` แล้วติด `#[rig_tool(...)]` ตัว Macro จะสร้าง Struct ชื่อ PascalCase (`CalculateDiscount`) พร้อม JSON Schema จากชื่อและชนิดตัวแปรให้อัตโนมัติ:

{% highlight rust %}
use rig::rig_tool;
use rig::tool::ToolExecutionError;

#[rig_tool(
    description = "Calculate discounted price in THB after applying a percentage discount",
    params(
        price = "Original product price in THB",
        discount_percent = "Discount percentage from 0 to 100"
    )
)]
fn calculate_discount(price: f64, discount_percent: f64) -> Result<f64, ToolExecutionError> {
    if !(0.0..=100.0).contains(&discount_percent) {
        return Err(ToolExecutionError::invalid_args(
            "discount_percent must be between 0 and 100",
        ));
    }
    let final_price = price * (1.0 - discount_percent / 100.0);
    Ok((final_price * 100.0).round() / 100.0)
}
{% endhighlight %}

### 2.2 แบบ Manual ผ่าน `impl Tool` (ควบคุม Error และ `ToolContext`)

กรณีที่ต้องการเข้าถึง `ToolContext` ของ Agent Runtime หรือกำหนด Custom Error Type ของตัวเอง สามารถ implement `rig::tool::Tool` โดยตรงร่วมกับ `schemars::JsonSchema`:

{% highlight rust %}
use rig::tool::{Tool, ToolContext};
use schemars::JsonSchema;
use serde::Deserialize;

#[derive(Deserialize, JsonSchema)]
pub struct OrderLookupArgs {
    /// Order ID such as ORD-1001
    pub order_id: String,
}

#[derive(Debug, thiserror::Error)]
#[error("Order '{0}' not found")]
pub struct OrderNotFoundError(String);

pub struct OrderLookupTool;

impl Tool for OrderLookupTool {
    const NAME: &'static str = "lookup_order";
    type Args = OrderLookupArgs;
    type Output = String;
    type Error = OrderNotFoundError;

    fn description(&self) -> String {
        "Look up the current shipping status of an order by its ID".to_string()
    }

    fn parameters(&self) -> serde_json::Value {
        serde_json::to_value(schemars::schema_for!(OrderLookupArgs)).unwrap_or_default()
    }

    async fn call(
        &self,
        _context: &mut ToolContext,
        args: Self::Args,
    ) -> std::result::Result<Self::Output, Self::Error> {
        match args.order_id.as_str() {
            "ORD-1001" => Ok("Shipped via Kerry Express (Tracking: TH998877)".to_string()),
            "ORD-1002" => Ok("Preparing in Bangkok warehouse".to_string()),
            _ => Err(OrderNotFoundError(args.order_id)),
        }
    }
}
{% endhighlight %}

จากนั้นนำทั้ง `CalculateDiscount` (ที่สร้างจาก `#[rig_tool]`) และ `OrderLookupTool` ไปผูกเข้ากับ `AgentBuilder` ด้วย `.tool(...)`:

{% highlight rust %}
let agent = AgentBuilder::new(model)
    .preamble("You are an e-commerce support assistant.")
    .tool(CalculateDiscount)
    .tool(OrderLookupTool)
    .default_max_turns(4)
    .build();
{% endhighlight %}

## 3. สกัดข้อมูลเป็น Rust Struct ด้วย `ExtractorBuilder<T>`

งานสาย AI Application จำนวนมากต้องการแปลงข้อความอิสระ (เช่น อีเมลลูกค้า, Ticket แจ้งปัญหา หรือ Log) ให้กลายเป็นโครงสร้างข้อมูลที่มี Type ชัดเจนเพื่อนำไปบันทึกฐานข้อมูลต่อ ใน `Rig` สามารถใช้ `ExtractorBuilder<T>` ได้ทันที:

{% highlight rust %}
use anyhow::Result;
use rig::extractor::ExtractorBuilder;
use rig::providers::openai::{self, OpenAI};
use schemars::JsonSchema;
use serde::{Deserialize, Serialize};

#[derive(Debug, Deserialize, JsonSchema, Serialize, PartialEq, Eq)]
pub struct SupportTicket {
    #[schemars(required)]
    pub customer_name: String,
    #[schemars(required)]
    pub category: String,
    #[schemars(required)]
    pub urgency: String,
    #[schemars(required)]
    pub summary: String,
}

async fn extract_ticket() -> Result<()> {
    let client = OpenAI::from_env()?;
    let extractor = ExtractorBuilder::<SupportTicket>::new(
        client.completion(openai::GPT_4O),
    )
    .build();

    let res = extractor
        .extract("Hi, I'm Somchai. My payment failed twice for ORD-1001, please fix urgently!")
        .await?;

    println!("Ticket: {:?}", res.output);
    println!("Total tokens: {:?}", res.usage.total_tokens);
    Ok(())
}
{% endhighlight %}

## 4. สร้าง RAG Pipeline ด้วย `#[derive(Embed)]` และ `InMemoryVectorStore`

สำหรับการค้นหาเอกสารเชิงความหมาย (Semantic Search) และส่งข้อมูลอ้างอิงเข้า Prompt แบบอัตโนมัติ (Retrieval-Augmented Generation) `Rig` มี `#[derive(Embed)]` ที่ให้เราติด `#[embed]` เฉพาะฟิลด์ที่ต้องการนำไปสร้าง Vector Embedding:

{% highlight rust %}
use anyhow::Result;
use rig::embeddings::EmbeddingsBuilder;
use rig::prelude::*;
use rig::providers::openai::{self, OpenAI};
use rig::vector_store::in_memory_store::InMemoryVectorStore;
use rig::vector_store::VectorSearchRequest;
use serde::{Deserialize, Serialize};

#[derive(Embed, Serialize, Deserialize, Clone, Debug, PartialEq, Eq)]
pub struct PolicyDoc {
    pub id: String,
    pub title: String,
    #[embed]
    pub content: String,
}

async fn run_rag() -> Result<()> {
    let client = OpenAI::from_env()?;
    let embedding_model = client.embedding(openai::TEXT_EMBEDDING_3_SMALL, None);
    let completion_model = client.completion(openai::GPT_4O);

    let docs = vec![
        PolicyDoc {
            id: "policy-1".into(),
            title: "Refund Policy".into(),
            content: "Customers can request a full refund within 14 days of purchase.".into(),
        },
        PolicyDoc {
            id: "policy-2".into(),
            title: "Shipping SLA".into(),
            content: "Domestic orders in Thailand arrive within 2-3 business days.".into(),
        },
    ];

    let embeddings = EmbeddingsBuilder::new(embedding_model.clone())
        .documents(docs)?
        .build()
        .await?;

    let store = InMemoryVectorStore::from_documents(embeddings);
    let index = store.index(embedding_model);

    // 1) ค้นหาจาก Vector Store โดยตรงผ่าน VectorSearchRequest
    let req = VectorSearchRequest::builder()
        .query("refund")
        .samples(1)
        .build();
    let hits = index.top_n::<PolicyDoc>(req).await?;
    println!("Top hit score={:.4}, title={}", hits[0].score, hits[0].document.title);

    // 2) หรือผูกเข้า Agent ด้วย .dynamic_context(1, index) ให้ค้นหาอัตโนมัติทุกคำถาม
    let rag_agent = AgentBuilder::new(completion_model)
        .preamble("Answer user questions using the retrieved company policy documents.")
        .dynamic_context(1, index)
        .build();

    let answer = rag_agent
        .prompt("How many days do I have for a refund?")
        .await?
        .output();
    println!("{answer}");
    Ok(())
}
{% endhighlight %}

## 5. เขียน Unit Test แบบ Offline 100% ด้วย `test-utils`

ข้อดีอย่างมากของการใช้งาน `Rig` บนระบบ Production คือเราไม่ต้องพึ่ง API Key จริงตอนรัน CI Test เพราะ `rig-core` มี `test_utils` (`MockCompletionModel`, `MockTurn`, `MockEmbeddings`) ให้จำลองทั้งลำดับการเรียก Tool, การ Extract Struct และ Vector Search:

{% highlight rust %}
#[cfg(test)]
mod tests {
    use super::*;
    use rig_core::message::{AssistantContent, ToolCall, ToolFunction, ToolName};
    use rig_core::test_utils::{MockCompletionModel, MockEmbeddings, MockTurn};
    use rig_core::vector_store::VectorStoreIndex;
    use serde_json::json;

    #[tokio::test]
    async fn test_agent_with_rig_tool_and_manual_tool() -> Result<()> {
        let model = MockCompletionModel::from_turns([
            MockTurn::from_contents([AssistantContent::ToolCall(ToolCall::from_wire(
                "call-1",
                ToolFunction::new(
                    ToolName::new("calculate_discount".to_string())?,
                    json!({ "price": 1000.0, "discount_percent": 15.0 }),
                ),
            ))]),
            MockTurn::from_contents([AssistantContent::ToolCall(ToolCall::from_wire(
                "call-2",
                ToolFunction::new(
                    ToolName::new("lookup_order".to_string())?,
                    json!({ "order_id": "ORD-1001" }),
                ),
            ))]),
            MockTurn::text("Final price is 850 THB and ORD-1001 is shipped via Kerry Express."),
        ]);

        let agent = AgentBuilder::new(model)
            .preamble("You are an e-commerce support assistant.")
            .tool(CalculateDiscount)
            .tool(OrderLookupTool)
            .default_max_turns(4)
            .build();

        let response = agent
            .prompt("Check ORD-1001 and apply 15% discount on 1000 THB.")
            .await?;

        assert_eq!(
            response.output(),
            "Final price is 850 THB and ORD-1001 is shipped via Kerry Express."
        );
        Ok(())
    }

    #[tokio::test]
    async fn test_structured_extractor() -> Result<()> {
        let model = MockCompletionModel::from_turns([MockTurn::from_contents([
            AssistantContent::ToolCall(ToolCall::from_wire(
                "extract-1",
                ToolFunction::new(
                    ToolName::new("submit".to_string())?,
                    json!({
                        "customer_name": "Somchai",
                        "category": "billing",
                        "urgency": "high",
                        "summary": "Payment failed twice for ORD-1001"
                    }),
                ),
            )),
        ])]);

        let extractor = ExtractorBuilder::<SupportTicket>::new(model).build();
        let result = extractor
            .extract("Hi, I'm Somchai. My payment failed twice for ORD-1001, urgent!")
            .await?;

        assert_eq!(
            result.output,
            SupportTicket {
                customer_name: "Somchai".into(),
                category: "billing".into(),
                urgency: "high".into(),
                summary: "Payment failed twice for ORD-1001".into(),
            }
        );
        Ok(())
    }

    #[tokio::test]
    async fn test_in_memory_vector_store_and_rag_agent() -> Result<()> {
        let embedding_model = MockEmbeddings::model();
        let docs = vec![
            PolicyDoc {
                id: "doc-1".into(),
                title: "Refund Policy".into(),
                content: "Full refund within 14 days.".into(),
            },
            PolicyDoc {
                id: "doc-2".into(),
                title: "Warranty".into(),
                content: "1 year hardware warranty.".into(),
            },
        ];

        let embeddings = EmbeddingsBuilder::new(embedding_model.clone())
            .documents(docs)?
            .build()
            .await?;

        let store = InMemoryVectorStore::from_documents(embeddings);
        let index = store.index(embedding_model);

        let req = VectorSearchRequest::builder()
            .query("refund")
            .samples(1)
            .build();
        let top_hits = index.top_n::<PolicyDoc>(req).await?;
        assert_eq!(top_hits.len(), 1);

        let completion_model = MockCompletionModel::from_turns([MockTurn::text(
            "You can request a full refund within 14 days.",
        )]);

        let rag_agent = AgentBuilder::new(completion_model)
            .preamble("Answer based on policy context.")
            .dynamic_context(1, index)
            .build();

        let reply = rag_agent.prompt("What is the refund window?").await?.output();
        assert_eq!(reply, "You can request a full refund within 14 days.");
        Ok(())
    }
}
{% endhighlight %}

ผลการรัน `cargo test` จริงในโปรเจคตัวอย่าง:

{% highlight text %}
running 3 tests
test tests::test_in_memory_vector_store_and_rag_agent ... ok
test tests::test_structured_extractor ... ok
test tests::test_agent_with_rig_tool_and_manual_tool ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.10s
{% endhighlight %}

## สรุป: เมื่อไหร่ควรเลือกใช้ Rig

- **เหมาะมากกับ**: บริการ Backend ภาษา Rust ที่ต้องการเชื่อมต่อ LLM หลายเจ้า (หรือเปลี่ยนไปใช้ Local Ollama ได้ง่าย), งานที่ต้องการ Type-Safe Tool Calling และ Structured JSON Extraction รวมถึงระบบที่ต้องรวม RAG + Vector Search เข้ากับ Rust Microservice หรือ WebAssembly
- **ข้อควรระวัง**: ตัวเฟรมเวิร์กยังอยู่ในช่วง `0.x` (Pre-1.0) ซึ่งอาจมี Breaking Change ระหว่าง Minor Version (เช่น Signature ของ `top_n` ที่เปลี่ยนมารับ `VectorSearchRequest` และ `.output()` บน Response) จึงควร Pin เวอร์ชันใน `Cargo.toml` และอ่าน `CHANGELOG.md` / `MIGRATING.md` ก่อนอัปเกรดทุกครั้ง
