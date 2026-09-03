# Welcome to the Pocket-Dial Wiki

**Pocket-Dial** is a self-contained, enterprise-capable SIP PBX that runs on a ~$10 ESP32-S3 microcontroller. It implements the full SIP signaling stack in C++17, routes peer-to-peer RTP audio between clients without server-side transcoding, and ships a retro CGA-style touchscreen and web dashboard — all from firmware that fits on a commodity microcontroller.

**Current stable release:** [v1.2.0](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.2.0) — released June 4, 2026. A newer pre-release, [v1.3.0-pre-alpha](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.3.0-pre-alpha) (June 24), adds call parking, paging zones, BLF/presence, session timers, and hold/resume.

> **`main` has moved a long way past the newest tag.** The entire security stack — WPA2 on
> the access point, the admin PIN and dark-by-default HTTP plane, SIP digest auth with
> selectable registrar modes, per-session CSRF tokens, security headers, the SDP admission
> gate — plus the browser flasher, server-mixed conferencing, the dial plan and the
> PCAP/trace endpoints are all on `main` and **in no published release**. A device flashed
> from a release is materially less hardened than one built from source. See
> [Changelog](Changelog) for the split, and [Security](Security) for what it means in
> practice.

[PR #92](https://github.com/GlomarGadaffi/pocket-dial/pull/92) has **merged**: the project is now Apache 2.0 and carries the vendor-agnostic anchored-media extension point — see [Architecture](Architecture) and [Changelog](Changelog).

---

## What Can You Do With It?

- Connect SIP softphones (Linphone, Zoiper, Telephone.app) or hardware IP phones to the device's Wi-Fi or Ethernet network and make calls between them — no external SIP provider, no cloud dependency, no monthly fee.
- Deploy it in a classroom, field office, maker space, or pop-up event where you need internal voice calling in under five minutes.
- Use the touchscreen LVGL dashboard to monitor registrations, active calls, and system health in real time.
- Connect legacy hardware VoIP desk phones via PoE Ethernet for a permanent, low-power, always-on office PBX.

---

## Wiki Pages

| Page | What It Covers |
|------|----------------|
| [Home](Home) | Project overview, quick orientation (this page) |
| [Quick Start](Quick-Start) | Flash prebuilt firmware and make your first call in < 15 minutes |
| [Hardware Guide](Hardware-Guide) | Supported boards, pin maps, BOM, assembly notes |
| [Building From Source](Building-From-Source) | ESP-IDF, Arduino IDE, and desktop CMake build instructions |
| [Architecture](Architecture) | SIP stack design, RTP routing model, FreeRTOS task layout |
| [Configuration & Scaling](Configuration-and-Scaling) | Pool sizing, hardware tiers, build flags, graceful degradation |
| [API Reference](API-Reference) | HTTP dashboard API endpoints |
| [Security](Security) | The layered security model, SoftAP WPA2, registrar auth, residual risks, hardening checklist |
| [Changelog](Changelog) | Release history and migration notes |
| [Roadmap & Known Issues](Roadmap-and-Known-Issues) | Open issues, backlog features, resolved fixes |

---

## Five-Second Summary

| | |
|---|---|
| **Language** | C++17 |
| **Target MCU** | ESP32-S3 (also runs on desktop Linux/macOS/Windows) |
| **SIP port** | UDP 5060 |
| **Max clients (default)** | 32 registered endpoints |
| **Max concurrent calls (default)** | 8 simultaneous sessions |
| **Audio** | Peer-to-peer RTP — server never touches the audio stream, except for the opt-in `888` conference |
| **Codecs enforced** | G.711 (µ-law / a-law) via SDP stripping |
| **Admin dashboard** | Admin PIN + server-side session; the HTTP socket is dark by default once provisioned |
| **SoftAP** | Open by default; WPA2 available as an opt-in, per-device passphrase |
| **SIP registrar** | Runtime `open` / `learn` / `secure` modes with digest auth; `open` is still the shipped default |
| **License** | Apache 2.0 (originally forked from BarGabriel/SipServer, MIT — see [LICENSE-MIT](https://github.com/GlomarGadaffi/pocket-dial/blob/main/LICENSE-MIT)) |

---

> **Note:** Discussions are not enabled on this repository. For questions, open a [GitHub Issue](https://github.com/GlomarGadaffi/pocket-dial/issues).
