# Building From Source

| Build path | When to use |
|---|---|
| ESP-IDF **v6.0 or later** | Production firmware for any supported ESP32 board. v6.0 is the enforced floor: `main/CMakeLists.txt` stops the build at configure time on anything older, because LEDC/GPIO/SPI/I2C were split out of the monolithic `driver` component after v5.2 and this project requires them by their split names. CI and the release workflow both build on v6.0.1. |
| Desktop CMake | Running the SIP engine on Linux, macOS, or Windows for testing or CI |

---

## ESP-IDF Build

### Choosing a transport

The build selects one hardware transport with `-D SIP_TRANSPORT=<value>`. **It defaults to `eth`**, so a display or Wi-Fi board needs the flag — this is the single most common first-build mistake.

| Value | Target hardware |
|---|---|
| `eth` | W5500 SPI Ethernet (LilyGO T-ETH-Elite pins by default). Add `-D PD_ETH_BOARD=waveshare` for the Waveshare ESP32-S3-ETH pin map. **The default** |
| `display` | Guition JC3248W535 touch display, SoftAP + LVGL + captive portal |
| `wifi` | Headless Wi-Fi SoftAP |
| `lan8720` | LAN8720 RMII Ethernet — **requires the classic ESP32's internal EMAC**; the build fails at configure time on any other target |

### Default build

```bash
git clone https://github.com/GlomarGadaffi/pocket-dial.git
cd pocket-dial
idf.py set-target esp32s3
idf.py -D SIP_TRANSPORT=display build
idf.py -p /dev/ttyUSB0 flash monitor
```

### Office tier (ESP32-S3 with PSRAM)

```bash
idf.py build \
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=64 -DPOCKETDIAL_MAX_SESSIONS=24"
```

Do not pass `-DPOCKETDIAL_MSG_POOL`. The pool size is derived from `MAX_CLIENTS` (84 at 64 clients), and a smaller value makes the board refuse SIP packets under load. See [docs/SCALING.md](https://github.com/GlomarGadaffi/pocket-dial/blob/main/docs/SCALING.md).

### Rack tier (W5500/PoE wired Ethernet)

```bash
idf.py build \
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=128 -DPOCKETDIAL_MAX_SESSIONS=48"
```

Leave `POCKETDIAL_MSG_POOL` unset here too (derived value 148).

### Constrained tier (classic ESP32, 4 MB flash, no PSRAM)

```bash
idf.py -B build_constrained -D SIP_TRANSPORT=lan8720 -D SIP_CONSTRAINED=1 -D SIP_OUTSIDE_LINE=anchor \
  -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.esp32_constrained" \
  set-target esp32 build
```

This profile sets its own small pool sizes and uses `partitions_4mb.csv`. `SIP_OUTSIDE_LINE=anchor` is mandatory with `SIP_CONSTRAINED`, and the build refuses it without `SIP_CONSTRAINED`.

### What a local build does not run

CI also runs static checks (cppcheck, clang-tidy), a re2c drift check and a task stack-depth gate. A local `idf.py build` runs none of them. ESP-IDF builds also expect full git history and tags, because the firmware version is derived from them.

### Registrar mode (security-relevant)

The registrar's admission mode (`learn` / `secure`) is a **runtime** NVS setting, not a build option. A board with no stored mode starts in `learn`; the open registrar is retired.

> **There is no compile-time switch for it.** The old `POCKETDIAL_OPEN_REGISTRAR` macro has been removed, so no compiler flag changes the mode. Earlier guidance on this wiki about `-UPOCKETDIAL_OPEN_REGISTRAR` never worked and no longer applies.

Set the mode from the dashboard's *Registration and Learn* panel, from `POST /api/registrar`, or — on a headless board, before first boot — from the browser flasher's flash-time `cfgseed` record. That last route requires **v1.4.1 or newer**: on v1.3.0 and v1.4.0 the value was written to NVS namespace `storage` while the registrar reads `pbxcfg`, so it did nothing ([#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151)). See [Security](Security#choosing-a-registrar-mode).

---

## Arduino IDE Build — removed in v1.4.0

`sketches/` was deleted ([#144](https://github.com/GlomarGadaffi/pocket-dial/issues/144)). It was a second, parallel build of the
same firmware that nothing verified, and it had not compiled since 2026-06-01, when
`HttpServer`'s third constructor parameter changed from a reference to a pointer. Nobody
noticed for three months, which is the clearest evidence available that nothing depended
on it.

It was removed by decision, not because it was unfixable: with arduino-cli 1.5.2 and ESP32
Arduino Core 3.3.11 a one-character fix gets **three of the five** sketches building for
`esp32:esp32:esp32s3`. The other two need a third-party display library and an unresolved
LAN8720 Ethernet issue ([#41](https://github.com/GlomarGadaffi/pocket-dial/issues/41), [#143](https://github.com/GlomarGadaffi/pocket-dial/issues/143)). Getting even that far
also needed two things the repo never carried: every `src/` subdirectory on the include
path, and a partition scheme larger than the 1.2 MB default. Keeping the path meant a
second toolchain in CI and in the contributor docs for something nothing shipped from.

Use the ESP-IDF build above.

---

## Desktop CMake Build

### Linux / macOS

Unset `IDF_PATH` first. If it is set (for example after sourcing `export.sh`), CMake configures the ESP-IDF build instead and the host `SipServer` target is not generated.

```bash
git clone https://github.com/GlomarGadaffi/pocket-dial.git
cd pocket-dial
unset IDF_PATH
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/SipServer --ip 127.0.0.1 --port 5060 --web 8080
```

### Windows

```powershell
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
.\build\Release\SipServer.exe --ip 127.0.0.1 --port 5060 --web 8080
```

### Office-tier pool sizes for desktop testing

```bash
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=64 -DPOCKETDIAL_MAX_SESSIONS=24"
cmake --build build
```

### Host test suite

CI runs the suite on Linux; Linux or WSL works. It also builds and runs natively on Windows since #1140 (test sockets bind loopback, so there is no firewall prompt). On the multi-config Visual Studio generator, add `-C Release` to `ctest`. Native Windows is not run in CI.

```bash
unset IDF_PATH
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build/tests --output-on-failure
```

`--test-dir build/tests` is required, because testing is enabled only inside `tests/`. OpenSSL is optional: without it the build still configures, and the five RS256 signing tests are skipped. Install `libssl-dev` (Debian/Ubuntu/WSL) or `brew install openssl` to run them.

---

## Repository Layout

```
/src/          Shared C++17 SIP engine, built for host and firmware (ESP_PLATFORM-guarded branches)
/main/         ESP-IDF entry points: esp_main.cpp (wifi), esp_main_eth.cpp (eth),
               esp_main_eth_lan8720.cpp (lan8720), esp_main_display.cpp (display)
/docs/         SCALING.md, HARDWARE.md, and other reference docs
/tests/        Host test suite (sip_parser_tests)
/tests/load/   Load and stress scripts (sip_stress.py, http_load.py, ...)
```
