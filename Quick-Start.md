# Quick Start

After completing this guide you will have a running Pocket-Dial SIP PBX and will have placed a call between two softphones — in under 15 minutes.

**Prerequisites:**
- [ ] An ESP32-S3 board (see [Hardware Guide](Hardware-Guide))
- [ ] A USB-C data cable (not a charge-only cable)
- [ ] Python 3.8+ with `pip` installed (for esptool)
- [ ] Two SIP softphones on devices that can join the same Wi-Fi network (Linphone, Zoiper, or Telephone.app)

---

## Step 1: Flash the Firmware

### The easy route: the browser flasher

The [browser flasher](https://glomargadaffi.github.io/pocket-dial/flasher/) installs
pocket-dial over USB from Chrome, Edge, or Opera on desktop — no esptool, no Python. It
reads back what is already on the board, fetches the release images itself, and preserves
NVS (saved Wi-Fi, admin PIN, extensions) unless you tick *Erase the whole chip first*.
Nothing is uploaded anywhere.

Web Serial exists only in those browsers, on desktop — not Firefox, not Safari, not
mobile. Close anything holding the COM port (`idf.py monitor`, PuTTY, any serial terminal)
first.

> **Flash-time configuration** (shipped in v1.3.0; it did not actually write anything
> until the manifest fix — see the note below):
> a collapsed *Set Wi-Fi and AP security while flashing* panel writes a settings seed to
> the board, so a headless `eth` / `wifi` board can be given its Wi-Fi mode, its WPA2
> access-point passphrase, and its **registrar mode** at install time — the only place a
> human ever sees a generated passphrase, or can pick a registrar mode, on a board with no
> screen before first boot. (The registrar-mode control needs **v1.4.1 or newer**; see the
> second note below.) It is **opt-in and off by default**: while
> unchecked the flasher writes nothing there, so reflashing a configured board never
> clobbers its passphrase. Every control has a *Leave as is* position.
>
> **It did not work before v1.4.0.** The release workflow's manifest generator compared
> partition magic against `0xAA50` where the little-endian read is `0x50AA`, so the
> `cfgseed_offset` field was silently omitted from every manifest ever generated, and the
> flasher — reading a missing offset as "this release predates flash-time configuration" —
> warned and wrote nothing. The v1.3.0 manifest has since been backfilled in place, so the
> Wi-Fi mode, AP security and passphrase fields work on both v1.3.0 and v1.4.0 today —
> confirmed on hardware by dumping NVS off a board after flashing.
>
> **The registrar-mode control needs v1.4.1 or newer** ([#151](https://github.com/GlomarGadaffi/pocket-dial/issues/151)). On v1.3.0
> and v1.4.0 the seed wrote `reg_mode` into NVS namespace `storage` while the registrar reads
> `pbxcfg`, so that one control silently did nothing and the board came up `open` regardless.
> If you seeded a mode at flash time on an older build, check `GET /api/registrar` rather
> than assuming it took.

### The manual route

Go to the [v1.4.0 release page](https://github.com/GlomarGadaffi/pocket-dial/releases/tag/v1.4.0) and download the firmware bundle
that matches your hardware. Bundles are named `<chip>-<transport>`:

| Hardware | Firmware variant |
|---|---|
| Guition JC3248W535 display board | `esp32s3-display` |
| Waveshare ESP32-S3-ETH / LilyGO T-ETH-Elite (W5500) | `esp32s3-eth` |
| Any generic ESP32-S3 DevKit | `esp32s3-wifi` |

Each bundle contains bootloader, partition table, OTA data and application binaries, plus a
`flasher_args-<variant>.json` giving the offsets and flash settings. `SHA256SUMS` covers
every asset in the release.

---

## Step 2: Install esptool

Only needed for the manual route.

```bash
pip install esptool
esptool.py version
```

---

## Step 3: Write the Images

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

The device broadcasts a Wi-Fi access point named **`esp32-sipserver`**.

- **Gateway / SIP server IP:** `192.168.4.1`
- **SIP port:** `5060` (UDP)
- **Open by default** — no passphrase

WPA2 on the access point is available but **opt-in and off by default**, so an update
never strands a fleet of already-paired phones. If it has been switched on, the device
generates its own 20-character passphrase — see the passphrase-location table in
[Security](Security#where-to-find-the-passphrase).

> **Security note:** the open AP and the open registrar are intentional for lab and demo
> use, and they mean anyone in radio range can join, register as any extension, and record
> call audio. Read the [Security](Security) page before deploying on any untrusted
> network.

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

Leaving the password blank is correct because the registrar ships in **`open` mode** and
challenges nothing — any device on the network can register as any extension. Once you
move it to `learn` or `secure`, each extension needs its real digest secret here. See
[Security](Security#choosing-a-registrar-mode).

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

Navigate to `http://192.168.4.1` in a browser on the same network to see registered
clients, active calls, and system stats. A device with no admin PIN set serves this
unconditionally.

## Step 8: Set the Admin PIN — and Know What It Changes

Set an admin PIN from the dashboard. Use **≥6 alphanumeric characters**, not four digits,
and **not one beginning `4887`** (that prefix is reserved for the DTMF star-code and is
rejected).

> **Read this before you walk away.** Setting the PIN switches the device to a
> **dark-by-default** admin plane: about **10 minutes** later the HTTP socket closes
> entirely and `http://192.168.4.1` stops responding. That is the design, not a fault —
> it means an attacker cannot even reach the login page to start guessing.

To open the dashboard again, do one of:

| To reopen | How |
|---|---|
| From a phone | Dial **`*4887`** from the admin extension (default `1001`) while it is registered. The call's source IP must match the registration's |
| Before the window closes | Click *Keep open* in the dashboard, which extends it by an hour |

Calls, registrations, and the SIP service are entirely unaffected — only the admin
interface goes dark. Full detail in [Security](Security#dark-by-default-http).

---

## Step 9: Lock Down the Registrar (before real use)

Out of the box the registrar is in **`open` mode** — it challenges nothing, so anyone who
can reach port 5060 can register as any extension and can tear down calls. That is fine
for the demo you just ran and not fine for anything else.

The path, from the dashboard's *Extension Registration & Onboarding* panel:

1. Switch to **`learn`** and let your phones register — they are adopted trust-on-first-use, keyed by MAC.
2. Check the adopted roster and **Secure** each device you recognise. Forget anything you don't.
3. Switch to **`secure`**, which digest-challenges every registration from then on.

> Do not skip step 2. Switching straight to `secure` with nothing secured is refused with
> a `409` for good reason — it would reject every phone at once and leave you no working
> handset. On a headless board, set the mode at flash time instead; there is no screen to
> drive the dashboard from on first boot.

---

## Next Steps

- [Security](Security) — turn on WPA2, choose a registrar mode, work the hardening checklist
- [API Reference](API-Reference) — the HTTP API, including scripted access with `X-CSRF`
- [Configuration & Scaling](Configuration-and-Scaling) — pool sizing for more phones
