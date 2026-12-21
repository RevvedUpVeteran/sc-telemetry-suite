# Star Citizen Telemetry, Hologram HUD, VoiceAttack & Keybind Suite
## Chadarius Package v1.2 (ASMBL Edition)

Welcome, Chad, and welcome to every pilot in ASMBL and beyond! This is a free community gift from **RevvedUpVeteran (Patrick Ryan)**: org-branded Star Citizen keybinds, a Stream Deck pack, a resizable Hologram HUD, a local Live Telemetry Bridge, and two-way VoiceAttack integration, all in one ready-to-gift `.zip`.

---

## What's New in v1.2

Built from Chad's feedback on Heading, SCM / Master Mode, and Speed Limiter telemetry:

- **Official Star Citizen 5.0 Read-Only gRPC Telemetry Client (`127.0.0.1:2942`).** Connects directly to CIG's official local SC 5.0 Telemetry API using the published `sc.game.telemetry.v1` Protocol Buffers (`authorization: Bearer <passphrase>`). Streams live compass heading, speed, master mode, speed limiter ON/OFF, flight settings, altitude, radar altitude, VSI, G-meter, boost, fuel, shields, and hull—with clean automatic fallback to `Game.log` or Demo Preview when the game is offline or unauthenticated.
- **0–360° Heading Compass Tape & Flight Instruments.** Added a centered dark-cockpit compass tape (`N / NE / E / SE / S / SW / W / NW` + bold `HDG` readout) to Combat & Flight (All-Panels Dashboard and Slot A), plus high-contrast **Flight Control Pills** (`SCM`/`NAV`, `LIMITER ON`/`OFF`, `CPLD`/`DECPL`, `G-SAFE`, `GEAR`, `VTOL`) and an **Instrument Strip** (`ALT`, `RAD ALT`, `VSI`, `G-METER`, `BOOST`).
- **In-Browser SC 5.0 Telemetry Setup Card (`Tools` / `Alt+5`).** Shows live connection status, a 1-click source switcher (`SC 5.0 API` / `Game.log` / `Demo Preview`), masked passphrase input saved only locally in `~/.sc-telemetry-suite/telemetry_config.json` (never logged, shared, or returned by the API), a **Test Connection** button, and a copyable `user.cfg` snippet.
- **VoiceAttack Spoken Readouts.** Added `GET /api/va/readout/heading`, `/api/va/readout/speed`, and `/api/va/readout/flight`, plus three new `.vap` commands (`HUD Report Heading`, `HUD Report Speed`, `HUD Report Flight Status`) using verified `Launch`/`Say` action types. Extended `POST /api/va/telemetry` to accept `heading`, `master_mode`, `speed_limiter_on`, `speed_limiter_target` (labelled external), `altitude`, `radar_altitude`, `vsi`, and `g_force`.
- **Bundled `hud-check` fix.** `Chadarius-SC-Suite.exe hud-check` now resolves its bundled `hud/` schema cleanly out of the box.

---

## What's New in v1.1

Built from Chad's pilot review of v1.0:

- **Dark high-contrast cockpit theme (default ON).** Near-solid dark charcoal cards, pure white text, bright labels, amber keybind badges and bright hull, shield and fuel bars, so the HUD is easy to read on a second monitor. A **High Contrast** button on the bottom bar switches back to the older Glass overlay look, and `?contrast=glass` opens straight into Glass.
- **All Panels dashboard (default in the browser).** The HUD now fills the whole window: a header bar plus three panels side by side (Combat & Flight, Industry & Systems, and the searchable Keybinds Reference). The single-corner slots A to D are still there. Switch with the bottom bar **All, A Combat, B Industry, C Stream, D Keybinds, Tools**, with **Alt+0** (All), **Alt+1** to **Alt+4** (A to D) and **Alt+5** (Tools), by voice (**"HUD All Panels"**), or with `?slot=ALL` / `?slot=A` ... `?slot=D`. For a single-corner OBS overlay use `?slot=A` (or B, C, D).
- **VoiceAttack import fix.** The v1.0 starter profile used `ExecuteApplication`, which is not a valid VoiceAttack action type, so VoiceAttack reported *"Instance validation error: 'ExecuteApplication' is not a valid value for ActionTypeEnum."* v1.1 writes `Launch`, the action type real VoiceAttack XML exports use to run an application (`powershell.exe` in `<Context>`, the command in `<Context2>`). The profile also adds the **"HUD All Panels"** command.
- **Stream Deck import fix.** The v1.0 `.streamDeckProfile` had an extra top-level `manifest.json` and a device name instead of Elgato's model ID, so Stream Deck imported nothing (no error, no new profile). v1.1 profiles follow a real Elgato Stream Deck export: one top-level `<UUID>.sdProfile/` folder, a profile `manifest.json` with `Device.Model` set to the Elgato model ID (XL `20GAT9901`, MK.2 `20GBA9901`), lowercase page UUIDs under `Pages`, and `Version` "3.0". Delete the old v1.0 profile file and import the v1.1 one.
- **Suite Tools tab in the web interface.** Click **Tools** (or press **Alt+5**) to run the command-line tools from the browser: Detect Rig & Devices, Check Swap Guard (js1/js2), Generate Keybinds PDF, Build Stream Deck Profile Pack, Build VoiceAttack .vap Pack, and Run XML Patch Diff. Built files go to `output\suite-tools` next to `Chadarius-SC-Suite.exe` and are offered as download links. If the HUD HTML is opened directly as a file, the tab says *"Start Chadarius-SC-Suite.exe to run local tools from the browser"*.

The v1.0 download stays available below for reference.

---

## Download

### v1.2 (current)

### [Download `Chadarius-Package-v1.2-ASMBL.zip` (32.6 MB) from Google Drive](https://drive.google.com/file/d/1XmrCsWsz6PFyIu2uBxH6nLf9PS8NnF3S/view?usp=sharing)

- Google Drive page (view / download): <https://drive.google.com/file/d/1XmrCsWsz6PFyIu2uBxH6nLf9PS8NnF3S/view?usp=sharing>
- Direct download: <https://drive.google.com/uc?export=download&id=1XmrCsWsz6PFyIu2uBxH6nLf9PS8NnF3S>
- Checksum file (`.sha256`): [Google Drive](https://drive.google.com/file/d/1mF-ttFlFYd1mb3fGVqaNGRVdQDk7qP0m/view?usp=sharing) · [GitHub](Chadarius-Package-v1.2-ASMBL.zip.sha256)
- SHA-256 (`Chadarius-Package-v1.2-ASMBL.zip`): `305975e9efc25fb38b7cf3acb1adc4924813e2df56175696eed29510795b0e47`
- SHA-256 (`Chadarius-SC-Suite.exe`): `16a656cfd4ba568b3f5fdf77c33f3d892ff648cce5192b35aa27c31fb984bfa2`

### v1.1 (previous)

### [Download `Chadarius-Package-v1.1-ASMBL.zip` (25.7 MB) from Google Drive](https://drive.google.com/file/d/1u6g_BVwghYm8Ri4jWRsFG3L38ETOqtMI/view?usp=sharing)

- Google Drive page (view / download): <https://drive.google.com/file/d/1u6g_BVwghYm8Ri4jWRsFG3L38ETOqtMI/view?usp=sharing>
- Direct download: <https://drive.google.com/uc?export=download&id=1u6g_BVwghYm8Ri4jWRsFG3L38ETOqtMI>
- Checksum file (`.sha256`): [Google Drive](https://drive.google.com/file/d/18I_Tj-OulO_khphkcOny8JZFMz_b9jJS/view?usp=sharing) or [in this repo](Chadarius-Package-v1.1-ASMBL.zip.sha256)

The `.zip` holds 45 files: the standalone `Chadarius-SC-Suite.exe`, the ASMBL Keybinds PDF and HTML chart, Hologram HUD pages (All Panels, Slots A and D), `ASMBL-StreamDeck-XL.streamDeckProfile` plus 27 ASMBL icons, `Chadarius-ASMBL-VoiceAttack-Starter.vap`, the six guides in `docs/`, `LICENSE.txt` and `CREDITS.txt`.

### v1.0 (previous)

### [Download `Chadarius-Package-v1.0-ASMBL.zip` (25.4 MB) from Google Drive](https://drive.google.com/file/d/1JTwAJhS48LvKB_I3vIvIS1xaUuJAbehv/view?usp=sharing)

- Google Drive page (view / download): <https://drive.google.com/file/d/1JTwAJhS48LvKB_I3vIvIS1xaUuJAbehv/view?usp=sharing>
- Direct download: <https://drive.google.com/uc?export=download&id=1JTwAJhS48LvKB_I3vIvIS1xaUuJAbehv>
- Checksum file (`.sha256`): [Google Drive](https://drive.google.com/file/d/1XG0cvNFxv8iz0JgFrQsznK2CawLqv_tS/view?usp=sharing) or [in this repo](Chadarius-Package-v1.0-ASMBL.zip.sha256)

The `.zip` holds 44 files: the standalone `Chadarius-SC-Suite.exe`, the ASMBL Keybinds PDF and HTML chart, Hologram HUD pages (Slots A and D), `ASMBL-StreamDeck-XL.streamDeckProfile` plus 27 ASMBL icons, `Chadarius-ASMBL-VoiceAttack-Starter.vap`, the six guides in `docs/`, `LICENSE.txt` and `CREDITS.txt`.

---

## Verify Your Download (SHA-256)

| File | Size | SHA-256 |
|---|---|---|
| `Chadarius-Package-v1.1-ASMBL.zip` | 26,943,840 bytes (25.7 MB) | `3d365e6026f107c979cf120e047daa16559a5bb252a8349391fa0dc098d085e0` |
| `Chadarius-SC-Suite.exe` v1.1 (inside the v1.1 `.zip`) | 25,038,871 bytes (about 23.9 MB) | `1e3cdf0155382df77afcf60c8ebdf381f35a0c68b7e8850049309ea696470bdf` |
| `Chadarius-Package-v1.0-ASMBL.zip` | 26,633,743 bytes (25.4 MB) | `ea36fc53d8935472bc2a6b0c41a25ff8565ba098c46facb5451f286c47e6e6a9` |
| `Chadarius-SC-Suite.exe` (inside the `.zip`) | about 23.9 MB | `8a0d08b4e041e591f494c802ac6c1def0af318485b6ff9b425e11e41448484f6` |

In PowerShell, from the folder holding the download:

```powershell
Get-FileHash .\Chadarius-Package-v1.1-ASMBL.zip -Algorithm SHA256
Get-FileHash .\Chadarius-SC-Suite.exe -Algorithm SHA256
```

The hash shown should match the table above exactly.

**Windows SmartScreen note:** this free tool is built without a paid Microsoft code-signing certificate, so the first time you run `Chadarius-SC-Suite.exe`, Windows may show *"Windows protected your PC"*. After checking the checksum, click **More info**, then **Run anyway**.

---

## What's Inside

- **No Python needed.** `Chadarius-SC-Suite.exe` is a standalone Windows program. Unzip and double-click.
- **Five independent wizard checkboxes.** Pick just one piece or any mix:
  1. **Keybinds PDF**: ASMBL-branded keybind chart built from your Star Citizen XML.
  2. **Stream Deck Pack**: importable `.streamDeckProfile` and ASMBL icons for Stream Deck MK.2, XL, Plus (4 dials) and Plus Plus, or skip Stream Deck entirely.
  3. **Hologram HUD (Slots A–D)**: Combat Cockpit, Hauling/Mining, Streamer Strip, and searchable Live XML Keybinds, switched with `Alt+1` to `Alt+4`, Stream Deck or voice.
  4. **Live Telemetry Bridge**: localhost-only server on port `8775` with read-only `Game.log` tailing and an OBS Browser Source.
  5. **VoiceAttack add-on**: optional, conflict-free starter profile whose commands all start with `HUD ...`.
- **vJoy / Joystick Gremlin auto-detection.** Rigs routed through vJoy and Joystick Gremlin (with HidHide) are recognized as `vJoy Device`, with the right *Swap Devices* guidance.
- **ASMBL Free macro hooks.** One-line calls let existing *Red Alert / Condition Red*, *Condition Yellow*, *Condition Green / Stand Down*, *Prepare for take off* and *Final approach* macros drive the Hologram HUD.
- **Zero overwrites.** Your live Star Citizen `actionmaps.xml`, `Game.log` and Elgato Stream Deck folders are only ever read, never changed.

---

## Guides

1. [01 — Quick Start](docs/01-QUICK-START.md)
2. [02 — Keybinds, XML Parsing & Patch Updates](docs/02-KEYBINDS-AND-PATCH-UPDATES.md)
3. [03 — Stream Deck Setup](docs/03-STREAM-DECK-SETUP.md)
4. [04 — Hologram HUD, All Panels, High Contrast, Suite Tools & Slots A–D](docs/04-HOLOGRAM-HUD-AND-SLOTS.md)
5. [05 — VoiceAttack & Local Telemetry API](docs/05-VOICEATTACK-AND-TELEMETRY-API.md) (includes the IT-pro developer reference)
6. [06 — Troubleshooting, FAQ & Credits](docs/06-TROUBLESHOOTING-AND-CREDITS.md)

Licence: [LICENSE.txt](LICENSE.txt) · Credits: [CREDITS.txt](CREDITS.txt)

---

## Copyright & Credits

**© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold.** All rights reserved.

A big thank-you to **BuzZz Killer** for freely sharing his Star Citizen keybinds with the community, including the Dual Virpil Constellation Alpha bindings this suite starts from.

The ASMBL logo is ASMBL's own artwork and is used here only for ASMBL packages.

This is an unofficial, fan-made Star Citizen community tool. It is not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries.
