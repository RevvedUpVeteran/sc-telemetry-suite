# 06 — Troubleshooting, FAQ & Credits (Chadarius Package)

## Common Questions & Quick Fixes
- **Port 8775 already in use?** Pass any free port with `--port`, for example:
  ```powershell
  .\Chadarius-SC-Suite.exe telemetry --xml your.xml --org asmbl-chad --port 8785
  ```
- **Windows SmartScreen warning on first run?** Normal for an unsigned free community tool. Click **More info -> Run anyway** after verifying the `.sha256` checksum.
- **Game.log not found?** Start with `--simulate` to test offline, or point `--game-log` at your actual `StarCitizen\LIVE\Game.log`. The bridge opens `Game.log` strictly read-only.
- **HUD looks too small or too big on your monitor?** Drag the **Scale** slider in the bottom-right HUD control bar (goes from `0.5×` up to `2.0×`).
- **Will this touch my live Star Citizen or Elgato files?** Never. All reads are read-only, and staging refuses to write into Star Citizen or Elgato directories.

## Licence & Credits
- **Copyright & Ownership:** © 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold. All rights reserved. Special thanks to BuzZz Killer for his community Star Citizen keybinds.
- **Distribution:** Free to use and share as a non-commercial community gift. Never sold.
- **Keybinds Credit:** Huge thank-you to **BuzZz Killer** for generously sharing his Star Citizen Dual Virpil / joystick keybind profiles with the community.

---
© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold. All rights reserved. Special thanks to BuzZz Killer for his community Star Citizen keybinds.
