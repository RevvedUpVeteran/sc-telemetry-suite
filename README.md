# Star Citizen Telemetry, Hologram HUD, VoiceAttack & Keybind Suite
## Chadarius Package v1.0 (ASMBL Edition)

Welcome, Chad, and welcome to every pilot in ASMBL and beyond! This is a free community gift from **RevvedUpVeteran (Patrick Ryan)**: org-branded Star Citizen keybinds, a Stream Deck pack, a resizable Hologram HUD, a local Live Telemetry Bridge, and two-way VoiceAttack integration, all in one ready-to-gift `.zip`.

---

## Download

### [Download `Chadarius-Package-v1.0-ASMBL.zip` (25.4 MB) from Google Drive](https://drive.google.com/file/d/1JTwAJhS48LvKB_I3vIvIS1xaUuJAbehv/view?usp=sharing)

- Google Drive page (view / download): <https://drive.google.com/file/d/1JTwAJhS48LvKB_I3vIvIS1xaUuJAbehv/view?usp=sharing>
- Direct download: <https://drive.google.com/uc?export=download&id=1JTwAJhS48LvKB_I3vIvIS1xaUuJAbehv>
- Checksum file (`.sha256`): [Google Drive](https://drive.google.com/file/d/1XG0cvNFxv8iz0JgFrQsznK2CawLqv_tS/view?usp=sharing) or [in this repo](Chadarius-Package-v1.0-ASMBL.zip.sha256)

The `.zip` holds 44 files: the standalone `Chadarius-SC-Suite.exe`, the ASMBL Keybinds PDF and HTML chart, Hologram HUD pages (Slots A and D), `ASMBL-StreamDeck-XL.streamDeckProfile` plus 27 ASMBL icons, `Chadarius-ASMBL-VoiceAttack-Starter.vap`, the six guides in `docs/`, `LICENSE.txt` and `CREDITS.txt`.

---

## Verify Your Download (SHA-256)

| File | Size | SHA-256 |
|---|---|---|
| `Chadarius-Package-v1.0-ASMBL.zip` | 26,633,743 bytes (25.4 MB) | `ea36fc53d8935472bc2a6b0c41a25ff8565ba098c46facb5451f286c47e6e6a9` |
| `Chadarius-SC-Suite.exe` (inside the `.zip`) | about 23.9 MB | `8a0d08b4e041e591f494c802ac6c1def0af318485b6ff9b425e11e41448484f6` |

In PowerShell, from the folder holding the download:

```powershell
Get-FileHash .\Chadarius-Package-v1.0-ASMBL.zip -Algorithm SHA256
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
4. [04 — Hologram HUD & Layout Slots A–D](docs/04-HOLOGRAM-HUD-AND-SLOTS.md)
5. [05 — VoiceAttack & Local Telemetry API](docs/05-VOICEATTACK-AND-TELEMETRY-API.md) (includes the IT-pro developer reference)
6. [06 — Troubleshooting, FAQ & Credits](docs/06-TROUBLESHOOTING-AND-CREDITS.md)

Licence: [LICENSE.txt](LICENSE.txt) · Credits: [CREDITS.txt](CREDITS.txt)

---

## Copyright & Credits

**© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold.** All rights reserved.

A big thank-you to **BuzZz Killer** for freely sharing his Star Citizen keybinds with the community, including the Dual Virpil Constellation Alpha bindings this suite starts from.

The ASMBL logo is ASMBL's own artwork and is used here only for ASMBL packages.

This is an unofficial, fan-made Star Citizen community tool. It is not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries.
