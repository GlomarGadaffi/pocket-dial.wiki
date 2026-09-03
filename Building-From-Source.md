# Building From Source

| Build path | When to use |
|---|---|
| ESP-IDF **v6.0 or later** | Production firmware for any supported ESP32 board. v6.0 is the enforced floor: `main/CMakeLists.txt` stops the build at configure time on anything older, because LEDC/GPIO/SPI/I2C were split out of the monolithic `driver` component after v5.2 and this project requires them by their split names. CI and the release workflow both build on v6.0.1. |
| Arduino IDE | If you prefer Arduino over ESP-IDF |
| Desktop CMake | Running the SIP engine on Linux, macOS, or Windows for testing or CI |

---

## ESP-IDF Build

### Choosing a transport

The build selects one hardware transport with `-D SIP_TRANSPORT=<value>`. **It defaults to `eth`**, so a display or Wi-Fi board needs the flag — this is the single most common first-build mistake.

| Value | Target hardware |
|---|---|
| `eth` | W5500 SPI Ethernet (LilyGO T-ETH-Elite pins by default; see `PD_ETH_BOARD`). **The default** |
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
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=64 -DPOCKETDIAL_MAX_SESSIONS=24 -DPOCKETDIAL_MSG_POOL=64"
```

### Rack tier (W5500/PoE wired Ethernet)

```bash
idf.py build \
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=128 -DPOCKETDIAL_MAX_SESSIONS=48 -DPOCKETDIAL_MSG_POOL=128"
```

### Registrar mode (security-relevant)

The registrar's admission mode (`open` / `learn` / `secure`) is a **runtime** NVS setting, not a build option.

> **Do not try to set it with a compiler flag.** `POCKETDIAL_OPEN_REGISTRAR` is `#define`d **unconditionally** at the top of `src/SIP/RequestsHandler.hpp`, so a `-UPOCKETDIAL_OPEN_REGISTRAR` on the command line is undone by the header and has no effect. Earlier guidance on this wiki recommended it; it never worked.

Set the mode from the dashboard's *Extension Registration & Onboarding* panel, from `POST /api/registrar`, or — on a headless board, before first boot — from the browser flasher's flash-time `cfgseed` record. See [Security](Security#choosing-a-registrar-mode).

---

## Arduino IDE Build

> **Status:** [Issue #41](https://github.com/GlomarGadaffi/pocket-dial/issues/41) is closed on the strength of a **static audit** of every platform guard — nobody has actually compiled this under Arduino IDE. `HttpServer` and `OtaUpdater` guard on `ESP_PLATFORM` alone with no `ESP32`/`ARDUINO` fallback, and both are compiled into every sketch. Against the documented minimum (**ESP32 Arduino Core ≥ 3.0**, built as an ESP-IDF component, which does define `ESP_PLATFORM`) that is fine; on a 2.x core it would not be. Install a 3.x core, and treat this path as unverified.

1. Install Arduino IDE 2.x and the `esp32` board package from Espressif
2. Open the sketch from `/sketches/` for your board
3. Set the board to **ESP32S3 Dev Module**
4. Set PSRAM to **OPI PSRAM** for the JC3248W535
5. Click **Verify** before flashing

The expanded platform detection guard:

```cpp
// Before (ESP-IDF only):
#if defined(ESP_PLATFORM)

// After (ESP-IDF + Arduino IDE):
#if defined(ESP_PLATFORM) || defined(ESP32) || defined(ARDUINO)
```

---

## Desktop CMake Build

### Linux / macOS

```bash
git clone https://github.com/GlomarGadaffi/pocket-dial.git
cd pocket-dial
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
  -DCMAKE_CXX_FLAGS="-DPOCKETDIAL_MAX_CLIENTS=64 -DPOCKETDIAL_MAX_SESSIONS=24 -DPOCKETDIAL_MSG_POOL=64"
cmake --build build
```

---

## Repository Layout

```
/src/          Core cross-platform SIP engine (C++17, no ESP-IDF dependency)
/main/         ESP32-S3 entry points, FreeRTOS task setup, driver initialization
/sketches/     Arduino IDE sketch templates for each supported board
/docs/         SCALING.md, HARDWARE.md, and other reference docs
/tests/load/   Stress test scripts and findings (STRESS_FINDINGS.md)
ISSUES.md      Architectural roadmap and resolved issue log
```
