# 01 — Quick Start (Chadarius Package · ASMBL (Assemble))

Welcome! This package gives you org-branded Star Citizen keybinds, Stream Deck assets, a resizable Hologram HUD, a local Telemetry Bridge, and VoiceAttack integration — **with zero Python installation required**.

## 1. Unzip & Try One Piece at a Time
Unzip the package into any normal folder (for example `C:\Users\<You>\Desktop\Chadarius Package\`).
Nothing here ever overwrites your live Star Citizen `actionmaps.xml` or your Elgato Stream Deck profiles. You can try just the PDF, just the Hologram HUD, just the Stream Deck pack, or the full VoiceAttack + Telemetry setup one piece at a time.

## 2. Launching `Chadarius-SC-Suite.exe` (No Python Needed)
Double-click `Chadarius-SC-Suite.exe` or run it from PowerShell / Command Prompt:
```powershell
.\Chadarius-SC-Suite.exe --help
.\Chadarius-SC-Suite.exe detect-rig --xml "path\to\your_actionmaps.xml"
.\Chadarius-SC-Suite.exe telemetry --xml "path\to\your_actionmaps.xml" --org asmbl-chad --simulate --port 8775
```
Then open `http://127.0.0.1:8775/` in any browser or add it as an OBS Browser Source.

## 3. Windows SmartScreen Note ("More info -> Run anyway")
Because this is a free community gift built without a paid Microsoft code-signing certificate, Windows Defender SmartScreen may show *"Windows protected your PC"* the very first time you run `Chadarius-SC-Suite.exe`.
1. Click **More info**.
2. Click **Run anyway**.

## 4. Verify File Integrity (SHA-256)
In PowerShell, run:
```powershell
Get-FileHash .\Chadarius-SC-Suite.exe -Algorithm SHA256
```
Expected SHA-256 (from the matching `.sha256` file): `1e3cdf0155382df77afcf60c8ebdf381f35a0c68b7e8850049309ea696470bdf`

## 5. Zero-Overwrite Guarantee
- Your live Star Citizen `actionmaps.xml` and `Game.log` are **read-only** inputs.
- Your live Elgato Stream Deck folder is **never** modified directly.
- Every staged bundle writes only into a brand-new, empty folder you choose.

---
© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold. All rights reserved. Special thanks to BuzZz Killer for his community Star Citizen keybinds.
