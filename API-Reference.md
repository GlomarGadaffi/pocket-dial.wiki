# API Reference

The HTTP dashboard runs on port 80 at the device's IP (`192.168.4.1` on SoftAP, or DHCP-assigned on Ethernet) — `8080` on the desktop build via `--web`. All endpoints are unauthenticated by default — see [Security](Security).

> **This page is a high-level summary.** The repo's `docs/API.md` is the maintained, detailed
> spec (request/response schemas, CSRF/same-origin rules, captive-portal redirect behavior) and
> is the source of truth if this page and the code disagree. It also doesn't yet catalog every
> endpoint the dashboard exposes — DND, call-forwarding, ring-group, and call-park management
> all have HTTP routes per `CLAUDE.md`'s description of the dashboard query API, not yet written
> up here in detail.

---

## Registrar & Session State

### GET `/api/clients`

Returns the current list of registered SIP clients.

**Response (200 OK):**

```json
[
  {
    "extension": "1001",
    "address": "192.168.4.10:5060",
    "expires_in_seconds": 42
  }
]
```

### GET `/api/sessions`

Returns the current list of active call sessions.

**Response (200 OK):**

```json
[
  {
    "call_id": "abc123@192.168.4.10",
    "caller": "1001",
    "callee": "1002",
    "state": "CONNECTED",
    "duration_seconds": 14
  }
]
```

---

## Call Control

### POST `/api/kill`

Terminates an active call session by Call-ID. The server sends BYE to both parties.

**Request body:**

```json
{
  "call_id": "abc123@192.168.4.10"
}
```

**Response (200 OK):** `{ "status": "terminated" }`
**Response (404 Not Found):** Call-ID not found.

---

## Web Terminal

The web dashboard includes a retro CGA-style terminal. Planned commands:

| Command | Status | Description |
|---|---|---|
| `trace on` | Planned ([Issue #32](https://github.com/GlomarGadaffi/pocket-dial/issues/32)) | Stream raw SIP packets to the terminal |
| `trace off` | Planned | Stop SIP packet streaming |

---

## Planned Endpoints

### GET `/config`

Zero-touch auto-provisioning for hardware VoIP phones (Yealink, Cisco, Grandstream). Planned — not yet implemented ([Issue #35](https://github.com/GlomarGadaffi/pocket-dial/issues/35)).

### GET `/api/pcap`

Downloads recent SIP/network packets in PCAP format for Wireshark analysis. Planned — not yet implemented ([Issue #33](https://github.com/GlomarGadaffi/pocket-dial/issues/33)).

### GET `/api/sd/status`

Returns SD card mount status. Planned — not yet implemented ([Issue #80](https://github.com/GlomarGadaffi/pocket-dial/issues/80)).

---

## OTA Update

The v1.2.0 release notes reference an OTA UI in the dashboard. Full authentication mechanism and firmware format are not yet documented publicly.
