# Security

> **Status of this page:** describes `main` as of **2026-10-26** (after v1.7.0-rc.2; some behaviour here is not in any published release yet).
>
> Read this page as a list of what is on, what is off, and what you still have to do. Three
> things matter most on a fresh board:
>
> - **Every device ships with a default admin login that you must replace before any other
>   admin action.** The dashboard refuses everything else until you do.
> - **The SIP registrar boots in `learn` mode** (trust on first use). It is not authenticated
>   by default. The old `open` mode is retired and cannot be selected.
> - **WPA2 on the access point is off by default.** You turn it on.
>
> The HTTP listener is always open; the login, not reachability, is the control. OTA images
> are unsigned and flash is not encrypted.

The repo's `docs/THREAT_MODEL.md` is the maintained, STRIDE-structured source of truth and
wins if this page and it disagree. This page is the operator-facing summary.

---

## The Layered Model

Pocket-Dial is an appliance on a local link. There is no single control doing the work;
these layers stack, and each one assumes the ones under it can fail.

| # | Layer | What it does | Default |
|---|---|---|---|
| 1 | **Link: WPA2 on the SoftAP** | Encrypts the whole RF link: dashboard HTTP, SIP signaling **and** RTP audio. Gates association. | **Off**, opt-in, see below |
| 2 | **Identity: admin login + server-side session** | `pd_session` cookie (HttpOnly, `SameSite=Strict`), salted and iterated SHA-256 credential, lockout. Two roles: sysop and owner | Always on. A shipped default credential must be replaced first |
| 3 | **Request: same-origin + per-session CSRF token** | `Origin` vs `Host`, plus an `X-CSRF` header on mutating admin requests | Always on |
| 4 | **Response: security headers** | CSP, `X-Frame-Options`, `nosniff`, `no-store`, `Referrer-Policy` on every response | Always |

Separately on the SIP plane: **digest authentication** with a runtime registrar mode
(`learn` / `secure`) and an **SDP admission gate**. See [The SIP Plane](#the-sip-plane) below.

---

## Default Security Posture

| Component | Default | Risk if left at default |
|---|---|---|
| Wi-Fi SoftAP | **Open** (no passphrase). WPA2 available but opt-in | Anyone in radio range joins and can sniff call audio, SIP signaling, and the admin session cookie |
| SIP registrar | **`learn` mode**: the first `REGISTER` for an unclaimed extension is accepted without a credential, then locked to the device's MAC. `secure` is selectable. `open` is retired | A peer on the link can claim an extension nobody has claimed yet, and unsecured extensions have no secret to check |
| HTTP admin dashboard | **Login always required.** A default credential ships on every device and the dashboard refuses every other admin action until you replace it | Until you replace it, whoever reaches the dashboard first can claim the device. See [The First-Run Claim](#the-first-run-claim) |
| OTA images | **Unsigned.** Firmware upload needs the owner role (a sysop session counts until an owner credential is set) | An admin-session compromise is a persistent firmware compromise |
| Flash / NVS | **Not encrypted**, no Secure Boot | Physical possession yields the Wi-Fi password, admin hashes, and per-extension digest secrets |

**Appropriate for:** isolated demo networks, classrooms, maker spaces, a wired VLAN you
control.

**NOT appropriate for:** networks with untrusted users, deployments where call
confidentiality matters, or anything reachable from a public Wi-Fi or the internet.

---

## Turning On SoftAP WPA2

**This is the single highest-leverage change available on the device.** The threat model names it as the top hardening in the whole project, ahead of every
app-layer control, because it is the only one change that encrypts the dashboard, SIP, and
RTP link against outsiders at once and stops "anyone in range is a peer" from being the
baseline. (It does not protect you from anyone who already holds the passphrase; see the
trade-off below.)

**It defaults to off, deliberately.** Turning WPA2 on forces every already-associated
phone to be re-paired, so a firmware update must not do it to a live fleet. It is an
explicit operator action.

### How to turn it on

| Route | How |
|---|---|
| Dashboard | *Security* → *Wi-Fi access point security*. Tick and save. |
| At flash time | The [browser flasher](https://glomargadaffi.github.io/pocket-dial/flasher/) writes the setting and passphrase into the `cfgseed` partition, the practical route for the headless `esp32s3-eth` / `esp32s3-wifi` builds |
| API | `POST /api/ap-security` (admin session and CSRF token required). See [API Reference](API-Reference#post-apiap-security) |

The change takes effect at the **next access-point bringup**. The radio is deliberately
not restarted on save: dropping the AP would lose the response carrying the passphrase,
and would tear down any live calls with it.

### Where to find the passphrase

The device generates its own, per unit. There is **no factory default and nothing baked
into the firmware image**: 20 characters from a 30-symbol unambiguous alphabet (no
`0`/`O`, no `1`/`I`/`L`, no `U`), about 100 bits, chosen so it survives being read off a
small screen and retyped into a desk phone.

| Build | Where it appears |
|---|---|
| `display` | On the screen during captive-portal onboarding |
| `wifi` / `eth` (headless) | Logged over serial at boot (`idf.py monitor`) |
| Any | The dashboard panel above, once logged in as admin |
| Any | The browser flasher, if you set it at flash time |

You can rotate it from the same panel. **Write the new one down before restarting the
access point**: rotating drops every associated phone.

> **Trade-off, stated plainly:** WPA2-PSK is still vulnerable to offline handshake
> cracking against a weak passphrase, and the passphrase has to be distributed to every
> legitimate client. The generated one is strong; a hand-chosen short one is not. WPA2-PSK protects the link from
> people who do not have the passphrase. Anyone who has it is on the inside and can read
> other clients' traffic.

---

## Why HTTPS Is Not the Answer

This comes up every time, so the project answered it in writing
(`docs/THREAT_MODEL.md` §6) and the answer is **no, not as the primary control**. The
dashboard serves plain HTTP; there is no TLS server in the firmware. Self-signed HTTPS is
listed in the threat model as an optional future add-on on top of WPA2, for deployments
that specifically mandate app-layer transport security.

**Four reasons self-signed HTTPS is a bad primary control here:**

| # | Problem |
|---|---|
| 1 | **The browser-trust UX is actively harmful.** No public CA will issue for `192.168.4.1` or `pocketdial.local`, so every visit throws a full-page certificate warning. On an appliance, users get trained to click through warnings, which erodes the very signal TLS exists to provide. |
| 2 | **Constrained-MCU cost.** TLS handshakes and the record layer cost real RAM and CPU on an ESP32 whose HTTP path already runs on a small per-connection thread stack. Concurrent sessions pressure the heap. |
| 3 | **Certificate provisioning has no clean story.** A self-signed cert must be generated and rotated per device, or a single key is baked into firmware, which is worse, because one compromise breaks every unit. There is no good trust-on-first-use path for a headless box. |
| 4 | **It only protects the dashboard.** HTTPS does nothing for SIP or RTP. The call-audio and signaling eavesdropping gaps stay wide open. |

**WPA2 is the better lever** because it encrypts the entire link (dashboard, signaling,
and media) in one change; it gates association rather than just protecting one service;
it needs no per-device certificates and produces no browser warning; and the passphrase
can be shown on-screen or printed on a label.

Relatedly, the dashboard sends **no `Strict-Transport-Security` header**, on purpose. The
device is plain HTTP on a LAN; pinning HSTS would make it permanently unreachable over
`http://` with no way for a user to override.

---

## The First-Run Claim

There is no unauthenticated window. Every admin route requires a valid session from the
very first boot. To make that workable, each device ships with a default admin login, and
until you replace it the server refuses every admin action except
`POST /api/admin/set-credential` (the dashboard walks you through it on first login).
The default is public, so on a fresh board the real control is **who reaches the dashboard
first**.

> **Operational guidance: replace the default admin credential as the very first
> onboarding step**, on a link you trust, before the board is reachable by anyone else.

What you set:

- **Dashboard password:** at least 8 characters (the server enforces the floor; strength
  beyond that is yours to own).
- **DTMF PIN (optional):** 4 to 16 digits, for the phone-keypad admin menu. There is no
  default PIN, and the keypad menu stays off until you set one. Use as many digits as you
  can comfortably key. A PIN may not begin with `11`, `60`, `69`, `72`, `73` or `80`,
  because those are star-code prefixes that would fire first.
- **Owner credential (optional):** a second principal. The owner role gates factory reset,
  firmware upload and the encrypted config export. Until an owner credential is set, a
  sysop session satisfies owner-only actions, so existing single-credential boards keep
  working.

## HTTP Reachability

The HTTP listener opens at startup and stays open. It is not gated behind a star-code or
a timed window. Every admin route runs the checks described below, so the session and CSRF
checks are the gate, not the socket. HTTP is plaintext: on an open link a peer can sniff
the admin session, which is why WPA2 matters.

> **SSH is gone.** The `SshServer` / `Tui` sysop terminal and its wolfSSH transport were
> **deleted**, not hardened. HTTP is now the only admin surface. Ring groups, call-forward,
> and DND are configured from the web dashboard instead. (The TUI design docs under
> `docs/design/` are historical.)

## Brute-Force Protection

A failed login counts toward a lockout. After **5** consecutive failures the lockout
engages for **60 s**, during which even a correct credential is refused (`429`).

- The failure count **survives the cooldown**, and each successive lockout **doubles**
  (capped at 16 minutes). A successful login clears it.
- Failures are counted **per client address**, in a fixed table of 8 LRU-evicted buckets,
  so one guessing client cannot lock the legitimate admin out of new logins.
- Because source addresses are spoofable on a shared link, a second **aggregate counter**
  runs across all clients at a higher threshold (**20** consecutive failures) with the same
  doubling cooldown, bounding the total guess rate no matter how many identities an
  attacker invents. It sits far above ordinary fat-fingering.

**Credential strength is yours to own.** A 4-digit DTMF PIN is only 10^4 candidates and is
trivially crackable offline by anyone who can read flash. The stored form is salted,
iterated SHA-256 (50,000 rounds, 128-bit per-credential salt), which defeats rainbow
tables and slows guessing; it does not rescue a weak secret.

## Same-Origin and the CSRF Token

The `Origin` check compares the `Origin` header's host against `Host` and rejects
mismatches with `403`. It deliberately **allows requests with no `Origin` header at all**,
which is what lets `curl`, native clients and the CI smoke suite work, and is exactly why
it cannot stand alone.

That gap is closed by a **per-session CSRF token**: 128 bits, minted alongside the
session, stored server-side, rendered into the dashboard document and returned in the
login response as `"csrf"`. It is **never set as a cookie**, because a browser would
attach a cookie to a cross-origin request on its own, so only a value our own page has to
read and echo back proves where the request came from. Mutating admin requests must send
it in an `X-CSRF` header.

Each admin route calls `HttpServer::requireAdmin()`, which checks, in order: same-origin,
a valid session (`401` otherwise), the CSRF token on mutating routes (`403`), forced
initial setup, and the owner role where a route needs it. Login and logout are the
exceptions: login has no session to check yet, and logout checks same-origin only. The
sensitive read-only routes (`/api/pcap`, `/api/trace`, `/api/diagnostics/pcap`,
`/api/registrar`, `/api/ap-security`) also require a session, because they expose raw SIP
bytes or credential-adjacent configuration. The session lasts 30 minutes, sliding.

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
| `learn` | Trust-on-first-use. **The shipped default.** Adopts unknown devices keyed by MAC (resolved from the source IP via ARP) and locks each extension to its MAC once the device is seen again at least 30 s after the first sighting. Digest is enforced on extensions an admin has promoted to Secured (promotion needs a stored SIP secret; see the caveat below). Adoption is rate limited |
| `secure` | Every `REGISTER` for a provisioned extension is digest-challenged (RFC 2617, MD5, `qop=auth`). An extension with no secret is refused with `403 Extension Not Provisioned` |

`open` (accept every `REGISTER`, no challenge) is **retired** and cannot be selected. A
board that stored the old value boots as `learn`. Digest auth, the per-extension secret
store, and Learn-mode adoption are all implemented (`src/SIP/Registrar.*`,
`src/Helpers/SipDigest.*`, `src/Helpers/SipSecretStore.*`).

### Choosing a registrar mode

| Route | How |
|---|---|
| **Dashboard** | The *Registration and Learn* section: a mode selector plus the adopted roster, with Secure / Forget buttons per device |
| **API** | `GET`/`POST /api/registrar` and `POST /api/registrar/device`. See [API Reference](API-Reference#3a-registrar-administration) |
| **At flash time** | The `regMode` field in the `cfgseed` record, settable from the browser flasher. The only way to set it on a headless board before first boot. Verify with `GET /api/registrar` rather than trusting the flasher's confirmation |

**Switching to `secure` while no extension is yet secured is refused with `409`** unless
you resend with `confirm=LOCKOUT`. That transition digest-challenges every `REGISTER` at
once, and a device that has no secured extensions would leave every phone unable to
register. It mirrors the `confirm=ERASE` convention on `/api/factory-reset`.

> **Secure mode needs per-extension secrets, and today the only path that writes them is
> restoring a config backup that carries them (owner role and backup password required).**
> Until every extension has a secret, `secure` locks phones out rather than protecting
> them. The threat model says so directly: on most deployments the strongest mode that can
> run today is `learn`. Read `docs/THREAT_MODEL.md` §9 and `docs/LEARN_MODE.md` before
> relying on `secure`.

> **The registrar gap is closable, not closed.** The shipped default is `learn`, which
> protects only extensions that have been promoted to Secured. The MAC lock is a
> convenience on a trusted LAN, not authentication. It is defence in depth alongside digest
> auth, never a substitute for it.

### What digest auth does and does not close

It stops extension spoofing for secured extensions, and it does so **independently of the
link**, unlike WPA2.

Honest limits:

- **REGISTER and INVITE are challenged** (`401`) in `secure` mode and for any Secured
  extension. An `INVITE` from an unsecured Learned extension is not challenged; it is only
  admitted from the address that extension registered from. `BYE` is not digest-challenged.
- **MD5, not RFC 8760 SHA-256**, matched to the installed phone fleet. Digest is `auth`,
  not `auth-int`, so bodies are not integrity-protected.
- **The MAC lock is trust-the-LAN, not cryptographic.** It defeats accidental collisions
  and casual impersonation; it is not a security boundary. Phones on another subnet are
  never MAC-locked; use `secure` for them.
- **Learn mode is trust-on-first-use by design.** An unclaimed extension can be claimed
  with no credential. Run it on a trusted or WPA2 link, verify the adopted roster, and
  promote devices to Secured as soon as you can.
- **The secret store holds HA1**, which is a *bearer credential* at rest, not a one-way
  hash, because the protocol requires the server to recompute the response. Anyone who can
  read NVS can authenticate as that extension. Flash encryption is the durable fix.

### SDP admission gate

Every SDP body is structurally checked **once**, before any decoder runs and before it can
be relayed to a peer phone. It enforces flat limits (body ≤ 4 KB, ≤ 256 lines, ≤ 512 B per
line, ≤ 40 tokens per line, ≤ 32 formats per `m=`) in one allocation-free pass, and refuses
RFC 5939 capability-negotiation attributes outright because this PBX does not implement
them. Violations get `488 Not Acceptable Here` on a request; responses and ACKs are
silently dropped.

The motivation is that a PBX which relays bodies untouched, as this one does on
hold/resume and peer-to-peer legs, can otherwise pass hostile bodies on to phones whose own
parsers are weak. Recursion in the checker is pinned structurally by a call-graph check
in CI.

### Rate limiting

A per-source-IP token bucket on SIP signaling: **~40 packet burst, ~20 packets/second
sustained** per source address, with bucket storage bounded so many unique attacking IPs
cannot exhaust memory. Registered extensions, the trunk peer and emergency calls have
their own reserved budgets so a flood from other addresses does not use up their budget.
The trunk-peer and live-911 exemption and the reserved handset 911 INVITE budget are on
`main` after v1.7.0-rc.2 and are not in any published release yet.

---

## Residual Risks

The device is an appliance on a local link. These are real and documented, not hedges:

| Risk | Why it remains |
|---|---|
| **HTTP is plaintext** | On an open link a same-link attacker can sniff the `pd_session` cookie and replay it until expiry (30 min, sliding). WPA2 is the fix; TLS is not the plan |
| **Call audio and signaling are cleartext** | G.711 RTP and SIP cross an open link in the clear. WPA2 fixes this at the link layer; SRTP/SIP-TLS are expensive on the MCU |
| **IP-based checks are spoofable** | Source-IP checks and the per-client lockout buckets are IP-layer controls on a shared link. The aggregate lockout backstop exists precisely because of this |
| **No flash encryption, no Secure Boot** | Physical possession yields the Wi-Fi password, the admin hashes, per-extension HA1 secrets, and the ability to rewrite the registrar mode directly |
| **OTA images are unsigned** | Gated by the owner role only. An admin compromise becomes persistent |
| **Two shared credentials, no audit trail** | Sysop and owner are credential slots, not user accounts, and there is no tamper-evident audit log, so admin actions are not attributable to a person |
| **RF jamming / deauth** | Inherent to Wi-Fi, out of scope |
| **Captive-portal phishing** | On an open AP an attacker can stand up a look-alike portal. Same-origin protects the real device's API but cannot stop a user typing secrets into a fake one |

---

## Hardening Checklist

- [ ] **Replace the default admin credential as the very first step**, before anyone else can reach the board. Dashboard password of 8+ characters; optional DTMF PIN of 4 to 16 digits
- [ ] Set an **owner** credential if firmware upload, factory reset and export should be separate from day-to-day admin
- [ ] **Turn WPA2 on** and record the passphrase **before** the access point restarts
- [ ] **Know that the registrar boots in `learn`.** Keep the Learn window short and supervised, verify the adopted roster, and secure devices where you can. Read the `secure` caveat above before switching modes
- [ ] On a headless board, set the registrar mode at flash time via `cfgseed`, and verify it with `GET /api/registrar`
- [ ] Put the device on a wired VLAN or a segment that restricts who can reach ports 80 and 5060
- [ ] Treat port 80 as an internal management interface, never a public service
- [ ] **Never** expose port 5060 or port 80 to the public internet, and never port-forward to the device
- [ ] Understand that anyone who can reach the SIP port can claim an unclaimed extension in `learn` mode
- [ ] Physically secure the device, because flash is not encrypted
- [ ] Only apply OTA images you built or trust; they are unsigned

---

## Anchored Media and the Threat Model

The `AnchorClient` / `MediaBridge` / `TelephonyProvider` extension point (see
[Architecture](Architecture#anchored-media)) is wired into routing; with no provider slot
active it runs the `Loopback` reference client. The supported way to reach
an ITSP is the **3CX anchor**, which connects **outbound only**: WSS for control and HTTPS
for audio, on port 443 by default, with server certificate verification. It needs no
inbound WAN ports and no port-forwarding. The older direct SIP trunk is **deprecated**;
the code remains but new deployments should use the anchor. The firmware also ships a
`Loopback` reference connector that does not touch the network. A connector inherits the
credentials and trust you configure for it.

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
| Second admin surface | SSH sysop terminal (`SshServer` / `Tui`, wolfSSH) **deleted** rather than hardened |
| Brute-force counter | Lockout keeps its failure budget; exponential backoff plus per-client and aggregate accounting |
| CSRF on mutating requests | Per-session `X-CSRF` token |
| SDP body abuse | Structural admission gate before any decoder or relay |
| Open registrar | `open` mode retired; fresh boards boot in `learn` |
| INVITE authentication | Digest challenge on INVITE in `secure` mode and for Secured extensions |
