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
3. Elgato imports it as a **new profile** alongside your existing profiles — nothing is overwritten.
4. Custom 144×144 PNG icons are also included loose inside the `icons/` folder if you want to drop individual buttons onto your own existing deck layout.

## Switching HUD Slots from Stream Deck
You can assign any Stream Deck key to switch Hologram HUD slots (`A`–`D`) either via hotkey (`Alt+1` through `Alt+4`) or via a local POST call to `http://127.0.0.1:8775/api/slot`.

---
© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold. All rights reserved. Special thanks to BuzZz Killer for his community Star Citizen keybinds.
