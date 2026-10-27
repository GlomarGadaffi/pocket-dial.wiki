# API Reference

The HTTP dashboard runs on port 80 at the device's IP (`192.168.4.1` on SoftAP, or
DHCP-assigned on Ethernet) — `8080` on the desktop build via `--web`.

> **This page is a high-level summary.** The repo's `docs/API.md` is the maintained,
> detailed spec (request/response schemas, CSRF/same-origin rules, captive-portal redirect
> behavior) and is the source of truth if this page and the code disagree. The route
> dispatch in `src/Helpers/HttpServer.cpp` (`handleClient()`) is the source of truth over
> both.

> **Status:** describes `main` as of **2026-10-26**, which is past the **v1.7.0-rc.2**
> pre-release; some routes and fields are not in any published release yet. A few routes
> below only exist on some builds; each says so.

---

## 0. Read This First: Reachability and First Login

**The HTTP listener is always on.** There is no dark-by-default window and no star-code to
open one. Every endpoint on this page is reachable as soon as the device has an IP; what
differs is whether a request passes the checks in §1.

**The device ships with a default login credential** (see `docs/API.md` and the first-boot
instructions for it). Log in with it, then change it. Until you do, the device is in
*setup required* state: every gated endpoint except
[`POST /api/admin/set-credential`](#2-admin-session) answers

```json
{"error":"setup_required","message":"Change the default admin credential before continuing."}
```

with `403`. `GET /api/admin/status` reports `needsSetup` so a client can tell. There is no
unprovisioned bypass: a factory-fresh device needs a session like any other.

---

## 1. Authentication and Request Requirements

Gated endpoints are checked centrally in `HttpServer::requireAdmin()`, in this order:

| Check | Applies to | On failure |
|---|---|---|
| **Same-origin** | All gated endpoints | `403` `{"error":"cross-origin request rejected"}` |
| **Session** (`pd_session` cookie) | All gated endpoints | `401` `{"error":"authentication required"}` |
| **CSRF** (`X-CSRF` header) | **Mutating** gated endpoints (`POST`, `PUT`, `DELETE`) | `403` `{"error":"missing or invalid CSRF token"}` |
| **Setup complete** | All gated endpoints except `POST /api/admin/set-credential` | `403` `setup_required` (see §0) |
| **Role** | Owner-only endpoints | `403` `{"error":"owner privilege required"}` |

Read-only `GET` endpoints that are gated are same-origin checked and need a session, but no
CSRF token.

The same-origin check compares the `Origin` header's host against `Host`. A request with
**no `Origin` header at all is allowed by design** — that is what lets `curl`, native
clients, and the CI smoke suite work, and it is precisely why the CSRF token exists.

A session lasts 30 minutes and slides forward while it is used.

### Roles

There are two admin roles. **Sysop** is the everyday login. **Owner** is a second account
that gates the most consequential actions: factory reset, firmware upload, config export
and import *with secrets*, the raw coredump download, the DTMF admin PIN, and the bench
and media-TX switches. On a device that has never had an owner account created, a sysop
session also satisfies the owner check, so upgrading does not lock anyone out; once an
owner exists, only an owner session passes. Create the owner with
`POST /api/admin/set-owner-credential`. `GET /api/admin/status` reports your `role` and
whether an owner exists. The tables below mark owner-only routes with **Owner**.

### The `X-CSRF` token

A 128-bit token is minted alongside the session at login and stored server-side beside it.
It is delivered two ways: rendered into the dashboard document, and returned in the login
response body as `"csrf"`. It is **never set as a cookie** — the browser would attach a
cookie to a cross-origin request on its own, so only a value the device's own page has to
read and echo back proves where a request came from.

**CSRF exemptions, and why:**

| Exempt | Why |
|---|---|
| `POST /api/admin/login` | No session exists yet, so there is nothing to bind a token to. Same-origin is still checked |
| `POST /api/admin/logout` | A forced logout is a nuisance, not a compromise, and `SameSite=Strict` already blocks it. Same-origin is still checked |
| All `GET` endpoints | Reads are not state changes. Gated `GET` endpoints are still same-origin checked and need a session; the ungated ones listed in section 4 need nothing |

### Security response headers

Emitted on **every** response:

| Header | Value |
|---|---|
| `Content-Security-Policy` | `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; connect-src 'self'; form-action 'self'; frame-ancestors 'none'; base-uri 'none'` |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Cache-Control` | `no-store` |
| `Referrer-Policy` | `same-origin` |

The dashboard is one self-contained page with inline `<script>`/`<style>` and no external
origins, which is why the policy can be this tight.

There is deliberately **no** `Strict-Transport-Security` — the dashboard is plain HTTP on
a LAN appliance, and pinning HSTS would make the device permanently unreachable over
`http://` with no user override. See [Security](Security).

No `Access-Control-Allow-Origin` header is ever sent; wildcard CORS is prohibited.

### Limits

| Limit | Value |
|---|---|
| Request body cap | 16 KB — larger gets `413 Payload Too Large`. The two streamed uploads (`/api/ota/upload`, `/api/moh/upload`) are exempt and read the body in chunks |
| Socket receive timeout | 5 s per `recv()` (`SO_RCVTIMEO`), never longer than the server's read deadline |

Request bodies are `application/x-www-form-urlencoded`, not JSON, unless a route says
otherwise.

---

## 2. Admin Session

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/admin/status` | `GET` | None | `{provisioned, needsSetup, authenticated, role, ownerProvisioned, sessionRemainingSec}`. `role` is `"owner"`, `"sysop"`, or `""` when not logged in. The dashboard uses it to choose between the login form, the setup form, and the dashboard |
| `/api/admin/login` | `POST` | Same-origin only | Form: `username`, `password`. Returns `{status, authenticated, needsSetup, role, csrf}` and sets the `pd_session` cookie (`HttpOnly`, `Path=/`, `SameSite=Strict`). `401` `{"error":"invalid username or password"}` on bad credentials; `429` after repeated failures (lockout is tracked per source address and per account) |
| `/api/admin/logout` | `POST` | Same-origin only | Destroys the session and expires the cookie. No session or CSRF token needed |
| `/api/admin/set-credential` | `POST` | Session + CSRF | Changes the login and/or the DTMF admin PIN. Form: `username` and `password` (both or neither), and optionally `dtmfPin` (4–16 digits; **Owner** only; refused with a `400` that names the feature code if it begins with one). `400` `nothing to change` if you send neither. Response: `{status, provisioned, needsSetup}`. This is the one gated route that works while setup is still required |
| `/api/admin/set-owner-credential` | `POST` | **Owner** + CSRF | Creates or replaces the owner account. Form: `ownerUsername`, `ownerPassword`. `400` if either is missing, invalid, or collides with the sysop username. Response: `{"status":"ok","ownerProvisioned":true}` |

---

## 3. Access Point Security

### GET `/api/ap-security`

Session-gated, **CSRF-exempt** (it is a read). Returns the current SoftAP security state
**and the passphrase in clear** to an authenticated admin. That is deliberate: on the
headless `eth` / `wifi` builds there is no screen, so this response is the only way an
operator can learn the passphrase — and it is exactly what they need in hand to
re-associate the phones after switching WPA2 on.

**Response (200 OK):**

```json
{
  "secure": false,
  "psk": "<your-passphrase>"
}
```

### POST `/api/ap-security`

Session-gated **and** CSRF-checked.

| Form param | Values | Effect |
|---|---|---|
| `secure` | `1` / `true` / `0` / `false` | Turns WPA2 on or off. Omit to leave unchanged |
| `psk` | 8–63 printable ASCII | Sets the passphrase. Omit to leave unchanged |
| `regenerate` | `1` / `true` | Generates a fresh 20-character passphrase |

Validation happens **before** anything is changed, so a rejected passphrase cannot leave
the AP half-configured (WPA2 switched on with a passphrase the Wi-Fi driver refuses would
bring the AP up open, or not at all, on the next boot).

**Response (200 OK):** the same body as the `GET`, reflecting the new state.
**Response (400 Bad Request):** `{"error":"passphrase must be 8-63 printable ASCII characters"}`

> **The radio is deliberately not restarted.** Dropping the access point out from under
> the client that just made the request would lose the response — including the passphrase
> it still has to display — and on a device carrying live calls it would tear down SIP and
> RTP with it. The change takes effect at the next AP bringup.

---

## 3a. Registrar Administration

Controls the SIP registrar's admission mode and the adopted-device roster. See
[Security](Security) for choosing a mode.

### GET `/api/registrar`

Session-gated, CSRF-exempt (a read).

```json
{
  "attached": true,
  "mode": "learn",
  "devices": [
    { "mac": "000000000001", "extension": "1001", "state": "secured", "online": true,  "locked": true,  "shared": false, "assigned": false },
    { "mac": "000000000002", "extension": "1002", "state": "learned",  "online": false, "locked": false, "shared": false, "assigned": false }
  ]
}
```

| Field | Meaning |
|---|---|
| `attached` | Whether the SIP engine is bound yet. **`false` is a normal transient state**, not an error — the dashboard can be up before the engine attaches. `mode` then reads `"unknown"` and `devices` is empty, rather than reporting a mode the server cannot actually read |
| `mode` | `learn` or `secure`. The old `open` mode is retired |
| `devices[].state` | `learned` (adopted by trust-on-first-use, not yet locked) or `secured` (MAC-locked and digest-enforced) |
| `devices[].online` | Whether the device currently holds a live registration binding |
| `devices[].locked` | Whether the row is MAC-locked |
| `devices[].shared` | Whether the extension is shared between devices |
| `devices[].assigned` | `true` for a zero-touch assignment that no phone has claimed yet (see `/api/zero-touch`) |

### POST `/api/registrar`

Session-gated **and** CSRF-checked.

| Form param | Values |
|---|---|
| `mode` | `learn` \| `secure` — required. `open` is retired and gets a `400` |
| `confirm` | `LOCKOUT` — required only for the guarded transition below |

**Response (200 OK):** the same body as the `GET`, reflecting the new mode.

| Status | Meaning |
|---|---|
| `400` | `{"error":"mode must be one of: learn, secure (open is retired)"}` |
| **`409`** | Switching to `secure` while **no** extension is secured yet |
| `503` | `{"error":"SIP engine not attached yet"}` |

> **The `409` guard.** Switching to `secure` digest-challenges every `REGISTER`. Securing an
> extension needs a stored SIP secret, which today only a config restore writes, so on most
> boards no extension is secured and every phone would fail to register at once and the operator would have no working handset left to notice
> with. Resending with `confirm=LOCKOUT` overrides it — the same convention
> `/api/factory-reset` uses with `confirm=ERASE`.

### POST `/api/registrar/device`

Session-gated **and** CSRF-checked. Acts on one adopted device.

| Form param | Values |
|---|---|
| `action` | `secure` (promote a learned device to MAC-locked and digest-enforced) or `forget` (drop it from the roster) |
| `target` | A 12-hex-character MAC **or** an extension number |

**Response (200 OK):** the same body as the `GET`, reflecting the updated roster.

| Status | Meaning |
|---|---|
| `400` | Missing `target`, or `action` is neither `secure` nor `forget` |
| `404` | `{"error":"no adopted device matches that MAC or extension"}` |
| `409` | More than one device holds that extension (send its MAC instead), or `secure` was requested for an extension with no SIP secret |
| `503` | SIP engine not attached yet |

### POST `/api/registrar/forget-learned`

Session-gated **and** CSRF-checked. No parameters. Drops every *learned* adoption in one
step and keeps the *secured* ones. **Response (200 OK):** the same body as
`GET /api/registrar`.

### GET / POST `/api/pnp`

Controls the plug-and-play discovery responder that hands phones their provisioning URL.
`GET` is session-gated; `POST` is session-gated and CSRF-checked.

`POST` takes `mode` = `off` | `discover` | `provision` (`400` otherwise; `503` if the SIP
engine is not attached). Both return the responder state:
`{attached, mode, listening, socketErrno, netmask, rx:{datagrams, offSubnet, notPnp, answered}, devices[]}`,
where each device carries `mac`, `vendor`, `model`, `version`, `ip`, `seen`, `lastSeen`
and `notified`. With no engine attached, `GET` answers `{"attached":false,"mode":"unknown","devices":[]}`.

### GET / POST `/api/zero-touch`

The zero-touch adoption window: for a bounded time, new phones that ask are assigned
extensions from a range you choose. `GET` is session-gated; `POST` is session-gated and
CSRF-checked.

`POST` form: `open=1` with `lo`, `hi` (3–6 digits, `lo` ≤ `hi`, fewer than 500 apart,
no leading zero) and `minutes` (1–120); or `open=0` to close the window. `400` for bad
values; `503` if the SIP engine is not attached. Both return
`{attached, open, lo, hi, secondsLeft, unclaimed, free, lastRefusal, refusals, learnOnly}`.
With no engine attached, `GET` answers `{"attached":false,"open":false}`.

---

## 4. Endpoint Catalog

Auth key: **None** needs nothing. **Session** needs the `pd_session` cookie and the
same-origin check. **Session + CSRF** adds the `X-CSRF` header and is required on every
mutating route. **Owner** additionally needs an owner session (§1). Every gated route
also answers `403 setup_required` until the default credential has been changed (§0).

### Dashboard, status and diagnostics

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/` , `/index.html` | `GET` | None | The retro CGA dashboard |
| `/api/status` | `GET` | None | Registrar counters, traffic and drop counters, memory, dial plan, and more. `clients` and `sessions` are returned only to an authenticated session; the counts are always present. See §5 |
| `/metrics` | `GET` | None | Prometheus text format (`text/plain; version=0.0.4`), every family prefixed `pocketdial_`: uptime, active registrations and calls, and packet, drop, keep-alive and receive-error counters. Always `200`; all zeros when the SIP engine is not attached. Ungated so a scraper does not need the login handshake. Not exempt from the captive-portal redirect (§7) |
| `/api/cdr` | `GET` | Session | The in-memory Call Detail Record ring, newest first: a JSON array of `{caller, callee, startMs, ageSec, duration, result}` |
| `/api/pcap` | `GET` | Session | Recent SIP packets as a Wireshark-readable `.pcap` (`Content-Disposition: attachment; filename="pocket-dial.pcap"`) |
| `/api/diagnostics/pcap` | `GET` | Session | Alias for `/api/pcap` — same ring, same gate, same response |
| `/api/trace` | `GET` | Session | The same capture ring as JSON, for the dashboard's live SIP tracer: an array of `{seq, tsUs, dir ("in"/"out"), peer, text, truncated}` |
| `/api/coredump/info` | `GET` | Session | `{supported, present, size}`, and when a dump is stored also `{valid, task, pc, elfSha, reason}` |
| `/api/coredump` | `GET` | **Owner** | Streams the raw stored coredump (`application/octet-stream`). `404` if none is stored; `503` if another download is in progress. See `docs/COREDUMP.md` |
| `/api/coredump/erase` | `POST` | Session + CSRF | Erases the stored dump. `409` `busy` while a call is up or ringing; `404` if the board has no coredump partition. Response `{"erased":true}` |
| `/api/syslog` | `GET` | Session | Remote syslog status: `{supported, enabled, host, port}` |
| `/api/syslog` | `POST` | Session + CSRF | Form: `host` (dotted-quad IPv4; empty disables), `port` (1–65535, default 514). `400` on a bad host or port |

> `/api/pcap`, `/api/trace` and `/api/diagnostics/pcap` serve **raw SIP bytes, including
> `Authorization` digest headers**. They are session-gated and same-origin checked.

### Call control and features

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/api/kill` | `POST` | Session + CSRF | Disconnects a station by extension. `409` if the extension is on an emergency call |
| `/api/dnd` | `POST` | Session + CSRF | Form: `extension`, `on` (`1`/`true`/`on` enables; anything else clears). `400` for virtual or service extensions. Response `{status, extension, dnd}` |
| `/api/voicemail` | `POST` | Session + CSRF | Enables or clears voicemail on an extension. Form: `extension`, `on` (same convention as DND). `400` for reserved, park-orbit or service extensions. Response `{status, extension, voicemail}` |
| `/api/forward` | `POST` | Session + CSRF | Call forwarding. Form: `extension`, `trigger` = `always` \| `busy` \| `noanswer` \| `timeout`, `target` (empty clears). For `timeout`, `target` is the no-answer ring time in seconds (5–120; empty restores the default). Response `{status, extension, trigger, target}` |
| `/api/group` | `POST` | Session + CSRF | Create, update, or delete a ring/hunt group. Form: `extension`, `members` (comma or space list; **empty deletes the group**), `mode` = `ringall` (default) \| `hunt`. Response `{status, extension, mode, members}` |
| `/api/dialplan` | `POST` | Session + CSRF | Create, update, or delete one dial-plan rule. Form: `pattern`; optional `action` = `group` (default) \| `page` \| `park` \| `trunk`, `target`, `stripDigits` (trunk rules only). **Send `pattern` alone to delete.** Rules evaluate in order, first match wins |
| `/api/moh` | `GET` | Session | Music-on-hold status: `{supported, loaded, seconds, listeners, preview}` |
| `/api/moh/preview` | `POST` | Session + CSRF | Rings an extension and plays the clip to it. Form: `extension`. `409` if the extension is not registered or no clip is loaded |
| `/api/moh/preview/stop` | `POST` | Session + CSRF | Stops a running preview. Idempotent |
| `/api/moh/upload` | `POST` | Session + CSRF | Streams a hold clip (8 kHz mono mu-law WAV, up to 8 MB) to the SD card. Needs a non-zero `Content-Length`. `501` on builds with no SD card; `422` if the stored file is not the required format |

### Telephony anchor, E911, SBC mode and DIDs

The 3CX anchor (outbound HTTPS/WSS) is configured through the telephony-config routes. A
slot is addressed by its numeric index, `<slot>`.

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/api/telephony-config` | `GET` | Session | `{acceptanceVersion, slots[]}`. Each slot: `index, type, enabled, implemented, active, baseUrl, clientId, routeDn, secretSet, accepted, acceptanceMissing, acceptedVersion, acceptedBy, acceptedAt`. The secret itself is never returned, only `secretSet` |
| `/api/telephony-config/<slot>` | `PUT` | Session + CSRF | Saves a slot. Form: `enabled`, `baseUrl`, `clientId`, `secret` (empty keeps the stored one), `routeDn`, `acceptLimitations`. It is a full replace: leaving out `enabled` leaves the slot disabled. Enabling needs `acceptLimitations=<acceptanceVersion>`; without it the answer is `409` with `acceptanceRequired` and `acceptanceVersion`. Response `{status, slot}` |
| `/api/telephony-config/<slot>/activate` | `POST` | Session + CSRF | Makes the slot the active anchor. A slot with no stored acceptance needs `acceptLimitations` here too (`409` otherwise). Response `{status, activeIndex}` |
| `/api/telephony-config/<slot>/test` | `POST` | Session + CSRF | Places and drops one test call through the active anchor. Always `200`: `{ok:true, participantId}` or `{ok:false, error}` |
| `/api/telephony-config/<slot>` | `DELETE` | Session + CSRF | Clears the slot, secret included. Response `{status, slot}` |
| `/api/e911-config` | `GET` | Session | `{notifyExts, callback, location, maxNotifyExts}` |
| `/api/e911-config` | `PUT` | Session + CSRF | Form: `notifyExts` (space or comma list; empty turns SIP notification off), `callback`, `location`. `400` on characters outside digits, letters, `#` and `*`. Echoes the stored result |
| `/api/sbc-mode` | `GET` | Session | `{enabled, route, maxRoute}` |
| `/api/sbc-mode` | `PUT` | Session + CSRF | Form: `enabled`, `route` (a slot index), `acceptLimitations` when it activates a slot that has no stored acceptance. `400` on a bad route, `409` if acceptance is required. Echoes the stored result |
| `/api/did-mapping` | `GET` | Session | `{mappings:[{did, extension}]}` |
| `/api/did-mapping` | `PUT` | Session + CSRF | Form: `did`, `extension`. `400` for a missing field, a reserved or non-dialable extension |
| `/api/did-mapping` | `DELETE` | Session + CSRF | Form: `did`. Idempotent. Response `{status, did}` |
| `/api/multicast-paging` | `GET` / `PUT` | Session / Session + CSRF | Only on builds with `POCKETDIAL_MULTICAST_PAGING` set. Fields `enabled`, `group` (dotted-quad), `port` (1–65535); omitted fields keep their value |

### Trunk and email (setup pages)

Trunk (ITSP registration) is **deprecated**. The code stays, and `/api/status` reports
`trunkDeprecated`, but the supported path is the 3CX anchor above.

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/setup/trunk` | `GET` | None | Page shell only; every value arrives through the gated `/api/trunk` |
| `/api/trunk` | `GET` | Session | `{host, port, proxyHost, proxyPort, fromUser, callerId, authUser, hasPassword, enabled}`. The password is never returned |
| `/api/trunk` | `POST` | Session + CSRF | Form: the fields above, plus `pass` (empty keeps the stored one) and `clearPassword=1`. `400` on a bad port or length, on enabling without `host` and `fromUser`, or on a host that is this board itself |
| `/setup/email` | `GET` | None | Page shell only; values arrive through the gated `/api/email` |
| `/api/email` | `GET` | Session | SMTP config: `{host, port, mode, auth, user, from, to, gsaEmail, hasPassword, hasGsaKey, insecure, hasCaPem}`. Secrets are reported as booleans |
| `/api/email` | `POST` | Session + CSRF | Form: `host`, `port`, `mode` = `tls` \| `starttls` \| `plain`, `auth` = `none` \| `plain` \| `login` \| `xoauth2-sa`, `user`, `from`, `to`, `gsaEmail`, `insecure`, and the secrets `pass`, `gsaKey`, `caPem` (empty keeps the stored value). `400` on a bad mode, auth or port |
| `/api/email/test` | `POST` | Session + CSRF | Sends a test mail. Form: `to` (optional, defaults to the saved recipient). Answers `200` with `{ok:false, error}` when it cannot send |

### Configuration backup

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/api/config/export` | `GET` | Session | Plaintext export: `{exportVer, plaintext:{...}}` covering adopted devices, ring groups, forwards, DND, voicemail, page zones, dial plan, DID mappings, registrar mode, anchor slots (without secrets), trunk, E911 and Wi-Fi SSID. No credentials |
| `/api/config/export` | `POST` | Session + CSRF; **Owner** if `password` is set | With no `password`, the same as the `GET`. With a `password` (at least 12 characters, else `400`) the response also carries a `secretsEnc` block, encrypted with that password, holding the secrets and MAC bindings |
| `/api/config/import` | `POST` | Session + CSRF; **Owner** if `password` is set | Replaces configuration from an export. Form: `blob` (the exported JSON), `confirm=REPLACE` (required, `400` otherwise), `password` (only to apply `secretsEnc`). `422` on a wrong password or damaged secrets block. Response `{status, applied[], skipped[]}`; `skipped` says what was not applied and why |

### Wi-Fi, setup and maintenance

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/config/<file>` | `GET` | None (the MAC in the path is the credential) | Phone auto-provisioning. Accepts Yealink (`<12hex>.cfg`), Grandstream (`cfg<12hex>.xml`), Polycom (`000000000000.cfg`, `<12hex>-phone.cfg`), Cisco SPA (`spa<12hex>.cfg`, `spa<model>.cfg`) and snom (`snom<12hex>.xml`) names. Served only for a MAC in the adopted-device registry, plus the Polycom master file; anything else is `404`. See `docs/PROVISIONING.md` |
| `/api/ap-security` | `GET` / `POST` | Session (+CSRF on POST) | SoftAP WPA2 state and passphrase (§3) |
| `/api/registrar` | `GET` / `POST` | Session (+CSRF on POST) | Registrar admission mode and adopted-device roster (§3a) |
| `/api/registrar/device` | `POST` | Session + CSRF | Secure or forget one adopted device |
| `/api/registrar/forget-learned` | `POST` | Session + CSRF | Drop all learned adoptions, keep secured ones |
| `/api/pnp` | `GET` / `POST` | Session (+CSRF on POST) | Plug-and-play responder mode and discovered devices |
| `/api/zero-touch` | `GET` / `POST` | Session (+CSRF on POST) | Zero-touch adoption window |
| `/api/wifi/scan` | `GET` | None | `{networks:[{ssid, rssi, encryption}]}`. On a build with no Wi-Fi radio, `{"networks":[], "note":...}` |
| `/api/wifi/connect` | `POST` | Session + CSRF | Form: `ssid` (`400` if missing), `password`. Saves the credentials to NVS and reboots into Station mode. `501` on builds with no Wi-Fi radio |
| `/api/wifi/mode_ap` | `POST` | Session + CSRF | Switches to standalone AP mode and reboots. `501` on builds with no Wi-Fi radio |
| `/api/configuring` | `POST` | Session + CSRF | Pauses the captive-portal auto-switch to standalone while a user is mid-setup |
| `/api/factory-reset` | `POST` | **Owner** + CSRF | Form: `confirm=ERASE` (`400` otherwise). Wipes the admin credentials, Wi-Fi and mode state, AP security keys, anchor slots, DID table and call history, then reboots to setup. `409` while an emergency call is live |
| `/api/ota/status` | `GET` | None | `{running, runningPartition, inProgress, boot, next, pendingVerify, otaSupported, error}` |
| `/api/ota/upload` | `POST` | **Owner** + CSRF | Streams a firmware image (raw body, `Content-Length` required, up to 32 MB) into the inactive OTA slot. `409` while a call is up or ringing; `422` if the image is rejected; `501` off-device. On success `{status, bytes, rebootRequired, nextPartition, message}` |
| `/api/ota/reboot` | `POST` | Session + CSRF | Reboots into the staged image. With nothing staged it needs `confirm=1` (`400` otherwise) and answers `409` during an emergency call. Response `{status, staged, message}` |
| `/api/media-tx` | `POST` | **Owner** + CSRF | Experimental switch for the anchor audio socket's `TCP_NODELAY`. Form: `nodelay` = `0` \| `1`. Read the current value from `mediaTx` in `/api/status` |
| `/api/bench/fault` | `GET` / `POST` | **Owner** (+CSRF on POST) | Exists only on bench-probe images (`docs/BENCH_PROBE.md`); not on release builds |

---

## 5. Selected Payloads

### GET `/api/status`

One endpoint carries registrar state, traffic counters, registered clients, active
sessions, and the dial-plan table. There is **no separate `/api/clients` or
`/api/sessions`** — earlier versions of this page listed them, and they have never
existed.

The example below is abbreviated. The full key list is in `docs/API.md`; the keys are the
ones `sendApiStatus()` produces, including drop and refusal counters, `memory`,
`ip4Guard`, `trunkDeprecated`, `mediaTx`, reset-journal fields and `version`.

```json
{
  "ip": "192.168.4.1",
  "port": 5060,
  "httpPort": 80,
  "uptime": 14205,
  "packetsProcessed": 10543,
  "packetsDropped": 12,
  "clientCount": 1,
  "rosterVisible": true,
  "clients": [
    { "number": "1001", "address": "192.168.4.12:5060" }
  ],
  "sessions": [
    { "caller": "1001", "callee": "1002", "state": "Connected", "duration": "03:45" }
  ]
}
```

Without a session, `clients` and `sessions` are empty arrays and `rosterVisible` is
`false`; the counts stay visible. `sessions[].state` is one of `Invited`, `Connected`,
`Busy`, `Unavailable`, `Cancel`, `Bye`, or `Unknown` (any other internal state, such as a
call on hold). `duration` is `MM:SS` or `HH:MM:SS`. A `dialplan` array lists rules **in
evaluation order** — first match wins, so the order is load-bearing.

### POST `/api/kill`

Disconnects a station **by extension**, removing its registration and terminating any
active calls involving it, except an emergency call (that answers `409`). The request is
`application/x-www-form-urlencoded`, not JSON.

```http
POST /api/kill HTTP/1.1
Host: 192.168.4.1
Origin: http://192.168.4.1
Cookie: pd_session=<session>
X-CSRF: <csrf-token>
Content-Type: application/x-www-form-urlencoded

extension=1001
```

**Response (200 OK):** `{ "status": "ok", "disconnected": "1001" }`
**Response (400 Bad Request):** `{ "error": "missing extension parameter" }`
**Response (409 Conflict):** `{ "error": "extension is on an emergency call" }`
**Response (401 / 403):** no valid session / same-origin, CSRF or setup check failed.

---

## 6. Scripted Access

A script must log in, capture the CSRF token, and send both the cookie and the header.
This is the OTA flow from `docs/OTA.md`. Firmware upload is **Owner**-only, so log in with
the owner account (or the sysop account on a device that has no owner yet):

```bash
DEVICE=http://192.168.4.1
JAR=$(mktemp)

# 1) Log in; capture the CSRF token from the response body.
LOGIN=$(curl -s -c "$JAR" -H "Origin: $DEVICE" \
             --data-urlencode "username=$ADMIN_USER" \
             --data-urlencode "password=$ADMIN_PASS" "$DEVICE/api/admin/login")
CSRF=$(printf '%s' "$LOGIN" | sed -n 's/.*"csrf":"\([0-9a-f]*\)".*/\1/p')

# 2) Every mutating call sends the cookie AND the header.
curl -s -b "$JAR" \
     -H "Origin: $DEVICE" \
     -H "X-CSRF: $CSRF" \
     -H "Content-Type: application/octet-stream" \
     -X POST --data-binary @build/SipServer.bin \
     "$DEVICE/api/ota/upload"
```

> A script that sends the cookie but no token gets
> `403 {"error":"missing or invalid CSRF token"}`. A script that logs in with the default
> credential gets `403 setup_required` from everything except `set-credential` until the
> credential has been changed.

---

## 7. Captive Portal Redirect

On ESP builds, any `GET` whose `Host` header does not contain `192.168.4.1`, `localhost`,
`pocketdial`, or the device's current IP gets `302 Found` → `http://192.168.4.1/`. This
triggers the OS captive-portal prompt. `GET /api/status` and `GET /api/wifi/scan` are
exempt; every other `GET` with a foreign `Host` (`/metrics` and `/api/ota/status`
included) is redirected. If the server was constructed with the address `0.0.0.0`, every
`Host` counts as local and the redirect never fires. The desktop build never redirects.
