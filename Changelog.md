# Changelog

---

## Unreleased — [PR #92](https://github.com/GlomarGadaffi/pocket-dial/pull/92), opened June 30, 2026 (not yet merged)

Bundles three things: lands a SIP-protocol feature backport that had been prepared in May but never merged; relicenses MIT → Apache 2.0 (original MIT notice preserved in `LICENSE-MIT`, not erased); and ports a vendor-agnostic media-anchor architecture from the project's commercial sibling.

**Now shipped (was the unmerged backport, landed in this PR):**
- Call parking (orbits `700`-`709`), paging zones (`980`-`989`), BLF/presence (`SUBSCRIBE`/`NOTIFY`), RFC 4028 session timers, RFC 3311 `UPDATE`, RFC 3261 §17 retransmit layer.

**New, opt-in, not wired into call routing:**
- `AnchorClient`/`MediaBridge`/`TelephonyProvider` — bridge a call to an external audio system; ships with only a `Loopback` reference, no vendor connector.
- `MixBus` — N-way conference audio mixer, tested standalone.
- See [Architecture](Architecture#anchored-media-opt-in) for what this does and doesn't do yet.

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
