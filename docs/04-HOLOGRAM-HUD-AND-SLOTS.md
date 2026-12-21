# 04 — Hologram HUD & Layout Slots A–D (ASMBL (Assemble))

The Hologram HUD is a 100% offline, self-contained HTML overlay — no cloud servers, no login, no external CDNs.

## The Four Layout Slots
Switch anytime with clickable pills, **`Alt+1` through `Alt+4`**, Stream Deck, or **VoiceAttack**:
- **Slot A — Combat Cockpit:** shields (Front/Rear/Left/Right), hull %, speed & SCM/NAV mode, power triangle (WEP/ENG/SHD), alert banner, and compact combat keybinds.
- **Slot B — Hauling / Mining / Industry:** hydrogen & quantum fuel, quantum spool %, cargo %, current zone/route, and utility keybinds.
- **Slot C — Streamer / OBS Compact:** minimal bottom corner status strip with org badge and alert flash.
- **Slot D — Keybind Reference & Trainer:** live searchable, grouped keybinds pulled straight from your XML.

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
