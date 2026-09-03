# Architecture

Pocket-Dial's default call path is a **signaling-only** SIP server. It handles the control plane — REGISTER, INVITE, ACK, BYE, CANCEL, OPTIONS, REFER, UPDATE, SUBSCRIBE — but it never sees, touches, or buffers audio for an ordinary call. Once two endpoints complete SDP offer/answer exchange, they stream G.711 RTP audio directly to each other. The ESP32 is not in the audio path for ordinary calls.

Two deliberate, opt-in exceptions put the server in the media path: the local N-way conference on extension `888`, and the [anchored-media](#anchored-media-opt-in) extension point.

## SIP Methods Supported

| Method | Role |
|---|---|
| `REGISTER` | Endpoint registration and TTL-based expiry. Digest-challenged in `secure` mode |
| `INVITE` | Call setup (1:1 and broadcast) |
| `ACK` | Three-way handshake completion |
| `BYE` | Call teardown |
| `CANCEL` | In-progress call cancellation |
| `OPTIONS` | Keep-alive / capability probe |
| `REFER` | Blind and attended transfer (RFC 3515 / 5589), with `sipfrag` NOTIFY progress |
| `UPDATE` | Hold/resume and session refresh (RFC 3311) |
| `SUBSCRIBE` / `NOTIFY` | BLF/presence, `dialog-info+xml` (RFC 6665 / 4235) |
| `INFO` | DTMF relay, including the `*4887` admin-transport star-code |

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
| `440` | Server-sourced RTP test tone. |
| `888` | **Local N-way conference.** `ConferenceRoom` owns one `MixBus`, `POCKETDIAL_CONF_LEGS` legs, and a single 20 ms mix tick. This is the one ordinary-call feature that *does* put the server in the media path — deliberately, and with no external anchor required. |
| `**<ext>` | Directed call pickup — answer a specific ringing extension. |
| `*8` | Group call pickup. |

## Call Control Beyond Basic Routing

Blind transfer (`REFER`, RFC 3515), attended transfer, hold/resume (re-INVITE + RFC 3311 `UPDATE`), session timers (RFC 4028), and BLF/presence (`SUBSCRIBE`/`NOTIFY`, RFC 6665, RFC 4235 `dialog-info+xml`) are all implemented in `RequestsHandler` — none of them touch media; they're pure signaling-state machinery on top of the existing `Session` pool.

## Anchored Media (opt-in)

> **Status:** merged ([PR #92](https://github.com/GlomarGadaffi/pocket-dial/pull/92)), on `main`, in no published release.

`src/SIP/AnchorClient.hpp` defines an interface for bridging a call to an external audio system (a SIP trunk, a recording server, an AI voice pipeline — anything that can consume/produce G.711 PCM). `MediaBridge` is the RTP↔`AnchorClient` glue; `TelephonyProvider`/`TelephonyApiConfig` are a registry/credential-table for selecting which `AnchorClient` implementation runs. `MixBus` is a separate, tested N-way audio mixer (int32 accumulate, saturate exactly once — see the worked math in `docs/CONFERENCE_MIXER.md`).

**The anchor side ships unwired into call routing.** Pocket-Dial includes only a `Loopback` reference `AnchorClient` (echoes audio back — a smoke test and a template). Deciding *when* a dialed number should route to an anchor instead of a local extension is left to whoever implements their own `AnchorClient` — that's deliberate: it's PSTN/trunk-origination policy, not generic architecture, and stays out of this public repo by design (see `ISSUES.md` Non-Goals in the source tree).

**`MixBus` is now wired, though.** It runs in `MediaBridge`'s BUS mode behind extension `888` (`ISSUES.md` #75), which needs no external anchor and no vendor credentials — handset legs alone supply enough ports. That crosses the "server never touches RTP" line for that call only, as a bounded opt-in, and does not change the invariant for ordinary calls.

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

> **SDP admission gate** — on branch `feat/sdp-negotiation-invite-auth`, not yet merged. Every SDP body is structurally checked once, before any decoder runs and before it can be relayed, against flat limits (body ≤ 4 KB, ≤ 256 lines, ≤ 40 tokens per line) with the RFC 5939 capability-negotiation attributes refused outright. The reasoning is that a PBX which relays bodies untouched — this one does, on hold/resume and peer-to-peer legs — is also the *delivery vector* for a peer phone's own parser bugs. See [Security](Security#sdp-admission-gate).

## Rate Limiting

A per-source-IP token bucket limits SIP signaling bursts to approximately **40 burst / 20 packets per second sustained** per source address.

> **Known issue [#79]:** All virtual UAs on a single load-test host share one source IP, so the rate limiter artificially constrains single-host load tests.

> **Fixed [#78]:** the IDF default `CONFIG_LWIP_UDP_RECVMBOX_SIZE` of 6 overran under bursts of simultaneous REGISTERs, dropping packets at the lwIP layer before the SIP task ever saw them (30 parallel REGISTERs measured zero responses). `sdkconfig.defaults` now ships `CONFIG_LWIP_UDP_RECVMBOX_SIZE=32` and `CONFIG_LWIP_TCPIP_RECVMBOX_SIZE=32`. The 4 MB / no-PSRAM constrained profile deliberately keeps 6 and is layered on top, so it is unaffected.
