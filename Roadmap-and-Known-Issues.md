# Roadmap and Known Issues

**Last updated:** June 4, 2026

---

## Open Issues

### [#78](https://github.com/GlomarGadaffi/pocket-dial/issues/78) — Raise `CONFIG_LWIP_UDP_RECVMBOX_SIZE` to absorb SIP signaling bursts

**Priority:** High (blocks accurate load testing)

Load testing revealed the lwIP UDP receive mailbox defaults to only 6 messages deep. When 30+ parallel REGISTER requests arrive, packets are dropped before the SIP task ever sees them.

**Workaround:**
```
CONFIG_LWIP_UDP_RECVMBOX_SIZE=32
CONFIG_LWIP_TCPIP_RECVMBOX_SIZE=32
```

---

### [#79](https://github.com/GlomarGadaffi/pocket-dial/issues/79) — Multi-source-IP load test to find true SIP concurrency ceiling

**Priority:** Medium

All virtual UAs on a single load-test host share one source IP, so the per-IP rate limiter artificially caps single-host load tests. The true concurrency ceiling has not been measured.

---

### [#80](https://github.com/GlomarGadaffi/pocket-dial/issues/80) — SD card support on JC3248W535

**Priority:** Medium

The JC3248W535 includes an SD card reader, but the interface mode (SPI vs SDMMC) and GPIO pin assignments have not been confirmed from vendor documentation. Peripheral conflicts with QSPI panel bus, backlight LED, and touch I2C must be verified before implementation.

---

### [#44](https://github.com/GlomarGadaffi/pocket-dial/issues/44) — End-to-end SIP call test on JC3248W535 hardware

**Labels:** enhancement

Required test cases:
1. Register SIP softphones → verify registration in logs and dashboard
2. Place a call → verify both sides ring
3. Answer the call → verify RTP audio flows between phones
4. Validate 15-second keepalive / registration pruning
5. Confirm registration TTL expiry removes stale entries
6. Test `/api/kill` terminates an active call
7. Stress test with 10 concurrent clients

---

### [#41](https://github.com/GlomarGadaffi/pocket-dial/issues/41) — Arduino IDE platform detection guards need verification

**Risk:** Low

Guards were expanded from `#if defined(ESP_PLATFORM)` to include `|| defined(ESP32) || defined(ARDUINO)`. Not yet verified to compile under Arduino IDE.

---

### [#64](https://github.com/GlomarGadaffi/pocket-dial/issues/64) — Document open registrar and admin UI risks

**Priority:** High | **Labels:** security

`POCKETDIAL_OPEN_REGISTRAR` is enabled by default. The HTTP admin dashboard has no authentication. Neither risk is prominently documented in the README.

---

## Feature Backlog

### [#35](https://github.com/GlomarGadaffi/pocket-dial/issues/35) — Zero-Touch Phone Auto-Provisioning

Add a `/config` endpoint that generates standard provisioning configuration files for hardware VoIP phones (Yealink, Cisco, Grandstream).

### [#32](https://github.com/GlomarGadaffi/pocket-dial/issues/32) — Live SIP Tracer in Web Terminal

Add `trace on` / `trace off` commands to stream raw SIP packets to the CGA-style web terminal in real time.

### [#33](https://github.com/GlomarGadaffi/pocket-dial/issues/33) — PCAP Dump Endpoint for Wireshark

Add `GET /api/pcap` to download a buffer of recent SIP packets in standard PCAP format.

---

## Resolved Issues (Historical)

| Fix | Description |
|---|---|
| Mutex contention | Snapshot buffer pattern decouples HTTP polling from the SIP receiver |
| Core task split | Real-time SIP receiver on Core 1; HTTP server on Core 0 |
| Non-blocking sockets | Async thread dispatch replaces synchronous per-client handling |
| Pre-allocated pools | Zero heap allocation on the steady-state signaling path |
| Buffer overflow | `strcpy` replaced with `strlcpy` throughout SIP parsing |
| AOR input validation | Address-of-Record fields validated against injection |
| Rate-limit memory cap | Bounded in-memory per-IP bucket storage |
| SIP header scoping | Header search restricted to prevent SDP body mutation |
