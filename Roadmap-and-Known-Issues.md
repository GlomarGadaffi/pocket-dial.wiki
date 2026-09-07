# Roadmap and Known Issues

**Last updated:** September 6, 2026 — reflects `main` at **v1.4.0**.

---

## Open Issues

### [#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151) — Flash-time registrar mode writes to the wrong NVS namespace

**Priority:** High | **Status:** confirmed on hardware, open

`DeviceConfig::applyFlashSeed()` writes the seed's `regMode` to NVS namespace `storage`;
`Registrar::loadMode()` reads it from `pbxcfg`. The value never arrives, so the `cfgseed`
registrar-mode field has never worked on any release. It was masked until v1.4.0 by a second
bug that stopped the seed being written at all.

Three documents describe this as *the only* way to put a headless `eth`/`wifi` board into
`learn` or `secure` before first boot. It is not, and once such a board is provisioned its
HTTP plane is dark — leaving only the unreliable `*4887` star-code. A headless board is
effectively stuck in `open`. The dashboard and `POST /api/registrar` paths are unaffected;
they use `pbxcfg` on both sides.

---

### [#148](https://github.com/GlomarGadaffi/pocket-dial/issues/148) — Register-beep INVITE retransmission flood

**Priority:** High | **Status:** confirmed on hardware, open

The register-beep INVITE retransmits roughly 55 times in 8 seconds and keeps retransmitting
after its own CANCEL. Any endpoint that does not answer it — a `486` is enough — drives the
board's message pool to exhaustion, after which **unrelated signalling is dropped
silently**. It bites synthetic test clients first, but any phone that ignores the beep will
trigger it. `tests/sipp/ooc.xml` shows the minimal correct response.

---

### [#146](https://github.com/GlomarGadaffi/pocket-dial/issues/146) — `Via` `received=` carries the server's own IP

**Priority:** High | **Status:** confirmed on hardware, open

RFC 3261 §18.2.1 says a server adding `received=` to the topmost `Via` must set it to the
**sender's** source address. Pocket-Dial stamps its own. Responses to a sender behind NAT
are therefore misdirected. The header is hand-rolled at many sites rather than built
centrally, which is most of the work in fixing it.

---

### [#145](https://github.com/GlomarGadaffi/pocket-dial/issues/145) — `mix_sum4_s16.S` has no `#ifdef` guard

**Priority:** Low | **Status:** open

The assembly mixer has no guard, while its scalar twin is wrapped in
`#ifndef POCKETDIAL_MIXBUS_PIE` — a one-sided pairing. Both can end up compiled in.

---

### [#80](https://github.com/GlomarGadaffi/pocket-dial/issues/80) — SD card support on JC3248W535

**Priority:** Medium

The JC3248W535 includes an SD card reader, but the interface mode (SPI vs SDMMC) and GPIO pin assignments have not been confirmed from vendor documentation. Peripheral conflicts with QSPI panel bus, backlight LED, and touch I2C must be verified before implementation.

---

### [#44](https://github.com/GlomarGadaffi/pocket-dial/issues/44) — End-to-end SIP call test on JC3248W535 hardware

**Labels:** enhancement

Required test cases:
1. Register SIP softphones → verify registration in logs and dashboard
2. Place a call → verify both sides ring
3. Answer the call → verify RTP audio flows between phones
4. Validate 15-second keepalive / registration pruning
5. Confirm registration TTL expiry removes stale entries
6. Test `/api/kill` terminates an active call
7. Stress test with 10 concurrent clients

---

## Feature Backlog

### Remaining

**Config import/export (backup/restore).** The strongest platform item in the repo's `docs/FEATURE_ROADMAP.md` (§3.2, P0): snapshot Wi-Fi mode, dial plan, and provisioning map to a JSON blob and restore onto a replacement unit. De-risks every later config feature.

**Per-`INVITE` digest challenge (`407`).** Only `REGISTER` is challenged on `main`; `INVITE` trusts the binding an authenticated `REGISTER` created.

**Signed OTA + Secure Boot v2 + flash encryption.** The durable fix for the physical and supply-chain boundary. OTA images are unsigned today, and NVS — Wi-Fi password, admin hash, per-extension digest secrets — is readable by anyone holding the board.

**Watchdog / health, `/metrics`, syslog.** Observability that rides the existing snapshot and log queue, adding no new locking on the real-time path.

**Multi-vendor provisioning and DHCP Option 66.** Extends the Yealink renderer that shipped with #35.

### Landed in v1.3.0

Merged as `e631fc2` on 2026-09-03, released September 4:

| Item | Notes |
|---|---|
| **WPA2 on the SoftAP** | The threat model's own top-priority hardening. Opt-in via NVS `ap_secure`, default off so an update cannot strand a live fleet; per-device `esp_random()` passphrase |
| **Per-IP brute-force lockout** | Replaces the global counter that reset itself the moment it tripped; adds exponential backoff plus an aggregate backstop against address spoofing |
| **Per-session CSRF token, security headers, centralised auth gate** | Also closed an ungated `/api/configuring` and the missing same-origin check on the pcap/trace endpoints |
| **Registrar-mode control surface** | `GET`/`POST /api/registrar`, `POST /api/registrar/device`, an *Extension Registration & Onboarding* dashboard panel, and a flash-time `regMode` seed field. Closes the gap where `setRegistrarMode()` was called from tests only, so every device came up `open` and stayed there — all the digest-auth machinery was real, tested, and unreachable. Makes the registrar gap **closable, not closed**: the default is still `open` |
| **`cfgseed` flash-time configuration** | New partition plus an opt-in browser-flasher panel, carrying Wi-Fi mode, AP security, and registrar mode |

The same fast-forward brought the **SDP admission gate** (a structural, allocation-free check on every SDP body before any decoder or relay), **relay codec negotiation** with a Secure-mode **INVITE** challenge, and the SIPp interop harness plus the ported `office_smoke` suite.

> **The registrar gap is closable, not closed.** Merging shipped the controls; it did not switch anyone's device over. The default is still `open`.

---

## Note: five issues redacted (2026-06-30)

Issues #83, #86, #87, #88, #89 tracked work on a private commercial SIP-trunk connector and contained that connector's implementation detail (protocol specifics, internal function names) in a public repo. They've been closed and their titles/bodies redacted. See `ISSUES.md` Non-Goals for the current scope boundary — this repo doesn't carry vendor-specific connector work.

---

## Resolved Issues (Historical)

| Fix | Description |
|---|---|
| Mutex contention | Snapshot buffer pattern decouples HTTP polling from the SIP receiver |
| Core task split | Real-time SIP receiver on Core 1; HTTP server on Core 0 |
| Non-blocking sockets | Async thread dispatch replaces synchronous per-client handling |
| Pre-allocated pools | Zero heap allocation on the steady-state signaling path |
| Zero-allocation UDP ingestion (#81) | `UdpServer` refactor |
| lwIP burst drops (#78) | `CONFIG_LWIP_UDP_RECVMBOX_SIZE=32` now shipped in `sdkconfig.defaults`; the constrained profile deliberately keeps 6 |
| Multi-source-IP load test (#79) | Run — it surfaced #115 (777 answering `200 OK` past the session pool cap) |
| Buffer overflow | `strcpy` replaced with `strlcpy` throughout SIP parsing |
| AOR input validation | Address-of-Record fields validated against injection |
| Rate-limit memory cap | Bounded in-memory per-IP bucket storage |
| SIP header scoping | Header search restricted to prevent SDP body mutation |
| Call parking (orbits `700`-`709`) | Park/retrieve/ring-back, peer-to-peer SDP-swap on retrieve, no media bridge |
| Paging zones (`980`-`989`) | Named subsets of the `999` all-page |
| BLF/presence | `SUBSCRIBE`/`NOTIFY`, RFC 4235 `dialog-info+xml`, bounded subscription table |
| Session timers | RFC 4028, server-as-refresher |
| Hold/resume | Re-INVITE + RFC 3311 `UPDATE`, CDR talk-time preserved across hold |
| Digest authentication | RFC 2617 MD5 challenge on `REGISTER`; runtime `open`/`learn`/`secure` modes; Learn-mode TOFU → MAC-locked, digest-enforced per extension |
| Admin PIN + session | Salted, iterated SHA-256 credential; `pd_session` cookie gates every mutating endpoint |
| Dark-by-default admin plane | The HTTP listen socket is not bound on a provisioned device except inside a bounded window |
| SSH sysop terminal **removed** | `SshServer`/`Tui` and the wolfSSH transport were **deleted**, not shipped — a second admin surface with no comparable auth discipline, listening on port 22 whenever the display transport was built. HTTP is now the only admin surface. *(An earlier version of this table listed this as a delivered feature; that was wrong.)* |
| Zero-touch provisioning (#35) | `GET /config/<mac>.cfg` Yealink renderer |
| Live SIP tracer (#32) | `GET /api/trace` — JSON capture ring polled by the dashboard, rather than the originally-proposed `trace on` terminal command |
| PCAP dump endpoint (#33) | `GET /api/pcap` and `/api/diagnostics/pcap`, Wireshark-readable |
| Directed / group call pickup (`ISSUES.md` #68) | `**<ext>` and `*8` |
| Dial plan (`ISSUES.md` #69) | Bounded pattern → action table generalizing ring groups |
| Local N-way conference (`ISSUES.md` #75) | `MixBus` wired into `MediaBridge`, dialable as extension `888` |
| REFER source authorization (#133) | `onRefer` gates on the dialog's own source IPs, for the referred dialog and the `Replaces` target separately. Before v1.4.0 an off-path host that knew a Call-ID could transfer a call in progress |
| Ethernet ARP lookup (#103) | `pdLookupMac()` now probes `ETH_DEF`, not only the two Wi-Fi netifs. Zero-touch provisioning had never worked on any `eth` build |
| Multi-host concurrency measurement (#79) | Two distinct source hosts, 50 offered calls: exactly 32 accepted, 18 rejected `503`, zero drops. The call pool is **global, not per-source** |
| Arduino sketch path removed (#144, #41) | Deleted in v1.4.0. It had not compiled since 2026-06-01; ESP-IDF v6.0+ is the only supported toolchain |
| Open-registrar / admin-UI risk documentation (#64) | Closed. The dashboard has an admin PIN plus a server-side session and is dark by default once provisioned; the shipped registrar default is still `open` |
