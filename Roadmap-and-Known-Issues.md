# Roadmap and Known Issues

**Last updated:** September 3, 2026 — reflects `main` at commit `e631fc2`.

---

## Open Issues

### [#82](https://github.com/GlomarGadaffi/pocket-dial/issues/82) — ARM Linux port + Orbic RC400L installer target (via EFF rayhunter)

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

### [#41](https://github.com/GlomarGadaffi/pocket-dial/issues/41) — Arduino IDE platform detection guards

**Risk:** Low | **Status:** closed by static audit, never compile-verified

`ISSUES.md` records this as resolved via a full static audit of every platform guard in `src/`, `main/`, and `sketches/` — but with **no Arduino IDE or toolchain available to actually compile it**. One flagged gap was deliberately left unchanged: `HttpServer` and `OtaUpdater` guard on `ESP_PLATFORM` alone with no `ESP32`/`ARDUINO` fallback, and both are compiled into every Arduino sketch. Against the documented minimum (ESP32 Arduino Core ≥ 3.0, which is built as an ESP-IDF component and defines `ESP_PLATFORM`) this is not a live gap; on a 2.x core it would be. Treat Arduino builds as unverified until someone runs one.

---

### [#64](https://github.com/GlomarGadaffi/pocket-dial/issues/64) — Document open registrar and admin UI risks

**Priority:** High | **Labels:** security

> **The issue text is now stale.** The HTTP admin dashboard **does** have authentication — an admin PIN plus a server-side session, on `main` — and the listen socket is dark by default once provisioned. `POCKETDIAL_OPEN_REGISTRAR` no longer decides policy on its own; it seeds a default for a runtime NVS-backed mode, and digest auth is implemented. What remains true is that the shipped default mode is still `open`. See [Security](Security).

---

## Feature Backlog

### Remaining

**Config import/export (backup/restore).** The strongest platform item in the repo's `docs/FEATURE_ROADMAP.md` (§3.2, P0): snapshot Wi-Fi mode, dial plan, and provisioning map to a JSON blob and restore onto a replacement unit. De-risks every later config feature.

**Per-`INVITE` digest challenge (`407`).** Only `REGISTER` is challenged on `main`; `INVITE` trusts the binding an authenticated `REGISTER` created.

**Signed OTA + Secure Boot v2 + flash encryption.** The durable fix for the physical and supply-chain boundary. OTA images are unsigned today, and NVS — Wi-Fi password, admin hash, per-extension digest secrets — is readable by anyone holding the board.

**Watchdog / health, `/metrics`, syslog.** Observability that rides the existing snapshot and log queue, adding no new locking on the real-time path.

**Multi-vendor provisioning and DHCP Option 66.** Extends the Yealink renderer that shipped with #35.

### Landed on `main`, not in any release

Merged as `e631fc2` on 2026-09-03. On `main`, absent from every published build:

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
