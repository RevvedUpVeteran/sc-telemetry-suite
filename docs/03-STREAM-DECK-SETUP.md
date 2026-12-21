# 03 — Stream Deck Setup (ASMBL (Assemble))

Supported models:
- **Stream Deck MK.2** (5×3 = 15 keys)
- **Stream Deck XL** (8×4 = 32 keys)
- **Stream Deck +** (4×2 = 8 keys + **4 dials** + touch strip)
- **Stream Deck Plus Plus** (configurable multi-key / multi-dial)
- **None** (skip Stream Deck completely in the wizard)

## Importing `ASMBL-StreamDeck-XL.streamDeckProfile` Safely
1. **Back up first:** In the Elgato Stream Deck app, open **Settings -> Profiles**, right-click your current Star Citizen profile, and choose **Back Up All** (or Export).
2. **Import:** Double-click `ASMBL-StreamDeck-XL.streamDeckProfile` (or use **Profiles -> Import** in the Stream Deck app).
3. **v1.1 fix:** the v1.0 profile archive carried an extra top-level `manifest.json` and a device name instead of Elgato's model ID, so Stream Deck imported nothing (no error, no new profile). v1.1 profiles match a real Elgato export: one top-level `<UUID>.sdProfile/` folder, `Device.Model` set to the Elgato model ID (XL `20GAT9901`, MK.2 `20GBA9901`), lowercase page UUIDs in `Pages`, and `Version` "3.0". If you still have the v1.0 file, download the v1.1 package and import the new profile.
3. Elgato imports it as a **new profile** alongside your existing profiles — nothing is overwritten.
4. Custom 144×144 PNG icons are also included loose inside the `icons/` folder if you want to drop individual buttons onto your own existing deck layout.

## Switching HUD Slots from Stream Deck
You can assign any Stream Deck key to switch Hologram HUD slots (`A`–`D`) either via hotkey (`Alt+1` through `Alt+4`) or via a local POST call to `http://127.0.0.1:8775/api/slot`.

---
© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold. All rights reserved. Special thanks to BuzZz Killer for his community Star Citizen keybinds.
