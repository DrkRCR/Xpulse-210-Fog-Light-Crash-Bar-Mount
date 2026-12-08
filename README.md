# Hero Xpulse 210 — Fog Light Crash Bar Mount & Fog Light Covers

3D-printable CAD files, SolidWorks sources, web 3D assembly previews, and zero-cut auxiliary wiring documentation for the **Hero Xpulse 210**:

1. **Fog Light Crash Bar Mount** — 2-piece bolted crash bar clamp/bracket (`MTG_P1` + `MTG_P2`) designed around the **LIU HJG 4-LED 20W Flash** auxiliary fog light pods, plus a complete ignition-switched wiring harness design.
2. **Fog Light Covers** — Snap-fit protective covers for the fog light pods.

---

## Live 3D Viewer (Browser)

Inspect, orbit, toggle individual assembly parts, measure, and download every assembly (`.GLB` / `.SLDASM`), CAD part (`.SLDPRT`), and print-ready `.STL` directly in your browser (powered by GitHub Pages + Three.js):

**[Open Live 3D Viewer](https://drkrcr.github.io/Xpulse-210-Fog-Light-Crash-Bar-Mount/)**

Direct part & assembly links:
- **Full SolidWorks Assemblies (3D CAD):**
  - [`ASSM_1 - V2.SLDASM` (Latest Assembly)](https://drkrcr.github.io/Xpulse-210-Fog-Light-Crash-Bar-Mount/?model=assm-1-v2)
  - [`ASSM_1.SLDASM`](https://drkrcr.github.io/Xpulse-210-Fog-Light-Crash-Bar-Mount/?model=assm-1)
- **Crash Bar Mount Print STLs (Latest):**
  - [`MTG_P1 - V2.STL`](https://drkrcr.github.io/Xpulse-210-Fog-Light-Crash-Bar-Mount/?model=mtg-p1-v2)
  - [`MTG_P2_V4.STL`](https://drkrcr.github.io/Xpulse-210-Fog-Light-Crash-Bar-Mount/?model=mtg-p2-v4)
- **Fog Light Covers (Latest):**
  - [`Fog Light Covers V3.STL`](https://drkrcr.github.io/Xpulse-210-Fog-Light-Crash-Bar-Mount/?model=cover-v3)

> You can also run the viewer locally from this folder with `python -m http.server 8000` and open `http://localhost:8000`.

---

## Setup & Exact Components Used

### 1. Fog Lights Used
| Specification | Details |
| :--- | :--- |
| **Model** | **LIU HJG 4-LED Auxiliary Fog Light Pods (`DC 12V–80V, 20W Flash`)** |
| **Quantity** | 1 Pair (Left + Right pods, with included U-brackets `Fog Light Mount`) |
| **Pod Pigtail Pinout** | **Black:** Ground `(-)` • **Red:** Solid ON `(+12V)` • **Yellow:** Flash Mode `(+12V)` |
| **Total Current Draw** | `~3.0A–3.4A` for the pair at `12V–14.2V` (protected by a `7.5A` fuse) |
| **3D CAD Reference** | [`Fog Light.SLDPRT`](Fog%20Light%20Crash%20Bar%20Mount/Fog%20Light.SLDPRT) ([View in 3D](https://drkrcr.github.io/Xpulse-210-Fog-Light-Crash-Bar-Mount/?model=fog-light-cad)) |

---

### 2. 3D-Printed Parts (Print-Ready STLs)
| Part | Latest File | Qty (1 Side) | Qty (Full Pair) | Purpose |
| :--- | :--- | :---: | :---: | :--- |
| **Clamp Half 1** | [`MTG_P1 - V2.STL`](Fog%20Light%20Crash%20Bar%20Mount/STLs/MTG_P1%20-%20V2.STL) | 1 | 2 | Crash bar clamp inner/outer half |
| **Clamp Half 2 / Pod Arm** | [`MTG_P2_V4.STL`](Fog%20Light%20Crash%20Bar%20Mount/STLs/MTG_P2_V4.STL) | 1 | 2 | Crash bar clamp half + M6 pod bracket seat |
| **Protective Cover** | [`Fog Light Covers V3.STL`](Fog%20Light%20Covers/Fog%20Light%20Covers%20V3.STL) | 1 | 2 | Snap-fit lens cover for LIU HJG 4-LED pod |

---

### 3. Mechanical Fasteners (per `ASSM_1 - V2.SLDASM`)
| Component | Spec | Qty (1 Side) | Qty (Full Pair) | Where Used |
| :--- | :--- | :---: | :---: | :--- |
| **Clamp Bolts** | `M5 × 16 mm` Pan Cross Head (`M5 × 0.8 × 16`) | 2 | 4 | Clamps `MTG_P1` + `MTG_P2` onto crash bar |
| **Clamp Nuts** | `M5` Hex Nut (`ISO 4035` thin hex nut) | 2 | 4 | Captured in `MTG_P1` / `MTG_P2` nut pockets |
| **Pod Bracket Bolt** | `M6 × 25 mm` Socket Head Cap Screw (`ISO 4762`) | 1 | 2 | Mounts pod U-bracket to `MTG_P2` |
| **Pod Bracket Nut** | `M6` Hex Nut (`ISO 4034`) | 1 | 2 | Secures `M6 × 25` bracket bolt |
| **Pod Side Screws** | `M2.5 × 8 mm` Pan Cross Head (`M2.5 × 0.45 × 8`) | 2 | 4 | Secures pod housing to U-bracket *(supplied with pods)* |

---

### 4. Electrical & Zero-Cut Wiring Harness Components
Designed for **zero OEM wire cutting** (ignition-switched via Fuse Box A tap + master relay + Deutsch DT-3 waterproof disconnects). Full schematic and step-by-step guide in [`harness_design.md`](Fog%20Light%20Crash%20Bar%20Mount/Wiring/harness_design.md) and [`xpulse210_aux_wiring_bom.xlsx`](Fog%20Light%20Crash%20Bar%20Mount/Wiring/xpulse210_aux_wiring_bom.xlsx).

| Category | Component | Spec / Notes | Qty |
| :--- | :--- | :--- | :---: |
| **Power & Protection** | ATC/ATO Blade Fuse Block (4- or 6-Way) | Compact moto/marine block with integrated `(-)` ground busbar & clear cover | 1 |
| **Power & Protection** | `12V 40A` 4-Pin Waterproof Relay + Socket | SPST (`30, 85, 86, 87`), sealed socket with `10/12 AWG` leads on `30` & `87` | 1 |
| **Power & Protection** | Waterproof Inline ATC/ATO Fuse Holder | `10 AWG` leads, placed within `10–15 cm` of battery `(+)` | 1 |
| **Power & Protection** | Add-A-Circuit Blade Fuse Tap | Match Xpulse 210 Fuse Box A blade size (Mini `ATM ~10.9 mm` vs Standard `ATO ~19.1 mm`) | 1 |
| **Power & Protection** | Assorted ATC/ATO Blade Fuses | `3A/5A` (relay trigger), `7.5A` (aux lights), `10A`, `15A`, `30A` (main) | 1 pack |
| **Power & Protection** | `M6` Insulated Ring Terminals (`10 AWG`) | Bolts directly onto Xpulse 210 battery `(+)` & `(-)` posts | 2 |
| **Switch & Connectors** | `22 mm` Waterproof Handlebar Switch | 3-position `ON–OFF–ON` or `ON–OFF–(ON)` momentary flash, rated `≥10A` | 1 |
| **Switch & Connectors** | Deutsch DT 3-Pin Connector Kits | Complete sets (`16–18 AWG` contacts + wedgelocks + seals): `1×` splitter + `2×` pod drops | 3 kits |
| **Switch & Connectors** | Step-Down Split Splices / Solder Seal Sleeves | `16–18 AWG` headstock Y-splitter for Pin 1 (Black), Pin 2 (Red), Pin 3 (Yellow) | 3 |
| **Automotive Wire** | `10 AWG` TXL/GXL Wire (Red & Black) | Battery `(+)` / `(-)` ↔ 30A fuse ↔ Relay ↔ Fuse Block | `0.5 m` each |
| **Automotive Wire** | `18 AWG` TXL/GXL Wire (Blue) | Fuse Box A Add-A-Circuit tap → Relay Pin 86 | `0.5 m` |
| **Automotive Wire** | `16 AWG` TXL/GXL Wire (Red & Black) | Under-seat Fuse Block ↔ Cockpit Switch & Headstock Y-splitter | `2.0 m` each |
| **Automotive Wire** | `18 AWG` TXL/GXL Wire (Red, Yellow, Black) | Switch & headstock Y-splitter → Left & Right DT-3 pod drops | `2.0 m` each |
| **Loom & Mounting** | PET Expandable Braided Sleeving | `6 mm` (`~2.5 m` main trunk) + `4 mm` (`~2.0 m` crash-bar drops) | 1 set |
| **Loom & Mounting** | `3:1` Adhesive-Lined Dual-Wall Heat Shrink | Assorted `6 mm`, `9 mm`, `12 mm` for sealing splices & sleeve ends | 1 pack |
| **Loom & Mounting** | Cloth Harness Tape, UV Zip Ties & `3M Dual Lock` | Tesa `51036/51608` tape + UV zip ties/silicone straps + Dual Lock for under-seat mount | 1 set |

---

## Repository Contents

### 1. `Fog Light Crash Bar Mount/`
- **Print-Ready STLs (`STLs/`):**
  - `MTG_P1 - V2.STL` *(latest P1)* & `MTG_P1.STL`
  - `MTG_P2_V4.STL` *(latest P2)*, `MTG_P2_V3.STL`, `MTG_P2_V2.STL`, `MTG_P2.STL`
- **SolidWorks Native CAD:**
  - Assemblies: `ASSM_1 - V2.SLDASM`, `ASSM_1.SLDASM`
  - Parts: `MTG_P1 - V2.SLDPRT`, `MTG_P1.SLDPRT`, `MTG_P2.SLDPRT`, `Fog Light Mount.SLDPRT`, `Fog Light.SLDPRT`
- **Auxiliary Light Wiring (`Wiring/`):**
  - [`harness_design.md`](Fog%20Light%20Crash%20Bar%20Mount/Wiring/harness_design.md) — Ignition-switched relay + fuse block + Deutsch DT-3 harness guide
  - [`wiring_diagram.svg`](Fog%20Light%20Crash%20Bar%20Mount/Wiring/wiring_diagram.svg) — Full schematic diagram
  - [`xpulse210_aux_wiring_bom.xlsx`](Fog%20Light%20Crash%20Bar%20Mount/Wiring/xpulse210_aux_wiring_bom.xlsx) — Bill of materials

### 2. `Fog Light Covers/`
- **Print-Ready STLs:**
  - `Fog Light Covers V3.STL` *(latest)*
  - `Fog Light Covers V2.STL`
  - `Fog Light Covers.STL`
- **SolidWorks Native CAD:**
  - `Fog Light Covers.SLDPRT`

### 3. `3D Previews/`
Browser-ready `.GLB` (glTF Binary) conversions exported directly from the `.SLDASM` and `.SLDPRT` files with original SolidWorks materials, assembly hierarchy, and part colors preserved for interactive 3D viewing.

---

## Recommended Print Notes
- **Material:** PETG, ASA, or ABS (recommended over PLA for outdoor UV exposure and engine/sun heat resistance).
- **Units:** All STL files are exported in **millimeters (mm)**; GLB previews are scaled to millimeters in the viewer.
