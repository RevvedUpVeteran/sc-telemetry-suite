# 04 — Hologram HUD & Layout Slots A–D (ASMBL (Assemble))

The Hologram HUD is a 100% offline, self-contained HTML overlay — no cloud servers, no login, no external CDNs.

## The Four Layout Slots
Switch anytime with clickable pills, **`Alt+1` through `Alt+4`**, Stream Deck, or **VoiceAttack**:
- **Slot A — Combat Cockpit:** shields (Front/Rear/Left/Right), hull %, speed & SCM/NAV mode, power triangle (WEP/ENG/SHD), alert banner, and compact combat keybinds.
- **Slot B — Hauling / Mining / Industry:** hydrogen & quantum fuel, quantum spool %, cargo %, current zone/route, and utility keybinds.
- **Slot C — Streamer / OBS Compact:** minimal bottom corner status strip with org badge and alert flash.
- **Slot D — Keybind Reference & Trainer:** live searchable, grouped keybinds pulled straight from your XML.

## v1.1 — All Panels Dashboard (default in the browser) & High Contrast
- **All Panels Dashboard (ALL)** is the new default view when you open the HUD in a normal browser (`http://127.0.0.1:8775/`). It fills the whole window with a header bar (org logo and name, Ship, Location, Speed, LIVE/PREVIEW indicator and the alert banner) plus three panels side by side: **Combat & Flight** (speed, flight mode, hull, 4-face shields, power WEP/ENG/SHD, combat keybinds), **Industry & Systems** (hydrogen and quantum fuel, quantum spool, cargo, zone/route, utility keybinds) and the **searchable Keybinds Reference**. Nothing is hidden in a corner.
- **Single-corner overlay slots A–D** are still one click away for OBS or in-game corners.
- Switch views with the bottom-bar buttons **All, A Combat, B Industry, C Stream, D Keybinds, Tools**, with hotkeys **Alt+0 = All**, **Alt+1 to Alt+4 = A to D**, **Alt+5 = Tools**, by voice (**"HUD All Panels"**), or with a URL: `?slot=ALL`, `?slot=A`, `?slot=B`, `?slot=C`, `?slot=D`, `?slot=TOOLS`.
- **OBS Browser Source:** use `http://127.0.0.1:8775/?slot=A` (or B, C, D) for a single-corner overlay. Add `&contrast=glass` for the see-through glass look, e.g. `http://127.0.0.1:8775/?slot=C&contrast=glass`.
- **High Contrast cockpit theme (default ON):** near-solid dark charcoal cards, pure white text, bright labels, amber keybind badges and bright hull/shield/fuel bars, for easy reading on a second monitor. Click **High Contrast** on the bottom bar to switch to the older Glass overlay look, or open with `?contrast=glass`.

## v1.1 — Suite Tools tab
Click **Tools** (or press Alt+5) to run the suite's command-line tools from the browser: **Detect Rig & Devices**, **Check Swap Guard (js1/js2)**, **Generate Keybinds PDF**, **Build Stream Deck Profile Pack**, **Build VoiceAttack .vap Pack** and **Run XML Patch Diff**. Built files are saved to the `output\suite-tools` folder next to `Chadarius-SC-Suite.exe` and offered as download links. If you opened the HUD HTML directly as a file, the tab shows: *"Start Chadarius-SC-Suite.exe to run local tools from the browser"*.

## On-HUD Controls
- **Opacity slider:** dial the glass translucency from subtle cockpit tint to crisp solid.
- **Scale slider (up to 2×):** auto-scales for 1080p, 27" (`2560×1440`), and 49" ultrawide (`5120×1440`), and lets you enlarge or shrink the card anytime.
- **Alert-Only mode:** hides routine telemetry and pops the HUD forward only when a warning or danger alert fires.

## OBS Browser Source Setup
1. Start the local bridge: `.\Chadarius-SC-Suite.exe telemetry --xml your.xml --org asmbl-chad --port 8775`
2. In OBS, add a **Browser Source** pointing to `http://127.0.0.1:8775/`.
3. Set width/height to match your canvas (e.g. `1920×1080` or `2560×1440`). The background is transparent automatically when served live.

---
© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold. All rights reserved. Special thanks to BuzZz Killer for his community Star Citizen keybinds.


## v1.2 Flight Instruments & SC 5.0 Telemetry
- **0-360° Heading Compass Tape** (`HDG`) at the top of Combat & Flight (All-Panels Dashboard and Slot A).
- **Flight Control Pills:** `SCM`/`NAV` Master Mode, `LIMITER ON/OFF` (plus optional external target via API), `CPLD`/`DECPL`, `G-SAFE`, `GEAR`, `VTOL`.
- **Instrument Strip:** `ALT`, `RAD ALT`, `VSI`, `G-METER`, and `BOOST` reserves.
- **In-Browser SC 5.0 Setup (`Tools` / `Alt+5`):** Enter your Star Citizen 5.0 Comms passphrase (masked, saved only locally in `~/.sc-telemetry-suite/telemetry_config.json`), test `127.0.0.1:2942`, copy the `user.cfg` snippet, or switch between `SC 5.0 API`, `Game.log`, and `Demo Preview`.
