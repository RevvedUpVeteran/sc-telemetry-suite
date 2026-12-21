# 05 — VoiceAttack & Local Telemetry API (ASMBL (Assemble))

Zero HCS monthly subscription required! This suite talks two-way with **VoiceAttack** over `http://127.0.0.1:8775` (localhost-only — never exposed to the internet).

## 1. Import the Starter Profile (`Chadarius-ASMBL-VoiceAttack-Starter.vap`)
1. Open **VoiceAttack**.
2. Click **Import Profile** and select `Chadarius-ASMBL-VoiceAttack-Starter.vap`.

**v1.1 fix:** the v1.0 starter profile used `ExecuteApplication`, which is not a valid VoiceAttack action type, so VoiceAttack showed *"Instance validation error: 'ExecuteApplication' is not a valid value for ActionTypeEnum."* v1.1 uses `Launch` (the action type real VoiceAttack XML exports use for "Run an application"), with `powershell.exe` in `<Context>` and the command in `<Context2>`. It also adds the **"HUD All Panels"** command.
3. Start the local bridge:
   ```powershell
   .\Chadarius-SC-Suite.exe telemetry --xml your.xml --org asmbl-chad --simulate --port 8775
   ```
   (Or pass `--game-log "C:\Program Files\Roberts Space Industries\StarCitizen\LIVE\Game.log"` for read-only live log tailing.)

### Included Voice Commands
| Say This | Action |
|---|---|
| *"Combat HUD"* | Switches to **Slot A** |
| *"Mining HUD"* / *"Hauling HUD"* | Switches to **Slot B** |
| *"Streamer HUD"* | Switches to **Slot C** |
| *"Keybind HUD"* / *"Show my keybinds"* | Switches to **Slot D** |
| *"Alerts only"* / *"Normal HUD"* | Toggles Alert-Only mode |
| *"Status report"* | Speaks `/api/va/summary` |
| *"Shield check"* | Speaks `/api/va/shields` |
| *"Location check"* / *"Alert check"* | Speaks `/api/va/location` or `/api/va/alerts` |

## 2. Full Local API Reference (`http://127.0.0.1:8775`)

### Read Endpoints (Plain Text for VoiceAttack TTS)
- `GET /api/va/summary` — spoken ship, mode, speed, average shields, hull, active slot, and alert.
- `GET /api/va/shields` — spoken front/rear/left/right shield percentages.
- `GET /api/va/ship` — spoken ship name, flight mode, speed, and hull %.
- `GET /api/va/location` — spoken current zone/location.
- `GET /api/va/alerts` — spoken alert status.
- `GET /api/va/keybind?action=quantum` — searches your XML bindings and speaks which stick/button it is bound to.

### Read Endpoints (JSON & Live Stream)
- `GET /api/state` — full JSON state (telemetry, slot, display_mode, theme, bindings summary).
- `GET /api/events` — Server-Sent Events (SSE) stream pushing instant HUD updates.

### Write Endpoints (Drive the HUD from Your Own VoiceAttack Scripts!)
- `POST /api/slot` — switch layout or mode:
  ```json
  {"slot": "B", "display_mode": "active"}
  ```
- `POST /api/va/telemetry` — push live telemetry fields from your own VoiceAttack scripts straight onto the Hologram HUD (merges with current state and pushes via SSE immediately):
  ```json
  {
    "ship": "Drake Corsair",
    "speed": 420,
    "mode": "SCM",
    "hull": 88,
    "shields": {"front": 95, "rear": 70, "left": 55, "right": 90},
    "location": "Stanton - Yela",
    "alert": {"level": "warn", "text": "SHIELDS LOW - LEFT FACE"},
    "custom": {"target": "Hammerhead"}
  }
  ```


## 2b. Hooking into ASMBL Free Macros

`Chadarius-ASMBL-VoiceAttack-Starter.vap` is an optional add-on. Its spoken phrases all start with **HUD** (`HUD Combat`, `HUD Mining`, `HUD Hauling`, `HUD Streamer`, `HUD Keybinds`, `HUD Alerts Only`, `HUD Normal`, `HUD Status Report`, `HUD Shield Check`), so importing it next to `ASMBL Free-Profile.vap` and `ASMBL Init.vap` does not collide with existing macros such as *Red Alert / Battle Stations / Condition Red*, *Condition Yellow*, *Condition Green / Stand Down*, *Prepare for take off* or *Final approach*.

To drive the Hologram HUD from those existing macros, add one **Execute an External Application** action (or one line in an inline function) to the macro:

| Existing ASMBL Free macro | Add this one-line call | Result |
|---|---|---|
| *Red Alert / Battle Stations / Condition Red* | `POST http://127.0.0.1:8775/api/slot` body `{"slot":"A"}` | Combat Cockpit (Slot A) |
| *Condition Yellow* | `POST http://127.0.0.1:8775/api/slot` body `{"display_mode":"alert_only"}` | Alert-Only mode |
| *Condition Green / Stand Down* | `POST http://127.0.0.1:8775/api/slot` body `{"display_mode":"active"}` | Normal HUD |
| *Prepare for take off* | `POST http://127.0.0.1:8775/api/va/telemetry` body `{"alert":{"level":"ok","text":"READY FOR TAKE OFF"}}` | HUD alert banner cleared / ready |
| *Final approach* | `POST http://127.0.0.1:8775/api/slot` body `{"slot":"B"}` | Hauling / landing view (Slot B) |

PowerShell form of the one-liner (External Application: `powershell.exe`, arguments as below):

```powershell
-NoProfile -WindowStyle Hidden -Command "Invoke-RestMethod -Uri 'http://127.0.0.1:8775/api/slot' -Method Post -ContentType 'application/json' -Body '{\"slot\":\"A\"}' | Out-Null"
```

VoiceAttack inline C# form:

```csharp
using System.Net.Http;
using System.Text;
public class VAInline {
    public void main() {
        new HttpClient().PostAsync("http://127.0.0.1:8775/api/slot",
            new StringContent("{\"slot\":\"A\"}", Encoding.UTF8, "application/json")).Wait();
    }
}
```

## 3. IT-Pro / Developer Reference (Plug In Your Own VoiceAttack Scripts)

> **The starter `Chadarius-ASMBL-VoiceAttack-Starter.vap` profile is 100% optional.** If you already write your own VoiceAttack commands, inline C# functions, or PowerShell/Python telemetry scripts, you can ignore the starter `.vap` completely and talk straight to `http://127.0.0.1:8775`.

### Endpoint Summary & Content Types
| Method & Path | Content-Type | Purpose |
|---|---|---|
| `GET /api/state` | `application/json` | Full live snapshot (slot, display_mode, telemetry, theme, bindings_summary, version) |
| `GET /api/events` | `text/event-stream` | Server-Sent Events (SSE) stream; emits `data: <state JSON>` on every change |
| `GET /api/va/summary` | `text/plain` | Spoken one-sentence ship/mode/speed/shields/hull/slot summary |
| `GET /api/va/shields` | `text/plain` | Spoken Front/Rear/Left/Right shield percentages |
| `GET /api/va/ship` | `text/plain` | Spoken ship name, flight mode, speed, hull % |
| `GET /api/va/location` | `text/plain` | Spoken current zone / jurisdiction |
| `GET /api/va/alerts` | `text/plain` | Spoken active alert or nominal status |
| `GET /api/va/keybind?action=<q>` | `text/plain` | Spoken XML keybind lookup (e.g. `?action=quantum`) |
| `POST /api/slot` | `application/json` | Switch HUD slot (`A`–`D`) and/or `display_mode` (`active` / `alert_only`) |
| `POST /api/va/telemetry` | `application/json` | Merge custom telemetry fields into live HUD state and broadcast via SSE |

### Exact JSON Schemas

**`GET /api/state` (Response 200)**
```json
{
  "slot": "A",
  "display_mode": "active",
  "telemetry": {
    "ship": "Drake Corsair",
    "location": "Stanton - Port Olisar",
    "speed": 320.0,
    "flight_mode": "SCM",
    "hull": 100.0,
    "shields": {"front": 100.0, "rear": 80.0, "left": 100.0, "right": 88.0},
    "power": {"weapons": 30, "engines": 40, "shields": 30},
    "fuel": {"hydrogen": 100.0, "quantum": 100.0},
    "quantum_spool": 0,
    "cargo": 0.0,
    "alert": {"level": "ok", "text": "All systems nominal"},
    "custom": {},
    "source": "simulated"
  },
  "theme": {"id": "asmbl-chad", "org_name": "ASMBL (Assemble)"},
  "bindings_summary": {"profile_name": "BK_DualAlpha_5-0", "bound": 217},
  "version": 1,
  "server_time": "2026-12-21T12:00:00"
}
```

**`POST /api/va/telemetry` (Request Body — all fields optional, partial merge)**
```json
{
  "ship": "Anvil F7C Hornet",
  "speed": 485,
  "mode": "SCM",
  "hull": 91,
  "shields": {"front": 100, "rear": 85, "left": 40, "right": 92},
  "location": "Stanton - Yela",
  "alert": {"level": "warn", "text": "LEFT SHIELD LOW"},
  "custom": {"target": "Cutlass Black", "va_script": "chad-v1"}
}
```
*(Returns HTTP 200 with the full updated `/api/state` JSON, or HTTP 400 on malformed JSON.)*

### Quick Examples (curl, PowerShell & VoiceAttack)

**curl — Read plain-text TTS & SSE stream:**
```bash
curl -s "http://127.0.0.1:8775/api/va/summary"
curl -s "http://127.0.0.1:8775/api/va/keybind?action=quantum"
curl -sN "http://127.0.0.1:8775/api/events"
```

**curl — Push custom telemetry & switch slot:**
```bash
curl -s -X POST "http://127.0.0.1:8775/api/slot" -H "Content-Type: application/json" -d '{"slot":"B"}'
curl -s -X POST "http://127.0.0.1:8775/api/va/telemetry" -H "Content-Type: application/json" -d '{"ship":"Drake Corsair","speed":510,"mode":"NAV","hull":96}'
```

**PowerShell — Read & Push from a script:**
```powershell
$summary = Invoke-RestMethod "http://127.0.0.1:8775/api/va/summary"
$payload = @{ ship="Drake Corsair"; speed=420; mode="SCM"; shields=@{ left=45 }; alert=@{ level="warn"; text="LEFT SHIELD LOW" } } | ConvertTo-Json -Depth 4
Invoke-RestMethod "http://127.0.0.1:8775/api/va/telemetry" -Method Post -ContentType "application/json" -Body $payload
```

**VoiceAttack Inline Function (C#) — Push telemetry straight from VoiceAttack variables:**
```csharp
using System.Net.Http;
using System.Text;
public class VAInline {
    static readonly HttpClient http = new HttpClient();
    public void main() {
        string ship = VA.GetText("sc_ship") ?? "Drake Corsair";
        string json = "{\"ship\":\"" + ship + "\",\"alert\":{\"level\":\"warn\",\"text\":\"VA TELEMETRY ACTIVE\"}}";
        http.PostAsync("http://127.0.0.1:8775/api/va/telemetry", new StringContent(json, Encoding.UTF8, "application/json")).Wait();
        string spoken = http.GetStringAsync("http://127.0.0.1:8775/api/va/summary").Result;
        VA.SetText("sc_va_response", spoken);
    }
}
```

---
© 2026 RevvedUpVeteran (Patrick Ryan) — Free Community Gift, Never Sold. All rights reserved. Special thanks to BuzZz Killer for his community Star Citizen keybinds.


## v1.2 Star Citizen 5.0 gRPC Telemetry & Spoken Readouts
- **Official SC 5.0 gRPC Telemetry (read-only):** Connects to `127.0.0.1:2942` with `authorization: Bearer <passphrase>` (enable via Comms settings or `server.game.telemetry.enabled = 1` in `user.cfg`). Falls back cleanly to `Game.log` or Demo Preview when the game is offline.
- **New Spoken Readout Endpoints (plain text for VoiceAttack TTS):**
  - `GET /api/va/readout/heading` — Heading digits, speed, and master mode
  - `GET /api/va/readout/speed` — Speed, master mode, and speed limiter ON/OFF
  - `GET /api/va/readout/flight` — Heading, speed, altitude, shields, and fuel summary
- **New `.vap` Commands:** `HUD Report Heading`, `HUD Report Speed`, `HUD Report Flight Status` (using verified `Launch` / `Say` action types).
- **Extended `POST /api/va/telemetry`:** Also accepts `heading`, `master_mode`, `speed_limiter_on`, `speed_limiter_target` (labelled external), `altitude`, `radar_altitude`, `vsi`, `g_force`.
