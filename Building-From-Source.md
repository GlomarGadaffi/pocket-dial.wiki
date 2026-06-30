# Building From Source

| Build path | When to use |
|---|---|
| ESP-IDF v5.1 - v6.0.1 | Production firmware for any supported ESP32 board |
| Arduino IDE | If you prefer Arduino over ESP-IDF |
| Desktop CMake | Running the SIP engine on Linux, macOS, or Windows for testing or CI |

---

## ESP-IDF Build

### Default build (Pocket tier)

```bash
git clone https://github.com/GlomarGadaffi/pocket-dial.git
cd pocket-dial
idf.py set-target esp32s3
idf.py build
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

---

## Arduino IDE Build

> **Status:** Arduino IDE platform detection guards have been added to `UdpServer`, `RequestsHandler`, `SipClient`, and `SipMessage`, but compilation under Arduino IDE has not yet been verified end-to-end. Track progress at [Issue #41](https://github.com/GlomarGadaffi/pocket-dial/issues/41).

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
