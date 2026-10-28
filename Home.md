# Welcome to the Pocket-Dial Wiki

**Pocket-Dial** is a self-contained SIP PBX that runs on an ESP32-S3 microcontroller. It implements the SIP signaling stack in C++17, routes peer-to-peer RTP audio between phones for ordinary extension-to-extension calls, and ships a retro CGA-style touchscreen and web dashboard — all from firmware that fits on a commodity microcontroller.

**Current stable release:** [v1.7.0](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.7.0) — released October 28, 2026, in which every call leg is torn down exactly once. The releases before it: [v1.6.0](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.6.0) (October 20, built to be left running); [v1.5.1](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.5.1) (October 3) and [v1.5.0](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.5.0) (October 2); [v1.4.1](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.4.1) (September 7, a one-bug patch on [v1.4.0](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.4.0), September 6), and [v1.3.0](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.3.0) (September 4), the large one: it turned a SIP registrar and proxy into a small PBX with an admin plane you can lock down. `main` moves ahead of the newest tag between releases; [Changelog](Changelog) says what landed when.

> **Some hardening is opt-in.** WPA2 on the access point and the `secure` registrar mode do
> nothing until you turn them on. The admin login, the forced change of the default
> credential, CSRF tokens, security headers and the SDP admission gate are always on.
>
> A board nobody configured has an open access point, a **Learn**-mode registrar (trust on
> first use: the first device to register an extension is adopted, no password needed),
> plain HTTP and unsigned OTA. The dashboard listens on every provisioned device; the
> admin login (and a forced change of the default credential) is what gates each route, so
> keep it on the local network. Do not expose UDP 5060 or the dashboard to the Internet,
> and do not port-forward to the device. See [Security](Security) for what to turn on.

[PR #92](https://github.com/GlomarGadaffi/pocket-dial/pull/92) has **merged**: the project is now Apache 2.0 and carries the vendor-agnostic anchored-media extension point — see [Architecture](Architecture) and [Changelog](Changelog).

---

## What Can You Do With It?

- Connect SIP softphones (Linphone, Zoiper, Telephone.app) or hardware IP phones to the device's Wi-Fi or Ethernet network and make calls between them — no external SIP provider needed for internal calls.
- Reach outside lines through a 3CX anchor: the board connects outbound only (control over WSS, audio over HTTPS), so no inbound WAN port is ever required. The direct carrier SIP trunk is deprecated; the anchor is the supported path, and the only route for 911 and 933.
- Deploy it in a classroom, field office, maker space, or pop-up event where you need internal voice calling quickly.
- Use the touchscreen LVGL dashboard to monitor registrations, active calls, and system health in real time.
- Connect legacy hardware VoIP desk phones via PoE Ethernet for a permanent, low-power, always-on office PBX.

---

## Wiki Pages

| Page | What It Covers |
|------|----------------|
| [Home](Home) | Project overview, quick orientation (this page) |
| [Quick Start](Quick-Start) | Flash prebuilt firmware and make your first call |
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
| **Target MCU** | ESP32-S3 (prebuilt images); classic ESP32 with a LAN8720 PHY from source; also builds as a desktop binary for Linux, macOS and Windows |
| **SIP port** | UDP 5060 |
| **Max clients (default)** | 32 registered endpoints |
| **Max concurrent calls (default)** | 8 simultaneous sessions (3CX anchor calls: 4) |
| **Audio** | Extension-to-extension RTP goes phone to phone. The board relays media only for the legs it terminates: the `888` conference (server-mixed), the `440` tone, and the 3CX anchor (outside lines, 911, 933) |
| **Codecs** | PCMU, PCMA and G.722 pass through; an offer with none of them is refused. 911 and 933 need PCMU |
| **Admin dashboard** | Admin login with a server-side session and CSRF tokens; the default credential must be changed on first use. The HTTP listener is always on, so keep it on the LAN |
| **SoftAP** | Open by default; WPA2 available as an opt-in, per-device passphrase |
| **SIP registrar** | `learn` (default, trust on first use) or `secure` (digest auth for every provisioned extension; see Security for why `secure` is not yet deployable on most boards); the old `open` mode is retired |
| **License** | Apache 2.0 (originally forked from BarGabriel/SipServer, MIT — see [LICENSE-MIT](https://github.com/GlomarGadaffi/pocket-dial/blob/main/LICENSE-MIT)) |

---

> **Note:** For bugs and questions, open a [GitHub Issue](https://github.com/GlomarGadaffi/pocket-dial/issues).
