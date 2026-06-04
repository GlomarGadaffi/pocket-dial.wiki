# Quick Start

After completing this guide you will have a running Pocket-Dial SIP PBX and will have placed a call between two softphones — in under 15 minutes.

**Prerequisites:**
- [ ] An ESP32-S3 board (see [Hardware Guide](Hardware-Guide))
- [ ] A USB-C data cable (not a charge-only cable)
- [ ] Python 3.8+ with `pip` installed (for esptool)
- [ ] Two SIP softphones on devices that can join the same Wi-Fi network (Linphone, Zoiper, or Telephone.app)

---

## Step 1: Download the Prebuilt Firmware

Go to the [v1.2.0 release page](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.2.0) and download the firmware bundle that matches your hardware:

| Hardware | Firmware variant |
|---|---|
| Guition JC3248W535 display board | `*-display-*` bundle |
| Waveshare ESP32-S3-ETH / LilyGO W5500 | `*-ethernet-*` bundle |
| Any generic ESP32-S3 DevKit | `*-wifi-*` bundle |

Each bundle contains bootloader, partition table, and application binaries, plus a flasher-args JSON file.

---

## Step 2: Install esptool

```bash
pip install esptool
esptool.py version
```

---

## Step 3: Flash the Firmware

Connect your board via USB-C. Put the board in download mode if needed (hold BOOT, press RESET, release BOOT).

```bash
esptool.py --chip esp32s3 --port /dev/ttyUSB0 --baud 460800 \
  write_flash --flash_mode dio --flash_freq 80m --flash_size 16MB \
  0x0000  bootloader.bin \
  0x8000  partition-table.bin \
  0x10000 pocket-dial.bin
```

Replace `/dev/ttyUSB0` with your serial port (`COM3` on Windows, `/dev/cu.usbserial-*` on macOS).

After flashing, press RESET. The board boots in roughly 3 seconds.

---

## Step 4: Join the Device's Network

The device broadcasts an open Wi-Fi access point named **`esp32-sipserver`**.

- **Gateway / SIP server IP:** `192.168.4.1`
- **SIP port:** `5060` (UDP)
- **No password** (open AP by default)

> **Security note:** The open AP and open registrar are intentional for lab and demo use. Read the [Security](Security) page before deploying on any untrusted network.

---

## Step 5: Register a Softphone

Create a new SIP account with these settings:

| Field | Value |
|---|---|
| SIP server / registrar | `192.168.4.1` |
| Port | `5060` |
| Username | Any extension number (e.g. `1001`) |
| Password | Leave blank |
| Transport | UDP |

Register a second softphone with a different extension (e.g. `1002`).

---

## Step 6: Make a Call

Dial `1002` from the `1001` softphone. Audio flows directly between the two phones — the ESP32 never sees the RTP stream.

### Built-in Test Extensions

| Dial | What happens |
|---|---|
| `777` | Echo test — everything you say is played back to you |
| `999` | Broadcast intercom — calls all registered extensions simultaneously |

---

## Step 7: Open the Web Dashboard

Navigate to `http://192.168.4.1` in a browser on the same network to see registered clients, active calls, and system stats.
