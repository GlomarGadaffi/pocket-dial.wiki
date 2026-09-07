# Changelog

> **The repo's [`CHANGELOG.md`](https://github.com/GlomarGadaffi/pocket-dial/blob/main/CHANGELOG.md) is the authoritative record** and
> wins if it and this page disagree. This page is the operator-facing narrative and is
> maintained by hand, which is how it once fell two releases behind.
>
> The newest tag is **v1.4.0** (September 6, 2026). Releases no longer lag `main`: the
> security work described below shipped in v1.3.0. It is all **opt-in and off by default**,
> so a release device is only as hardened as its configuration — see [Security](Security).

---

## v1.4.1 — September 7, 2026

A single-bug patch. It makes the flash-time registrar mode actually work — the
one thing v1.4.0 claimed and did not deliver.

- **`cfgseed`'s `regMode` reached the wrong NVS namespace** ([#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151)).
  `applyFlashSeed()` wrote it to `storage`, alongside every other seed field;
  `Registrar::loadMode()` reads `reg_mode` from `pbxcfg`. Written, committed,
  never read — so the field did nothing on every release that shipped it. Since
  three documents called this *the only* way to move a **headless** board off
  `open` before first boot, and a provisioned board's HTTP plane is dark, such a
  board had no supported way out at all.

  It hid behind the manifest bug v1.4.0 fixed: with no seed ever written, the
  line never got the chance to fail. v1.4.0 made the failure reachable; it did
  not introduce it.

  Fixed by opening a second NVS handle on `pbxcfg` for that one key. The
  namespace literal still has to be duplicated — `DeviceConfig` compiles into the
  host tests and the pure-Ethernet transports and must not pull in a `src/SIP`
  header — so it is now a named constant pinned by a `static_assert` against
  `pbxpersist::kNvsNamespace`. Renaming either fails the build. It is a
  compile-time guard rather than a test because `applyFlashSeed()` is inside
  `#if defined(ESP_PLATFORM)` and compiles out on the host entirely, which is
  how two releases shipped an inert feature past a green suite.

**Known issues** unchanged from v1.4.0: [#146](https://github.com/GlomarGadaffi/pocket-dial/issues/146) and
[#148](https://github.com/GlomarGadaffi/pocket-dial/issues/148).

---

## v1.4.0 — September 6, 2026

Small, but two of its changes alter what the firmware does rather than how it is built,
which is why it is a minor bump and not a patch.

- **A call transfer can no longer be forged.** `onRefer` never checked *where* a REFER came
  from, so any host that could reach UDP 5060 and learn a live Call-ID could transfer a
  call in progress to a destination of its choosing, with no participation from either real
  party. `Replaces` widened it — a REFER could name a second dialog the sender was not a leg
  of, splicing two unrelated calls together. Both paths now check the request's source
  against the dialog's own legs and answer **403 Forbidden** otherwise
  ([#133](https://github.com/GlomarGadaffi/pocket-dial/issues/133)).
- **Zero-touch provisioning works on Ethernet builds for the first time.** The ARP lookup
  behind device adoption probed the two Wi-Fi netifs and nothing else. An Ethernet build
  has neither, so every lookup silently missed, the device registry stayed permanently
  empty, and `GET /config/<mac>.cfg` returned 404 for every phone on the entire `eth`
  family. Verified on a LilyGO T-ETH-Elite S3 ([#103](https://github.com/GlomarGadaffi/pocket-dial/issues/103)).
- **The browser flasher can seed flash-time configuration.** The manifest generator
  compared partition magic against `0xAA50` where the little-endian read is `0x50AA`, so
  `cfgseed_offset` was omitted from *every manifest ever generated* — meaning the flasher's
  flash-time panel has never actually written anything, on any release. v1.4.0 is the first
  release whose manifest carries the field natively; the v1.3.0 manifest was backfilled in
  place rather than re-tagged. Verified on hardware: the seed is now written, read and
  applied. The registrar-mode field of that panel was still inert in v1.4.0 for a separate
  reason — [#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151), **fixed in v1.4.1**.
- **The Arduino sketch path is removed** ([#144](https://github.com/GlomarGadaffi/pocket-dial/issues/144)). It had not compiled since
  June 1, 2026 and nothing verified it. ESP-IDF **v6.0 or newer** is now the only supported
  firmware toolchain — see [Building From Source](Building-From-Source).

**Known issues in this release.** Both are confirmed and open:

| | |
|---|---|
| [#146](https://github.com/GlomarGadaffi/pocket-dial/issues/146) | `Via` `received=` is stamped with the server's own IP instead of the sender's, contrary to RFC 3261 §18.2.1. It misdirects responses to a sender behind NAT. |
| [#148](https://github.com/GlomarGadaffi/pocket-dial/issues/148) | The register-beep INVITE retransmits roughly 55 times in 8 seconds and continues past its own CANCEL. An endpoint that does not answer it (a 486 suffices) will exhaust the board's message pool, after which unrelated signalling is dropped silently. |
| [#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151) — **fixed in v1.4.1** | The `cfgseed` `regMode` field was written to NVS namespace `storage` while the registrar reads `pbxcfg`, so flash-time registrar mode never worked on v1.3.0 or v1.4.0. A headless `eth`/`wifi` board could not be moved off `open` before first boot. |

---

## v1.3.0 — September 4, 2026 — merged to `main` as `e631fc2`, September 3

Web-plane and link-layer hardening. Every control below defaults to **off**.

**SoftAP WPA2 (opt-in, default off)**
- `WIFI_AUTH_WPA2_PSK` on the standalone access point, behind the NVS flag `ap_secure`. **Defaults to off** so a firmware update cannot strand a deployed fleet — turning it on forces every associated phone to be re-paired, which is an operator decision, not an update's.
- Per-device passphrase generated from `esp_random()`: 20 characters over an alphabet with no ambiguous glyphs (no `0`/`O`, `1`/`I`/`L`, `U`), so it survives being read off a small screen. Surfaced on the LVGL display, over serial, in the dashboard, and settable at flash time.
- New `GET`/`POST /api/ap-security` (session-gated; the `GET` returns the passphrase in clear because on a headless build there is no other way to read it). The radio is deliberately not restarted on save — that would lose the response and tear down live calls.
- Retires a real bug: the captive-portal onboarding AP was already WPA2 but used a hardcoded `"12345678"` PSK, identical on every unit and published in a public repo. Anyone capturing the handshake could derive the key.

**Web request hardening**
- **Per-session CSRF token.** 128 bits, minted with the session, rendered into the dashboard document and returned from login as `"csrf"`, never set as a cookie. Every mutating request must echo it in an `X-CSRF` header. This closes the gap the `Origin` check leaves open by design for `curl` and native clients.
- **Security response headers** on every response: CSP, `X-Frame-Options: DENY`, `nosniff`, `no-store`, `Referrer-Policy: same-origin`. Deliberately **no HSTS** — the dashboard is plain HTTP on a LAN appliance and pinning it would make the device permanently unreachable over `http://`.
- **The auth gate was centralised** into `HttpServer::requireAdmin()`, which closed two live holes: `/api/configuring` had no gate at all, and `/api/pcap` / `/api/trace` / `/api/diagnostics/pcap` had no same-origin check while serving raw SIP bytes including `Authorization` digest headers.

**Brute-force lockout fixed**
- The lockout used to zero its own counter the moment it engaged, handing an attacker a fresh budget of 5 guesses every cooldown — roughly 5 guesses/minute forever, which walks a 4-digit PIN in about a day and a half. The trip count now survives the cooldown and each lockout doubles, capped at 16 minutes; only a correct PIN clears it.
- Failures are now counted **per client address** (8 LRU buckets), so one guesser cannot lock out the legitimate admin. Because source addresses are spoofable on a shared link, an **aggregate backstop** counter (20 consecutive failures, same doubling) runs across all clients so spoofing cannot buy an unbounded guess rate.

**Registrar mode is finally reachable**
- Until this landed, `setRegistrarMode()` was called from **tests only**. No HTTP endpoint, no dashboard control, nothing in production ever wrote `reg_mode` — so every device came up in the compiled-in `open` default and stayed there, and all the digest-auth, Learn-mode and MAC-lock machinery was real, tested, and unreachable. (`POCKETDIAL_OPEN_REGISTRAR` is `#define`d unconditionally in `RequestsHandler.hpp`, so a `-U` on the compiler command line could not change it either.)
- New `GET /api/registrar` — `{attached, mode, devices:[{mac, extension, state, online}]}`. `attached:false` is a normal transient state on a device whose SIP engine is not bound yet, reported honestly rather than guessing a mode.
- New `POST /api/registrar` — `mode=open|learn|secure`. Switching to `secure` with **no** extension yet secured returns `409` unless `confirm=LOCKOUT`, because that transition rejects every phone at once and leaves the operator no working handset. Mirrors `/api/factory-reset`'s `confirm=ERASE`.
- New `POST /api/registrar/device` — `action=secure|forget`, `target=<12-hex MAC or extension>`; `404` when nothing matches.
- New dashboard panel, *Extension Registration & Onboarding*: mode selector plus the adopted roster with per-device Secure / Forget.
- All three are same-origin + session gated, with `X-CSRF` on the two mutating ones.
- **Closable, not closed:** the shipped default is still `open`, so this protects deployments that actually switch. The MAC lock is learned from the ARP table and is spoofable on a hostile L2 — defence in depth alongside digest auth, not a substitute for it.

**Flash-time configuration**
- New `cfgseed` partition and a corresponding opt-in panel in the browser flasher, for configuring Wi-Fi mode, AP security, and registrar mode at install time. Off by default, with a *Leave as is* position on every control, so reflashing a configured board never clobbers its passphrase.
- The `regMode` field (byte 13, flag bit 5) is the **only** way to set the registrar mode on a headless board before first boot. It did not actually work until **v1.4.1** — see [#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151); on v1.3.0 and v1.4.0 the value landed in the wrong NVS namespace and the registrar never read it. `kSeedVersion` was deliberately **not** bumped: every reader ignores flags it does not recognise, so old firmware skips the field and applies the rest while new firmware leaves `reg_mode` alone when the bit is clear. Bumping the version would instead have made older firmware reject the whole record.

**SIP plane, in the same fast-forward**
- **SDP admission gate** — every SDP body structurally checked once, before any decoder runs and before it can be relayed, against flat allocation-free limits, with the RFC 5939 / 6871 / 7104 capability-negotiation attributes refused outright. Motivated by the UNISOC T612 VoLTE RCE, where an `a=acap` decoder recursed per token until the modem's task stack overflowed — a body this PBX used to relay verbatim to the held party.
- **Relay codec negotiation** and a Secure-mode **INVITE** challenge.
- **SIPp interop harness** and the ported `office_smoke` suite, including a codec-policy scenario.

See [Security](Security) for the operator-facing version.

---

## Also in v1.3.0 — earlier merges since `v1.3.0-pre-alpha`

Also released in v1.3.0:

| Change | Notes |
|---|---|
| SIP digest authentication + Learn mode | RFC 2617 MD5 `qop=auth` challenge on `REGISTER`; runtime registrar modes `open`/`learn`/`secure`; MAC-keyed trust-on-first-use adoption. The mode is now selectable from the dashboard, the API, or a flash-time seed (see the section above) — but `open` remains the shipped default, so the gap is **closable, not closed** |
| Admin PIN + server-side session | Salted, iterated SHA-256 (50k rounds); `pd_session` cookie, HttpOnly, `SameSite=Strict`, 30-minute sliding expiry |
| Dark-by-default HTTP admin plane | The listen socket is not bound on a provisioned device except inside a bounded window opened by a DTMF star-code, provisioning grace, or an authenticated keep-alive |
| SSH sysop terminal **removed** | `SshServer`/`Tui` and the wolfSSH transport were deleted rather than hardened — a second admin surface with no comparable auth discipline. HTTP is now the only admin surface |
| OTA | Dual-slot `ota_0`/`ota_1`, streaming upload, mark-valid-on-healthy-boot rollback. Images are **unsigned** |
| Browser flasher | Web Serial installer on GitHub Pages (#126) |
| Server-mixed conference | `MixBus` wired into `MediaBridge`, dialable as extension `888` (#75/#124) |
| Dial plan | Bounded pattern → action table generalizing ring groups (#69/#123) |
| Directed and group call pickup | `**<ext>` and `*8` (#68/#125) |
| PCAP / live SIP trace | `GET /api/pcap`, `/api/diagnostics/pcap`, `/api/trace` (#32/#33) |
| Zero-touch provisioning | `GET /config/<mac>.cfg` Yealink renderer (#35) |

---

## [PR #92](https://github.com/GlomarGadaffi/pocket-dial/pull/92) — merged (opened June 30, 2026)

Bundled three things: landed a SIP-protocol feature backport that had been prepared in May but never merged; relicensed MIT → Apache 2.0 (original MIT notice preserved in `LICENSE-MIT`, not erased); and ported a vendor-agnostic media-anchor architecture from the project's commercial sibling.

**Now shipped (was the unmerged backport, landed in this PR):**
- Call parking (orbits `700`-`709`), paging zones (`980`-`989`), BLF/presence (`SUBSCRIBE`/`NOTIFY`), RFC 4028 session timers, RFC 3311 `UPDATE`, RFC 3261 §17 retransmit layer.

**New, opt-in:**
- `AnchorClient`/`MediaBridge`/`TelephonyProvider` — bridge a call to an external audio system; ships with only a `Loopback` reference, no vendor connector, and still **not wired into call routing**.
- `MixBus` — N-way conference audio mixer, tested standalone. *Since wired into `MediaBridge` and dialable as extension `888` (#75/#124) — see the on-`main` section above.*
- See [Architecture](Architecture#anchored-media-opt-in) for what this does and doesn't do.

**Repo hygiene:** five GitHub issues (#83, #86-89) that had leaked a private commercial connector's implementation detail were closed and redacted; the `3cx` label was removed.

---

## v1.2.0 — June 4, 2026

**Released by:** github-actions (automated CI/CD)

### What Is New

**Dashboard authentication and OTA UI**
- Admin dashboard now includes authentication controls
- OTA firmware update interface added

**PBX features**
- Call Detail Records (CDR) — call history logging
- Do Not Disturb (DND) — per-extension DND flag

**Load testing suite**
- Stress test scripts added under `tests/load/`
- Initial findings documented in `tests/load/STRESS_FINDINGS.md`

### Hardware Verification

v1.2.0 is hardware-verified on the Guition JC3248W535: boots, joins Wi-Fi, SIP signaling and LVGL dashboard confirmed working.

### Known Issues at Release

| Issue | Description |
|---|---|
| [#80](https://github.com/GlomarGadaffi/pocket-dial/issues/80) | SD card not yet supported on JC3248W535 |
| [#79](https://github.com/GlomarGadaffi/pocket-dial/issues/79) | Load ceiling unmeasured — rate limiter blocks single-host load tests |
| [#78](https://github.com/GlomarGadaffi/pocket-dial/issues/78) | `CONFIG_LWIP_UDP_RECVMBOX_SIZE=6` drops SIP bursts |
| [#64](https://github.com/GlomarGadaffi/pocket-dial/issues/64) | Open registrar and open admin UI risks not documented in README |
| [#44](https://github.com/GlomarGadaffi/pocket-dial/issues/44) | Full end-to-end SIP call test on JC3248W535 not yet formally completed |
| [#41](https://github.com/GlomarGadaffi/pocket-dial/issues/41) | Arduino IDE platform detection guards added but not verified |

---

## v1.0.0 — May 29, 2026

### What Was New

- **W5500 PoE Ethernet support**
- **Registration Expiry TTL sweeps**
- **DoS mitigations** — per-source-IP rate limiting, memory-bounded bucket storage
- **Mutex optimizations** — snapshot buffer pattern
- **Secure hash-pinned installers**

### Security Fixes Included

| Fix | Description |
|---|---|
| Buffer overflow | `strcpy` → `strlcpy` throughout SIP parsing |
| AOR injection | Input validation on Address-of-Record fields |
| Rate-limit memory | Bucket count bounded |
| Header corruption | Header search scoped to prevent SDP body mutation |

### Architecture Changes

- Non-blocking socket architecture
- Core task separation — SIP receiver on Core 1, HTTP on Core 0
- Pre-allocated object pools — zero heap allocation on steady-state signaling path
