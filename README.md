# sensor-aggregator

A learning project exploring **Rust**, **MQTT**, **message-based architectures**, and **functional programming concepts** through a visual aggregator for simulated physical sensors (starting with **temperature**).

## Status

**Phase 0 — Concept & Contracts** (no Rust code scaffolded yet).

See:
- [`docs/concept.md`](docs/concept.md) — Goals, v1 scope, parked ideas, and a Rust/MQTT glossary mapped to .NET/C#
- [`docs/api-contract.md`](docs/api-contract.md) — MQTT topic hierarchy, JSON schemas, lifecycle state machine, and HTTP/SSE API contract

## Planned Layout

```text
sensor-aggregator/
├── README.md
├── .gitignore
├── Cargo.toml                  # Rust workspace (like a .NET .sln solution)
├── docker-compose.yml          # Mosquitto broker + sensor container(s)
├── docs/
│   ├── concept.md
│   └── api-contract.md
├── crates/
│   ├── sensor-temperature/     # First sensor executable (Docker container)
│   └── aggregator/             # Host app: MQTT subscriber, state, HTTP/SSE API
├── deploy/
│   └── mosquitto/
│       └── mosquitto.conf
└── frontend/                   # Vibe-coded whimsical web dashboard (decoupled)
```

## Quick Setup (Next Steps)

1. Install Rust via [`rustup`](https://rustup.rs/).
2. Verify Docker is running (`docker info`).
3. Scaffold the Cargo workspace and Mosquitto config.
4. Connect to GitHub:
   ```bash
   git add .
   git commit -m "docs: initial concept and API contract"
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```
