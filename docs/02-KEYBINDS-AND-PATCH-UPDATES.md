# 02 — Keybinds, XML Parsing & Patch Updates (ASMBL (Assemble))

## Single Source of Truth
Your Star Citizen XML (`actionmaps.xml` or exported layout XML) drives everything automatically:
- The **Keybinds PDF** (`ASMBL-Dual-Virpil-Alpha-SC-5.0-Keybinds.pdf` or freshly generated from your own XML)
- **Hologram HUD Slot D** (searchable live keybind reference)
- **Stream Deck icons & profiles**
- **VoiceAttack `/api/va/keybind?action=...`** spoken lookup

## BuzZz Killer's In-Game Tilde (`~`) `js1`/`js2` Swap
If your left and right sticks were ever reversed in Star Citizen and you fixed them in-game using the tilde (`~`) console swap command (such as `pp_resortdevices joystick 1 2`), **you do not need to redo anything**:
- This suite reads your current XML read-only and respects your active `js1`/`js2` mapping automatically.
- Your live `actionmaps.xml` is never overwritten.
- If you ever want a swapped XML file for a fresh patch, the built-in **Swap Guard** (`swap-guard` command) writes only a separate copy plus a timestamped backup.

## When Star Citizen Drops a New Patch
Compare your previous XML against the new patch XML with:
```powershell
.\Chadarius-SC-Suite.exe diff --old old_layout.xml --new new_layout.xml
```
This prints a plain-English **"What Changed This Patch"** summary and lists free button slots.

---
© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold. All rights reserved. Special thanks to BuzZz Killer for his community Star Citizen keybinds.
