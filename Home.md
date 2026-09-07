# Welcome to the Pocket-Dial Wiki

**Pocket-Dial** is a self-contained, enterprise-capable SIP PBX that runs on a ~$10 ESP32-S3 microcontroller. It implements the full SIP signaling stack in C++17, routes peer-to-peer RTP audio between clients without server-side transcoding, and ships a retro CGA-style touchscreen and web dashboard — all from firmware that fits on a commodity microcontroller.

**Current stable release:** [v1.4.1](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.4.1) — released September 7, 2026, a one-bug patch on [v1.4.0](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.4.0) (September 6). The release before it, [v1.3.0](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.3.0) (September 4), is the large one: it turned a SIP registrar and proxy into a small PBX with an admin plane you can lock down.

> **The security stack is in the published releases now.** WPA2 on the access point, the
> admin PIN and dark-by-default HTTP plane, SIP digest auth with selectable registrar
> modes, per-session CSRF tokens, security headers and the SDP admission gate all shipped
> in v1.3.0, alongside the browser flasher, server-mixed conferencing, the dial plan and
> the PCAP/trace endpoints. An earlier version of this page told you a release device was
> materially less hardened than a source build; that has not been true since September 4.
>
> What is still true, and matters more: **every one of those controls is opt-in and off by
> default.** Flashing a release does not harden a device — configuring it does. A board
> nobody configured has an open access point, an `open` registrar, plain HTTP and unsigned
> OTA regardless of where its firmware came from. See [Security](Security) for what to turn
> on, and [Changelog](Changelog) for what landed when.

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
| [Building From Source](Building-From-Source) | ESP-IDF and desktop CMake build instructions |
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
