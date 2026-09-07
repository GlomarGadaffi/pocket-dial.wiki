# Security

> **Status of this page:** describes `main` as of **2026-09-06**, which is also **v1.4.0**.
> Everything below is in the published releases — the security stack shipped in v1.3.0, so
> there is no longer a rebuild-to-get-it gap, and an earlier version of this page saying
> otherwise is obsolete.
>
> What has not changed is the part that actually decides your posture: **these controls are
> opt-in and off by default.** Flashing a release gives you none of WPA2, an admin PIN, a
> `secure` registrar, or a dark HTTP plane — configuring the device does. A board nobody
> configured has an open access point, an `open` registrar, plain HTTP and unsigned OTA,
> whether its firmware came from a release or from source. Read this page as the list of
> what to turn on.

The repo's `docs/THREAT_MODEL.md` is the maintained, STRIDE-structured source of truth and
wins if this page and it disagree. This page is the operator-facing summary.

---

## The Layered Model

Pocket-Dial is an appliance on a local link. There is no single control doing the work —
five layers stack, and each one assumes the ones under it can fail.

| # | Layer | What it does | Default |
|---|---|---|---|
| 1 | **Link — WPA2 on the SoftAP** | Encrypts the whole RF link: dashboard HTTP, SIP signaling **and** RTP audio. Gates association. | **Off** — opt-in, see below |
| 2 | **Transport — dark-by-default HTTP** | On a provisioned device the HTTP listen socket is **not bound at all** except inside a bounded window | On, once a PIN exists |
| 3 | **Identity — admin PIN + server-side session** | `pd_session` cookie (HttpOnly, `SameSite=Strict`), salted+iterated SHA-256 credential, lockout | On, once a PIN is set |
| 4 | **Request — same-origin + per-session CSRF token** | `Origin` vs `Host`, plus an `X-CSRF` header checked centrally on every mutating request | On, once provisioned |
| 5 | **Response — security headers** | CSP, `X-Frame-Options`, `nosniff`, `no-store`, `Referrer-Policy` on every response | Always |

Separately on the SIP plane: **digest authentication** with a runtime registrar mode
(`open` / `learn` / `secure`) and an **SDP admission gate**. See
[The SIP Plane](#the-sip-plane) below.

---

## Default Security Posture

| Component | Default | Risk if left at default |
|---|---|---|
| Wi-Fi SoftAP | **Open** (no passphrase). WPA2 available but opt-in | Anyone in radio range joins and can sniff call audio, SIP signaling, and the admin session cookie |
| SIP registrar | **`Open` mode** — accepts any `REGISTER` without a credential. `learn` and `secure` are implemented and now selectable | Any endpoint on the link can register as any extension, and can tear down calls with a spoofed `BYE` |
| HTTP admin dashboard | **PIN + session, dark by default once provisioned.** Unprovisioned it is open, by design | A device that is never given a PIN stays open forever — see [The First-Run Window](#the-first-run-window) |
| OTA images | **Unsigned**, admin-gated | An admin-session compromise is a persistent firmware compromise |
| Flash / NVS | **Not encrypted**, no Secure Boot | Physical possession yields the Wi-Fi password, admin hash, and per-extension digest secrets |

**Appropriate for:** isolated demo networks, classrooms, maker spaces, a wired VLAN you
control.

**NOT appropriate for:** networks with untrusted users, deployments where call
confidentiality matters, or anything reachable from a public Wi-Fi or the internet.

---

## Turning On SoftAP WPA2

**This is the single highest-leverage change available on the device.** The threat model names it as the top hardening in the whole project, ahead of every
app-layer control, because it is the only one change that closes the dashboard, SIP, and
RTP confidentiality gaps at once and stops "anyone in range is a peer" from being the
baseline.

**It defaults to off, deliberately.** Turning WPA2 on forces every already-associated
phone to be re-paired, so a firmware update must not do it to a live fleet. It is an
explicit operator action.

### How to turn it on

| Route | How |
|---|---|
| Dashboard | *Admin / Security & Firmware* → *Wi-Fi Access Point Security*. Tick and save. |
| At flash time | The [browser flasher](https://glomargadaffi.github.io/pocket-dial/flasher/) writes the setting and passphrase into the `cfgseed` partition — the practical route for the headless `esp32s3-eth` / `esp32s3-wifi` builds |
| API | `POST /api/ap-security` — see [API Reference](API-Reference#post-apiap-security) |

The change takes effect at the **next access-point bringup**. The radio is deliberately
not restarted on save: dropping the AP would lose the response carrying the passphrase,
and would tear down any live calls with it.

### Where to find the passphrase

The device generates its own, per unit. There is **no factory default and nothing baked
into the firmware image** — 20 characters from a 30-symbol unambiguous alphabet (no
`0`/`O`, no `1`/`I`/`L`, no `U`), about 100 bits, chosen so it survives being read off a
small screen and retyped into a desk phone.

| Build | Where it appears |
|---|---|
| `display` | On the LVGL screen during captive-portal onboarding |
| `wifi` / `eth` (headless) | Logged over serial at boot (`idf.py monitor`) |
| Any | The dashboard panel above, once logged in as admin |
| Any | The browser flasher, if you set it at flash time |

You can rotate it from the same panel. **Write the new one down before restarting the
access point** — rotating drops every associated phone.

> **This replaced a real bug.** The captive-portal onboarding AP was already WPA2, but
> used a hardcoded `"12345678"` PSK identical on every unit and published in a public
> repo. Anyone who captured the four-way handshake could derive the key, which made that
> encryption decorative.

> **Trade-off, stated plainly:** WPA2-PSK is still vulnerable to offline handshake
> cracking against a weak passphrase, and the passphrase has to be distributed to every
> legitimate client. The generated one is strong; a hand-chosen short one is not.

---

## Why HTTPS Is Not the Answer

This comes up every time, so the project answered it in writing
(`docs/THREAT_MODEL.md` §6) and the answer is **no, not as the primary control** — not
"TLS is coming later." Self-signed HTTPS on the dashboard is a documented *optional
add-on on top of WPA2*, for deployments that specifically mandate app-layer transport
security, and nothing more.

**Four reasons self-signed HTTPS is a bad primary control here:**

| # | Problem |
|---|---|
| 1 | **The browser-trust UX is actively harmful.** No public CA will issue for `192.168.4.1` or `pocketdial.local`, so every visit throws a full-page certificate warning. On an appliance, users get trained to click through warnings — which erodes the very signal TLS exists to provide. |
| 2 | **Constrained-MCU cost.** TLS handshakes and the record layer cost real RAM and CPU on an ESP32 whose HTTP path already runs on a small per-connection thread stack. Concurrent sessions pressure the heap. |
| 3 | **Certificate provisioning has no clean story.** A self-signed cert must be generated and rotated per device — or a single key is baked into firmware, which is worse, because one compromise breaks every unit. There is no good trust-on-first-use path for a headless box. |
| 4 | **It only protects the dashboard.** HTTPS does nothing for SIP or RTP. The call-audio and signaling eavesdropping gaps stay wide open. |

**WPA2 is the better lever** because it encrypts the entire link — dashboard, signaling,
and media — in one change; it gates association rather than just protecting one service;
it needs no per-device certificates and produces no browser warning; and the passphrase
can be shown on-screen or printed on a label.

Relatedly, the dashboard sends **no `Strict-Transport-Security` header**, on purpose. The
device is plain HTTP on a LAN; pinning HSTS would make it permanently unreachable over
`http://` with no way for a user to override.

---

## The First-Run Window

A factory-fresh device has **no admin PIN**, and while unprovisioned the mutating
endpoints keep their pre-auth behaviour: same-origin check only, no session, no CSRF
token. This is deliberate — captive-portal onboarding has to be able to claim a device
that has no credential yet, and demanding a token from a device with no session would
make it unclaimable.

The `401` gate engages the instant a PIN is set via `POST /api/admin/set-pin`.

> **Operational guidance: set the admin PIN as the first onboarding step.** Until you do,
> the device is exactly as open as the old "no authentication" dashboard was.

## Dark-by-Default HTTP

Once a PIN exists, the HTTP listen socket is **closed** — not merely gated. An attacker
who has not compromised a registered handset cannot even reach `/api/admin/login` to
begin guessing the PIN; the connection is refused at the socket.

It opens only for a bounded TTL (default **10 minutes**, NVS-configurable) after one of:

| Trigger | Detail |
|---|---|
| **DTMF star-code** | The admin extension (default `1001`), while registered, dials `*4887`. The SIP INFO's source IP must match the registration's bound IP. |
| **Provisioning grace** | A successful `POST /api/admin/set-pin` grants the same window, so onboarding is not self-defeating |
| **Keep-alive** | An authenticated `POST /api/admin/keepalive` extends the window by a flat 1 hour, so long configuration sessions are not cut off |

Opening the transport **does not bypass** PIN/session auth — the layers above still apply
once a connection is accepted. An unprovisioned device listens unconditionally.

This shrinks PIN-brute-force and session-theft exposure from "always" to "minutes, behind
a second factor." It does **not** add TLS: during an open window a same-link attacker can
sniff the admin session exactly as before. It changes *when*, not *whether*.

> **SSH is gone.** The `SshServer` / `Tui` sysop terminal and its wolfSSH transport were
> **deleted**, not hardened — it was a second admin surface with no comparable auth
> discipline, listening on port 22 whenever the display transport was built. HTTP is now
> the only admin surface. Ring groups, call-forward, and DND are configured from the web
> dashboard instead. (The TUI design docs under `docs/design/` are historical.)

## Brute-Force Protection

`verifyPin` counts consecutive failures; after **5** it engages a **60 s** lockout during
which even a correct PIN is refused (`429`).

The counter **used to be zeroed the moment the lockout engaged**, which handed an attacker
a fresh window of 5 every cooldown — a steady ~5 guesses/minute indefinitely, walking a
4-digit PIN in about a day and a half. Fixed:

- The trip count now **survives the cooldown**, and each successive lockout **doubles**
  (capped at 16 minutes). Only a correct PIN clears it.
- Failures are counted **per client address**, in a fixed table of 8 LRU-evicted buckets,
  so one guessing client can no longer lock the legitimate admin out of new logins.
- Because source addresses are trivially spoofable on a shared link, per-client buckets
  *alone* would be a downgrade — a spoofer would buy a fresh bucket and a fresh escalation
  ladder every 5 guesses. So a second **aggregate counter** runs across all clients at a
  much higher threshold (**20** consecutive failures) with the same doubling cooldown,
  bounding the total guess rate no matter how many identities an attacker invents. It sits
  far above ordinary fat-fingering.

**PIN strength is yours to own.** Use **≥6 alphanumeric characters**. A 4-digit numeric
PIN is 10⁴ candidates and trivially crackable offline by anyone who can read flash. The
stored form is salted, iterated SHA-256 (50,000 rounds, 128-bit per-credential salt),
which defeats rainbow tables and slows guessing — it does not rescue a weak PIN.

> **PINs beginning `4887` are rejected** (`POST /api/admin/set-pin`), because the DTMF
> star-code `*4887` fires mid-entry and would shadow them. A device provisioned *before*
> that guard shipped can still carry one, and the guard cannot detect it retroactively —
> the PIN is hashed. **Rotate any admin PIN beginning `4887`.**

## Same-Origin and the CSRF Token

The `Origin` check compares the `Origin` header's host against `Host` and rejects
mismatches with `403`. It deliberately **allows requests with no `Origin` header at all**,
which is what lets `curl`, native clients and the CI smoke suite work — and is exactly why
it cannot stand alone.

On a provisioned device that gap is closed by a **per-session CSRF token**: 128 bits,
minted alongside the session, stored server-side, rendered into the dashboard document and
returned in the login response as `"csrf"`. It is **never set as a cookie** — a browser
would attach a cookie to a cross-origin request on its own, so only a value our own page
has to read and echo back proves where the request came from. Every mutating request must
send it in an `X-CSRF` header, checked centrally in `HttpServer::requireAdmin()` so no
endpoint can forget it.

**Centralising that gate closed two real holes** that had been open:

| Hole | What was wrong |
|---|---|
| `/api/configuring` | Had no gate at all |
| `/api/pcap`, `/api/trace`, `/api/diagnostics/pcap` | Had no same-origin check, while serving **raw SIP bytes including `Authorization` digest headers** |

Response headers, emitted on every response: `Content-Security-Policy`
(`default-src 'none'` with inline script/style, no external origins), `X-Frame-Options:
DENY`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, `Referrer-Policy:
same-origin`. No `Strict-Transport-Security`, for the reason given above.

---

## The SIP Plane

### Registrar modes

The registrar's admission policy is a runtime, NVS-backed setting (`reg_mode`):

| Mode | Behavior |
|---|---|
| `open` | Accept every `REGISTER`, no challenge. **The shipped default.** |
| `learn` | Trust-on-first-use: adopt unknown devices keyed by MAC (resolved from the source IP via ARP), enforce digest on already-secured ones |
| `secure` | Every `REGISTER` is digest-challenged (RFC 2617, MD5, `qop=auth`) |

Digest auth, the per-extension secret store, and Learn-mode adoption are all implemented
(`src/SIP/Registrar.*`, `src/Helpers/SipDigest.*`, `src/Helpers/SipSecretStore.*`).

> **`POCKETDIAL_OPEN_REGISTRAR` is not a build knob.** It is `#define`d
> **unconditionally** at the top of `src/SIP/RequestsHandler.hpp`, so `-U` on the compiler
> command line is simply undone by the header and changes nothing. Earlier versions of
> this page recommended exactly that; it never worked. Use the mode controls below.

### Choosing a registrar mode

Until recently, `setRegistrarMode()` was called from **tests only** — no endpoint, no
dashboard control, nothing in production ever wrote `reg_mode`. Every device came up in
the compiled-in `open` default and stayed there, which made all of the protection above
real, tested, and unreachable. Two operator paths now write it:

| Route | How |
|---|---|
| **Dashboard** | The *Extension Registration & Onboarding* panel: a mode selector plus the adopted roster, with Secure / Forget buttons per device |
| **API** | `GET`/`POST /api/registrar` and `POST /api/registrar/device` — see [API Reference](API-Reference#3a-registrar-administration) |
| **At flash time** | The `regMode` field in the `cfgseed` record, settable from the browser flasher. **Intended as the only way to set it on a headless board before first boot — but it does not work** ([#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151)): the value is written to NVS namespace `storage` while the registrar reads `pbxcfg`, on every release to date |

**Switching to `secure` while no extension is yet secured is refused with `409`** unless
you resend with `confirm=LOCKOUT`. That transition digest-challenges every `REGISTER` at
once, and a device that has never been through Learn mode has no secured extensions — so
every phone would fail to register and you would have no working handset left to notice
with. It mirrors the `confirm=ERASE` convention on `/api/factory-reset`.

The normal path is therefore: **`learn` → adopt the fleet → verify the roster → secure the
devices → `secure`.**

> **This makes the registrar gap *closable*, not closed.** The shipped default is still
> `open`, so it protects only deployments that actually switch. And the MAC lock is
> learned from the ARP table and spoofable on a hostile L2 — it is defence in depth
> alongside digest auth, never a substitute for it.

### What digest auth does and does not close

It stops extension spoofing and raises `BYE`-based teardown from "trivial on an open link"
to "requires the registered contact or live-session knowledge" — and it does so
**independently of the link**, unlike WPA2.

Honest limits:

- **Only `REGISTER` is digest-challenged.** `INVITE` is not independently authenticated —
  it trusts the binding an authenticated `REGISTER` created. Per-`INVITE` `407` challenge
  is tracked follow-up work. A Secure-mode INVITE challenge is now on `main`.
- **MD5, not RFC 8760 SHA-256** — matched to the installed phone fleet.
- **The MAC lock is trust-the-LAN, not cryptographic.** MAC comes from the ARP table and
  is spoofable. It defeats accidental collisions and casual impersonation; it is not a
  security boundary on a hostile L2.
- **Learn mode is a deliberate, temporary weakening.** While the window is open, an
  unknown MAC can claim an *unclaimed* extension with no credential. Left open, it is
  functionally an open registrar for those extensions. Run it short, admin-initiated, on a
  trusted or WPA2 link, verify the adopted roster, then close it.
- **The secret store holds HA1**, which is a *bearer credential* at rest, not a one-way
  hash — the protocol requires the server to recompute the response. Anyone who can read
  NVS can authenticate as that extension. Flash encryption is the durable fix.

### SDP admission gate

Every SDP body is structurally checked **once**, before any decoder runs and before it can
be relayed to a peer phone. It enforces flat limits (body ≤ 4 KB, ≤ 256 lines, ≤ 512 B per
line, ≤ 40 tokens per line, ≤ 32 formats per `m=`) in one allocation-free pass, and refuses
the RFC 5939 / 6871 / 7104 capability-negotiation attributes outright because this PBX does
not implement them. Violations get `488 Not Acceptable Here` on a request; responses and
ACKs are silently dropped.

The motivation is that a PBX which relays bodies untouched — this one does, on hold/resume
and peer-to-peer legs — is also the **delivery vector** for phones whose own parsers are
vulnerable. The UNISOC T612 VoLTE RCE was a normal video offer carrying repeated
`a=acap` tokens that recursed a modem's decoder into a stack overflow. Recursion is pinned
structurally by a call-graph check in CI.

### Rate limiting

A per-source-IP token bucket on SIP signaling: **~40 packet burst, ~20 packets/second
sustained** per source address, with bucket storage bounded so many unique attacking IPs
cannot exhaust memory.

---

## Residual Risks

The device is an appliance on a local link. These are real and documented, not hedges:

| Risk | Why it remains |
|---|---|
| **HTTP is plaintext** | During an open window a same-link attacker can sniff the `pd_session` cookie and replay it until expiry (30 min, sliding). WPA2 is the fix; TLS is not the plan |
| **Call audio and signaling are cleartext** | G.711 RTP and SIP cross an open link in the clear — any peer can record calls and map who-calls-whom. WPA2 fixes this at the link layer; SRTP/SIP-TLS are expensive on the MCU |
| **Every IP-based check is spoofable** | The DTMF trigger's source-IP verification, and the per-client lockout buckets, are IP-layer controls on a shared link. The aggregate lockout backstop exists precisely because of this |
| **No flash encryption, no Secure Boot** | Physical possession yields the Wi-Fi password, the admin hash, per-extension HA1 secrets, and the ability to rewrite the registrar mode directly |
| **OTA images are unsigned** | Admin-gated only. An admin compromise becomes persistent |
| **Single shared admin PIN** | No per-operator identity and no tamper-evident audit log, so admin actions are not attributable |
| **RF jamming / deauth** | Inherent to Wi-Fi, out of scope |
| **Captive-portal phishing** | On an open AP an attacker can stand up a look-alike portal. Same-origin protects the real device's API but cannot stop a user typing secrets into a fake one |

---

## Hardening Checklist

- [ ] **Set an admin PIN as the very first step.** ≥6 alphanumeric characters, not 4 digits, not beginning `4887`
- [ ] **Rotate any existing PIN beginning `4887`** if the device was provisioned before that guard
- [ ] **Turn WPA2 on** and record the passphrase **before** the access point restarts
- [ ] **Move the registrar off `open`.** It is the shipped default and challenges nothing. Run `learn` to adopt the fleet, secure each device, then switch to `secure`
- [ ] If you use Learn mode, keep the window **short and supervised**, verify the adopted roster, then close it — left open it is functionally an open registrar for unclaimed extensions
- [ ] On a headless board, be aware there is currently **no working way** to leave `open` before first boot: the `cfgseed` registrar-mode field is broken ([#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151)) and the HTTP plane goes dark once provisioned. Plan to set the mode over the API during the provisioning window, before the board darkens
- [ ] Put the device on a wired VLAN or behind a NAT that restricts who can reach ports 80 and 5060
- [ ] Treat port 80 as an internal management interface, never a public service
- [ ] **Never** expose port 5060 or port 80 to the public internet
- [ ] Understand that anyone who can reach the SIP port in `open` mode can register as any extension and can terminate calls
- [ ] Physically secure the device — flash is not encrypted
- [ ] Only apply OTA images you built or trust; they are unsigned

---

## Anchored Media and the Threat Model

The `AnchorClient` / `MediaBridge` / `TelephonyProvider` extension point (see
[Architecture](Architecture#anchored-media-opt-in)) does not change the default threat
model. Pocket-Dial ships only a `Loopback` reference `AnchorClient`, which does not touch
the network, and no vendor connector. If a fork wires in a real connector, that connector
inherits whatever credentials and trust the fork configures — that is the fork's threat
model to own, not this repo's.

The local N-way conference (`MixBus` via `MediaBridge`, extension `888`) *does* put the
server in the media path for that call, by deliberate opt-in. It involves no external
anchor and no vendor credentials.

---

## Resolved Security Fixes (Historical)

| Fix | Description |
|---|---|
| Buffer overflow prevention | Replaced `strcpy` with bounded `strlcpy` throughout the SIP parsing path |
| AOR input validation | Address-of-Record fields validated against injection attacks |
| Rate-limit memory cap | In-memory per-IP bucket storage bounded |
| SIP header corruption | Header search restricted to the header section, preventing accidental SDP body mutation |
| Unauthenticated admin dashboard | Admin PIN + server-side session gate on all mutating endpoints (audit SEC-04) |
| Second admin surface | SSH sysop terminal (`SshServer` / `Tui`, wolfSSH) **deleted** rather than hardened |
| Always-listening admin transport | HTTP dark by default on a provisioned device; bounded open window only |
| Hardcoded onboarding PSK | `"12345678"`, identical on every unit and public in the repo, replaced by a per-device `esp_random()` passphrase |
| Brute-force counter reset | Lockout no longer resets its own failure budget; exponential backoff plus per-client and aggregate accounting |
| Ungated `/api/configuring` | Had no auth gate at all; now covered by the central `requireAdmin()` |
| Unchecked diagnostics endpoints | `/api/pcap`, `/api/trace`, `/api/diagnostics/pcap` served raw SIP bytes including `Authorization` digests with no same-origin check |
| CSRF on mutating requests | Per-session `X-CSRF` token, checked centrally |
| SDP body abuse (CWE-674 class) | Structural admission gate before any decoder or relay |
