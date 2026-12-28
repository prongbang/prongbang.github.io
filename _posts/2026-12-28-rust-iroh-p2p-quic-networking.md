---
layout: post
title: "[Rust] สร้างระบบ P2P ผ่าน QUIC เชื่อมต่อด้วย Public Key ด้วย iroh 1.7"
short_description: "เจาะลึก n0-computer/iroh (v1.7.0) ไลบรารี P2P QUIC Networking สำหรับภาษา Rust ที่ใช้ Ed25519 EndpointId แทน IP Address พร้อม NAT Hole-Punching, Encrypted Relay Fallback, Post-Quantum Key Exchange (ML-KEM) โดยค่าเริ่มต้น, ALPN Router และ Connection Screening ทดสอบจริงด้วย Cargo"
date: 2026-12-28 09:05:00 +0700
categories: [rust]
tags: [rust]
cover_image: /assets/images/rust/22.png
author: "Devไปวันๆ"
---

เวลาเขียนระบบเชื่อมต่อระหว่างอุปกรณ์แบบ **Peer-to-Peer (P2P)** เช่น เครื่องมือ Sync ไฟล์, ระบบ Agent สื่อสารกันข้ามเครือข่าย หรือบริการ Edge ที่ต้องคุยกันตรง ๆ โดยไม่อยากพึ่ง Central Server ตัวกลาง ปัญหาคลาสสิกที่เจอมักเป็นเรื่องเดิมเสมอ: IP Address เปลี่ยนตลอดเวลาเมื่อสลับ Wi-Fi/4G, เครื่องอยู่หลัง NAT/Firewall ทำให้ Dial เข้าหาไม่ได้, ต้องทำ TLS Certificate และ Authentication เอง และถ้า Hole-Punching ไม่ผ่านทราฟฟิกก็ขาดหายทันที

**`iroh`** ([n0-computer/iroh](https://github.com/n0-computer/iroh)) คือไลบรารี **P2P QUIC Networking** สำหรับภาษา Rust (Dual-licensed: MIT OR Apache-2.0) ที่เปลี่ยนโมเดลการเชื่อมต่อจาก **"Dial by IP"** มาเป็น **"Dial by Public Key (`EndpointId`)"** บนโปรโตคอล QUIC โดยจัดการทั้งการเข้ารหัส TLS, การค้นหา Peer, NAT Hole-Punching, Multipath Switching ไปจนถึง Encrypted Relay Fallback ให้ครบในตัว และในเวอร์ชัน **`1.7.0`** ยังเปิดใช้ **Post-Quantum Key Exchange (`ML-KEM` via `tls-ring-ml-kem`)** เป็นค่าเริ่มต้นอีกด้วย

Repository: [github.com/n0-computer/iroh](https://github.com/n0-computer/iroh) | Docs: [docs.rs/iroh/1.7.0](https://docs.rs/iroh/1.7.0) | Website: [iroh.computer](https://www.iroh.computer)

## `iroh` คืออะไร และต่างจากการเขียน Socket/QUIC เองอย่างไร

หัวใจของ `iroh` คือ `Endpoint` ซึ่งทำหน้าที่แทน Socket สมัยใหม่ที่ไม่ผูกติดกับ IP Address เพียงอย่างเดียว แต่ผูกตัวตนกับกุญแจ **Ed25519 (`SecretKey` / `EndpointId`)** เมื่อ Peer ฝั่งหนึ่งต้องการคุยกับอีกฝั่ง `iroh` จะพยายามเชื่อมต่อผ่าน Relay ที่ใกล้ที่สุดก่อนเพื่อให้สื่อสารได้ทันที แล้วจึงทำ **NAT Hole-Punching** เบื้องหลังเพื่อยกระดับเป็น Direct QUIC Connection โดยไม่ตัดการเชื่อมต่อ

| ความสามารถ | TCP / Raw QUIC ทั่วไป | `iroh` (`v1.7.0`) |
| --- | --- | --- |
| **Address & Identity** | อ้างอิงด้วย IP:Port ต้องจัดการ TLS Cert เอง | อ้างอิงด้วย **Ed25519 `EndpointId`** ยืนยันตัวตนผ่าน TLS ให้อัตโนมัติ |
| **NAT & Firewall** | ต้องทำ Port Forwarding หรือ STUN/TURN เอง | Built-in **Hole-Punching + Encrypted Relay Fallback** (Payload เข้ารหัส E2E Relay อ่านไม่ได้) |
| **Security & Key Exchange** | ตั้งค่า TLS เอง (มักเป็น Classical KX) | เปิด **`tls-ring-ml-kem` (Post-Quantum ML-KEM)** เป็นค่าเริ่มต้นใน v1.7.0 |
| **Protocol Multiplexing** | ต้องเขียน Demultiplexer บน Stream เอง | มี **`Router` + ALPN** แยก Handler ตามชื่อโปรโตคอล และรองรับทั้ง Bi-Stream, Uni-Stream, Datagram |
| **Ecosystem ต่อยอด** | เขียนโปรโตคอลชั้นบนเองทั้งหมด | มี Modular Crates เสริม เช่น `iroh-blobs` (BLAKE3), `iroh-gossip`, `iroh-docs` |

นอกจากนี้ `iroh` ยังแบ่งการตั้งค่าเริ่มต้นเป็น **Presets** ชัดเจนใน `iroh::endpoint::presets`:

- **`presets::N0`**: ใช้โครงสร้างพื้นฐาน Relay และ Address Lookup (DNS/Pkarr ผ่าน `iroh.link`) ของ Number 0 สำหรับเชื่อมข้ามอินเทอร์เน็ตและหลัง NAT
- **`presets::N0DisableRelay`**: ใช้ Address Lookup เดียวกับ N0 แต่ปิด Relay (`RelayMode::Disabled`)
- **`presets::Minimal`**: ตั้งค่าเฉพาะ `CryptoProvider` ที่จำเป็น (ไม่ต่อ Relay/DNS ภายนอก) เหมาะกับวง LAN, Private Network หรือการเขียน Unit/Integration Test แบบ Offline

## ติดตั้งและเตรียมโปรเจคทดสอบ

`iroh 1.7.0` ระบุ Minimum Supported Rust Version (MSRV) ที่ **Rust `1.91`** ขึ้นไป ตัวอย่างและ Unit Test ทั้งหมดในบทความนี้ทดสอบจริงกับ **Cargo `1.100.1`**, **`iroh 1.7.0`**, **`tokio 1`** และ **`anyhow 1`** ผ่านคำสั่ง `cargo test` และ `cargo run`

เริ่มต้นสร้างโปรเจคและเพิ่ม Dependencies:

{% highlight shell %}
cargo new iroh_demo && cd iroh_demo
cargo add iroh@1.7.0
cargo add tokio@1 --features full
cargo add anyhow@1
{% endhighlight %}

ไฟล์ `Cargo.toml` ที่ได้จะมีลักษณะดังนี้ (สังเกตว่าฟีเจอร์มาตรฐานของ `iroh` จะเปิด `metrics`, `fast-apple-datapath`, `portmapper` และ `tls-ring-ml-kem` มาให้พร้อม):

{% highlight toml %}
[package]
name = "iroh_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1"
iroh = "1.7.0"
tokio = { version = "1", features = ["full"] }
{% endhighlight %}

## 1. สร้าง `Endpoint` และจัดการตัวตนด้วย `SecretKey` / `EndpointId`

ใน `iroh` กุญแจ `SecretKey` (Ed25519 ขนาด 32 bytes) จะกำหนดค่า `EndpointId` (Public Key) ของโหนดนั้นอย่างตายตัว ไม่ว่าโหนดจะย้าย IP หรือย้ายเครือข่าย `EndpointId` ก็ยังเหมือนเดิม

สำหรับโหนดที่ต้องการเชื่อมข้ามอินเทอร์เน็ตผ่าน Relay ของ Number 0 ให้ใช้ `presets::N0` และรอให้พร้อมด้วย `endpoint.online().await`:

{% highlight rust %}
use iroh::{Endpoint, SecretKey, endpoint::presets};

async fn create_internet_endpoint(secret: SecretKey) -> anyhow::Result<Endpoint> {
    let endpoint = Endpoint::builder(presets::N0)
        .secret_key(secret)
        .bind()
        .await?;

    // รอจนเชื่อมต่อ Home Relay และเผยแพร่ Address Lookup เรียบร้อย
    endpoint.online().await;
    println!("My EndpointId: {}", endpoint.id());
    Ok(endpoint)
}
{% endhighlight %}

ส่วนกรณีเขียน Test ในเครื่องหรือสื่อสารในเครือข่ายปิดที่ไม่ต้องการเรียก Relay ภายนอก เราสามารถใช้ `presets::Minimal` คู่กับ `.clear_ip_transports().bind_addr(...)` เพื่อให้ `Endpoint` ผูก Socket บน Localhost และได้ `EndpointAddr` ที่ยิงหากันได้ทันที:

{% highlight rust %}
async fn local_endpoint(secret: Option<SecretKey>) -> anyhow::Result<Endpoint> {
    let mut builder = Endpoint::builder(presets::Minimal)
        .clear_ip_transports()
        .bind_addr((std::net::Ipv4Addr::LOCALHOST, 0))?;
    if let Some(sk) = secret {
        builder = builder.secret_key(sk);
    }
    Ok(builder.bind().await?)
}
{% endhighlight %}

## 2. Multiplexing หลายโปรโตคอลด้วย `Router`, ALPN, Bi-Stream และ Datagram

แทนที่จะต้องเขียนลูป `endpoint.accept().await` แล้วแยกโปรโตคอลเองทั้งหมด `iroh::protocol::Router` ให้เรา Implement trait **`ProtocolHandler`** แล้วผูกเข้ากับ **ALPN (Application-Layer Protocol Negotiation)** แต่ละตัวบน `Endpoint` เดียวกันได้เลย:

- **Bidirectional / Unidirectional Streams (`open_bi` / `accept_bi`)**: ส่งข้อมูลแบบ Reliable Stream เหมาะกับ RPC, ส่งไฟล์ หรือ Request-Response
- **QUIC Datagrams (`send_datagram` / `read_datagram`)**: ส่งข้อความขนาดเล็กแบบ Unreliable/Low-latency ไม่ติด Head-of-Line Blocking เหมาะกับ Telemetry, Ping หรือเกม

{% highlight rust %}
const ECHO_ALPN: &[u8] = b"demo/echo/1";
const PING_DATAGRAM_ALPN: &[u8] = b"demo/datagram/1";

#[derive(Debug, Clone)]
struct DatagramHandler;

impl ProtocolHandler for DatagramHandler {
    async fn accept(&self, connection: Connection) -> Result<(), AcceptError> {
        let msg = connection.read_datagram().await.map_err(AcceptError::from_err)?;
        let reply = format!("ack:{}", String::from_utf8_lossy(&msg));
        connection
            .send_datagram(reply.into_bytes().into())
            .map_err(AcceptError::from_err)?;
        connection.closed().await;
        Ok(())
    }
}
{% endhighlight %}

ฝั่ง Server แค่ประกอบเข้ากับ `Router::builder(server_ep)` โดยระบุ `.accept(ALPN, handler)` ได้หลายโปรโตคอลพร้อมกัน:

{% highlight rust %}
let router = Router::builder(server_ep)
    .accept(ECHO_ALPN, EchoHandler { allowed_peers: None })
    .accept(PING_DATAGRAM_ALPN, DatagramHandler)
    .spawn();
{% endhighlight %}

## 3. คัดกรองการเชื่อมต่อด้วย `on_accepting` Allowlist และ `IncomingFilter`

ในงาน Production เราไม่อยากให้ Peer แปลกหน้าใช้ทรัพยากรหรือเปิด Stream เข้ามาได้อิสระ `iroh` มีจุดคัดกรอง 2 ระดับให้เลือกใช้:

1. **`RouterBuilder::incoming_filter`**: กรองตั้งแต่ระดับ Packet ขาเข้า (`Incoming`) ก่อนทำ Handshake เต็มรูปแบบ เช่น สั่ง `IncomingFilterOutcome::Retry` เพื่อทำ QUIC Address Validation ป้องกัน Spoofed IP DoS สำหรับการเชื่อมต่อตรงผ่าน UDP
2. **`ProtocolHandler::on_accepting`**: ตรวจ `conn.remote_id()` หลังยืนยัน Cryptographic Identity แล้ว หากไม่อยู่ใน Allowlist สามารถสั่ง `conn.close(...)` และคืน `Err(AcceptError::...)` ก่อนเข้าสู่ `accept()`

{% highlight rust %}
#[derive(Debug, Clone)]
struct EchoHandler {
    allowed_peers: Option<Arc<HashSet<EndpointId>>>,
}

impl ProtocolHandler for EchoHandler {
    async fn on_accepting(&self, accepting: Accepting) -> Result<Connection, AcceptError> {
        let conn = accepting.await?;
        if let Some(allowed) = &self.allowed_peers {
            let remote = conn.remote_id();
            if !allowed.contains(&remote) {
                conn.close(403u32.into(), b"peer not in allowlist");
                return Err(AcceptError::from_err(std::io::Error::new(
                    std::io::ErrorKind::PermissionDenied,
                    format!("unauthorized peer: {remote}"),
                )));
            }
        }
        Ok(conn)
    }

    async fn accept(&self, connection: Connection) -> Result<(), AcceptError> {
        let (mut send, mut recv) = connection.accept_bi().await?;
        let payload = recv.read_to_end(64 * 1024).await.map_err(AcceptError::from_err)?;
        send.write_all(&payload).await.map_err(AcceptError::from_err)?;
        send.finish()?;
        connection.closed().await;
        Ok(())
    }
}
{% endhighlight %}

## 4. ตัวอย่างโปรเจคเต็มและการทดสอบด้วย `cargo test`

ด้านล่างคือไฟล์ `src/main.rs` ฉบับสมบูรณ์ที่รวมทั้ง Server `Router`, `IncomingFilter`, Bi-Stream Echo, QUIC Datagram และ Unit Tests 4 กรณี (`test_deterministic_endpoint_id`, `test_incoming_filter_retry_validation`, `test_bi_stream_echo_and_datagram_multiplexing`, `test_peer_allowlist_screening`):

{% highlight rust %}
use std::collections::HashSet;
use std::sync::Arc;

use anyhow::Result;
use iroh::{
    Endpoint, EndpointAddr, EndpointId, SecretKey,
    endpoint::{Accepting, Connection, IncomingAddr, presets},
    protocol::{AcceptError, IncomingFilterOutcome, ProtocolHandler, Router},
};

const ECHO_ALPN: &[u8] = b"demo/echo/1";
const PING_DATAGRAM_ALPN: &[u8] = b"demo/datagram/1";

#[derive(Debug, Clone)]
struct EchoHandler {
    allowed_peers: Option<Arc<HashSet<EndpointId>>>,
}

impl ProtocolHandler for EchoHandler {
    async fn on_accepting(&self, accepting: Accepting) -> Result<Connection, AcceptError> {
        let conn = accepting.await?;
        if let Some(allowed) = &self.allowed_peers {
            let remote = conn.remote_id();
            if !allowed.contains(&remote) {
                conn.close(403u32.into(), b"peer not in allowlist");
                return Err(AcceptError::from_err(std::io::Error::new(
                    std::io::ErrorKind::PermissionDenied,
                    format!("unauthorized peer: {remote}"),
                )));
            }
        }
        Ok(conn)
    }

    async fn accept(&self, connection: Connection) -> Result<(), AcceptError> {
        let (mut send, mut recv) = connection.accept_bi().await?;
        let payload = recv.read_to_end(64 * 1024).await.map_err(AcceptError::from_err)?;
        send.write_all(&payload).await.map_err(AcceptError::from_err)?;
        send.finish()?;
        connection.closed().await;
        Ok(())
    }
}

#[derive(Debug, Clone)]
struct DatagramHandler;

impl ProtocolHandler for DatagramHandler {
    async fn accept(&self, connection: Connection) -> Result<(), AcceptError> {
        let msg = connection.read_datagram().await.map_err(AcceptError::from_err)?;
        let reply = format!("ack:{}", String::from_utf8_lossy(&msg));
        connection
            .send_datagram(reply.into_bytes().into())
            .map_err(AcceptError::from_err)?;
        connection.closed().await;
        Ok(())
    }
}

async fn local_endpoint(secret: Option<SecretKey>) -> Result<Endpoint> {
    let mut builder = Endpoint::builder(presets::Minimal)
        .clear_ip_transports()
        .bind_addr((std::net::Ipv4Addr::LOCALHOST, 0))?;
    if let Some(sk) = secret {
        builder = builder.secret_key(sk);
    }
    Ok(builder.bind().await?)
}

async fn send_echo(client: &Endpoint, server_addr: EndpointAddr, data: &[u8]) -> Result<Vec<u8>> {
    let conn = client.connect(server_addr, ECHO_ALPN).await?;
    let (mut send, mut recv) = conn.open_bi().await?;
    send.write_all(data).await?;
    send.finish()?;
    let reply = recv.read_to_end(64 * 1024).await?;
    conn.close(0u32.into(), b"done");
    Ok(reply)
}

#[tokio::main]
async fn main() -> Result<()> {
    let server_ep = local_endpoint(None).await?;
    let router = Router::builder(server_ep)
        .incoming_filter(Arc::new(|incoming| match incoming.remote_addr() {
            IncomingAddr::Ip(_) if !incoming.remote_addr_validated() => {
                IncomingFilterOutcome::Retry
            }
            _ => IncomingFilterOutcome::Accept,
        }))
        .accept(ECHO_ALPN, EchoHandler { allowed_peers: None })
        .accept(PING_DATAGRAM_ALPN, DatagramHandler)
        .spawn();

    let server_addr = router.endpoint().addr();
    println!("Server EndpointId: {}", server_addr.id);

    let client_ep = local_endpoint(None).await?;
    let reply = send_echo(&client_ep, server_addr.clone(), b"Sawasdee iroh 1.7!").await?;
    println!("Echo reply: {}", String::from_utf8_lossy(&reply));

    let dg_conn = client_ep.connect(server_addr, PING_DATAGRAM_ALPN).await?;
    dg_conn.send_datagram(b"ping-42".as_slice().into())?;
    let dg_reply = dg_conn.read_datagram().await?;
    println!("Datagram reply: {}", String::from_utf8_lossy(&dg_reply));
    dg_conn.close(0u32.into(), b"done");

    client_ep.close().await;
    router.shutdown().await?;
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_bi_stream_echo_and_datagram_multiplexing() -> Result<()> {
        let server_ep = local_endpoint(None).await?;
        let router = Router::builder(server_ep)
            .accept(ECHO_ALPN, EchoHandler { allowed_peers: None })
            .accept(PING_DATAGRAM_ALPN, DatagramHandler)
            .spawn();

        let server_addr = router.endpoint().addr();
        let client_ep = local_endpoint(None).await?;

        let echoed = send_echo(&client_ep, server_addr.clone(), b"hello-quic").await?;
        assert_eq!(echoed, b"hello-quic");

        let dg_conn = client_ep.connect(server_addr, PING_DATAGRAM_ALPN).await?;
        dg_conn.send_datagram(b"sensor-1".as_slice().into())?;
        let dg_reply = dg_conn.read_datagram().await?;
        assert_eq!(&dg_reply[..], b"ack:sensor-1");
        dg_conn.close(0u32.into(), b"done");

        client_ep.close().await;
        router.shutdown().await?;
        Ok(())
    }

    #[tokio::test]
    async fn test_peer_allowlist_screening() -> Result<()> {
        let allowed_secret = SecretKey::from_bytes(&[7u8; 32]);
        let allowed_id = allowed_secret.public();
        let blocked_secret = SecretKey::from_bytes(&[9u8; 32]);

        let mut allowset = HashSet::new();
        allowset.insert(allowed_id);

        let server_ep = local_endpoint(None).await?;
        let router = Router::builder(server_ep)
            .accept(
                ECHO_ALPN,
                EchoHandler {
                    allowed_peers: Some(Arc::new(allowset)),
                },
            )
            .spawn();
        let server_addr = router.endpoint().addr();

        let allowed_client = local_endpoint(Some(allowed_secret)).await?;
        let ok_reply = send_echo(&allowed_client, server_addr.clone(), b"vip").await?;
        assert_eq!(ok_reply, b"vip");
        allowed_client.close().await;

        let blocked_client = local_endpoint(Some(blocked_secret)).await?;
        let blocked_res = send_echo(&blocked_client, server_addr, b"intruder").await;
        assert!(blocked_res.is_err(), "unlisted peer must be rejected");
        blocked_client.close().await;

        router.shutdown().await?;
        Ok(())
    }

    #[tokio::test]
    async fn test_deterministic_endpoint_id() -> Result<()> {
        let key_bytes = [42u8; 32];
        let sk1 = SecretKey::from_bytes(&key_bytes);
        let sk2 = SecretKey::from_bytes(&key_bytes);
        assert_eq!(sk1.public(), sk2.public());

        let ep = local_endpoint(Some(sk1)).await?;
        assert_eq!(ep.id(), sk2.public());
        ep.close().await;
        Ok(())
    }

    #[tokio::test]
    async fn test_incoming_filter_retry_validation() -> Result<()> {
        let server_ep = local_endpoint(None).await?;
        let router = Router::builder(server_ep)
            .incoming_filter(Arc::new(|incoming| match incoming.remote_addr() {
                IncomingAddr::Ip(_) if !incoming.remote_addr_validated() => {
                    IncomingFilterOutcome::Retry
                }
                _ => IncomingFilterOutcome::Accept,
            }))
            .accept(ECHO_ALPN, EchoHandler { allowed_peers: None })
            .spawn();

        let server_addr = router.endpoint().addr();
        let client_ep = local_endpoint(None).await?;
        let reply = send_echo(&client_ep, server_addr, b"validated-peer").await?;
        assert_eq!(reply, b"validated-peer");

        client_ep.close().await;
        router.shutdown().await?;
        Ok(())
    }
}
{% endhighlight %}

ผลการรันจริงด้วย `cargo test && cargo run`:

{% highlight text %}
running 4 tests
test tests::test_deterministic_endpoint_id ... ok
test tests::test_incoming_filter_retry_validation ... ok
test tests::test_bi_stream_echo_and_datagram_multiplexing ... ok
test tests::test_peer_allowlist_screening ... ok

test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 2.07s

Server EndpointId: 7506d557a9261e7bb727173c7f2ec8e772427281c5fb4d212f71b9b4feb8b324
Echo reply: Sawasdee iroh 1.7!
Datagram reply: ack:ping-42
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้จริง

- **Stream บน QUIC ถูกสร้างแบบ Lazy**: การเรียก `conn.open_bi().await` ฝั่งผู้ส่งยังไม่ทำให้ฝั่งผู้รับหลุดจาก `connection.accept_bi().await` จนกว่าผู้ส่งจะเขียนข้อมูลอย่างน้อย 1 byte (`write_all`) ออกไปบน Stream นั้น
- **ปิดการเชื่อมต่ออย่างถูกวิธี (`close().await` และ `router.shutdown().await`)**: เมธอด `conn.close(...)` เป็น Synchronous (แค่เข้าคิวส่ง Close Frame) ดังนั้นก่อนจบโปรเซสควรเรียก `endpoint.close().await` หรือ `router.shutdown().await` เสมอ เพื่อให้ Packet ปิดการเชื่อมต่อถูกส่งถึงอีกฝั่งครบถ้วน
- **แยกการใช้งาน `presets::N0` กับ `presets::Minimal` ให้ชัด**: หากใช้ `presets::Minimal` สำหรับ Local Test อย่าลืมกำหนด `.bind_addr(...)` เพื่อให้ `endpoint.addr()` มี IP สำหรับเชื่อมต่อโดยตรง ส่วนงานข้ามอินเทอร์เน็ตที่ต้องพึ่ง Hole-Punching/Relay ให้ใช้ `presets::N0` (หรือตั้ง Self-hosted Relay ผ่าน `RelayMode::Custom`)
- **เก็บรักษา `SecretKey` ให้ปลอดภัย**: เพราะ `EndpointId` ถูกคำนวณจาก `SecretKey` ถ้าไม่ Persist กุญแจลงไฟล์/Secret Store ทุกครั้งที่ Restart ตัวตนของ Peer จะเปลี่ยนเป็น `EndpointId` ใหม่ทันที
- **กำหนด Authorization เองเสมอ**: `iroh` ยืนยันว่าอีกฝั่งคือเจ้าของ `EndpointId` นั้นจริง (Authentication) แต่ไม่ได้จำกัดว่าใครเชื่อมเข้ามาได้บ้าง จึงควรตรวจสิทธิ์ใน `on_accepting` หรือ `accept` ก่อนเปิดสิทธิ์เข้าถึงข้อมูลสำคัญ

## สรุป

`iroh 1.7` (`n0-computer/iroh`) ทำให้การสร้างระบบ P2P บน QUIC ในภาษา Rust กลายเป็นเรื่องตรงไปตรงมาอย่างมาก ตั้งแต่การเชื่อมต่อด้วย `EndpointId` โดยไม่ต้องง้อ Static IP, ระบบ NAT Hole-Punching พร้อม Encrypted Relay Fallback, `Router` สำหรับ Multiplexing หลายโปรโตคอลผ่าน ALPN ไปจนถึง Post-Quantum Key Exchange (`ML-KEM`) ที่เปิดให้เป็นค่าเริ่มต้น เหมาะทั้งสำหรับการสร้าง CLI/Sync Tools, IoT/Edge Mesh และระบบ Distributed Agent ยุคใหม่ครับ
