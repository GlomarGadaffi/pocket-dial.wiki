# Changelog

> **The repo's [`CHANGELOG.md`](https://github.com/GlomarGadaffi/pocket-dial/blob/main/CHANGELOG.md) is the authoritative record** and
> wins if it and this page disagree. This page is the operator-facing narrative and is
> maintained by hand, which is how it once fell two releases behind.
>
> The newest stable release is **v1.7.0** (October 28, 2026), which is also the GitHub
> "Latest" release. WPA2 on the access point and the `secure`
> registrar mode are opt-in and off by default, so a release device is only as
> hardened as its configuration — see [Security](Security).

---

## v1.7.0 — October 28, 2026

Stable release, and the GitHub "Latest". 55 PRs since v1.6.0, on one theme: every call
leg is torn down exactly once. The post-merge pass on commit `a9eb4fd7` ran on both
Ethernet boards (LilyGO T-ETH-Elite over serial, Waveshare ESP32-S3-ETH over OTA) and
passed. That pass is the only hardware evidence for this release; everything else was
covered by host tests and the interop suite. The rc.1 and rc.2 pre-releases stay
pre-releases.

**Highlights**
- A call leg is ended once. A de-registering phone's calls (other than a live 911, 933 or PSAP callback) end before the phone is released, a leg 3CX removed is freed locally, and a spliced park or pickup pair ends on its own dialogs.
- A caller's CANCEL gets the PBX's own 200, and a CANCEL after a call forward reaches the forward target.
- A 911 or 933 that a codec check refuses now gets the emergency lane's own refusal (503, the EMERGENCY log line and the E911 notification) instead of a generic 488. A registered handset has a reserved rate-limiter slot and a small separate budget for its 911 and 933 INVITEs.
- An inbound PSAP callback ends one non-emergency call instead of being dropped when the anchor is full, unless every call in the way is an emergency call or no single call makes room, in which case it is still dropped.
- The dashboard is rebuilt as an operator console.
- The SIP trunk is deprecated, and the no-inbound-ports rule is written down.

**Emergency calling (911 and 933)**
- A 911 or 933 refused before the emergency lane (codec refusal) logs the EMERGENCY line, sends the E911 notification and gets the emergency lane's own refusal ([#1113](https://github.com/GlomarGadaffi/pocket-dial/pull/1113)).
- The configured trunk peer gets its own rate-limiter bucket that a full table never refuses, and the in-dialog traffic of a live 911 or 933 skips the limiter ([#1108](https://github.com/GlomarGadaffi/pocket-dial/pull/1108)). A registered handset gets a reserved limiter slot and a small separate budget for 911 and 933 INVITEs ([#1114](https://github.com/GlomarGadaffi/pocket-dial/pull/1114)).
- Unknown-caller 911 and 933 notices are coalesced per source and number. Every refusal is still logged and the held count is announced exactly once ([#1129](https://github.com/GlomarGadaffi/pocket-dial/pull/1129)).
- A 911 or 933 whose INVITE source differs from the registered address of its extension is marked `[CALLER UNVERIFIED ...]` in the notification and the log. This is reporting only: routing, answers and timing are unchanged ([#1138](https://github.com/GlomarGadaffi/pocket-dial/pull/1138)).
- The 911 leg status is read on its own lane in the WebSocket worker, off the shared status lock ([#1088](https://github.com/GlomarGadaffi/pocket-dial/pull/1088)).
- An inbound PSAP callback that finds the anchor full ends one non-emergency anchored call and is routed. It never ends an emergency call, and when the original 911, an earlier callback or no single call is in the way it is still dropped ([#1065](https://github.com/GlomarGadaffi/pocket-dial/pull/1065)). On the deprecated SIP trunk, a PSAP callback whose carrier `c=` address is unusual is taken at that address instead of being refused 488; with no offer, no media port or a malformed address it is still refused 488 ([#1142](https://github.com/GlomarGadaffi/pocket-dial/pull/1142)).
- When every participant-list read fails, a 911 or 933 still gets `503 Emergency Call Not Routable` at the end of the 4 s window, and a bounded background retry drops the orphaned leg when exactly one candidate shows (two or more are left alone). Host tests only ([#1040](https://github.com/GlomarGadaffi/pocket-dial/pull/1040)).
- A stored telephony slot with an emergency `routeDn` is disabled on load, and a settings import reports the refusal ([#1066](https://github.com/GlomarGadaffi/pocket-dial/pull/1066)).
- A missing `tel_sweep` worker is reported on `/api/status` and raises an E911 notification-list alert ([#1137](https://github.com/GlomarGadaffi/pocket-dial/pull/1137)). The `tel_sweep` stack is sized for a fresh TLS connect ([#1119](https://github.com/GlomarGadaffi/pocket-dial/pull/1119)).
- A 911 or 933 with the anchor down or no E911 route is answered `503 Emergency Call Not Routable` with the on-site notification. The trunk is not a supported emergency path (see `docs/DEMARCATION.md` and ADR-002 in the repo's docs).

**Call legs and teardown**
- REGISTER `Expires: 0` ends that client's calls, BYEs the peer and writes the CDR before the client is released ([#1094](https://github.com/GlomarGadaffi/pocket-dial/pull/1094)). A live 911, 933 or PSAP callback is not torn down; the binding is kept with its lease lapsed and pruned after the call. A ringing handset of an inbound anchored call counts as a party to it, so its de-REGISTER cannot release it from under the call ([#1100](https://github.com/GlomarGadaffi/pocket-dial/pull/1100)).
- An anchor call whose leg 3CX removed before the call was bound fails instead of ringing on ([#1096](https://github.com/GlomarGadaffi/pocket-dial/pull/1096)). A removed leg is freed locally with no drop POST ([#1104](https://github.com/GlomarGadaffi/pocket-dial/pull/1104)). A WebSocket Remove that names no slot ends no call ([#1099](https://github.com/GlomarGadaffi/pocket-dial/pull/1099)).
- The PBX answers the caller's CANCEL with its own 200 ([#1064](https://github.com/GlomarGadaffi/pocket-dial/pull/1064)). A CANCEL after a CFU, CFB or CFNA forward reaches the forward target ([#1082](https://github.com/GlomarGadaffi/pocket-dial/pull/1082)). A BYE for an unknown dialog gets 481 and is not relayed ([#1083](https://github.com/GlomarGadaffi/pocket-dial/pull/1083)).
- The ring-expiry reap's 480 carries the To tag of the 180 the caller saw ([#1062](https://github.com/GlomarGadaffi/pocket-dial/pull/1062)).
- An ordinary call matches the 200 OK to the callee's registered address, a ring group to a pending member, and a callee's 200 without SDP gives the caller a 502 ([#1128](https://github.com/GlomarGadaffi/pocket-dial/pull/1128)). A callee 2xx whose From or To line the server BYE could not carry is refused ([#1072](https://github.com/GlomarGadaffi/pocket-dial/pull/1072)).
- A transfer leg's 100 Trying is swallowed, not relayed to the transferee ([#1139](https://github.com/GlomarGadaffi/pocket-dial/pull/1139)). An admin kill or session timer on a park retrieve or pickup ends both sessions on their own dialogs ([#1141](https://github.com/GlomarGadaffi/pocket-dial/pull/1141)).
- A recycled session slot no longer carries the previous call's forward target, cancelled-leg extension, forward INVITE or degraded-report flag ([#1130](https://github.com/GlomarGadaffi/pocket-dial/pull/1130)).
- A caller that sends `Require: timer` gets the timer echoed on every no-grant answer ([#1068](https://github.com/GlomarGadaffi/pocket-dial/pull/1068)), and the 440 tone and call-pickup answers strip `Session-Expires` only for callers that do not require it ([#1034](https://github.com/GlomarGadaffi/pocket-dial/pull/1034)).
- Every voicemail tombstone is honoured, not just the first 20 ([#1063](https://github.com/GlomarGadaffi/pocket-dial/pull/1063)).

**Telephony slots, config and dashboard**
- Enabling or activating a telephony slot needs an explicit acceptance of the limitations, stored with the slot (who, when, which text version). The API refuses it with 409 without one, an import cannot enable an unaccepted slot, and a slot enabled before this keeps working and shows a banner ([#1078](https://github.com/GlomarGadaffi/pocket-dial/pull/1078)). 911 and 933 routing is unchanged.
- A disabled selected telephony slot is no longer reported Active ([#1087](https://github.com/GlomarGadaffi/pocket-dial/pull/1087)). A telephony-config save that sends no `type` keeps the stored provider type ([#1091](https://github.com/GlomarGadaffi/pocket-dial/pull/1091)).
- An Owner, password-encrypted config export restores MAC bindings all or nothing. A plaintext or sysop-level import adopts none ([#1036](https://github.com/GlomarGadaffi/pocket-dial/pull/1036)).
- The dashboard is rebuilt as an ISA-101 operator console, generated from `web/` sources ([#1061](https://github.com/GlomarGadaffi/pocket-dial/pull/1061)).

**Trunk, network and build**
- The SIP trunk is deprecated. No code is removed and a configured trunk does not change. The supported carrier path is the anchor, which is outbound HTTPS only. Nothing is opened or forwarded from the WAN side to the board or the phones; phone RTP stays on the LAN. See Network requirements in `SETUP_GUIDE.md` ([#1135](https://github.com/GlomarGadaffi/pocket-dial/pull/1135)).
- The constrained 4 MB profile drops lwIP IPv6 to keep its app-slot margin ([#1147](https://github.com/GlomarGadaffi/pocket-dial/pull/1147)).

**Security hardening**
- Security hardening in SIP request handling (details in published advisories on the repository's Security tab).

**CI, tools and docs**
- The task stack-depth gate runs in CI ([#1031](https://github.com/GlomarGadaffi/pocket-dial/pull/1031)) on every firmware image: eth, lan8720, wifi, display and the constrained profile ([#1134](https://github.com/GlomarGadaffi/pocket-dial/pull/1134)). It bounds `tel_sweep` with at least 512 B free on every variant; [#1116](https://github.com/GlomarGadaffi/pocket-dial/issues/1116) was closed on that static figure, not on a measured high-water mark.
- Commit hygiene rejects a disallowed attribution address ([#1106](https://github.com/GlomarGadaffi/pocket-dial/pull/1106)). The host suite builds and runs natively on Windows ([#1140](https://github.com/GlomarGadaffi/pocket-dial/pull/1140), [#1143](https://github.com/GlomarGadaffi/pocket-dial/pull/1143)). The interop harness takes an optional `BARESIP_MODULES` directory ([#1084](https://github.com/GlomarGadaffi/pocket-dial/pull/1084)).
- `docs/DEMARCATION.md` for E911 and anchor deployment ([#1080](https://github.com/GlomarGadaffi/pocket-dial/pull/1080)), the ADR-002 fallback-routing claim corrected ([#1085](https://github.com/GlomarGadaffi/pocket-dial/pull/1085)), design records for the pending-makeCall window, sibling lock holds on the 911 path and the `endHandle` routing audit ([#1069](https://github.com/GlomarGadaffi/pocket-dial/pull/1069), [#1071](https://github.com/GlomarGadaffi/pocket-dial/pull/1071), [#1077](https://github.com/GlomarGadaffi/pocket-dial/pull/1077)), an Origins section crediting BarGabriel/SipServer ([#1081](https://github.com/GlomarGadaffi/pocket-dial/pull/1081)), and refreshed site, README and flasher docs ([#1067](https://github.com/GlomarGadaffi/pocket-dial/pull/1067), [#1105](https://github.com/GlomarGadaffi/pocket-dial/pull/1105), [#1109](https://github.com/GlomarGadaffi/pocket-dial/pull/1109), [#1152](https://github.com/GlomarGadaffi/pocket-dial/pull/1152)).

**Fixed since the v1.6.0 known gaps**
- An inbound PSAP callback via the anchor that finds the media bridge busy now ends one non-emergency call and is routed; it is still dropped when only emergency calls are in the way ([#967](https://github.com/GlomarGadaffi/pocket-dial/issues/967), [#1065](https://github.com/GlomarGadaffi/pocket-dial/pull/1065)).
- A `Require: timer` caller no longer hangs up on the 440 and call-pickup answers or the other no-grant answers ([#1042](https://github.com/GlomarGadaffi/pocket-dial/issues/1042), [#739](https://github.com/GlomarGadaffi/pocket-dial/issues/739), [#1068](https://github.com/GlomarGadaffi/pocket-dial/pull/1068), [#1034](https://github.com/GlomarGadaffi/pocket-dial/pull/1034)).
- The PBX answers a caller's CANCEL with its own 200 ([#1057](https://github.com/GlomarGadaffi/pocket-dial/issues/1057), [#1064](https://github.com/GlomarGadaffi/pocket-dial/pull/1064)).
- A stored emergency `routeDn` no longer loads at boot ([#1060](https://github.com/GlomarGadaffi/pocket-dial/issues/1060), [#1066](https://github.com/GlomarGadaffi/pocket-dial/pull/1066)). The voicemail tombstone cap no longer lights phantom messages ([#1043](https://github.com/GlomarGadaffi/pocket-dial/issues/1043), [#1063](https://github.com/GlomarGadaffi/pocket-dial/pull/1063)).

**Known limitations**
- Ring groups are not a DID target on the anchor: a DID mapped to a ring-group number rings every registered handset instead of the group, and a PSAP callback on that DID does the same. Map callback DIDs to a single extension.
- The SIP trunk is deprecated and experimental, and is not a supported way to reach a PSAP. No SIP trunk carries 911 or 933. On the trunk, a PSAP callback whose codec negotiation fails is still refused 488 ([#1146](https://github.com/GlomarGadaffi/pocket-dial/issues/1146), closed not planned; [#873](https://github.com/GlomarGadaffi/pocket-dial/issues/873)).
- A far-side or loopback-only board has no 911 route: 911 and 933 get `503 Emergency Call Not Routable` and the Kari's Law notification ([#1046](https://github.com/GlomarGadaffi/pocket-dial/issues/1046)).
- The config export does not carry a telephony slot's client secret (on purpose: two boards with one secret fight for the control WebSocket), and the constrained 4 MB image does not export or import the trunk, SMTP, E911, admin_ext or MAC-binding sections ([#483](https://github.com/GlomarGadaffi/pocket-dial/issues/483)).
- An inbound PSAP callback on the anchor can wait behind another call's status GET for its caller-ID lookup, and the emergency no-slot drop holds the control lock across its POST ([#949](https://github.com/GlomarGadaffi/pocket-dial/issues/949) items 2 and 3, planned for v1.8.0).
- If 3CX ends a call by removing only a far leg whose id was never recorded, the call stays up until the phone hangs up; no recovery path covers it ([#1101](https://github.com/GlomarGadaffi/pocket-dial/issues/1101)).
- `http_conn` has 128 B of stack headroom on `GET /api/config/export` ([#1044](https://github.com/GlomarGadaffi/pocket-dial/issues/1044)). A TASK_WDT was seen under an OTA upload with orphaned 888 legs ([#1016](https://github.com/GlomarGadaffi/pocket-dial/issues/1016)). The heap audit lists 85 high-severity allocation sites on call paths ([#1048](https://github.com/GlomarGadaffi/pocket-dial/issues/1048)).
- Hardware evidence is two boards: LilyGO T-ETH-Elite and Waveshare ESP32-S3-ETH. There is no Waveshare release image; build it from source with `PD_ETH_BOARD=waveshare`.

**Upgrade note.** On firmware older than [#1094](https://github.com/GlomarGadaffi/pocket-dial/pull/1094), a handset that leaves without hanging
up can leave a call stuck open, and the OTA guard counts it as live and refuses the
upload. The uploader then sees "connection reset by peer" instead of a 409. Reboot the
board first so its call count is 0, then flash.

**Planned.** A pre-lwIP ingress filter, count-only first, with nothing armed, is planned for v1.8.0 ([#1145](https://github.com/GlomarGadaffi/pocket-dial/issues/1145)). It is not part of this release.

---

## v1.7.0-rc.2 — October 22, 2026 (pre-release)

Release candidate. Four fixes on top of rc.1.

**Fixed**
- A client that de-registers without hanging up has its calls ended before it is released ([#1094](https://github.com/GlomarGadaffi/pocket-dial/pull/1094)).
- A WebSocket Remove that names no slot no longer ends the only active call ([#1097](https://github.com/GlomarGadaffi/pocket-dial/issues/1097)).
- An inbound anchored call counts its ringing handsets as its parties ([#1100](https://github.com/GlomarGadaffi/pocket-dial/pull/1100)).
- The anchor drops an orphaned leg when every participant-list read fails ([#1040](https://github.com/GlomarGadaffi/pocket-dial/pull/1040)).

**Upgrade note.** On firmware older than #1094, a handset that leaves without hanging
up can leave a call stuck open, and the OTA guard counts it as live and refuses the
upload. The uploader then sees "connection reset by peer" instead of a 409. Reboot the
board first so its call count is 0, then flash.

---

## v1.7.0-rc.1 — October 21, 2026 (pre-release)

Release candidate. Summarised from the GitHub release notes.

**Added**
- The dashboard is rebuilt as an ISA-101 operator console, generated from `web/` sources ([#1061](https://github.com/GlomarGadaffi/pocket-dial/pull/1061)).
- A demarcation and responsibility document for emergency calling and anchor deployment ([#1080](https://github.com/GlomarGadaffi/pocket-dial/pull/1080)).

**Changed**
- A telephony slot needs explicit acceptance before it can be enabled or activated ([#1078](https://github.com/GlomarGadaffi/pocket-dial/pull/1078)).
- A stored telephony slot whose routeDn is an emergency number is disabled on load, and a config import reports its refusals ([#1066](https://github.com/GlomarGadaffi/pocket-dial/pull/1066)).
- A disabled selected telephony slot is no longer shown as Active ([#1087](https://github.com/GlomarGadaffi/pocket-dial/pull/1087)).
- A backup restores MAC bindings from the encrypted export, all or nothing ([#1036](https://github.com/GlomarGadaffi/pocket-dial/pull/1036)).

**Fixed**
- Session-Expires is stripped from 440 and call-pickup answers ([#1034](https://github.com/GlomarGadaffi/pocket-dial/pull/1034)).
- A caller that requires session timers gets the timer echoed on every no-grant answer ([#1068](https://github.com/GlomarGadaffi/pocket-dial/pull/1068)).
- A caller's CANCEL is answered with the PBX's own 200 ([#1064](https://github.com/GlomarGadaffi/pocket-dial/pull/1064)).
- A CANCEL after a CFU, CFB or CFNA forward is relayed to the forward target ([#1082](https://github.com/GlomarGadaffi/pocket-dial/pull/1082)).
- A BYE for an unknown dialog is answered 481 instead of relayed ([#1083](https://github.com/GlomarGadaffi/pocket-dial/pull/1083)).
- The ring-expiry 480 carries a To tag ([#1062](https://github.com/GlomarGadaffi/pocket-dial/pull/1062)).
- Voicemail tombstones are honoured beyond the first 20 ([#1063](https://github.com/GlomarGadaffi/pocket-dial/pull/1063)).
- A callee 2xx whose From or To line cannot carry a BYE is refused ([#1072](https://github.com/GlomarGadaffi/pocket-dial/pull/1072)).
- An inbound PSAP callback pre-empts one non-emergency call ([#1065](https://github.com/GlomarGadaffi/pocket-dial/pull/1065)).
- A 911's leg status is read on the sos lane in the WebSocket worker ([#1088](https://github.com/GlomarGadaffi/pocket-dial/pull/1088)).

---

## v1.6.0 — October 20, 2026

114 pull requests since v1.5.1. Hardware evidence is stated per item in the repo
`CHANGELOG.md`; anything not marked as benched there was covered by host tests and the
interop suite only. Sections below are in the CHANGELOG's own order.

**Emergency (911 and 933)**
- A 911 or 933 is never placed over a SIP trunk ([#956](https://github.com/GlomarGadaffi/pocket-dial/pull/956)).
- A 911 whose anchor leg never comes up is refused and reported NOT ROUTED ([#878](https://github.com/GlomarGadaffi/pocket-dial/pull/878)).
- The header gate yields to every emergency route: trunk-dialog Call-IDs, PSAP callbacks and rule-produced 911s ([#877](https://github.com/GlomarGadaffi/pocket-dial/pull/877)).
- A trunk 911 that drew any provisional is never timed out, and a carrier final after the 2xx never tears down a live trunk call (#894, #895).
- `setSlot` and the telephony test dial refuse an emergency `routeDn`, so a test dial can no longer place a 911 through the anchor (#1047).

**Call legs**
- Plain direct calls and forwarded CFU, CFB and CFNA legs are bounded by the ring time and CANCEL the callee (#1022, #1025). Each extension has a no-answer timeout, default 20 s (#1010).
- A 440 tone call ends after 600 s (#1038). An 888 conference leg whose phone stopped sending RTP is ended (#1014).
- A session in Cancel state whose callee never answers the forwarded CANCEL is ended after 32 s, and the caller gets its 487 (#1049).
- PBX-built 480s carry a To tag (#1028).
- Splice failures re-ACK a retransmitted 200 and BYE the refusing leg (#927, #928). Pickup absorbs the caller and picker ACKs on bridged sessions (#916).

**Memory, stack and HTTP**
- HTTP allows 3 concurrent connections, 2 per source, and the 4th gets 503 (#981). The per-connection read buffer comes from PSRAM (#974).
- NVS writes for device adoption, DID mappings, config import and the telephony config move off the SIP thread's lock, and one `flash_writer` task owns the CDR ring and the NVS writer (#990, #995, #1012, #1015).
- A firmware upload is refused with HTTP 409 while a call is live (#1037), and a coredump erase is refused the same way (#1045).
- Factory reset: no CDR line or voicemail reaches the SD card after the wipe (#855).
- Ethernet: `CONFIG_ETH_TRANSMIT_MUTEX` is on and a failed L2 transmit is retried once (#1002, #1001).

**SIP**
- `Supported: timer` is advertised (#914). 100rel and PRACK are honoured on the 777 echo (#953), and an optional 100rel takeover on a forwarded extension call is available, default off (#960).
- The URI of a name-addr with a stray quote is parsed correctly (#857).

**Registrar, devices and features**
- Learn mode: a locked phone's REGISTER after a reboot is no longer refused for an expired ARP entry (#867). `GET /api/registrar` and the dashboard show locked and shared state per Learn device (#887).
- Mailbox counts are seeded from the SD card at boot (#1039).
- Host-only: an IVR digit-menu state machine (#944). Conference VAD gating, default off (#957).

**Trunk and build**
- The inbound carrier path exists and is **experimental**: carrier calls can be answered, forked to their DID's extension and torn down in both directions (#847, #848, #849, #850).
- The trunk is compiled out when disabled (#922). The constrained build is anchor-only, and `SIP_OUTSIDE_LINE=trunk` is refused at configure time (#933).
- The MSVC build of `RequestsHandler.cpp` is fixed (#875). Telephony worker calls run on a boot-created worker pool (#863).

**Release evidence.** Host suite on the release candidate: 2784 passed, 0 failed. The
CHANGELOG records a bench on two boards (LilyGO T-ETH-Elite and Waveshare ESP32-S3-ETH)
and a 4 h 1 min soak on the first with no failures and no reboot. There is no Waveshare
release image; build it from source with `PD_ETH_BOARD=waveshare`.

**Known gaps at release** (full list in the repo `CHANGELOG.md`)
- An inbound PSAP callback via the anchor can be dropped while the media bridge is busy (#967). Accepted for this release and addressed in v1.7.0 work; do not rely on this unit as the only callback path.
- A far-side or loopback-only board has no 911 route: 911 and 933 get `503 Emergency Call Not Routable` and the Kari's Law notification (#1046).
- A telephony slot saved by an older build with an emergency `routeDn` still loads at boot in v1.6.0.
- Several of the gaps listed in the v1.6.0 CHANGELOG (session-timer handling for callers that send `Require: timer`, the caller's CANCEL answer) are fixed in the v1.7.0 release candidates above.

---

## v1.5.1 — October 3, 2026

Two firmware changes on top of v1.5.0, from the v1.5.0 release reviews. None is claimed
bench-verified one by one.

**Changed**
- Release soak tooling: an explicit `--expect-registrations` wins, and `run_soak.sh` can run over the rig ssh wrapper (#842, #843).

**Fixed**
- A pooled SIP message keeps at most 64 header lines and 8 KB of line buffer (4 KB on the constrained build). The cut applies only to datagrams off the socket, so PBX-built messages and retransmits are never truncated (#844, #838).
- Learn mode locks an extension only on a sighting at least 30 s after the device's first one. Rows loaded from flash behave as before (#840).

**Release smoke.** 1 h of the `rc1` load profile on the Waveshare test rig: soak and load verdicts both PASS, no reboot, no coredump.

**Found after release (#864):** after a reboot, a phone whose extension is Learn-locked and whose ARP entry had aged out got `503 Retry-After: 5` on every REGISTER. Fixed in v1.6.0 (#867).

---

## v1.5.0 — October 2, 2026

The same commit as v1.5.0-rc.1: no code changed between the release candidate and this
release. Its changes are those of v1.5.0-rc.1 below.

**Release soak.** 4.6 h on the test rig: soak and load verdicts both PASS. 167 echo
calls, 54 extension-to-extension calls, 18 conferences, 14 park/MoH retrievals and 1096
REGISTERs, none failed. 0 reboots, no coredump, 0 HTTP 503s, and the rig returned to
exactly the expected registrations after the last call.

---

## v1.5.0-rc.1 — October 2, 2026 (pre-release)

One line per change merged to `main` after beta.2, from its squash title. The repo
`CHANGELOG.md` lists several dozen more. None of this is claimed bench-verified there.

**Added**
- RFC 4733 DTMF receive, so feature codes work from a stock phone (#233).
- Per-extension voicemail, deposit and retrieval (#261, #246), and message-waiting indication, RFC 3842 (#757).
- Kari's Law: on-site notification when 911 is dialed (#166).
- Config export/import with owner and sysop roles (#227).
- SD card CDR archive (#223).
- Grandstream, Polycom and Cisco provisioning routes wired into `HttpServer` (#313, #234).
- 422 Session Interval Too Small with Min-SE on a short Session-Expires (#591).
- lwIP IPv4 reassembly is enabled, so SIP over UDP larger than 1,472 B is no longer silently dropped (#509).

**Changed**
- 911 and 933 are resolved before the dial plan; no route answers 503, not 404 (#166, #240).
- Reboot and factory reset are refused while a 911 or 933 is live (#655).
- Security hardening in SIP request authorization.

**Fixed**
- E.164 normalization: a DID matches however it is written (#165).
- Blind-transfer swap and attended-splice re-INVITEs use a real CSeq, not 100 (#291, #308).
- A de-REGISTER is answered 200 at its source, not 404 (#527).
- A CANCEL mid-ring answers the anchored INVITE 487 (#556).
- A re-INVITE for a dead dialog gets 481, not a new anchored call (#611).
- A relayed call whose RTP stops with no BYE is ended (#612).
- A handset hangup on an inbound anchored call ends it at once (#831).
- A recycled pooled session clears its voicemail state (#353).

---

## v1.5.0-beta.2 — September 14, 2026 (pre-release)

Twelve pull requests landed in one evening on top of beta.1, proved on the host suite
and, per the CHANGELOG, not on the bench board.

**Added**
- The complete RFC 3261 §17 transaction layer, so every PBX-originated BYE, CANCEL and NOTIFY is retransmitted; capability headers are advertised beyond OPTIONS replies (#226).
- RFC 4733 DTMF receive (#233).
- Multi-vendor provisioning renderers: Grandstream, Polycom, Cisco (#224).
- Config export/import with owner and sysop roles (#227).
- SD card CDR archive, stage 1 (#223).
- Outbound email, phase 1: a generic SMTP client (#230).

**Fixed**
- `/api/kill` (`forceDisconnect()`) now BYEs both legs (#231).
- REGISTER for a reserved, emergency or PSTN-shaped identity is refused (#220).
- A task watchdog on the SIP task, and heap and stack telemetry on `/api/status` (#225).

---

## v1.5.0-beta.1 — September 14, 2026 (pre-release)

A deliberate beta: nine changes in one session, proved on the bench board with a real
handset and synthetic SIP endpoints.

**Added**
- Music on hold end to end: upload, preview to an extension, and hold music for parked callers (#205, #206).
- Service-extension table for the names the engine owns (#212).
- NVS schema version stamped at boot (#210).
- RFC 5424 syslog wired up (#209).
- SIP digest authentication, client side: a REGISTER user agent (#214).
- The T-ETH-Elite microSD card is mounted (#195).
- Admin login is a username and password, with a forced setup on first use.
- Telephony onboarding UI and DID routing (#165).

**Changed**
- Dashboard patch-bay redesign (#165), and the dial plan, groups, call log and trace open as toolbar modals (#187).
- The dashboard stays reachable once provisioned.
- The Waveshare W5500 pin map is corrected (#155).

**Fixed**
- Blind transfer moves the transferee, not the transferor (#197, #211).
- Factory reset reports success and wipes the call-history ring (#193).
- A transfer whose target does not resolve no longer destroys the call (#204).
- Security hardening in the HTTP admin plane: request-handling and access-control fixes, described in the repo `CHANGELOG.md`. If you run a board on a network you do not fully control, this beta is not optional.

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

**Known issues** at this release: [#146](https://github.com/GlomarGadaffi/pocket-dial/issues/146) and
[#148](https://github.com/GlomarGadaffi/pocket-dial/issues/148), both since closed (see the v1.4.0 table).

---

## v1.4.0 — September 6, 2026

Small, but two of its changes alter what the firmware does rather than how it is built,
which is why it is a minor bump and not a patch.

- **Call transfer requests are now checked against the call.** Both the plain and the `Replaces` paths now check the
  request's source against the dialog's own legs and answer **403 Forbidden** otherwise
  ([#133](https://github.com/GlomarGadaffi/pocket-dial/issues/133)). This is security hardening in SIP request authorization.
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

**Known issues in this release.** All three were confirmed and open at release. Status today:

| | |
|---|---|
| [#146](https://github.com/GlomarGadaffi/pocket-dial/issues/146) — **closed since** | `Via` `received=` was stamped with the server's own IP instead of the sender's, contrary to RFC 3261 §18.2.1. It misdirected responses to a sender behind NAT. |
| [#148](https://github.com/GlomarGadaffi/pocket-dial/issues/148) — **closed since** | The register-beep INVITE retransmitted for far longer than intended and continued past its own CANCEL. Confirmed fixed in the v1.5.0-beta.1 CHANGELOG entry. |
| [#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151) — **fixed in v1.4.1** | The `cfgseed` `regMode` field was written to NVS namespace `storage` while the registrar reads `pbxcfg`, so flash-time registrar mode never worked on v1.3.0 or v1.4.0. A headless `eth`/`wifi` board could not be moved off `open` before first boot. |

---

## v1.3.0 — September 4, 2026 — merged to `main` as `e631fc2`, September 3

Web-plane and link-layer hardening. Every control below defaults to **off**.

**SoftAP WPA2 (opt-in, default off)**
- `WIFI_AUTH_WPA2_PSK` on the standalone access point, behind the NVS flag `ap_secure`. **Defaults to off** so a firmware update cannot strand a deployed fleet — turning it on forces every associated phone to be re-paired, which is an operator decision, not an update's.
- Per-device passphrase generated from `esp_random()`: 20 characters over an alphabet with no ambiguous glyphs (no `0`/`O`, `1`/`I`/`L`, `U`), so it survives being read off a small screen. Surfaced on the LVGL display, over serial, in the dashboard, and settable at flash time.
- New `GET`/`POST /api/ap-security` (session-gated; the `GET` returns the passphrase in clear because on a headless build there is no other way to read it). The radio is deliberately not restarted on save — that would lose the response and tear down live calls.
- The captive-portal onboarding AP is now also covered by the per-device passphrase instead of a fixed one.

**Web request hardening**
- **Per-session CSRF token.** 128 bits, minted with the session, rendered into the dashboard document and returned from login as `"csrf"`, never set as a cookie. Every mutating request must echo it in an `X-CSRF` header.
- **Security response headers** on every response: CSP, `X-Frame-Options: DENY`, `nosniff`, `no-store`, `Referrer-Policy: same-origin`. Deliberately **no HSTS** — the dashboard is plain HTTP on a LAN appliance and pinning it would make the device permanently unreachable over `http://`.
- **The auth gate was centralised** into `HttpServer::requireAdmin()`, and the same-origin and session checks now apply uniformly, including to the capture and trace endpoints (`/api/pcap`, `/api/trace`, `/api/diagnostics/pcap`).

**Brute-force lockout fixed**
- The PIN lockout now survives its own cooldown and each lockout doubles, capped at 16 minutes; only a correct PIN clears it.
- Failures are now counted **per client address** (8 LRU buckets), so one guesser cannot lock out the legitimate admin. An **aggregate backstop** counter (20 consecutive failures, same doubling) runs across all clients.

**Registrar mode is settable**
- The registrar mode is now settable from the dashboard, the API and a flash-time seed.
- New `GET /api/registrar` — `{attached, mode, devices:[{mac, extension, state, online}]}`. `attached:false` is a normal transient state on a device whose SIP engine is not bound yet, reported honestly rather than guessing a mode.
- New `POST /api/registrar` — `mode=open|learn|secure`. Switching to `secure` with **no** extension yet secured returns `409` unless `confirm=LOCKOUT`, because that transition rejects every phone at once and leaves the operator no working handset. Mirrors `/api/factory-reset`'s `confirm=ERASE`.
- New `POST /api/registrar/device` — `action=secure|forget`, `target=<12-hex MAC or extension>`; `404` when nothing matches.
- New dashboard panel, *Extension Registration & Onboarding*: mode selector plus the adopted roster with per-device Secure / Forget.
- All three are same-origin + session gated, with `X-CSRF` on the two mutating ones.
- **Closable, not closed:** the shipped default is still `open`, so this protects deployments that actually switch. The MAC lock is defence in depth alongside digest auth, not a substitute for it.

**Flash-time configuration**
- New `cfgseed` partition and a corresponding opt-in panel in the browser flasher, for configuring Wi-Fi mode, AP security, and registrar mode at install time. Off by default, with a *Leave as is* position on every control, so reflashing a configured board never clobbers its passphrase.
- The `regMode` field (byte 13, flag bit 5) is the **only** way to set the registrar mode on a headless board before first boot. It did not actually work until **v1.4.1** — see [#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151); on v1.3.0 and v1.4.0 the value landed in the wrong NVS namespace and the registrar never read it. `kSeedVersion` was deliberately **not** bumped: every reader ignores flags it does not recognise, so old firmware skips the field and applies the rest while new firmware leaves `reg_mode` alone when the bit is clear. Bumping the version would instead have made older firmware reject the whole record.

**SIP plane, in the same fast-forward**
- **SDP admission gate** — every SDP body structurally checked once, before any decoder runs and before it can be relayed, against flat allocation-free limits, with the RFC 5939 / 6871 / 7104 capability-negotiation attributes refused outright.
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
| Dark-by-default HTTP admin plane | The listen socket is not bound on a provisioned device except inside a bounded window opened by a DTMF star-code, provisioning grace, or an authenticated keep-alive. (v1.5.0-beta.1 later changed this: the dashboard stays reachable once provisioned.) |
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

Bundled three things: landed a SIP-protocol feature backport that had been prepared in May but never merged; relicensed MIT → Apache 2.0 (original MIT notice preserved in `LICENSE-MIT`, not erased); and ported a vendor-agnostic media-anchor architecture.

**Now shipped (was the unmerged backport, landed in this PR):**
- Call parking (orbits `700`-`709`), paging zones (`980`-`989`), BLF/presence (`SUBSCRIBE`/`NOTIFY`), RFC 4028 session timers, RFC 3311 `UPDATE`, RFC 3261 §17 retransmit layer.

**New, opt-in:**
- `AnchorClient`/`MediaBridge`/`TelephonyProvider` — bridge a call to an external audio system; ships with only a `Loopback` reference, no vendor connector in that PR. (A telephony anchor was wired into call routing in v1.5.0-beta.1.)
- `MixBus` — N-way conference audio mixer, tested standalone. *Since wired into `MediaBridge` and dialable as extension `888` (#75/#124) — see the v1.3.0 section above.*
- See [Architecture](Architecture#anchored-media) for what this does and doesn't do.

---

## v1.3.0-pre-alpha — June 23, 2026 (pre-release)

Built from the `sip-backport` branch for the LilyGO T-ETH-Elite (W5500 Ethernet). Most of
this reached `main` in PR #92 above.

**Added**
- RFC 3261 §17 transaction layer: Timer A retransmit and Timer B timeout for outgoing INVITEs.
- RFC 4028 session timers, with a server-originated BYE on expiry.
- RFC 3311 mid-dialog UPDATE relay, and RFC 3261 §12.2 hold/resume re-INVITE with CDR talk time preserved across hold.
- Call parking (orbits 700-709); paging zones (980-989); BLF/presence (RFC 6665 SUBSCRIBE/NOTIFY).
- An `AnchorClient` interface with a `LoopbackAnchorClient` reference.
- A `PlayoutBuffer` adaptive jitter buffer.
- Security hardening in SIP request authorization.

**Fixed**
- Blind-transfer leg orphaning and RtpSender teardown races.
- A thread-spawn failure in the HTTP accept loop no longer reboots the device.
- The `udp_receiver` and `rtp_media` task stacks are enlarged (stack-overflow crash loop).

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

## v1.1.0 — May 29, 2026

A tag only: there is no GitHub release for it. Summarised from the commits between
v1.0.0 and v1.1.0.

**Added**
- Native mDNS responder and active OPTIONS keepalive pings to prune offline clients.

**Changed**
- SHA-256 installer verification checks removed to simplify setup.

**Fixed**
- LF line endings enforced on `.sh` files (a shebang crash on Linux, #39).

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
