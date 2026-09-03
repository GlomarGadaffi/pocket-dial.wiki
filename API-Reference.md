# API Reference

The HTTP dashboard runs on port 80 at the device's IP (`192.168.4.1` on SoftAP, or
DHCP-assigned on Ethernet) — `8080` on the desktop build via `--web`.

> **This page is a high-level summary.** The repo's `docs/API.md` is the maintained,
> detailed spec (request/response schemas, CSRF/same-origin rules, captive-portal redirect
> behavior) and is the source of truth if this page and the code disagree. The route
> dispatch in `src/Helpers/HttpServer.cpp` (`handleClient()`) is the source of truth over
> both.

> **Status:** describes `main` as of **2026-09-03**. Items tagged **_(branch)_** are on
> `feat/ap-wpa2-and-web-hardening`, **not yet merged** and not in any release.

---

## 0. Read This First: Reachability

**On a provisioned device the HTTP server is dark by default.** Once an admin PIN exists,
the TCP listener itself is closed and *every endpoint on this page is unreachable* —
connections are refused at the socket, not answered with an error. Scripts that "stop
working" usually hit this, not a bug.

The listener opens for a bounded window (default **600 s**) after one of:

| Trigger | Detail |
|---|---|
| **DTMF star-code** | The admin extension (default `1001`), while registered, dials `*4887`. The SIP INFO's source IP must match the registration's bound IP. |
| **Provisioning grace** | A successful `POST /api/admin/set-pin` |
| **Keep-alive** | An authenticated `POST /api/admin/keepalive`, which extends the window by 1 hour |

An **unprovisioned** device listens unconditionally — onboarding needs the web UI before
any credential exists. See [Security](Security#dark-by-default-http).

---

## 1. Authentication and Request Requirements

Three checks stack on mutating endpoints, all applied centrally in
`HttpServer::requireAdmin()`:

| Check | Applies to | On failure |
|---|---|---|
| **Same-origin** | All gated endpoints | `403` `{"error":"cross-origin request rejected"}` |
| **Session** (`pd_session` cookie) | All gated endpoints, once provisioned | `401` `{"error":"authentication required"}` |
| **CSRF** (`X-CSRF` header) _(branch)_ | **Mutating** endpoints only, once provisioned | `403` `{"error":"missing or invalid CSRF token"}` |

The same-origin check compares the `Origin` header's host against `Host`. A request with
**no `Origin` header at all is allowed by design** — that is what lets `curl`, native
clients, and the CI smoke suite work, and it is precisely why the CSRF token exists.

### The `X-CSRF` token _(branch)_

A 128-bit token is minted alongside the session at login and stored server-side beside it.
It is delivered two ways: rendered into the dashboard document, and returned in the login
response body as `"csrf"`. It is **never set as a cookie** — the browser would attach a
cookie to a cross-origin request on its own, so only a value the device's own page has to
read and echo back proves where a request came from.

**CSRF exemptions, and why:**

| Exempt | Why |
|---|---|
| `POST /api/admin/login` | No session exists yet, so there is nothing to bind a token to |
| `POST /api/admin/logout` | A forced logout is a nuisance, not a compromise, and `SameSite=Strict` already blocks it. Requiring a token would strand a user on a stale page |
| Any request while **unprovisioned** | A factory-fresh device has no session. Demanding a token would make it unclaimable and break captive-portal onboarding |
| All `GET` endpoints | Reads are not state changes. They are still same-origin checked and, where sensitive, session-gated |

### Security response headers _(branch)_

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
`http://` with no user override. See [Security](Security#why-https-is-not-the-answer).

No `Access-Control-Allow-Origin` header is ever sent; wildcard CORS is prohibited.

### Limits

| Limit | Value |
|---|---|
| Request body cap | 16 KB — larger gets `413 Payload Too Large` |
| Socket receive timeout | 5 s (`SO_RCVTIMEO`) |

---

## 2. Admin Session

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/admin/status` | `GET` | None | `{provisioned, authenticated}` booleans, so the dashboard knows whether to render a set-PIN or a login form |
| `/api/admin/set-pin` | `POST` | None if unprovisioned; session if changing | Sets or changes the admin PIN (`pin=`, ≥4 chars, **must not begin `4887`** — reserved for the DTMF star-code). Grants the provisioning grace window |
| `/api/admin/login` | `POST` | PIN in body | Issues the `pd_session` cookie (HttpOnly, `SameSite=Strict`) and returns `"csrf"`. Rate-limited with lockout |
| `/api/admin/logout` | `POST` | Session | Invalidates the session |
| `/api/admin/keepalive` | `POST` | Session | Extends the HTTP-open window by 3600 s |

---

## 3. Access Point Security

_(branch — `feat/ap-wpa2-and-web-hardening`, not yet merged)_

### GET `/api/ap-security`

Session-gated, **CSRF-exempt** (it is a read). Returns the current SoftAP security state
**and the passphrase in clear**. That is deliberate: on the headless `eth` / `wifi` builds
there is no screen, so this response is the only way an operator can learn the passphrase
— and it is exactly what they need in hand to re-associate the phones after switching WPA2
on.

**Response (200 OK):**

```json
{
  "secure": false,
  "psk": "K7MPQ4XW29VDHRJ3TBNZ"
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

_(branch — `feat/ap-wpa2-and-web-hardening`, not yet merged)_

Controls the SIP registrar's admission mode and the adopted-device roster. Before this
branch, nothing in production could write `reg_mode` at all — see
[Security](Security#choosing-a-registrar-mode).

### GET `/api/registrar`

Session-gated, CSRF-exempt (a read).

```json
{
  "attached": true,
  "mode": "learn",
  "devices": [
    { "mac": "805e0c1a2b3c", "extension": "1001", "state": "secured", "online": true },
    { "mac": "805e0c4d5e6f", "extension": "1002", "state": "learned",  "online": false }
  ]
}
```

| Field | Meaning |
|---|---|
| `attached` | Whether the SIP engine is bound yet. **`false` is a normal transient state**, not an error — the dashboard can be up before the engine attaches on an unprovisioned device. `mode` then reads `"unknown"` and `devices` is empty, rather than reporting a mode the server cannot actually read |
| `mode` | `open`, `learn`, or `secure` |
| `devices[].state` | `learned` (adopted by trust-on-first-use, not yet locked) or `secured` (MAC-locked and digest-enforced) |
| `devices[].online` | Whether the device currently holds a live registration binding |

### POST `/api/registrar`

Session-gated **and** CSRF-checked.

| Form param | Values |
|---|---|
| `mode` | `open` \| `learn` \| `secure` — required |
| `confirm` | `LOCKOUT` — required only for the guarded transition below |

**Response (200 OK):** the same body as the `GET`, reflecting the new mode.

| Status | Meaning |
|---|---|
| `400` | `{"error":"mode must be one of: open, learn, secure"}` |
| **`409`** | Switching to `secure` while **no** extension is secured yet |
| `503` | `{"error":"SIP engine not attached yet"}` |

> **The `409` guard.** Switching to `secure` digest-challenges every `REGISTER`. A device
> that has never been through Learn mode has no secured extensions, so *every* phone would
> fail to register at once and the operator would have no working handset left to notice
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
| `503` | SIP engine not attached yet |

---

## 4. Endpoint Catalog

Endpoints marked *Session* require the `pd_session` cookie once the device is provisioned;
mutating ones additionally require `X-CSRF` _(branch)_.

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/` , `/index.html` | `GET` | None | The retro CGA dashboard |
| `/api/status` | `GET` | None | Registrar uptime, packet counters, registered clients, active sessions, dial plan |
| `/api/cdr` | `GET` | None | The in-memory Call Detail Record ring, newest first |
| `/api/kill` | `POST` | Same-origin + session | Disconnects a station by extension |
| `/api/dnd` | `POST` | Same-origin + session | Sets or clears Do-Not-Disturb on an extension |
| `/api/forward` | `POST` | Same-origin + session | Call forwarding (`always` / `busy` / `noanswer`) |
| `/api/group` | `POST` | Same-origin + session | Create, update, or delete a ring/hunt group |
| `/api/dialplan` | `POST` | Same-origin + session | Create, update, or delete one dial-plan rule (pattern → action) |
| `/api/pcap` | `GET` | Session | Recent SIP packets as a Wireshark-readable `.pcap` |
| `/api/diagnostics/pcap` | `GET` | Session | Alias for `/api/pcap` — same ring, same gate, same response |
| `/api/trace` | `GET` | Session | The same capture ring as JSON, for the dashboard's live SIP tracer |
| `/config/<mac>.cfg` | `GET` | None (MAC is the bearer token) | Yealink auto-provisioning config for an adopted device |
| `/api/ap-security` | `GET` / `POST` | Session (+CSRF on POST) | SoftAP WPA2 state and passphrase _(branch)_ |
| `/api/registrar` | `GET` / `POST` | Session (+CSRF on POST) | Registrar admission mode and adopted-device roster _(branch)_ |
| `/api/registrar/device` | `POST` | Session + CSRF | Secure or forget one adopted device _(branch)_ |
| `/api/wifi/scan` | `GET` | None | Scans nearby Wi-Fi APs |
| `/api/wifi/connect` | `POST` | Same-origin + session | Saves Wi-Fi credentials to NVS and reboots into Station mode |
| `/api/wifi/mode_ap` | `POST` | Same-origin + session | Switches to standalone AP mode and reboots |
| `/api/configuring` | `POST` | Same-origin + session _(branch)_ | Pauses the captive-portal decay while a user is mid-setup. **Had no gate at all before the branch** |
| `/api/factory-reset` | `POST` | Same-origin + session | Wipes the admin credential, Wi-Fi/mode state, and AP security keys, then reboots to setup. ESP-only (`501` on desktop) |
| `/api/ota/status` | `GET` | None | Running/boot/next OTA partition labels and pending-verify flag |
| `/api/ota/upload` | `POST` | Same-origin + session | Streams a firmware image into the inactive OTA slot. ESP-only |
| `/api/ota/reboot` | `POST` | Same-origin + session | Reboots into the freshly staged image |

> `/api/pcap`, `/api/trace` and `/api/diagnostics/pcap` serve **raw SIP bytes, including
> `Authorization` digest headers**. Before the branch they had no same-origin check.

---

## 5. Selected Payloads

### GET `/api/status`

One endpoint carries registrar state, traffic counters, registered clients, active
sessions, and the dial-plan table. There is **no separate `/api/clients` or
`/api/sessions`** — earlier versions of this page listed them, and they have never
existed.

```json
{
  "ip": "192.168.4.1",
  "port": 5060,
  "httpPort": 80,
  "uptime": 14205,
  "packetsProcessed": 10543,
  "packetsDropped": 12,
  "clients": [
    { "number": "1001", "address": "192.168.4.12:5060" }
  ],
  "sessions": [
    { "caller": "1001", "callee": "1002", "state": "Connected", "duration": "03:45" }
  ]
}
```

`sessions[].state` is one of `Invited`, `Connected`, `Busy`, `Unavailable`, `Cancel`,
`Bye`. `duration` is `MM:SS` or `HH:MM:SS`. A `dialplan` array lists rules **in evaluation
order** — first match wins, so the order is load-bearing.

### POST `/api/kill`

Disconnects a station **by extension**, removing its registration and terminating any
active calls involving it. The request is `application/x-www-form-urlencoded`, not JSON.

```http
POST /api/kill HTTP/1.1
Host: 192.168.4.1
Origin: http://192.168.4.1
Content-Type: application/x-www-form-urlencoded

extension=1001
```

**Response (200 OK):** `{ "status": "ok", "disconnected": "1001" }`
**Response (400 Bad Request):** `{ "error": "missing extension parameter" }`
**Response (401 / 403):** no valid session / same-origin or CSRF failure.

---

## 6. Scripted Access

A script must log in, capture the CSRF token, and send both the cookie and the header.
This is the OTA flow from `docs/OTA.md`:

```bash
DEVICE=http://192.168.4.1
JAR=$(mktemp)

# 1) Log in; capture the CSRF token from the response body.
LOGIN=$(curl -s -c "$JAR" -H "Origin: $DEVICE" \
             -d "pin=$ADMIN_PIN" "$DEVICE/api/admin/login")
CSRF=$(printf '%s' "$LOGIN" | sed -n 's/.*"csrf":"\([0-9a-f]*\)".*/\1/p')

# 2) Every mutating call sends the cookie AND the header.
curl -s -b "$JAR" \
     -H "Origin: $DEVICE" \
     -H "X-CSRF: $CSRF" \
     -H "Content-Type: application/octet-stream" \
     -X POST --data-binary @build/SipServer.bin \
     "$DEVICE/api/ota/upload"
```

> A script written against earlier firmware sends the cookie but no token, and now gets
> `403 {"error":"missing or invalid CSRF token"}`. Unprovisioned devices are unaffected —
> no session means no token to check.

---

## 7. Captive Portal Redirect

In onboarding mode the device answers all DNS queries with its own IP and returns
`302 Found` → `http://192.168.4.1/` for any `GET` whose `Host` is not `192.168.4.1`,
`localhost`, `pocketdial`, or the current DHCP-assigned address. This triggers the OS
captive-portal prompt.

---

## 8. Not Yet Implemented

| Feature | Status |
|---|---|
| Config import/export | Proposed (`docs/FEATURE_ROADMAP.md` §3.2 P0) |
| Prometheus-style `/metrics` | Proposed |
