# Hardware Guide

## Supported Boards at a Glance

| Board | MCU | Connectivity | Display | Use case |
|---|---|---|---|---|
| Guition JC3248W535 | ESP32-S3R8 | Wi-Fi (SoftAP or client) | 3.5" 320×480 QSPI TFT | Desk PBX, demo, classroom |
| Waveshare ESP32-S3-ETH | ESP32-S3R8 | W5500 SPI Ethernet + PoE | None (headless) | Office / rack deployment |
| LilyGO T-ETH-Lite W5500 | ESP32-S3 | W5500 SPI Ethernet | None (headless) | Office / rack deployment |
| LilyGO T-POE-Pro LAN8720 | ESP32-WROVER-E | LAN8720 RMII Ethernet + PoE | None (headless) | Legacy ESP32 deployment |
| Generic ESP32 / ESP32-S3 DevKit | ESP32 or ESP32-S3 | Wi-Fi SoftAP | None (headless) | Development, testing |

---

## 1. Guition JC3248W535 Smart Display

The reference hardware for the Pocket-Dial display build. Hardware-verified at v1.2.0.

This is the only build with a screen, which makes it the easiest place to read a generated WPA2 access-point passphrase — it is shown on the LVGL display during captive-portal onboarding. The display build can also boot into a separate onboarding access point named `My-Ap`, showing a join QR code, with a five-minute decay watchdog that reboots into standalone AP mode if nothing is confirmed.

**MCU:** ESP32-S3R8 (8 MB Octal PSRAM, 16 MB QSPI Flash)
**Display:** 3.5 inch, 320×480, AXS15231B QSPI controller
**Touch:** Capacitive, I2C bus
**Estimated cost:** ~$14.50

### Pin Map

| Signal | GPIO | Direction | Notes |
|---|---|---|---|
| `TFT_CS` | 45 | Output | Display SPI Chip Select |
| `TFT_SCK` | 47 | Output | Display SPI Clock |
| `TFT_D0` | 21 | Bidir | QSPI Data Line 0 |
| `TFT_D1` | 48 | Bidir | QSPI Data Line 1 |
| `TFT_D2` | 40 | Bidir | QSPI Data Line 2 |
| `TFT_D3` | 39 | Bidir | QSPI Data Line 3 |
| `TFT_BL` | 1 | Output | Backlight control (HIGH = on) |
| `TOUCH_SDA` | 4 | Bidir | Touch I2C SDA — requires 4.7 kΩ pull-up |
| `TOUCH_SCL` | 8 | Output | Touch I2C SCL — requires 4.7 kΩ pull-up |
| `TOUCH_RST` | 12 | Output | Touch controller reset |
| `TOUCH_INT` | 11 | Input | Touch controller interrupt |
| `BATTERY_ADC` | 5 | Analog in | ADC1_CH4, voltage divider |

> **PSRAM:** Enable Octal PSRAM at 80 MHz in `sdkconfig`. LVGL allocates two frame buffers of 307.2 KB each in `MALLOC_CAP_SPIRAM`. Keep SIP pool objects in internal SRAM.

> **SD card:** The JC3248W535 includes an SD card slot but firmware support is not yet implemented. Pinout must be confirmed from vendor documentation first. Tracked in [Issue #80](https://github.com/GlomarGadaffi/pocket-dial/issues/80).

---

## 2. Waveshare ESP32-S3-ETH (W5500 + PoE)

**MCU:** ESP32-S3R8
**Ethernet:** Wiznet W5500 via SPI2 at 36 MHz
**Estimated cost:** ~$18.90

### Pin Map

| Signal | GPIO | SPI signal |
|---|---|---|
| `W5500_SCLK` | 12 | SPI2 SCLK |
| `W5500_MISO` | 13 | SPI2 MISO |
| `W5500_MOSI` | 11 | SPI2 MOSI |
| `W5500_CS` | 10 | SPI2 CS |
| `W5500_INT` | 14 | Hardware interrupt |

---

## 3. LilyGO T-ETH-Lite W5500 (ESP32-S3)

**Estimated cost:** ~$15.50

### Pin Map

| Signal | GPIO |
|---|---|
| `W5500_SCLK` | 10 |
| `W5500_MISO` | 11 |
| `W5500_MOSI` | 12 |
| `W5500_CS` | 9 |
| `W5500_INT` | 13 |
| `W5500_RST` | 14 |

---

## 4. LilyGO T-POE-Pro LAN8720 (ESP32-WROVER-E)

Legacy ESP32 board using the internal Ethernet MAC with a LAN8720 RMII PHY.
**Estimated cost:** ~$19.90

### Pin Map

| Signal | GPIO | Notes |
|---|---|---|
| `ETH_MDC_PIN` | 23 | Management Data Clock |
| `ETH_MDIO_PIN` | 18 | Management Data I/O |
| `ETH_POWER_PIN` | 5 | Active-low reset + power enable |
| `ETH_CLK_MODE` | 17 | 50 MHz reference clock output |

---

## 5. Generic ESP32 / ESP32-S3 DevKit (Wi-Fi Only)

- **Wi-Fi mode:** SoftAP
- **SSID:** `esp32-sipserver` — **open by default**; WPA2 is available as an opt-in with a per-device generated passphrase (see [Security](Security#turning-on-softap-wpa2))
- **Gateway:** `192.168.4.1`
- **Channel:** 1
- **SoftAP client limit:** ~10–16 stations (ESP-IDF driver cap)
- **mDNS hostname:** `pocketdial.local`

> On headless boards there is no screen to read a generated WPA2 passphrase from. It is logged over serial at boot, readable from the dashboard once logged in as admin, and settable at flash time from the browser flasher.

---

## Bill of Materials

| Component | Qty | Est. unit price (USD) |
|---|---|---|
| Guition JC3248W535 | 1 | $14.50 |
| Waveshare ESP32-S3-ETH | 1 | $18.90 |
| LilyGO T-ETH-Lite S3 | 1 | $15.50 |
| LilyGO T-POE-Pro | 1 | $19.90 |
| Pull-up resistors (touch I2C) | 1 set | $0.10 |
| USB-C data cable | 1 | $2.00 |

## Assembly Notes

**Touch I2C Pull-Ups:** Many JC3248W535 clones omit the 4.7 kΩ pull-up resistors on GPIO 4 and 8. If the firmware crashes at panel initialization with I2C timeout errors, solder 4.7 kΩ resistors between each pin and the 3.3 V rail.

**W5500 SPI Routing:** Keep all SPI traces shorter than 5 cm. At 36 MHz, loose jumper wires on a breadboard frequently cause packet corruption — use a PCB or short, tightly-paired wires.
