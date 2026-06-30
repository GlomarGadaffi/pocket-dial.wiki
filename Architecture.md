# Architecture

Pocket-Dial's default call path is a **signaling-only** SIP server. It handles the control plane — REGISTER, INVITE, ACK, BYE, CANCEL, OPTIONS, REFER, UPDATE, SUBSCRIBE — but it never sees, touches, or buffers audio for an ordinary call. Once two endpoints complete SDP offer/answer exchange, they stream G.711 RTP audio directly to each other. The ESP32 is not in the audio path for ordinary calls. (See [Anchored Media](#anchored-media-opt-in) below for the opt-in exception, pending [PR #92](https://github.com/GlomarGadaffi/pocket-dial/pull/92).)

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
| `700`–`709` | Call parking. Park an active call to a free orbit slot; any extension retrieves it by dialing the orbit number (fresh peer-to-peer SDP offer/answer — no media bridge needed). Ring-back on timeout. |
| `980`–`989` | Paging zones. Named subsets of `999` — pages only the zone's configured member list. |

## Call Control Beyond Basic Routing

Blind transfer (`REFER`, RFC 3515), attended transfer, hold/resume (re-INVITE + RFC 3311 `UPDATE`), session timers (RFC 4028), and BLF/presence (`SUBSCRIBE`/`NOTIFY`, RFC 6665, RFC 4235 `dialog-info+xml`) are all implemented in `RequestsHandler` — none of them touch media; they're pure signaling-state machinery on top of the existing `Session` pool.

## Anchored Media (opt-in)

> **Status:** pending [PR #92](https://github.com/GlomarGadaffi/pocket-dial/pull/92), not yet on `main`.

`src/SIP/AnchorClient.hpp` defines an interface for bridging a call to an external audio system (a SIP trunk, a recording server, an AI voice pipeline — anything that can consume/produce G.711 PCM). `MediaBridge` is the RTP↔`AnchorClient` glue; `TelephonyProvider`/`TelephonyApiConfig` are a registry/credential-table for selecting which `AnchorClient` implementation runs. `MixBus` is a separate, tested N-way audio mixer (int32 accumulate, saturate exactly once — see the worked math in the PR's `docs/CONFERENCE_MIXER.md`).

**None of this ships wired into call routing.** Pocket-Dial includes only a `Loopback` reference `AnchorClient` (echoes audio back — a smoke test and a template). Deciding *when* a dialed number should route to an anchor instead of a local extension is left to whoever implements their own `AnchorClient` — that's deliberate: it's PSTN/trunk-origination policy, not generic architecture, and stays out of this public repo by design (see `ISSUES.md` Non-Goals in the source tree).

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
