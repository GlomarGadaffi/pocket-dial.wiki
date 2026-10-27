# Architecture

Pocket-Dial's default call path is a **signaling-only** SIP server. It handles the control plane — REGISTER, INVITE, ACK, BYE, CANCEL, OPTIONS, REFER, UPDATE, SUBSCRIBE — but it never sees, touches, or buffers audio for an ordinary extension-to-extension call. Once two endpoints complete SDP offer/answer exchange, they stream RTP audio (PCMU, PCMA or G.722, whatever the two phones negotiate) directly to each other. The ESP32 is not in the audio path for ordinary calls.

The engine is a back-to-back call broker, not an RFC 3261 proxy: it ends each call leg and starts the next one itself, and it stays in the dialog by rewriting `Contact`. SDP passes through with only the codec list narrowed, never the `c=` line.

A small, fixed set of features does put the board in the media path: the `440` test tone, the `888` conference, the `555` anchor bridge (and `911`/`933`, which only ever leave through it), voicemail, and a parked call when a hold-music clip is loaded. Each is listed under [Virtual Extensions](#virtual-extensions) and described under [Anchored Media](#anchored-media). Everything else stays peer to peer.

## SIP Methods Supported

| Method | Role |
|---|---|
| `REGISTER` | Endpoint registration and TTL-based expiry. In `learn` mode (the default) already-secured devices are digest-challenged; in `secure` mode every REGISTER is |
| `INVITE` | Call setup (1:1 and broadcast) |
| `ACK` | Three-way handshake completion |
| `BYE` | Call teardown |
| `CANCEL` | In-progress call cancellation |
| `OPTIONS` | Keep-alive / capability probe |
| `REFER` | Blind transfer (RFC 3515) and attended transfer (`Replaces`, RFC 3891), with `sipfrag` NOTIFY progress |
| `UPDATE` | Hold/resume and session refresh (RFC 3311) |
| `SUBSCRIBE` / `NOTIFY` | BLF via the `dialog` event package (RFC 6665 / 4235), up to 16 subscriptions; `message-summary` (MWI, RFC 3842) on full builds. Any other package gets `489` |
| `INFO` | DTMF relay for star codes and the admin-menu PIN entry |

### Response Codes

| Code | Meaning |
|---|---|
| `100 Trying` | INVITE received, processing |
| `180 Ringing` | Callee is alerting |
| `200 OK` | Success. A CANCEL also gets its own `200 OK` |
| `404 Not Found` | Extension not registered |
| `480 Temporarily Unavailable` | Do Not Disturb is on for the callee, or nobody answered within the ring time (unless the callee forwards on no answer or has voicemail) |
| `486 Busy Here` | The called phone is busy (relayed from the callee), or a board-terminated feature such as `440`, `888` or voicemail has no free leg |
| `487 Request Terminated` | The original INVITE, ended by a CANCEL |
| `488 Not Acceptable Here` | The offer carries none of PCMU, PCMA or G.722 |
| `503 Service Unavailable` | Pool exhausted — retry later. For `911`/`933` the answer is `503 Emergency Call Not Routable` |

## Virtual Extensions

| Extension | Behavior |
|---|---|
| `777` | Echo test. An SDP loopback: the board answers with the caller's own offer (narrowed to PCMU), so the phone streams to its own address. The board sources and receives no RTP. |
| `999` | Broadcast intercom. The server forks the INVITE to every other registered extension in parallel with intercom headers (`Call-Info: answer-after=0`, `Alert-Info: info=alert-autoanswer`, `P-Auto-Answer: normal`). Each page target receives one `Session` slot. |
| `700`–`709` | Call parking. Park an active call to a free orbit slot; any extension retrieves it by dialing the orbit number (an SDP swap back to peer to peer). The parker is rung back after 90 s. With a hold-music clip loaded, the board streams the clip to the parked phone (transmit only); with none loaded, park answers `a=inactive` and the board sources nothing. |
| `980`–`989` | Paging zones. Like `999`, but pages only the zone's configured member list (up to 8 members per zone). |
| `997` | Multicast paging. Compiled out on the constrained build, and off at runtime until an administrator enables it. |
| `440` | Server-sourced RTP test tone, PCMU only. One stream at a time (a second dial gets `486`); the call ends after 600 s. |
| `888` | **Local N-way conference.** `ConferenceRoom` owns one `MixBus`, `POCKETDIAL_CONF_LEGS` legs (4 by default), and a single 20 ms mix tick. Callers must offer PCMU. The constrained build has no room and answers `403`. |
| `555` | Dials the media anchor (see below). |
| `796` | Voicemail retrieval. Voicemail exists only on builds with an SD card. |
| `911`, `933`, `9911` | Emergency lane. Checked before the dial plan and registrar policy, and routed only through the real 3CX anchor; otherwise the caller gets `503 Emergency Call Not Routable`. Never a SIP trunk. |
| `**<ext>` | Directed call pickup — answer a specific ringing extension. |
| `*8` | Group call pickup. |

## Call Control Beyond Basic Routing

Blind transfer (`REFER`, RFC 3515), attended transfer (`Replaces`, RFC 3891), hold/resume (re-INVITE and RFC 3311 `UPDATE`), session timers (RFC 4028), and BLF/presence (`SUBSCRIBE`/`NOTIFY`, RFC 6665, RFC 4235 `dialog-info+xml`) are all implemented in `RequestsHandler`. For ordinary calls none of them touch media; they are pure signaling-state machinery on top of the existing `Session` pool. The full detail is in `docs/ARCHITECTURE.md` in the source tree.

## Anchored Media

`src/SIP/AnchorClient.hpp` defines an interface for bridging a call to an external audio system. `MediaBridge` is the RTP↔`AnchorClient` glue; `TelephonyProvider`/`TelephonyApiConfig` are a registry and credential table for selecting which `AnchorClient` implementation runs. `MixBus` is a separate, tested N-way audio mixer (see the worked math in `docs/CONFERENCE_MIXER.md`).

**The anchor is wired into call routing.** Dialing `555`, and every `911`/`933`, goes to the anchor selected at boot. Two implementations are registered:

- **`LoopbackAnchorClient`** is the default. It echoes audio back with no external system, a smoke test and a template. It declares one concurrent call, so a stock board runs one `555` call at a time. It places no real calls, so `911`/`933` get `503` on it.
- **`TelephonyAnchorClient`** is the 3CX Call Control client. It is used when an enabled provider slot is active at boot. Everything it does is outbound: token and REST calls over HTTPS, call events over a WebSocket (WSS), and audio as HTTPS streams, on port 443 by default. It carries up to 4 concurrent calls.

An Apidaze client (`ApidazeAnchorClient`) exists as a host-test scaffold only; nothing in the firmware constructs it.

**The anchor is the supported path to the outside world.** The direct carrier SIP trunk (`SipTrunk`, registration with an ITSP) is deprecated (#1133). The code stays and existing trunk configurations keep working, but new deployments should use the anchor. The anchor needs no inbound ports from the WAN: nothing is opened or forwarded to the board or the phones. The 4 MB constrained build is anchor-only, and refuses `SIP_OUTSIDE_LINE=trunk` at configure time.

**`MixBus` is wired too.** It runs in `MediaBridge`'s BUS mode behind extension `888`, which needs no external anchor and no vendor credentials — handset legs alone supply enough ports. That crosses the "server never touches RTP" line for that call only, as a bounded feature, and does not change the invariant for ordinary calls.

## FreeRTOS Task Layout

Core placement depends on the build. The display build (JC3248W535) runs LVGL on Core 1 and the SIP tasks on Core 0. Headless builds (`eth`, `lan8720`, headless Wi-Fi) have no LVGL task and put the SIP tasks on Core 1.

| Task | Core | Priority | Responsibility |
|---|---|---|---|
| `sip_server_task` | Core 0 (display), Core 1 (headless) | 5 | Calls `RequestsHandler::tick()` (self-throttled to at most 1 Hz) to sweep expired registrations and session timers, and refresh the snapshot |
| `udp_receiver_task` | Same core as the SIP task | 5 | Receives UDP on port 5060, parses datagrams, and runs `RequestsHandler::handle()` inline |
| `http_server_task` | Core 0 | 4 | Starts the HTTP server (dashboard, HTTP API, OTA). The accept loop runs on its own unpinned thread; at most 3 connections at once, 2 per source address |
| `lvgl_task` | Core 1 (display build only) | 5 | Refreshes the display and handles touch events |

There is no separate watchdog or tick task: `tick()` runs inside the SIP task loop. Media, anchor (`tel_*`) and storage workers are additional tasks; `docs/ARCHITECTURE.md` lists them with stack sizes.

HTTP polling uses a **snapshot buffer** pattern: `tick()` refills a scratch copy of the registrar state under the engine's lock and swaps it into place under a short `_snapshotMutex`. The HTTP threads read from the snapshot and never take the SIP engine's lock.

## Pre-Allocation Memory Model

The object pools are allocated once at boot and recycled thereafter. The steady-state hot path performs **zero heap allocations**. Sizes below are the defaults in `src/SIP/PoolConfig.hpp`; per-object costs come from `docs/SCALING.md`.

| Pool | Default size | Constrained 4 MB build | Per-object cost | Default total |
|---|---|---|---|---|
| `SipClient` | 32 | 8 | ~100 B | ~3.2 KB |
| `Session` | 8 | 4 | ~200 B | ~1.6 KB |
| Message pool (`SipSdpMessage`) | 52 (clients + subscriptions + 4) | 8 | ~1 KB typical; header buffers can grow to ~12.5 KB each | ~53 KB |

Transaction records (40 client, 16 server at the defaults) are a further ~98 KB; `docs/SCALING.md` has the full budget of about 156 KB.

When a pool is exhausted:
- **Client pool full:** reuse an expired registration slot that is not on a live call; if there is none, reply `503` to the REGISTER
- **Session pool full:** reply `503` to the INVITE; existing calls are unaffected
- **Message pool empty:** the draw is refused and counted (`msgPoolRefusals` on `/api/status`). There is no heap fallback; the caller drops the message and the peer retransmits

## Codec Gate and SDP Handling

An INVITE whose offer carries none of PCMU, PCMA or G.722 is refused with `488` before anything rings. Otherwise the SDP passes through unchanged between two phones, so two G.722 phones get wideband; unsupported payloads are dropped from the relayed copy. Legs the board terminates itself (`440`, `888`, `555`, voicemail) accept PCMU only.

> **SDP admission gate** — shipped in v1.3.0. Every SDP body is structurally checked once, before any decoder runs and before it can be relayed, against flat limits (body ≤ 4 KB, ≤ 256 lines, ≤ 512 bytes and ≤ 40 tokens per line) with the RFC 5939 capability-negotiation attributes (and the related RFC 6871 and RFC 7104 ones) refused outright. The reasoning is that a PBX which relays bodies untouched — this one does, on hold/resume and peer-to-peer legs — is also the *delivery vector* for a peer phone's own parser bugs. See [Security](Security#sdp-admission-gate).

## Rate Limiting

A per-source-IP token bucket limits SIP signaling bursts to **40 burst / 20 packets per second sustained** per source address.

> **Note [#79]:** All virtual UAs on a single load-test host share one source IP, so the rate limiter constrains single-host load tests. `tests/load/sip_stress.py` can drive UAs from several source IPs (`--source-ips`, `--source-ip-base`) to measure past the limiter.

> **Fixed [#78]:** the IDF default `CONFIG_LWIP_UDP_RECVMBOX_SIZE` of 6 overran under bursts of simultaneous REGISTERs, dropping packets at the lwIP layer before the SIP task ever saw them (30 parallel REGISTERs reported getting zero responses). `sdkconfig.defaults` now ships `CONFIG_LWIP_UDP_RECVMBOX_SIZE=32` and `CONFIG_LWIP_TCPIP_RECVMBOX_SIZE=32`. The 4 MB / no-PSRAM constrained profile deliberately keeps 6 and is layered on top, so it is unaffected.
