# Hero Xpulse 210 — Fog Light Crash Bar Mount & Fog Light Covers

3D-printable CAD files, SolidWorks sources, web 3D assembly previews, and auxiliary wiring documentation for the **Hero Xpulse 210**:

1. **Fog Light Crash Bar Mount** — 2-piece clamp/bracket system (`MTG_P1` + `MTG_P2`) for mounting auxiliary fog light pods onto the crash bar, plus a complete zero-cut ignition-switched wiring harness design.
2. **Fog Light Covers** — Protective snap-fit covers for the fog lights.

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
