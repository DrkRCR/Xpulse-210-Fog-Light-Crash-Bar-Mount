# Hero Xpulse 210 — Ignition-Switched Fuse Block & Auxiliary Light Harness

**Design Goals:**
- **Zero OEM wire cuts** (non-destructive Add-A-Circuit fuse tap + battery ring terminals).
- **Future-ready power distribution** via an ignition-switched accessory fuse block under the seat.
- **Modular, waterproof & serviceable** front sub-harness using sealed **Deutsch DT-3** connectors so crash bars/pods unplug cleanly.
- **OCD-grade finishing:** proper automotive TXL/GXL wire gauges, adhesive-lined heat shrink, PET braided loom, and steering-lock slack.

---

## 1. Pre-Build Status & Quick Bike Check

1. **LIU HJG Pod Bench Test (`DC 12V–80V 20W Flash`) — Verified:**
   - **Black:** Ground `(-)`
   - **Red:** **Solid ON** (`+12V`)
   - **Yellow:** **Flash Mode** (`+12V`)
   - *Expected total draw:* ~`3.0A–3.4A` for the pair at `12V`–`14.2V` (protected by a `7.5A` fuse in Fuse Block Slot 1).
2. **Verify Fuse Box A blade size on the Xpulse 210:**
   - Remove the seat and open **Fuse Box A** (near the battery clamp).
   - Pull one `10A` or `15A` fuse (or one of the spares) to confirm the physical blade width:
     - **Mini (ATM):** ~`10.9 mm` wide
     - **Standard (ATO/ATC):** ~`19.1 mm` wide
   - Buy your **Add-A-Circuit Fuse Tap** in that exact physical blade size.

---

## 2. System Architecture

```text
[12V 6Ah Battery]
  ├── (+) ── 10 AWG Red ──► [30A Main Inline Fuse] ──► [Master Relay Pin 30]
  │                                                          │ (Switched by Key)
  │                                                     [Pin 87] ── 10 AWG Red ──► [6-Way Fuse Block (+) Bus]
  │                                                                                       │
  ├── (-) ── 10 AWG Black ──────────────────────────────────────────────────────► [Fuse Block (-) Busbar]
  │                                                                                       │
[Xpulse 210 Fuse Box A]                                                         ┌─────────┴─────────┐
  └── Switched 12V Slot ──► [Fuse Tap (3A/5A)] ── 18 AWG Blue ──► [Relay Pin 86] │ Slot 1: 7.5A Fuse │
                                                                  [Relay Pin 85]─┘         │
                                                                                          ▼
                                                                           [16/18 AWG Loom to Cockpit]
                                                                                          │
                                                                               [Handlebar Switch]
                                                                                 ├── Solid ON (Red)
                                                                                 └── Flash Mode (Yellow)
                                                                                          │
                                                                            [Headstock DT-3 Y-Splitter]
                                                                               ├──► [Left Pod DT-3]
                                                                               └──► [Right Pod DT-3]
```

> **Why this works cleanly:** When the ignition key is **OFF**, the Master 40A Relay opens and the entire accessory fuse block is dead (`0 mA` standby draw). When the key is **ON**, the fuse tap sends only `~150 mA` to energize the relay coil, feeding clean battery power to all 6 fused accessory slots.

---

## 3. Master Relay & Fuse Block Pinout

### 3.1 Master Relay (`12V 40A SPST`, 4-Pin Sealed Socket)
| Relay Pin | Function | Wire Spec | Connected To |
| :--- | :--- | :--- | :--- |
| **30** | Common Power Input | `10 AWG Red` | Battery `(+)` via **30A Main Inline Fuse** (within 10–15 cm of battery) |
| **87** | Switched Power Output | `10 AWG Red` | Accessory Fuse Block Main `(+)` Stud |
| **86** | Coil `(+)` Trigger | `18 AWG Blue` | Xpulse 210 **Fuse Box A** via **Add-A-Circuit Tap** (`3A` or `5A` fuse) |
| **85** | Coil `(-)` Ground | `18 AWG Black` | Fuse Block `(-)` Busbar (or Battery `(-)`) |

### 3.2 Recommended Fuse Block Layout (4-Way or 6-Way ATC/ATO with Ground Busbar)
| Slot | Recommended Fuse | Wire Gauge | Assignment |
| :--- | :--- | :--- | :--- |
| **1** | **7.5A** (or 5A) | `16/18 AWG` | **LIU HJG Aux Lights** (to handlebar switch) |
| **2** | 5A | `18 AWG` | *Spare — Handlebar GPS / CarPlay / Action Cam* |
| **3** | 5A | `18 AWG` | *Spare — Auxiliary USB / Phone Mount Charger* |
| **4** | 10A | `16 AWG` | *Spare — Heated Grips / Auxiliary Horn* |
| **5** | 15A | `14 AWG` | *Spare — Under-seat SAE Tire Inflator / Compressor Lead* |
| **6** | — | — | *Future Expansion* |

*(Tip: Keep your Xpulse 210's 12V 6Ah battery & stator headroom in mind—avoid running high-draw loads like a tire inflator with the engine off.)*

---

## 4. Handlebar Switch & Front DT-3 Splitter Pinout

### 4.1 Handlebar Switch Options (Updated for Solid ON + Flash)
- **Option A (Recommended) — 3-Position Waterproof Switch (`ON - OFF - ON` or `ON - OFF - (ON)`, rated ≥10A):**
  - `Center (COM)` ← `16/18 AWG Red` from Fuse Block **Slot 1 (`7.5A`)**
  - `Throw 1 (Latching ON)` → `18 AWG Red` → **Solid ON (`Red` wire on pods)**
  - `Throw 2 (Latching or Spring-Return Momentary)` → `18 AWG Yellow` → **Flash Mode (`Yellow` wire on pods)**
  - *Why this is ideal:* A single 3-position SPDT switch mechanically **prevents energizing Solid ON and Flash at the same time** (protecting the internal pod driver). Choosing `ON - OFF - (ON)` with a **momentary** Flash side also lets you flash quickly as a warning/passing pulse without accidentally leaving strobe on!
- **Option B — Dual Independent Waterproof Push Buttons:**
  - Only use if you explicitly want separate buttons; avoid pressing both Solid ON and Flash buttons simultaneously unless you isolate `Red` and `Yellow` or confirm the internal driver handles both energized together.
- **Important Switch Warning:** If your chosen handlebar switch has thin **22–24 AWG** leads (typical of tiny CNC micro-buttons), do **not** run full pod current through it long-term—use the switch to trigger **two mini 12V relays** tucked behind the headlight mask instead. For `≤4A` total draw on a proper `10A`-rated switch with `18 AWG` leads, direct switching off Fuse Block Slot 1 is clean and reliable.

### 4.2 Deutsch DT-3 Connector Standard (Use Identical Pinout Everywhere)
| DT-3 Pin | Signal | Harness Wire Color | Pod Wire Color |
| :--- | :--- | :--- | :--- |
| **Pin 1** | Ground `(-)` | `18 AWG Black` | **Black** |
| **Pin 2** | **Solid ON** `(+)` | `18 AWG Red` | **Red** |
| **Pin 3** | **Flash Mode** `(+)` | `18 AWG Yellow` | **Yellow** |

**Y-Splitter Design (at Steering Head / Behind Headlight Mask):**
- **Harness Trunk Input:** `1x DT-3 Plug` (or Receptacle) receiving `Pin 1 (Black)`, `Pin 2 (Red)`, `Pin 3 (Yellow)` from the switch & fuse block ground busbar.
- **Left & Right Drops:** `2x DT-3` outputs branching out to the left and right crash-guard mounts (crimping two `18 AWG` wires into one `16–18 AWG` DT contact barrel or using a clean soldered/adhesive-heat-shrunk Y-splice before the DT-3 drops).
- **Pod Ends:** Crimp mating **DT-3** connectors directly onto each LIU HJG pod's `Black / Red / Yellow` pigtail.

---

## 5. Complete Bill of Materials (BOM)

### Power & Protection (Under Seat)
- [ ] **1x Compact 4-Way or 6-Way ATC/ATO Blade Fuse Block** with integrated Ground Busbar & clear cover (e.g., Blue Sea ST Blade 5025 or compact sealed moto PDM)
- [ ] **1x 12V 40A 4-Pin Waterproof Automotive Relay** + sealed pre-wired socket (or 10 AWG crimps)
- [ ] **1x Waterproof Inline ATC/ATO Fuse Holder (`10 AWG` leads)** + **30A Blade Fuse**
- [ ] **1x Add-A-Circuit Blade Fuse Tap** (match Xpulse 210 Fuse Box A size: Mini or Standard) + **3A/5A Blade Fuse**
- [ ] **Assorted Blade Fuses:** `3A/5A`, `7.5A`, `10A`, `15A`, `30A`
- [ ] **2x M6 Insulated Ring Terminals (`10 AWG`)** for Xpulse 210 battery `(+)` and `(-)` posts

### Wire, Connectors & Looming
- [ ] **Automotive TXL or GXL Wire** (thin-wall high-temp cross-linked polyethylene — much cleaner & tougher than PVC):
  - `10 AWG Red` (~0.5 m) & `10 AWG Black` (~0.5 m) — battery to fuse/relay/fuse block
  - `16 AWG Red` (~2.0 m) & `16 AWG Black` (~2.0 m) — fuse block trunk to cockpit/ground splitter
  - `18 AWG Red` (~2.0 m), `18 AWG Yellow` (~2.0 m), `18 AWG Black` (~2.0 m) — switch & crash bar drops
  - `18 AWG Blue` (~0.5 m) — relay trigger from Fuse Box A
- [ ] **3x Complete Deutsch DT 3-Pin Connector Kits** (Housings + Wedgelocks + Solid or Stamped `16–18 AWG` Contacts + Silicone Seal Plugs)
- [ ] **1x Waterproof 22mm Handlebar Switch** (`ON-OFF-ON` or Dual Button, `≥10A` rating preferred)
- [ ] **PET Expandable Braided Sleeving** (`6 mm` / `1/4"` for trunk & `4 mm` / `3/16"` for crash-guard drops)
- [ ] **3:1 Adhesive-Lined Dual-Wall Heat Shrink Tubing** (`6 mm`, `9 mm`, `12 mm`)
- [ ] **Cloth Automotive Wiring Harness Tape** (Tesa 51036 high-temp or 51608) + UV-resistant black zip ties (or reusable velcro/silicone cable straps on painted crash bars)

---

## 6. Step-by-Step Zero-Cut Installation Checklist

1. **Locate & Test Switched Slot in Fuse Box A:**
   - Set multimeter to `20V DC`. Black probe on battery `(-)`.
   - With key **OFF**, test fuses in Fuse Box A to find ones at `0V`.
   - Turn key **ON** (do not start) and confirm one of those slots jumps to `~12.5V` (typically the accessory/USB/meter circuit — avoid ECU/FI/ABS).
   - Pull that fuse and check with key **ON** which socket cavity is `12V` (**Supply/Line**) and which is `0V` (**Load**). Orient the Add-A-Circuit tap so its lead pulls from the **Line** side through its own fuse, with the original OEM fuse in the bottom slot and a `3A/5A` fuse in the top slot.
2. **Mount Fuse Block & Master Relay Under Seat:**
   - Test-fit the fuse block and relay in the under-seat tray / side pocket with the seat reinstalled to guarantee zero seat-pan interference.
   - Secure with **3M Dual Lock** (repositionable, vibration-damping) + a safety zip tie.
3. **Build & Loom the Main Trunk (Off the Bike):**
   - Measure the exact path from the under-seat fuse block, alongside the frame backbone under the tank, up to the steering neck (~`1.3 m–1.6 m`).
   - Run `16 AWG Red` (to handlebar switch) and `16 AWG Black` (ground to DT-3 Y-splitter) inside `6 mm` PET braided sleeve.
   - Leave `~15 cm` service loop and terminate both ends with adhesive-lined heat shrink.
4. **Route Past Steering Head (Crucial!):**
   - Route the trunk and switch harness along the **same path as the OEM throttle/clutch cables** near the steering stem, **never** pinched against the steering stops.
   - Turn handlebars **full lock left and full lock right** to verify zero tension before securing zip ties.
5. **Crimp & Seal Deutsch DT-3 Drops:**
   - Route left and right DT-3 drops neatly behind the crash-guard tubing toward your PETG mounts.
   - Insert `Pin 1 (Black)`, `Pin 2 (Red)`, `Pin 3 (Yellow)` until each clicks, then press in the orange/green wedgelock.
6. **Final Battery Connection & Smoke Test:**
   - Remove the `30A` main fuse and `7.5A` light fuse first.
   - Connect battery `(-)` and `(+)` `M6` ring terminals cleanly under the OEM terminal bolts.
   - Insert the `30A` main fuse. Key **OFF** → verify `0V` at the fuse block `(+)` bus.
   - Key **ON** → listen/feel for the relay click, verify `~12.5V` at the fuse block `(+)` bus.
   - Insert the `7.5A` fuse in Slot 1 and test **Solid ON**, **OFF**, and **Flash Mode**!
