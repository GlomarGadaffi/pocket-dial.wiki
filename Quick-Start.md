# Quick Start

After completing this guide you will have a running Pocket-Dial SIP PBX and will have placed a call between two softphones — in under 15 minutes.

**Prerequisites:**
- [ ] An ESP32-S3 board with octal PSRAM (N8R8 / N16R8 class; see [Hardware Guide](Hardware-Guide))
- [ ] A USB-C data cable (not a charge-only cable)
- [ ] Python with `pip` installed (for esptool; manual route only)
- [ ] Two SIP softphones on devices that can join the same network as the board (Linphone, Zoiper, MicroSIP or Groundwire all have baseline configs in the repo's phone-compatibility notes)

---

## Step 1: Flash the Firmware

### The easy route: the browser flasher

The [browser flasher](https://glomargadaffi.github.io/pocket-dial/flasher/) installs
pocket-dial over USB from Chrome, Edge, or Opera on desktop — no esptool, no Python. It
reads back what is already on the board, fetches the release images itself, and preserves
NVS (saved Wi-Fi, admin credential, extensions) unless you tick *Erase the whole chip first*.
Nothing is uploaded anywhere.

Web Serial exists only in those browsers, on desktop — not Firefox, not Safari, not
mobile. Close anything holding the COM port (`idf.py monitor`, PuTTY, any serial terminal)
first.

> **Flash-time configuration:** a collapsed *Set Wi-Fi, AP security and SIP registrar mode
> while flashing* panel writes a settings seed to the board, so a headless `eth` / `wifi`
> board can be given its Wi-Fi mode, its WPA2 access-point passphrase, and its registrar
> mode at install time. It is **opt-in and off by default**: while unchecked the flasher
> touches no configuration, so reflashing a configured board never clobbers its passphrase.
> Every control has a *Leave as is* position.
>
> Flash-time seeding of the registrar mode works on v1.4.1 and newer. On v1.3.0 and v1.4.0
> that control silently did nothing ([#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151)),
> so if you seeded a mode on an older build, check `GET /api/registrar` rather than
> assuming it took.

### The manual route

Go to the [Releases page](https://github.com/GlomarGadaffi/pocket-dial/releases), pick a
release (pre-releases are marked), and download the assets for your hardware. Assets are
named by variant, for example `SipServer-esp32s3-wifi.bin`, `bootloader-esp32s3-wifi.bin`,
`partition-table-esp32s3-wifi.bin`, `ota_data_initial-esp32s3-wifi.bin` and
`flasher_args-esp32s3-wifi.json`:

| Hardware | Firmware variant |
|---|---|
| Guition JC3248W535 display board | `esp32s3-display` |
| LilyGO T-ETH-Elite (W5500) | `esp32s3-eth` |
| Any ESP32-S3 DevKit with octal PSRAM | `esp32s3-wifi` |

The published `esp32s3-eth` image is built for the LilyGO T-ETH-Elite. For a Waveshare
ESP32-S3-ETH, build from source with `-D PD_ETH_BOARD=waveshare` (see the repo's
`docs/HARDWARE.md`). There is no published image for the classic-ESP32 `lan8720`
transport.

The `flasher_args-<variant>.json` file gives the offsets and flash settings, and
`SHA256SUMS` covers every asset in the release.

---

## Step 2: Install esptool

Only needed for the manual route.

```bash
pip install esptool
esptool.py version
```

---

## Step 3: Write the Images

Connect your board via USB-C. If the board will not connect, hold BOOT while connecting to
force download mode.

```bash
esptool.py --chip esp32s3 --port /dev/ttyUSB0 --baud 460800 \
  write_flash --flash-mode dio --flash-freq 80m --flash-size 16MB \
  0x0     bootloader-esp32s3-wifi.bin \
  0x8000  partition-table-esp32s3-wifi.bin \
  0xf000  ota_data_initial-esp32s3-wifi.bin \
  0x20000 SipServer-esp32s3-wifi.bin
```

Swap `wifi` for your variant, and replace `/dev/ttyUSB0` with your serial port (`COM3` on
Windows, `/dev/cu.usbserial-*` on macOS). The offsets must match the ones in your
bundle's `flasher_args-<variant>.json`: the app lives in the `ota_0` slot at `0x20000`, and
the `ota_data_initial` image at `0xf000` points the bootloader at it. Writing the app at
any other offset will not boot.

After flashing, press RESET.

---

## Step 4: Join the Device's Network

**Wi-Fi and display builds** broadcast a Wi-Fi access point named **`esp32-sipserver`**.

- **Gateway / SIP server IP:** `192.168.4.1`
- **SIP port:** `5060` (UDP)
- **Open by default** — no passphrase

**The Ethernet build has no access point.** It joins your wired LAN by DHCP: find its
address in your router's DHCP table and use that wherever this guide says `192.168.4.1`.

WPA2 on the access point is available but **opt-in and off by default**, so an update
never strands a fleet of already-paired phones. If it has been switched on, the device
generates its own 20-character passphrase — see the passphrase-location table in
[Security](Security#where-to-find-the-passphrase).

> **Security note:** the open access point is intentional for lab and demo use, and it
> means anyone in radio range can join your network and see unencrypted signalling and
> media. Read the [Security](Security) page before deploying on any untrusted network.

---

## Step 5: Replace the Factory Login (required)

A new board ships with a well-known factory admin login so first contact needs no secret.
It is a username and password, not a PIN, and it is published in the repo's
`docs/FLASHING.md`. You must replace it before the board is useful:

- The dashboard answers on port 80 at all times. There is no timeout, no star-code and no
  window to open. A refused connection means a wrong address or a board still booting.
- Until the factory login is replaced, every admin route returns
  `403 {"error":"setup_required"}`. The only exception is `POST /api/admin/set-credential`.
- **On the `wifi` and `eth` builds the SIP registrar does not start until you do this.**
  Port 5060 is simply not listening, so no phone can register. If nothing is committed
  within 30 minutes the board reboots and waits again; that is by design, not a crash.
  The `display` build is not held back this way.

Open `http://192.168.4.1`, log in with the factory login, and set your own: a username and
a password of at least 8 characters. You can optionally set a separate DTMF admin PIN of
4 to 16 digits; it has no default and stays disabled until you set it. Command-line steps
are in the repo's `docs/SETUP_GUIDE.md`, section 3.

---

## Step 6: Register a Softphone

Create a new SIP account with these settings:

| Field | Value |
|---|---|
| SIP server / registrar | `192.168.4.1` (or the Ethernet board's LAN address) |
| Port | `5060` |
| Username | Any extension number (e.g. `1001`) |
| Password | Leave blank |
| Transport | UDP |

Leaving the password blank is correct on a new board. The registrar boots in **`learn`
mode**, which adopts a new phone on its first REGISTER without a challenge. Only in
**`secure`** mode does each extension need its real digest secret. See
[Security](Security#choosing-a-registrar-mode).

Register a second softphone with a different extension (e.g. `1002`). Do not use `777` or
`999` as extensions; they are reserved.

---

## Step 7: Make a Call

Dial `1002` from the `1001` softphone. For an ordinary extension-to-extension call, audio
flows directly between the two phones — the ESP32 never sees the RTP stream. (Calls to
the built-in services such as `440`, `555` and `888`, and outside calls through the 3CX anchor, do pass through the
board.)

### Built-in Test Extensions

| Dial | What happens |
|---|---|
| `777` | Echo test — the board hands your own audio address back to your phone, so you hear yourself |
| `999` | All-page broadcast — rings every other registered extension with intercom auto-answer headers |

---

## Step 8: Use the Web Dashboard

Navigate to `http://192.168.4.1` in a browser on the same network and log in to see
registered clients, active calls, and system stats.

## Step 9: Lock Down the Registrar (before real use)

Out of the box the registrar is in **`learn`** mode. There is no `open` mode; it has been
retired. Learn mode adopts unsecured phones without a challenge, so until you secure them
any device on the network can claim an extension. That is fine for the demo you just ran
and not fine for anything else.

Stay in `learn` mode. From the dashboard's *Registration and Learn* section, adopt phones
on a trusted network, check the adopted roster, and Forget anything you do not recognise.
Promoting a device to Secured, and the `secure` mode, both need a per-extension SIP secret
that the firmware cannot create yet, so they are not usable on a fresh board. See
[Security](Security#choosing-a-registrar-mode).

> Securing a device with no stored SIP secret is refused with a `409`, and switching to
> `secure` with nothing secured is refused too, because it would reject every phone at
> once. Only an explicit `confirm=LOCKOUT` overrides the second refusal, and it leaves you
> no working handset. On a headless board, you can set the mode at flash time instead.

---

## Next Steps

- [Security](Security) — turn on WPA2, choose a registrar mode, work the hardening checklist
- [API Reference](API-Reference) — the HTTP API, including scripted access with `X-CSRF`
- [Configuration & Scaling](Configuration-and-Scaling) — pool sizing for more phones
