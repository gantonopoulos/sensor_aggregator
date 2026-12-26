# API Contract — v1 (Read-Only Telemetry)

> **Status:** Draft contract for Sensor #1 (`temperature`).
> Future control/command topics and endpoints are intentionally omitted until v1 is working.

---

## 1. MQTT Topic Hierarchy

All topics follow `sensors/{sensor_id}/{channel}` so the aggregator can subscribe with single-level wildcards:

- `sensors/+/meta`
- `sensors/+/status`
- `sensors/+/telemetry`

| Topic | Retained | QoS | Publisher | Description |
|---|---:|---:|---|---|
| `sensors/{id}/meta` | Yes | 1 | Sensor | Self-description published on connect/boot. Enables instant discovery. |
| `sensors/{id}/status` | Yes | 1 | Sensor / Broker (LWT) | `online` on connect; `offline` on graceful shutdown or broker-fired LWT. |
| `sensors/{id}/telemetry` | No | 0 | Sensor | Periodic physical measurement readings. |

---

## 2. MQTT JSON Payloads (Temperature Example)

### `sensors/{id}/meta` (retained, QoS 1)

```json
{
  "schema_version": 1,
  "sensor_id": "temp-01",
  "kind": "temperature",
  "display_name": "Balcony Thermometer",
  "boot_id": "9f8c2a10-3b4d-4e5f-a6b7-1234567890ab",
  "interval_ms": 1000,
  "fields": {
    "celsius": {
      "label": "Temperature",
      "unit": "°C",
      "min": -20.0,
      "max": 50.0
    }
  }
}
```

### `sensors/{id}/status` (retained, QoS 1)

Published by the sensor when connected:
```json
{
  "state": "online",
  "boot_id": "9f8c2a10-3b4d-4e5f-a6b7-1234567890ab",
  "ts": "2026-12-26T17:00:00Z"
}
```

Published automatically by the broker via **LWT** on unexpected disconnect (or by the sensor on graceful shutdown with `"reason": "shutdown"`):
```json
{
  "state": "offline",
  "reason": "lwt",
  "boot_id": "9f8c2a10-3b4d-4e5f-a6b7-1234567890ab",
  "ts": null
}
```
*(Note: `ts` may be `null` for LWT messages because the broker publishes the pre-registered payload verbatim when the connection drops; the aggregator stamps receipt time.)*

### `sensors/{id}/telemetry` (non-retained, QoS 0)

```json
{
  "sensor_id": "temp-01",
  "boot_id": "9f8c2a10-3b4d-4e5f-a6b7-1234567890ab",
  "seq": 42,
  "ts": "2026-12-26T17:00:42Z",
  "values": {
    "celsius": 19.4
  }
}
```

---

## 3. Aggregator Lifecycle State Machine

The aggregator owns the authoritative 3-state health status per sensor so clients never duplicate timeout logic.

Thresholds are relative to each sensor's declared `interval_ms`:

| State | Condition |
|---|---|
| `online` | MQTT status is `online` **and** last telemetry arrived within `3 × interval_ms`. |
| `stale` | MQTT status is `online`, **and** no telemetry for `> 3 × interval_ms` up to `10 × interval_ms`. |
| `offline` | MQTT status is `offline` (LWT or graceful shutdown), **or** no telemetry for `> 10 × interval_ms`. |

*(This function can be modeled purely as `(last_status, last_telemetry_at, now, interval_ms) -> HealthState`, making it trivial to unit-test in isolation.)*

---

## 4. Rolling Window

- Stored in-memory per sensor as a bounded ring buffer (`VecDeque`).
- Configurable cap (default proposal: `max_samples = 3600`, which is 1 hour at 1 Hz).
- Each entry retains `boot_id`, `seq`, `ts`, and `values` so sensor restarts are visible in the history instead of silently stitched together.

---

## 5. Aggregator HTTP + SSE Boundary (for Web UI)

The frontend communicates **only** with the aggregator over HTTP JSON and Server-Sent Events (SSE).

| Method & Path | Response | Purpose |
|---|---|---|
| `GET /api/sensors` | `200 OK` JSON array | Snapshot of all discovered sensors: `meta`, `health` (`online`/`stale`/`offline`), `last_seen_at`, `latest` reading. |
| `GET /api/sensors/{id}/history?limit=300` | `200 OK` JSON array | Recent readings from the backend rolling window (oldest → newest). |
| `GET /api/events` | `text/event-stream` (SSE) | Live push stream of typed events: `sensor_discovered`, `sensor_status`, `telemetry`. |
| `GET /api/health` | `200 OK` JSON | Simple aggregator liveness/broker-connection status. |
