# Hardware Guide

Every ESP32-S3 image needs a module with **octal PSRAM** (the "R8" class, such as ESP32-S3-WROOM-1 N8R8 or N16R8). An S3 module without PSRAM panics in the bootloader, before any log line appears. There is no no-PSRAM S3 build. The only image without PSRAM is the classic-ESP32 LAN8720 build (section 5), which you build from source.

## Supported Boards at a Glance

| Board | MCU | Connectivity | Display | Release image | Use case |
|---|---|---|---|---|---|
| Guition JC3248W535 | ESP32-S3 (octal PSRAM) | Wi-Fi (SoftAP or client) | 3.5" 320×480 QSPI TFT | `esp32s3-display` | Desk PBX, demo, classroom |
| LilyGO T-ETH-ELITE S3 | ESP32-S3-WROOM-1 (octal PSRAM) | W5500 SPI Ethernet + PoE, microSD | None (headless) | `esp32s3-eth` (default `eth` board) | Office / rack deployment |
| Waveshare ESP32-S3-ETH | ESP32-S3 (octal PSRAM) | W5500 SPI Ethernet + PoE | None (headless) | None: build from source | Office / rack deployment |
| LilyGO T-Internet-COM (LAN8720) | Classic ESP32 | LAN8720 RMII Ethernet + PoE | None (headless) | None: build from source | Older boards you already own |
| Any ESP32-S3 board with octal PSRAM | ESP32-S3 | Wi-Fi SoftAP | None (headless) | `esp32s3-wifi` | Development, testing |

The LilyGO T-ETH-Lite is not supported. The build does not accept it, so earlier versions of this page that listed it were wrong.

Releases publish three images named `SipServer-<variant>.bin`: `esp32s3-eth`, `esp32s3-wifi` and `esp32s3-display`. The browser flasher serves the same three.

## Choosing a build

You pick the board with two CMake variables:

- `-D SIP_TRANSPORT=<eth|lan8720|wifi|display>`: `eth` is the default.
- `-D PD_ETH_BOARD=<elite|waveshare>`: only read for `eth`. `elite` is the default. Any other value stops configure with a fatal error.

Building for a Waveshare board without `-D PD_ETH_BOARD=waveshare` flashes the Elite pin map. A wrong W5500 pin map is not a soft failure: the Ethernet driver times out at install, the boot aborts, and the board sits in a reset loop with no network to diagnose it over.

---

## 1. Guition JC3248W535 Smart Display

The reference hardware for the display build.

This is the only build with a screen, which makes it the easiest place to read a generated WPA2 access-point passphrase. It is shown on the LVGL display during captive-portal onboarding. The display build can also boot into a separate onboarding access point named `My-Ap`, showing a join QR code, with a five-minute decay watchdog that reboots into standalone AP mode if nothing is confirmed.

**Flash and PSRAM (firmware configuration):** octal PSRAM at 80 MHz, 16 MB flash in QIO mode
**Display:** 3.5 inch, 320×480, AXS15231B QSPI controller
**Touch:** capacitive, I2C bus 0, polled

### Pin Map

| Signal | GPIO | Direction | Notes |
|---|---|---|---|
| `TFT_CS` | 45 | Output | Display SPI chip select |
| `TFT_SCK` | 47 | Output | Display SPI clock |
| `TFT_D0` | 21 | Bidir | QSPI data line 0 |
| `TFT_D1` | 48 | Bidir | QSPI data line 1 |
| `TFT_D2` | 40 | Bidir | QSPI data line 2 |
| `TFT_D3` | 39 | Bidir | QSPI data line 3 |
| `TFT_BL` | 1 | Output | Backlight, driven by LEDC PWM (5 kHz, full duty). It is not a plain on/off pin: a bare GPIO high leaves the backlight dim |
| `TFT_TE` | 38 | Input | Tearing-effect (vblank) line from the panel |
| `TOUCH_SDA` | 4 | Bidir | Touch I2C SDA |
| `TOUCH_SCL` | 8 | Output | Touch I2C SCL |
| `TOUCH_RST` | not routed | n/a | The firmware passes `GPIO_NUM_NC` |
| `TOUCH_INT` | not routed | n/a | The firmware passes `GPIO_NUM_NC`; touch is polled |
| `BATTERY_ADC` | 5 | Analog in | Hardware divider only. No firmware reads it |

> **Warning:** GPIO 11 and 12 are the microSD CMD and CLK lines on this board. They are not touch pins. Do not wire touch lines to them.

> **Display memory:** The panel garbles on partial writes, so LVGL runs in full-refresh mode with one full-screen 320×480 draw buffer (307.2 KB) allocated in PSRAM. Flushes go out through a small internal DMA band buffer, because the SPI master cannot DMA from PSRAM. The firmware does not use double-buffered or partial flushing.

> **SD card:** The JC3248W535 may include a microSD slot, but the firmware has no SD support on this build. [docs/HARDWARE.md](https://github.com/GlomarGadaffi/pocket-dial/blob/main/docs/HARDWARE.md) records the candidate pins and what is still unconfirmed. Tracked in [Issue #80](https://github.com/GlomarGadaffi/pocket-dial/issues/80).

---

## 2. LilyGO T-ETH-ELITE S3 (W5500 + PoE): default `eth` board

The board behind the `esp32s3-eth` release image and the default for `SIP_TRANSPORT=eth`. It is an ESP32-S3-WROOM-1 carrier with a W5500 SPI Ethernet controller, 802.3af PoE and a microSD slot.

Build from source with `idf.py -D SIP_TRANSPORT=eth build`. `PD_ETH_BOARD` defaults to `elite`.

**Ethernet:** Wiznet W5500 on SPI2 at 40 MHz. 80 MHz fails at driver install on this pin map, and any request from 40 to 79 MHz runs at 40.

### Pin Map

| Signal | GPIO | SPI signal |
|---|---|---|
| `W5500_SCLK` | 48 | SPI2 SCLK |
| `W5500_MISO` | 47 | SPI2 MISO |
| `W5500_MOSI` | 21 | SPI2 MOSI |
| `W5500_CS` | 45 | SPI2 CS |
| `W5500_INT` | 14 | Hardware interrupt |
| `W5500_RST` | not wired | Reset is by SPI soft command |

### microSD

The slot is on a second SPI bus (SPI3), so it never contends with the W5500. It is mounted at `/sdcard` during boot.

| Signal | GPIO |
|---|---|
| `SD_MISO` | 9 |
| `SD_MOSI` | 11 |
| `SD_SCLK` | 10 |
| `SD_CS` | 12 |

The SD stack is linked for the Elite only. On the Waveshare these GPIOs are the W5500's own pins. Use a FAT32 card: ESP-IDF's FatFs does not mount exFAT, which is how cards over 32 GB usually ship.

---

## 3. Waveshare ESP32-S3-ETH (W5500 + PoE)

**Ethernet:** Wiznet W5500 on SPI2 at 40 MHz.
**Release image:** none. The `esp32s3-eth` image is the T-ETH-ELITE. Build from source with `-D SIP_TRANSPORT=eth -D PD_ETH_BOARD=waveshare`. No SD support is built for this board.

### Pin Map

| Signal | GPIO | SPI signal |
|---|---|---|
| `W5500_SCLK` | 13 | SPI2 SCLK |
| `W5500_MISO` | 12 | SPI2 MISO |
| `W5500_MOSI` | 11 | SPI2 MOSI |
| `W5500_CS` | 14 | SPI2 CS |
| `W5500_INT` | 10 | Hardware interrupt |
| `W5500_RST` | 9 | Reset (this board wires a real reset line) |

---

## 4. Not supported: LilyGO T-ETH-Lite

The T-ETH-Lite W5500 is not a buildable target. `PD_ETH_BOARD` accepts only `elite` and `waveshare`. No pin map for it exists in the firmware, so this page no longer lists one. If you want it added, open an issue.

---

## 5. LilyGO T-Internet-COM (LAN8720), classic ESP32

A classic-ESP32 board that uses the internal Ethernet MAC with a LAN8720 RMII PHY. The firmware names it the T-Internet-COM and takes the pins from that board's reference config. [HARDWARE_SELECTION.md](https://github.com/GlomarGadaffi/pocket-dial/blob/main/docs/HARDWARE_SELECTION.md) calls it the T-POE-Pro. The repo does not show whether these are one board, so check the name and the pin map against your board before relying on it.

**Target:** the classic ESP32 only (`idf.py set-target esp32`). CMake stops at configure time on any other target.
**Release image:** none. Build from source. The profile in `sdkconfig.defaults.esp32_constrained` is the no-PSRAM, 4 MB flash, IPv4-only build:

```bash
idf.py -B build_constrained -D SIP_TRANSPORT=lan8720 -D SIP_CONSTRAINED=1 \
       -D SIP_OUTSIDE_LINE=anchor \
       -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.esp32_constrained" \
       set-target esp32 build
```

### Pin Map

| Signal | GPIO | Notes |
|---|---|---|
| `ETH_MDC` | 23 | Management data clock |
| `ETH_MDIO` | 18 | Management data I/O |
| `LAN8720_POWER` | 4 | PHY power enable, driven HIGH before init |
| RMII clock | 0 | 50 MHz reference clock output (`EMAC_CLK_OUT`) |
| PHY address | 0 | |
| PHY reset | not driven | GPIO 5 is believed to be the 4G modem reset on this board, not the PHY's |

GPIO 0 is also a boot-strapping pin. If flashing becomes flaky, hold BOOT during the esptool sync.

---

## 6. Wi-Fi only (any ESP32-S3 with octal PSRAM)

You can run the `wifi` image on any ESP32-S3 board whose module has octal PSRAM, for example an ESP32-S3-WROOM-1 N8R8 or N16R8 dev board. Modules sold without the R suffix (N8, N16) have no PSRAM and will not boot this image. Classic ESP32 boards are not supported by the Wi-Fi image.

- **Wi-Fi mode:** SoftAP
- **SSID:** `esp32-sipserver`, **open by default**. WPA2 is available as an opt-in with a per-device generated passphrase (see [Security](Security#turning-on-softap-wpa2))
- **Gateway:** `192.168.4.1`
- **Channel:** 1
- **SoftAP client limit:** 10 stations
- **mDNS hostname:** `pocketdial.local` by default

> On headless boards there is no screen to read a generated WPA2 passphrase from. When WPA2 is on, the passphrase is logged over serial at boot. An admin can also read it from the dashboard after logging in, and you can set it at flash time from the browser flasher.

---

## Flash layout (16 MB S3 images)

The image uses two 6 MB OTA slots, a 128 KB core-dump partition, a raw `prompts` partition, and a 4 KB `cfgseed` partition at the top of flash where the browser flasher writes its settings. A board flashed before `cfgseed` existed simply has no seed partition. That is normal. The 4 MB LAN8720 profile uses its own table with two 1.9 MB OTA slots and a core-dump partition.

---

## Bill of Materials

Prices are rough vendor estimates and not checked against the repo.

| Component | Qty | Est. unit price (USD) |
|---|---|---|
| Guition JC3248W535 | 1 | $14.50 |
| LilyGO T-ETH-ELITE S3 | 1 | $21.90 |
| Waveshare ESP32-S3-ETH | 1 | $18.90 |
| LAN8720 board (T-Internet-COM / T-POE-Pro) | 1 | $19.90 |
| USB-C data cable | 1 | $2.00 |

## Assembly Notes

**Touch I2C pull-ups:** The firmware enables only the ESP32's weak internal pull-up on the touch bus. Many JC3248W535 clones also omit external pull-ups on GPIO 4 and 8. If the firmware crashes at panel initialization with I2C timeout errors, solder 4.7 kΩ resistors between each pin and the 3.3 V rail.

**W5500 SPI routing:** Keep SPI traces short, under about 5 cm. At 40 MHz, loose jumper wires on a breadboard frequently cause packet corruption. Use a PCB or short, tightly-paired wires.

**PoE and USB on the Elite:** Power the board only from active 802.3af or 802.3at equipment, not passive injectors. Leave the OTG switch off whenever a computer is attached. This comes from the board schematic, which is not in the repo.
