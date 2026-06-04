# Architecture

Pocket-Dial is a **signaling-only** SIP server. It handles the control plane — REGISTER, INVITE, ACK, BYE, CANCEL, OPTIONS — but it never sees, touches, or buffers audio. Once two endpoints complete SDP offer/answer exchange, they stream G.711 RTP audio directly to each other. The ESP32 is not in the audio path.

## SIP Methods Supported

| Method | Role |
|---|---|
| `REGISTER` | Endpoint registration and TTL-based expiry |
| `INVITE` | Call setup (1:1 and broadcast) |
| `ACK` | Three-way handshake completion |
| `BYE` | Call teardown |
| `CANCEL` | In-progress call cancellation |
| `OPTIONS` | Keep-alive / capability probe |

### Response Codes

| Code | Meaning |
|---|---|
| `100 Trying` | INVITE received, processing |
| `180 Ringing` | Callee is alerting |
| `200 OK` | Success |
| `404 Not Found` | Extension not registered |
| `480 Temporarily Unavailable` | Extension registered but not reachable |
| `486 Busy Here` | Extension already in a call |
| `487 Request Terminated` | CANCEL acknowledged |
| `503 Service Unavailable` | Pool exhausted — retry later |

## Virtual Extensions

| Extension | Behavior |
|---|---|
| `777` | Echo test. Uses zero-media-processing SDP loopback — the callee's own IP:port is reflected back as the RTP destination. No audio is processed by the server. |
| `999` | Broadcast intercom. The server forks the INVITE to every registered extension in parallel and injects `Auto-Answer: 1`. Each page target receives one `Session` slot. |

## FreeRTOS Task Layout

| Task | Core | Priority | Responsibility |
|---|---|---|---|
| SIP receiver | Core 1 | High | UDP receive loop, parse SIP datagrams, dispatch to `RequestsHandler` |
| HTTP server | Core 0 | Normal | Serve dashboard API, web terminal, OTA endpoint |
| LVGL tick | Core 0 | Normal | Refresh display, handle touch events |
| Watchdog / tick | Core 1 | High | `RequestsHandler::tick()` — sweep expired registrations, session TTL |

HTTP polling uses a **snapshot buffer** pattern: the SIP task writes a consistent copy of registrar state under a short mutex lock, and the HTTP task reads from the snapshot without holding the lock.

## Pre-Allocation Memory Model

All three object pools are allocated once at boot and recycled thereafter. The steady-state hot path performs **zero heap allocations**.

| Pool | Default size | Per-object cost | Default total |
|---|---|---|---|
| `SipClient` | 32 | ~100 B | ~3.2 KB |
| `Session` | 8 | ~200 B | ~1.6 KB |
| `SipSdpMessage` | 32 | ~1 KB (owns packet buffer) | ~32.8 KB |
| **Total** | | | **~37.6 KB** |

When a pool is exhausted:
- **Client pool full:** evict the oldest expired binding first; if every slot is live, reply `503`
- **Session pool full:** reply `503` to the INVITE; existing calls are unaffected
- **Message pool empty:** log a warning and fall back to `std::make_shared` (heap allocation)

## SDP Stripping and G.711 Enforcement

When a client advertises codecs other than G.711 (µ-law / a-law), Pocket-Dial rewrites the SDP offer to remove non-G.711 codec lines. This ensures interoperability with hardware desk phones and prevents codec negotiation failures.

## Rate Limiting

A per-source-IP token bucket limits SIP signaling bursts to approximately **40 burst / 20 packets per second sustained** per source address.

> **Known issue [#79]:** All virtual UAs on a single load-test host share one source IP, so the rate limiter artificially constrains single-host load tests.

> **Known issue [#78]:** With the default `CONFIG_LWIP_UDP_RECVMBOX_SIZE` of 6, bursts of 30+ simultaneous REGISTER packets overflow the lwIP queue before the SIP task sees them. Workaround: set `CONFIG_LWIP_UDP_RECVMBOX_SIZE=32` in `sdkconfig.defaults`.
