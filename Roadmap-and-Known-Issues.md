# Roadmap

**Last updated:** October 26, 2026. Reflects `main` after v1.6.0 (released 2026-10-20) and the v1.7.0 release candidates.

The authoritative plan is the [GitHub milestones](https://github.com/GlomarGadaffi/pocket-dial/milestones). This page summarises them. Milestone contents move as work lands; the issue tracker is always newer than this page.

---

## Where we are

| Milestone | Theme | State |
|---|---|---|
| v1.6.0 | Safe to leave running | Released 2026-10-20 |
| v1.7.0 | Every call leg torn down exactly once | Release candidates out (rc.1, rc.2). No open issues. Scope freezes 2026-11-06; release is planned for 2026-11-10 |
| v1.8.0 | No crashes under memory pressure | Next. Open, in progress |
| v1.9.0 | Green means something | Open |
| v1.9.0 | Proved on hardware | Open |
| v2.0.0 | Production release | Open. Gated by the release-gates issue ([#1050](https://github.com/GlomarGadaffi/pocket-dial/issues/1050)) |
| Post-2.0 | Feature backlog, MixBus conference quality, transport security extras | Not scheduled |

No dates are promised beyond the v1.7.0 freeze and release above.

---

## v1.7.0: every call leg torn down exactly once

Complete as far as the tracker goes (0 open issues). It covers call parking (orbits `700`-`709`), hold and resume, session timers, and the teardown fixes that give the milestone its name. What remains is the freeze and the release.

---

## v1.8.0: no crashes under memory pressure

The next target. The theme is that the firmware stays up when internal RAM, task stacks or locks run short. Representative open items:

- Zero allocation on any RTOS task after init, with a heap audit of the SDP, SIP transaction and string-building paths ([#284](https://github.com/GlomarGadaffi/pocket-dial/issues/284), [#1048](https://github.com/GlomarGadaffi/pocket-dial/issues/1048)).
- HTTP routes: shrink the 35 per-request allocations to zero ([#1033](https://github.com/GlomarGadaffi/pocket-dial/issues/1033)).
- Stack headroom: config export on the HTTP connection task ([#1044](https://github.com/GlomarGadaffi/pocket-dial/issues/1044)) and the telephony sweep after a fresh TLS connect ([#1116](https://github.com/GlomarGadaffi/pocket-dial/issues/1116)). A CI stack-depth gate now runs on every firmware image; [#457](https://github.com/GlomarGadaffi/pocket-dial/issues/457) tracks the rest.
- Blocking work held under the SIP handler mutex: NVS commits, syslog send, PIN hashing, factory reset ([#986](https://github.com/GlomarGadaffi/pocket-dial/issues/986)).
- Watchdog starvation during an OTA upload while calls are streaming ([#1016](https://github.com/GlomarGadaffi/pocket-dial/issues/1016)).
- The dashboard does not start in STA mode when internal RAM is exhausted ([#1005](https://github.com/GlomarGadaffi/pocket-dial/issues/1005)).
- An inbound call or PSAP callback arriving during a pending outbound setup can be missed ([#888](https://github.com/GlomarGadaffi/pocket-dial/issues/888)).
- Session-timer leftovers, including interop with callers that send `Require: timer` ([#1090](https://github.com/GlomarGadaffi/pocket-dial/issues/1090)).
- The constrained profile's message pool is below the documented subscription rule ([#1151](https://github.com/GlomarGadaffi/pocket-dial/issues/1151)).
- Source-authenticity hardening: ingress filtering below the IP stack, deferred here from v1.7.0. It starts count-only, with nothing armed, and only gets enforcement after 24-hour soaks on both Ethernet boards ([#1145](https://github.com/GlomarGadaffi/pocket-dial/issues/1145)). It must never delay or refuse an emergency call.

---

## v1.9.0: green means something

Test and CI trustworthiness: flaky host-suite tests ([#1075](https://github.com/GlomarGadaffi/pocket-dial/issues/1075), [#1144](https://github.com/GlomarGadaffi/pocket-dial/issues/1144)), harness fixes, and a few behaviours that need a closer look, such as an OTA upload "busy" reply that sometimes arrives as a connection reset ([#1093](https://github.com/GlomarGadaffi/pocket-dial/issues/1093)) and anchor WebSocket close handling ([#1035](https://github.com/GlomarGadaffi/pocket-dial/issues/1035)). It also carries the SIP message builder and lexer epic ([#744](https://github.com/GlomarGadaffi/pocket-dial/issues/744)).

## v1.9.0: proved on hardware

Features that exist and pass tests but have not been verified on a bench. The owed verifications are batched into one bench session ([#384](https://github.com/GlomarGadaffi/pocket-dial/issues/384)). Other items:

- Config backup and restore. Export/import shipped ([#186](https://github.com/GlomarGadaffi/pocket-dial/issues/186)), but it cannot yet reproduce a whole board ([#483](https://github.com/GlomarGadaffi/pocket-dial/issues/483)) and has never moved a config between two units ([#396](https://github.com/GlomarGadaffi/pocket-dial/issues/396)).
- 3CX anchor robustness: crash on a call 3CX rejects ([#370](https://github.com/GlomarGadaffi/pocket-dial/issues/370)), heap corruption on a stream retry ([#350](https://github.com/GlomarGadaffi/pocket-dial/issues/350)), a call wrongly reported failed when 3CX already set it up ([#349](https://github.com/GlomarGadaffi/pocket-dial/issues/349)), WebSocket reconnect after long uptime ([#336](https://github.com/GlomarGadaffi/pocket-dial/issues/336)), a stream outliving its access token ([#952](https://github.com/GlomarGadaffi/pocket-dial/issues/952)), and a leg stuck when BYE cannot transmit under memory exhaustion ([#279](https://github.com/GlomarGadaffi/pocket-dial/issues/279)).
- Yealink T29 answers the register-beep INVITE with 404 after a board reboot ([#856](https://github.com/GlomarGadaffi/pocket-dial/issues/856)).

Hardware verification of the SIP call path replaces the old "end-to-end call test on JC3248W535" item; that issue was closed as not planned and is tracked here instead.

---

## v2.0.0: production release

Gated by the release-gates issue ([#1050](https://github.com/GlomarGadaffi/pocket-dial/issues/1050)): scope freeze, exit tests and accepted gaps. v2.0.0 is not a feature milestone.

---

## Transport direction

The supported path to a carrier is the 3CX anchor over **outbound** HTTPS and WebSocket. pocket-dial never needs an inbound port forwarded from the WAN, and no feature may require one.

The SIP trunk (ITSP registration) is **deprecated** ([#1133](https://github.com/GlomarGadaffi/pocket-dial/issues/1133)). The code stays in the tree, but no trunk features are planned, and the milestone is shelved.

---

## Post-2.0 backlog

Not scheduled. Notable items:

- SD-card support on JC3248W535, pending a confirmed SD pinout ([#80](https://github.com/GlomarGadaffi/pocket-dial/issues/80)).
- Signed OTA, Secure Boot v2 and flash encryption ([#182](https://github.com/GlomarGadaffi/pocket-dial/issues/182)).
- Optional self-signed HTTPS for the dashboard ([#179](https://github.com/GlomarGadaffi/pocket-dial/issues/179)).
- DHCP Option 66 zero-touch discovery ([#178](https://github.com/GlomarGadaffi/pocket-dial/issues/178)) and SIP PnP discovery ([#826](https://github.com/GlomarGadaffi/pocket-dial/issues/826)).
- IVR / auto-attendant ([#168](https://github.com/GlomarGadaffi/pocket-dial/issues/168)), site-to-site federation ([#174](https://github.com/GlomarGadaffi/pocket-dial/issues/174)), RFC 3262 100rel/PRACK ([#172](https://github.com/GlomarGadaffi/pocket-dial/issues/172)), a browser-hosted softphone ([#208](https://github.com/GlomarGadaffi/pocket-dial/issues/208)).
- SD-backed CDR archive, music on hold, recording and voicemail ([#194](https://github.com/GlomarGadaffi/pocket-dial/issues/194), [#221](https://github.com/GlomarGadaffi/pocket-dial/issues/221)).
- MixBus conference quality: VAD gating and a PIE sum kernel ([#169](https://github.com/GlomarGadaffi/pocket-dial/issues/169), [#171](https://github.com/GlomarGadaffi/pocket-dial/issues/171)).
- Architecture work: putting the 3CX anchor behind the common far-leg interface ([#381](https://github.com/GlomarGadaffi/pocket-dial/issues/381)) and separating call dispositions from dialog states ([#690](https://github.com/GlomarGadaffi/pocket-dial/issues/690)).

---

## Shipped, for reference

### v1.3.0 (September 2026)

- WPA2 on the SoftAP, opt-in via `ap_secure`. The default remains open so an update cannot strand a deployed fleet.
- Per-IP brute-force lockout with exponential backoff.
- Per-session CSRF token, security headers and a central auth gate on the admin plane.
- Registrar-mode control surface (`GET`/`POST /api/registrar`) and a dashboard panel for extension onboarding.
- `cfgseed` flash-time configuration (Wi-Fi mode, AP security, registrar mode).
- SDP admission gate, relay codec negotiation and the SIPp interop harness.

### Since v1.3.0

- The open registrar is retired. Learn mode is the minimum, and Secure mode challenges both REGISTER and INVITE ([#500](https://github.com/GlomarGadaffi/pocket-dial/issues/500)). Existing configs migrate to Learn.
- Flash-time registrar mode fixed in v1.4.1 ([#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151)).
- Config export/import, multi-vendor auto-config (Yealink, Grandstream, Polycom, Cisco), watchdog and heap monitoring, RFC 5424 syslog and a `/metrics` endpoint, all in v1.5.0 and later.
- Call parking (orbits `700`-`709`), hold and resume, session timers and BLF presence.

### Resolved earlier

| Item | Notes |
|---|---|
| Snapshot buffer ([#48](https://github.com/GlomarGadaffi/pocket-dial/issues/48)) | Decouples HTTP polling from the SIP receiver. Blocking work under the handler mutex is still open ([#986](https://github.com/GlomarGadaffi/pocket-dial/issues/986)) |
| Core task split ([#49](https://github.com/GlomarGadaffi/pocket-dial/issues/49)) | SIP receiver and HTTP server on separate cores |
| Zero-allocation UDP ingestion ([#81](https://github.com/GlomarGadaffi/pocket-dial/issues/81)) | `UdpServer` refactor. The wider "no allocation after init" goal is in v1.8.0 |
| lwIP burst drops ([#78](https://github.com/GlomarGadaffi/pocket-dial/issues/78)) | `CONFIG_LWIP_UDP_RECVMBOX_SIZE=32` in `sdkconfig.defaults`; the constrained profile keeps 6 |
| Multi-host concurrency ([#79](https://github.com/GlomarGadaffi/pocket-dial/issues/79)) | Call pool is global, not per source |
| `strcpy` replaced with `strlcpy` | Done throughout SIP parsing |
| BLF/presence ([#106](https://github.com/GlomarGadaffi/pocket-dial/issues/106)) | RFC 4235 `dialog-info+xml` |
| Admin PIN and session ([#93](https://github.com/GlomarGadaffi/pocket-dial/issues/93)) | Salted, iterated SHA-256 credential and session cookie |
| Dark-by-default admin plane ([#113](https://github.com/GlomarGadaffi/pocket-dial/issues/113)) | Replaced in v1.5.0-beta.1: the listener is always on and the login is the gate |
| SSH sysop terminal | Removed before v1.3.0. HTTP is the only admin surface |
| Zero-touch provisioning ([#35](https://github.com/GlomarGadaffi/pocket-dial/issues/35)) | `GET /config/<mac>.cfg` |
| Live SIP tracer ([#32](https://github.com/GlomarGadaffi/pocket-dial/issues/32)) | `GET /api/trace` |
| PCAP dump ([#33](https://github.com/GlomarGadaffi/pocket-dial/issues/33)) | `GET /api/pcap` |
| REFER source authorization ([#133](https://github.com/GlomarGadaffi/pocket-dial/issues/133)) | Fixed in v1.4.0 |
| Ethernet ARP lookup ([#103](https://github.com/GlomarGadaffi/pocket-dial/issues/103)) | Fixed in v1.4.0 |
| Arduino sketch path removed ([#41](https://github.com/GlomarGadaffi/pocket-dial/issues/41)) | ESP-IDF v6.0+ is the only supported toolchain |
| Mixer guard, Via handling, register-beep retransmits ([#145](https://github.com/GlomarGadaffi/pocket-dial/issues/145), [#146](https://github.com/GlomarGadaffi/pocket-dial/issues/146), [#148](https://github.com/GlomarGadaffi/pocket-dial/issues/148)) | Closed |
| Conference (extension `888`) | Shipped; crash fixed in [#498](https://github.com/GlomarGadaffi/pocket-dial/issues/498) |

