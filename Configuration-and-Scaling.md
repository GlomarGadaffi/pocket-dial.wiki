# Configuration and Scaling

Pocket-Dial's concurrency limits are set entirely at compile time via three macros in `src/SIP/PoolConfig.hpp`.

## The Three Pool Macros

| Macro | Default | Controls |
|---|---|---|
| `POCKETDIAL_MAX_CLIENTS` | `32` | Maximum simultaneously registered SIP endpoints |
| `POCKETDIAL_MAX_SESSIONS` | `8` | Maximum concurrent call sessions (dialogs) |
| `POCKETDIAL_MSG_POOL` | `32` | Depth of the `SipSdpMessage` scratch pool |

Override them at build time with `-D` flags. Never edit `PoolConfig.hpp` directly.

## Per-Object RAM Cost

| Object | Heap owned | Budget per slot |
|---|---|---|
| `SipClient` | None | ~100 B |
| `Session` | ~40 B (Call-ID) | ~200 B |
| `SipSdpMessage` | ~600–900 B (full SIP+SDP packet buffer) | ~1 KB |

## Hardware Tiers

| Tier | Board | `MAX_CLIENTS` | `MAX_SESSIONS` | `MSG_POOL` | Pool RAM | Practical concurrent calls |
|---|---|---|---|---|---|---|
| **Pocket** | Generic ESP32 (Wi-Fi SoftAP) | 32 | 8 | 32 | ~37 KB | 6–8 calls, ~16 phones |
| **Office** | ESP32-S3 + PSRAM (JC3248W535) | 64 | 24 | 64 | ~90 KB | ~24 calls, 50+ phones |
| **Rack** | ESP32-S3 + W5500 PoE | 128 | 48 | 128 | ~180 KB | ~48 calls, 100+ phones |

> The SoftAP Wi-Fi driver caps associated stations at 10–16 regardless of `MAX_CLIENTS`. On the Pocket tier, the network is the bottleneck, not the pool.

## Build Commands by Tier

### Pocket (defaults)

```bash
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### Office

```bash
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=64 -DPOCKETDIAL_MAX_SESSIONS=24 -DPOCKETDIAL_MSG_POOL=64"
```

### Rack

```bash
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=128 -DPOCKETDIAL_MAX_SESSIONS=48 -DPOCKETDIAL_MSG_POOL=128"
```

## Graceful Degradation

| Pool exhausted | What happens |
|---|---|
| Client pool (REGISTER) | Evict oldest expired binding first. If every slot is live, reply `503`. Phone retries on next REGISTER refresh. |
| Session pool (INVITE) | Reply `503`. Caller hears fast-busy. Existing calls unaffected. |
| Message pool | Log `[WARNING] SIP Message pool exhausted! Fallback to heap allocation.` and serve the request from a one-off `std::make_shared`. Work is never refused. |

## lwIP UDP Buffer Tuning

> **Active issue:** [#78](https://github.com/GlomarGadaffi/pocket-dial/issues/78)

The default `CONFIG_LWIP_UDP_RECVMBOX_SIZE` is 6. When 30+ simultaneous REGISTER packets arrive, the queue overruns and packets are dropped.

**Workaround:** Add to `sdkconfig.defaults`:

```
CONFIG_LWIP_UDP_RECVMBOX_SIZE=32
CONFIG_LWIP_TCPIP_RECVMBOX_SIZE=32
```

RAM cost: negligible (~128 B).
