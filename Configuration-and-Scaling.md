# Configuration and Scaling

Pocket-Dial's concurrency limits are set at compile time by macros in `src/SIP/PoolConfig.hpp`. Three of them size the main object pools. The SIP transaction layer and the BLF subscription table add more RAM, covered below.

## The Pool Macros

| Macro | Default | Controls |
|---|---|---|
| `POCKETDIAL_MAX_CLIENTS` | `32` | Maximum simultaneously registered SIP endpoints |
| `POCKETDIAL_MAX_SESSIONS` | `8` | Maximum concurrent call sessions (dialogs) |
| `POCKETDIAL_MSG_POOL` | derived: `MAX_CLIENTS + MAX_SUBSCRIPTIONS + 4` (52 at defaults) | Depth of the `SipSdpMessage` scratch pool |
| `POCKETDIAL_MAX_SUBSCRIPTIONS` | `16` | Concurrent BLF/presence subscriptions |

Override them at build time with `-D` flags. Never edit `PoolConfig.hpp` directly.

Leave `POCKETDIAL_MSG_POOL` unset. It tracks `MAX_CLIENTS` automatically, and a smaller value under-sizes the NOTIFY and all-page fan-out it is sized for. The header says subscriptions should stay at or below the message pool depth.

The transaction pools are also macros: `POCKETDIAL_MAX_TRANSACTIONS` (`2*SESSIONS + SUBSCRIPTIONS + 8`, 40 at defaults), `POCKETDIAL_MAX_SERVER_TRANSACTIONS` (`SESSIONS + 8`, 16 at defaults) and `POCKETDIAL_TX_MSG_BYTES` (1500). The full list of knobs is in `src/SIP/PoolConfig.hpp`; `docs/SCALING.md` in the repo has the derivations.

## Per-Object RAM Cost

These are rounded-up estimates, not measured `sizeof` values.

| Object | Heap owned | Budget per slot |
|---|---|---|
| `SipClient` | None | ~100 B |
| `Session` | ~40 B (Call-ID) | ~200 B |
| `SipSdpMessage` | ~600-900 B (full SIP+SDP packet buffer) | ~1 KB |
| `SipTransaction` | None (inline 1500 B retransmit buffer) | ~1.75 KB |

The transaction pools are the largest single term, ahead of the message pool. Each pooled message can also keep header-line buffers between uses (`POCKETDIAL_KEPT_LINE_BYTES`, 8192 by default, 4096 on the constrained build), up to about 12.5 KB per slot; the totals below do not include them.

## Hardware Tiers

| Tier | Board | `MAX_CLIENTS` | `MAX_SESSIONS` | Msg pool | Static pool RAM | Practical concurrent calls |
|---|---|---|---|---|---|---|
| **Constrained** | Classic ESP32, 4 MB flash, no PSRAM | 8 | 4 | 8 | not budgeted here | See `docs/SCALING.md` |
| **Pocket** | ESP32-S3 with octal PSRAM (Wi-Fi SoftAP) | 32 | 8 | 52 (derived) | ~156 KB | Up to 5 phone-to-phone calls, ~10 phones |
| **Office** | ESP32-S3 + PSRAM (JC3248W535) | 64 | 24 | 84 (derived) | ~280 KB | ~24 calls, 50+ phones |
| **Rack** | ESP32-S3 + W5500 PoE | 128 | 48 | 148 (derived) | ~480 KB | ~48 calls, 100+ phones |

The Office and Rack values are recommendations; no hardware run record for them is kept in the repo. Re-derive the RAM column if the macros change.

> The firmware sets the SoftAP to 10 associated stations (`main/esp_main.cpp:39`). On the Pocket tier, the network is the bottleneck, not the pool.

### Constrained build

`SIP_CONSTRAINED` (see `main/CMakeLists.txt`) sets 8 clients, 4 sessions, a message pool of 8 and a 4 KB kept-line limit. It turns off conference, multicast paging, MWI, inbound trunk calls, the trunk wire log and the trunk/SMTP/E911/admin section of the config backup. It requires the 3CX anchor as the outside-line path (`SIP_OUTSIDE_LINE=anchor`). The 4 MB app slot is nearly full, and CI fails the build if the free margin drops below 32 KiB (`tools/ci/app_slot_margin.py`). Note that the constrained message pool (8) is smaller than the default subscription table (16), which goes against the sizing rule in `PoolConfig.hpp`.

## Build Commands by Tier

### Pocket (defaults)

```bash
# Host build (tests/CI)
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build

# ESP-IDF firmware
idf.py build
```

### Office

```bash
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=64 -DPOCKETDIAL_MAX_SESSIONS=24"
```

### Rack

```bash
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=128 -DPOCKETDIAL_MAX_SESSIONS=48"
```

Do not pass `-DPOCKETDIAL_MSG_POOL` on these tiers. The derived value (84 and 148) is already correct. For firmware, pass the same flags through `idf.py build -DCMAKE_CXX_FLAGS=...`.

## Graceful Degradation

| Pool exhausted | What happens |
|---|---|
| Client pool (REGISTER) | Reuse the existing binding, then a free slot, then evict the first expired binding in pool order (not necessarily the oldest). An expired binding still on a live call is kept. If every slot is live, reply `503`. Phone retries on its next REGISTER refresh. |
| Session pool (INVITE) | Reply `503`. Caller hears fast-busy. Existing calls unaffected. If the message pool is also empty, the INVITE is dropped instead. |
| Message pool | The request is refused. There is no heap fallback (#409). The packet is dropped and the peer retransmits. Logs `[WARNING] SIP Message pool exhausted (N total)! Refusing (no heap fallback, #409).` (rate-limited to 1 in 100) and counts it as `msgPoolRefusals` in `/api/status`. |

## lwIP UDP Buffer Tuning

> Issue [#78](https://github.com/GlomarGadaffi/pocket-dial/issues/78) is closed. You no longer have to apply this yourself.

The ESP-IDF default `CONFIG_LWIP_UDP_RECVMBOX_SIZE` is 6. When 30+ simultaneous REGISTER packets arrive the queue overruns and packets are dropped at the lwIP layer, before the SIP task ever sees them. The repo reports 30 parallel REGISTERs getting zero responses while the same REGISTER sent singly succeeded; that run record is not kept in the tree.

`sdkconfig.defaults` now ships:

```
CONFIG_LWIP_UDP_RECVMBOX_SIZE=32
CONFIG_LWIP_TCPIP_RECVMBOX_SIZE=32
```

RAM cost: a few KB, against roughly 200 KB free internal RAM on a standard board (an estimate from the v1.2.0 size analysis).

> **The constrained profile deliberately keeps 6.** `sdkconfig.defaults.esp32_constrained` (4 MB flash, no PSRAM) is layered on top of this file and holds the IDF default, so a constrained build still needs the burst behavior taken into account. That profile also disables IPv6 (`CONFIG_LWIP_IPV6=n`).
