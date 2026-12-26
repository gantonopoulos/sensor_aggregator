# Project Concept — `sensor-aggregator`

## 1. Purpose & Learning Goals

Build a small, whimsical visual aggregator for simulated physical sensors (temperature, wind, humidity, etc.) running in Docker containers.

**Primary learning goals:**
- **Rust:** ownership/borrowing, enums & pattern matching, `Result`/`Option` error handling, async with `tokio`, Cargo workspaces.
- **MQTT & Messaging:** pub/sub decoupling, brokered discovery via retained messages, Last Will and Testament (LWT), QoS levels, message schemas.
- **Functional Programming:** immutable data flow, algebraic data types (Rust `enum`s), pure state-transition functions separated from I/O.
- **Clean Architecture Boundaries:** sensor containers, broker, host aggregator, and presentation UI know as little as possible about each other.

## 2. Scope for v1 (Reading Infrastructure)

Start with a single vertical slice using **temperature** as Sensor #1:

- **Broker:** Eclipse Mosquitto running in Docker.
- **Sensor #1:** A standalone Rust executable (`sensor-temperature`) running in a Docker container, publishing simulated temperature readings as JSON over MQTT.
- **Host Aggregator:** A Rust executable running natively on the host machine that:
  1. Connects to Mosquitto and subscribes to `sensors/+/meta`, `sensors/+/status`, and `sensors/+/telemetry`.
  2. Discovers available sensors immediately from retained MQTT messages (no port scanning or Docker inspection).
  3. Tracks each sensor's lifecycle state (`online`, `stale`, `offline`).
  4. Keeps a bounded in-memory rolling window of recent readings per sensor (tagged with `boot_id` so restarts are distinguishable).
  5. Exposes a read-only HTTP + SSE API on localhost.
- **Frontend:** Decoupled, vibe-coded web dashboard consuming only the aggregator's HTTP/SSE API (no MQTT or Docker awareness). Whimsical, domain-specific visual per sensor type.

### Scale & Environment Assumptions
- Small scale: 1 to ~15 sensor containers (well within host capacity: 4C/8T, 31 GiB RAM).
- JSON payloads for readability and easy debugging (e.g., with `mosquitto_sub`).
- No authentication/TLS on localhost in v1.

## 3. Parked for Later (Explicit Non-Goals in v1)

These ideas are intentionally deferred until the reading pipeline works end-to-end:

- **Per-sensor control panel / editor** (sending commands back via `sensors/{id}/cmd` to tweak sensor behavior or parameters at runtime).
- **Android client** (the HTTP/SSE API boundary keeps this option open without extra specialization now).
- **Additional sensor types** (e.g. wind speed/direction, humidity, barometric pressure) — added one by one once temperature works cleanly.
- **Persistent time-series storage** (e.g. SQLite) — v1 uses an in-memory rolling window.
- **Binary serialization** (Protobuf/CBOR) or **gRPC** comparison.
- **MQTT auth / TLS / multi-machine LAN discovery**.

## 4. Architecture Overview

```text
[sensor-temperature container] ──(MQTT pub)──▶ [Mosquitto broker] ◀──(MQTT sub)── [aggregator (host)]
                                                                                          │
                                                                                 HTTP REST + SSE (JSON)
                                                                                          │
                                                                                  [Web Dashboard (UI)]
```

Notice the inversion compared to HTTP/gRPC RPC: sensors do **not** open listening ports or expose an API. Every sensor and the aggregator connect *outbound* to the broker.

## 5. Quick Glossary (Rust & MQTT in .NET / C# Terms)

| Term | Closest .NET / C# / Haskell Mental Model |
|---|---|
| **Cargo** | The `dotnet` CLI + NuGet + MSBuild combined (`cargo new`, `cargo build`, `cargo run`, `cargo test`). |
| **Crate** | A single compilation unit — roughly a `.csproj` assembly (either a class library `.dll` or an executable `.exe`). |
| **Cargo workspace** | A `.sln` solution file grouping multiple crates (`sensor-temperature`, `aggregator`) that share dependencies and one `Cargo.lock`. Each crate owns its own DTOs rather than sharing a contracts library. |
| **`serde` / `serde_json`** | `System.Text.Json` — attributes like `#[derive(Serialize, Deserialize)]` generate fast serializers at compile time (like source generators, zero runtime reflection). |
| **`tokio`** | The async runtime / task scheduler behind `async`/`await` (roughly the .NET ThreadPool + SynchronizationContext, except explicit and opt-in). |
| **Rust `enum`** | A Haskell discriminated union (sum type) — far more expressive than a C# enum because each variant can carry typed data. |
| **MQTT Broker (Mosquitto)** | Lightweight pub/sub message router (think a minimal RabbitMQ/SignalR hub designed for constrained telemetry). |
| **Retained message** | The broker stores the *last* message on a topic and replays it immediately to any new subscriber (like a `BehaviorSubject` in Rx.NET). |
| **LWT (Last Will and Testament)** | A pre-registered "if I vanish without saying goodbye, publish this message for me" packet held by the broker — automatic crash/disconnect notification. |
| **QoS 0 / 1 / 2** | Delivery guarantees: at-most-once (fire & forget), at-least-once (ACKed, may duplicate), exactly-once (4-step handshake). |
