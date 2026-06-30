# Security

Pocket-Dial ships with an intentionally open default configuration suitable for demos, classrooms, and isolated lab networks.

## Default Security Posture

| Component | Default | Risk |
|---|---|---|
| Wi-Fi AP | Open (no WPA2 password) | Anyone within radio range can join |
| SIP registrar | Open (`POCKETDIAL_OPEN_REGISTRAR` enabled) | Any SIP endpoint can register without a password |
| HTTP admin dashboard | No authentication | Anyone on the network can view registrations, active calls, and use call control endpoints |

**Appropriate for:** Isolated demo networks, classroom exercises, maker space experiments.

**NOT appropriate for:** Any network with untrusted users, deployments where call confidentiality matters, devices exposed to a public Wi-Fi or the internet.

## The Open Registrar Flag

`POCKETDIAL_OPEN_REGISTRAR` is defined in `src/SIP/RequestsHandler.hpp`. When set, the registrar accepts any `REGISTER` request without validating credentials.

To build a closed-registrar firmware today (note: authentication logic must also be implemented):

```bash
idf.py build \
  -DCMAKE_CXX_FLAGS="-UPOCKETDIAL_OPEN_REGISTRAR"
```

Tracked in [Issue #64](https://github.com/GlomarGadaffi/pocket-dial/issues/64).

## HTTP Admin Dashboard

The dashboard at `http://192.168.4.1/` is accessible to any device on the network without authentication. It exposes:

- Full list of registered SIP clients and their IP addresses
- Active call sessions and Call-IDs
- The `/api/kill` endpoint which can terminate any active call
- (Planned) OTA firmware update functionality

**Hardening recommendations:**
- Place the device behind a NAT or VLAN restricting dashboard access
- Enable HTTP basic authentication (not yet implemented in v1.2.0)
- Treat port 80 as an internal management interface, not a public service

## Network Exposure Checklist

- [ ] The SoftAP is protected with WPA2-PSK, or the device is on a wired VLAN with restricted access
- [ ] You understand that anyone on the network can register as any extension
- [ ] You understand that anyone on the network can view all active calls
- [ ] You understand that anyone on the network can terminate any active call via the API
- [ ] You have NOT exposed port 5060 or port 80 to the public internet

## Rate Limiting (DoS Mitigation)

A per-source-IP token bucket:

- **Burst allowance:** ~40 SIP packets
- **Sustained rate:** ~20 packets/second per source IP
- **In-memory bucket storage:** capped to prevent memory exhaustion from many unique attacking IPs

## Anchored Media and the Threat Model (opt-in, pending [PR #92](https://github.com/GlomarGadaffi/pocket-dial/pull/92))

The `AnchorClient`/`MediaBridge` extension point (see [Architecture](Architecture#anchored-media-opt-in)) does not change the default threat model — it ships unwired, and the only included implementation (`Loopback`) doesn't touch the network. If a fork wires it into call routing with a real connector, that connector inherits whatever credentials/trust the fork configures (see `TelephonyApiConfig`'s secret-handling notes in source) — that's the fork's threat model to own, not this repo's.

## Resolved Security Fixes (Historical)

| Fix | Description |
|---|---|
| Buffer overflow prevention | Replaced `strcpy` with bounded `strlcpy` throughout the SIP parsing path |
| AOR input validation | Address-of-Record fields validated against injection attacks |
| Rate-limit memory cap | In-memory per-IP bucket storage bounded |
| SIP header corruption | Header search restricted to header section to prevent accidental SDP body mutation |
