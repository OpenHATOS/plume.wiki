# Print-Head Attachment (pen holder for the MK4 Nextruder)

Research notes for the plume pen-holder that mounts on the Prusa MK4 / MK4S / MK3.9
Nextruder. Researched December 2026. Every figure below is either cited to a source or
marked **(unverified)**. Printables, MakerWorld, MyMiniFactory, STLFinder and JetPens
block automated page fetches, so details for those listings come from search-engine
summaries of the pages. Open each listing yourself before relying on a number from it.

> **Update 2026-12-10:** The Printables listings in the "Official resources" and
> "Community designs" tables below were then read in a browser. Their licences and the
> key instructions in the tables are now **verified**. Listings on other sites are still
> based on search summaries.

## Summary

- **There are no official MK4 parts on GitHub.** Prusa's `Original-Prusa-i3` repository
  stops at MK3S/MMU2 branches, and no `Original-Prusa-MK4` repository exists (checked with
  the GitHub API). MK4 and MK4S printable parts, including the Nextruder housing, fan
  shroud and covers, are published on **Printables**. Prusa says it releases "all printed
  parts both in the easily editable STEP format and as an STL mesh"
  ([Prusa open-source page](https://www.prusa3d.com/page/open-source-at-prusa-research_236812/)).
- **No full MK4 CAD assembly is published.** The only full Prusa printer assembly is the
  CORE One, under the new Open Community License (OCL). The CORE One also uses a Nextruder,
  so it is a useful reference model for the toolhead.
- **Several community Nextruder pen plotters exist** (MK4, MK4S, CORE One; see the table).
  Most attach at the hotend-fan area: the two fan screws, a clip over the fan, or the fan
  bracket. **No published design uses the pen as the load-cell probe.** Each one removes or
  raises the pen during homing and probing (pen spacer, or fitting the pen after `G28`).
  ramity's Nextruder Plotters page warns that probing with the pen fitted "can result in
  damage to the adapter and printer". Using the pen as the probe is therefore new and
  untested.
- **The load cell is a usable pen-contact sensor.** The Prusa firmware triggers a Z-probe at
  about **125 g** (static tare) or **40 g** (continuous tare), with 80 g hysteresis
  ([`loadcell.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/00cc7e1870e30f8b673d13220d7ab179c61e5754/src/common/loadcell.hpp)).
  Classic plotter pen force is about 19 g (HP 7475A). A compliant holder therefore needs a
  **hard stop**, so that the probe triggers on the stop and not on the spring.
- **Recommendation:** use a bolt-on holder on the two hotend-fan screws, with a flexure or
  linear guide giving about 2–3 mm of travel, 20–60 g of pen force, and a positive end stop.
  Put the pen tip 2–5 mm below the nozzle. Use a clamp that takes 8–14 mm barrels. Mount it
  as close to the nozzle as the fan and cables allow, to keep the lost travel small.

## Official resources

| Resource | Link | Contents relevant to plume | License |
|---|---|---|---|
| MK4/MK3.9 printable parts (official, Prusa Research) | [printables.com/model/451501](https://www.printables.com/model/451501-mk4mk39-printable-parts) | All printed parts of the MK4/MK3.9. The **Nextruder** folder (26 files) has STL and **STP (STEP)** files for: main-plate-R2, idler-lever-A/B-R2, idler-nut-R2, idler-swivel-R2, pg-case-R1/R2/R3, fan-door-R2, fan-shroud-R2, LoveBoard-cover-R2, LoveBoard-cover-right-R2, plus PG assembly adapters. Other folders: Frame, X-axis & X-carriage, Z-axis, xLCD, Y-carriage & Heatbed. | **GPL-2.0** (verified on the listing) |
| MK4S/MK3.9S printable parts (official) | [printables.com/model/451500](https://www.printables.com/model/451500-mk4smk39s-printable-parts) | The same set for the MK4S (the MK4S has a different fan shroud and hotend-fan cooling). Recommended print settings: 0.20 mm STRUCTURAL, PETG, 15 % grid infill. | **GPL-2.0** (verified on the listing) |
| Prusa open-source overview | [prusa3d.com open-source page](https://www.prusa3d.com/page/open-source-at-prusa-research_236812/) | Lists what is released for MK4/MK4S/CORE One. For the MK4: printable parts ✅, firmware ✅, schematics ✅, frame DXF ✅, heatbed ✅, manufacturing data and BOM ✖. | Page names only the OCL (for full CAD) |
| Printable-parts help article | [help.prusa3d.com article 1824](https://help.prusa3d.com/article/printable-parts-for-original-prusa_1824) | Says STEP/SCAD files are on GitHub "in the branch where they were initially released". In practice this is true only up to MK3S. | Not stated |
| Original-Prusa-i3 GitHub | [github.com/prusa3d/Original-Prusa-i3](https://github.com/prusa3d/Original-Prusa-i3) | Branches MK2, MK2S, MK2.5, MK3, MK3S, MMU2 only. **No MK4 or Nextruder.** Useful only for the MK3S frame/extrusion DXF that the MK4 shares. | GPL-2.0 |
| MK4 frame DXF | [MK3v8b.dxf](https://github.com/prusa3d/Original-Prusa-i3/blob/MK3S/Frame/MK3v8b.dxf) | Frame is the same as on the MK3 | GPL-2.0 |
| Heatbed MK52 | [github.com/prusa3d/Heatbed_MK52_magnetic](https://github.com/prusa3d/Heatbed_MK52_magnetic) | Magnetic heatbed design (shows where the bed magnets are) | See repository |
| Firmware (Buddy) | [github.com/prusa3d/Prusa-Firmware-Buddy](https://github.com/prusa3d/Prusa-Firmware-Buddy) | Load-cell thresholds, homing and probing behaviour (see "Load cell" below) | See repository (`gh` reports NOASSERTION; upstream README states GPL-3.0, **unverified**) |
| MK4 electronics schematics | [MK4_electronics_schematics.zip](https://www.prusa3d.com/downloads/Electronics_drawings/MK4_electronics_schematics.zip) | Nextruder board connectors (only needed if plume ever adds a servo or switch) | Not stated |
| CORE One full CAD assembly | [printables.com/model/1520471](https://www.printables.com/model/1520471-prusa-core-one-full-cad-assembly) | STEP + Fusion assembly, including a Nextruder. Best available full-toolhead reference. The Nextruder on the MK4 and the CORE One is similar, but **not confirmed identical**. | **OCL v1** (verified on the listing; [announcement](https://blog.prusa3d.com/core-one-cad-files-release-under-the-new-open-community-license-ocl_127290/)): modify and share mods under OCL, internal commercial use allowed, selling machines or remixes needs an agreement |
| Hotend heatsink guide (MK4/MK3.9) | [help.prusa3d.com guide 697244](https://help.prusa3d.com/guide/how-to-replace-a-hotend-heatsink-mk4-mk3-9_697244) | According to a search summary: the hotend fan is held by **2 × M3x18** and the heatsink by 3 × M3x10. An older upgrade guide ([guide 754319](https://help.prusa3d.com/ja/guide/4-upgrading-the-nextruder_754319)) says 2 × M3x20. **Measure the screws on your printer.** | — |
| Print fan guides | [MK4/MK3.9](https://help.prusa3d.com/guide/how-to-replace-a-print-fan-mk4-mk3-9_641192), [MK4S/MK3.9S](https://help.prusa3d.com/guide/how-to-replace-a-print-fan-mk4s-mk3-9s_387647) | Print fan held by 2 × M3x6 (search summary). The MK4S fan layout is different, so a holder for MK4 may not fit MK4S. | — |

Community CAD that helps with the toolhead envelope:

- [Prusa MK4 space model](https://www.printables.com/model/961911-prusa-mk4-model): a
  community assembly of the official Printables parts plus simple models, with a Nextruder
  cable harness added in 2024. License **unverified**.
- [40 mm MK4 Nextruder fan grill cover with base model for mods](https://www.printables.com/model/952726-40mm-mk4-nextruder-fan-grill-cover-with-base-model):
  ships STEP files of the hotend-fan cover face, meant as a base for mods. This is the
  nearest ready-made interface for a fan-screw mount.

## Community designs

| Design | Printer | How it attaches | Compliance | Pens | Notes |
|---|---|---|---|---|---|
| [Pen plotter for Prusa MK4 mod M3](https://www.printables.com/model/860311-pen-plotter-for-prusa-mk4-mod-m3) (Xargas, remix of 827264) | MK4 | Loosen the **two hotend-fan screws**, slide the part onto the Nextruder, tighten again. A rail is fixed to the part with M3x6, and the pen clips go on a carriage with M3x8. | A spring on the pen carriage | Fine liner used in the photos | `NewPenCalibrate.gcode`: asks you to remove the pen, homes, moves to Z = 3 mm, then you insert the pen so that it rests on the paper. Plot G-code is made in [JSCut](https://jscut.org/jscut.html) as an "engrave" operation. The engrave depth sets pen pressure (0.5 mm worked for a fine liner; 0.2 mm gave less clean lines). A header file adds `M555` (print area for mesh levelling) and the remove/insert pen pauses. PLA, 0.2 mm layers. **CC BY-NC-SA 4.0** (verified). |
| [Pen plotter attachment for Prusa MK4](https://www.printables.com/model/827264-pen-plotter-attachment-for-prusa-mk4) (abikloro) | MK4 | **Clips onto the hotend fan.** No toolhead disassembly. Needs 3 × M3 and 4 × M2 heat-set inserts. | Rubber band or a printed spring. The carriage slides in a rail in Z. | Clamped with 4 × M2 screws; screw length chosen to suit the pen diameter. Fine-tip ballpoint recommended. | Pen tip "a couple millimeters below the nozzle". Y offset from the nozzle is about **50 mm**. G-code from [Kurvengefahr](https://kurvengefahr.org/) with a published [MK4 machine profile (gist)](https://gist.github.com/tibordp/3387accbc3cc2953e433ea99b3cd03eb). The author says to put `G28` first. That implies homing with the sprung pen fitted, but the page does not say so explicitly. [Onshape CAD](https://cad.onshape.com/documents/f6a20d1da26d52ada585dadd/w/3487466d66fbd70d56b143b1/e/e69840e50822861201722fe7) is public. Print the clip and spring in PETG. **CC BY 4.0** (verified). |
| [Nextruder Plotters](https://www.printables.com/model/1420683-nextruder-plotters) (ramity) | MK4, MK4S (author-tested), CORE One | MK4S: fitted on the **three M3x12 screws** that hold the LoveBoard, by partly taking the Nextruder apart (manual steps 21–42). Stays on for normal printing. | A slide-in spring and a click-in cartridge | Pilot G2 refill; a Fine Point Sharpie adapter | **The pen must be loaded after the probing sequence**, or the adapter and printer can be damaged. Paper: US Letter aligned to the top-right of the bed, held with binder clips, tape or magnets. Public Onshape document. **Public domain / CC0** (verified). |
| [Minimal Pen Plotter for Prusa MK4](https://www.printables.com/model/1900441-minimal-pen-plotter-for-prusa-mk4) (Naigo) | MK4 | One extra M4 screw and one heat-set insert | **Thin flexure, no springs** | — | Closest existing design to plume's flexure idea. PETG, no supports. **CC BY 4.0** (verified). |
| [Prusa MK4s Pen Plotter](https://www.printables.com/model/1756201-prusa-mk4s-pen-plotter) (Shunky) | MK4S | Bolts to the **left extruder fan bracket** with 6 × M3 | Based on abikloro's design | Ballpoint Sharpie | The bracket does not fit the geometry exactly; tighten hard. PETG, supports. **CC BY 4.0** (verified). |
| [MK4S Pen plotter – Magnetic Mount Adapter](https://www.printables.com/model/1633938-prusa-mk4s-pen-plotter-magnetic-mount-adapter) (Tom Zahradka) | MK4S | Adapter against the MK4S **metal front fan holder**, held by magnets, so MK4 plotters fit the MK4S | — | — | Shows that MK4 fan-mounted holders do not fit the MK4S directly. **CC BY-NC-SA 4.0** (verified). |
| [Prusa MK4 Plotter 2.0](https://www.printables.com/model/596570-prusa-mk4-plotter-20) (Space3D) | MK4 | Two-point pen mount; supports needed | — | — | Unusual workflow: SVG → STL → slice one layer in PrusaSlicer with Z-offset and Z-hop. Not useful for plume. **GPL-2.0** (verified). |
| [Core One Pen Plotter (V1.1)](https://www.printables.com/model/1451615-core-one-pen-plotter-v11) (mkronmiller) + [remix](https://www.printables.com/model/1503460-core-one-pen-plotter-remix) (johnnyruz) | CORE One | Nextruder extruder assembly; remix adds thumbscrews and rubber-band hooks | Rubber band | Remix widens the holder for Milwaukee Inkzall | A **pen spacer** lifts the pen during homing: the page says homing fails if the printer "detects the pen before the extruder nozzle". Header G-code homes, then pauses to remove the spacer. Remix: home without the pen; the head ends at Z = 2 mm; fit the pen to touch the paper. Paper held with ≥ 4 disc magnets. Inkscape + community laser tool for G-code. Both **CC BY-NC 4.0** (verified). |
| [MK3S Pen Plotter Mod, direct attachment](https://www.printables.com/model/114163-mk3s-pen-plotter-mod-direct-attachment-easy-fittin) (+ [setup-guide remix](https://printables.com/model/116532-mk3s-pen-plotter-mod-setup-guide-remix)) | MK3S | Two bolts into the extruder | Not confirmed | — | Non-intrusive idea that carries over to the Nextruder fan screws |
| [Prusa MK3 Pen Plotter](https://www.myminifactory.com/object/3d-print-prusa-mk3-pen-plotter-82098) | MK3 | Replaces the nozzle-fan plate | — | — | **Paper held with magnets on the bare bed (PEI sheet removed)**. Homes with `G28 W`. |
| [Prusa Mini Plotter Addon V2](https://www.printables.com/model/77900-prusa-mini-plotter-addon-v2) and remixes ([254246](https://www.printables.com/model/254246-prusa-mini-pen-plotter), [484773](https://printables.com/model/484773-high-precission-plotter-attachment-for-prusa-mini), [1100581](https://www.printables.com/model/1100581-prusa-mini-plotter-for-e3d-revo-micro)) | MINI | Toolhead clip | Elastic bands; a remix uses **magnets to hold the pen** | — | A spacer behind the steel sheet supports the paper. G-code made in Inkscape. |
| [Ender 5 pen holder for XY plotter](https://www.printables.com/model/311639-ender5-pen-holder-for-xy-plotter) | Ender 5 | Toolhead mount | **Printed meander springs**, about 2 mm travel | — | Good model for a single-part flexure |
| [Slot-mount force-limited attachment for Stabilo Point 88](https://www.printables.com/model/1292861-slot-mount-force-limited-pen-plotter-attachment-fo) + [add-on mount](https://www.printables.com/model/1292854-add-on-mount-eg-for-pen-plotter-with-quick-tool-ch) | Prusa i3, Anycubic Mega | Quick-change slot mount | **Breakaway / force-limited**: the tool yields in a Z crash | Stabilo Point 88 | Crash protection idea for plume |
| [CNC Penholder Spindlemount](https://www.printables.com/model/927659-cnc-penholder-spindlemount-plotter) ([MakerWorld](https://makerworld.com/en/models/517607-cnc-penholder-spindlemount-plotter)) | CNC | Spindle clamp | Spring | Various | Advises: set the holder at a fixed Z, insert the pen, then tighten. Use the least preload that stops skipping. |
| [Ender 3 Pen Plotter Toolhead](https://www.instructables.com/Ender-3-Pen-Plotter-Toolhead) | Ender 3 | Replaces toolhead | 0.3 × 4 × 15 mm springs | — | Starts at Z ≈ 0.5 mm. Raise to 0.7–0.9 mm if the pen skips. Lower if the paper tears. |
| [P1S/P1P pen plotter attachment](https://makerworld.com/en/models/1382919) | Bambu P1 | Toolhead clip | — | — | Clip-on on a closed toolhead, same problem as the Nextruder |
| [Ender 3 S1 Pro Sprite plotter](https://makerworld.com/models/2156752) | Ender 3 S1 Pro | Sprite extruder | Spring (from an RC car) | **6 – 15.6 mm** barrels | Wide-range clamp reference |
| [MPCNC pen holder spring constant](https://softsolder.com/2017/12/28/mpcnc-plotter-pen-holder-spring-constant/) (Softsolder blog) | MPCNC | — | PETG flexure measured at **≈100 g/mm** | — | HP 7475A spec is **19 g** of pen force. 100 g damaged pens. Longer or thinner arms give a softer spring. |

No Nextruder-specific **laser** or **drag-knife** mount turned up in searches. The MK3S
[toolless magnetic laser mount](https://www.printables.com/model/212310-toolless-magnetic-laser-mount-for-mk3s)
shows a magnet-plus-M3 quick-release pattern that could be reused.

## Design constraints

### Nextruder geometry

- **Published dimensions:** Prusa does not publish Nextruder outline dimensions or
  nozzle-to-mount-hole offsets. Take them from the official STEP files (model 451501 or
  451500), or from the CORE One assembly. **Measure the nozzle-to-fan-screw offset on the
  real printer and compare it with the CAD before printing.**
- **Mount points:**
  - The **two hotend-fan screws** are the proven mount (model 860311). These are M3, 18 or
    20 mm long depending on the guide. If the holder plate is thicker than a few mm, use
    screws a few mm longer.
  - Clipping over the fan (model 827264) needs no tools, but registration is less repeatable.
  - Do not take the mount from the print-fan screws (M3x6). These screws are too short to
    pass through a plate.
- **Version differences:** The MK4S and MK3.9S have a different fan shroud and print-fan
  layout. Design an MK4 variant and an MK4S variant, or design against the common hotend-fan
  face. **Unverified** whether the hotend-fan screw pattern is the same on MK4 and MK4S.
- **Clearance:** Keep clear of the hotend-fan inlet, the print-fan duct outlet, the
  Nextruder cable bundle at the rear, and the filament sensor lever at the top.
  - Plotting runs with the heaters off. Keep the hotend fan unblocked anyway: firmware runs
    it whenever the heatsink is warm.
  - Do not cover the fan grill fully. Prusa firmware checks fan RPM, and a stalled fan can
    raise an error (**unverified** for the idle state).

### The load cell and the pen-below-nozzle rule

- **Load-cell behaviour:**
  - The load cell is part of the Nextruder and "detects if the nozzle is close enough to the
    steel sheet" ([Prusa glossary](https://help.prusa3d.com/glossary/loadcell_850977)).
  - Prusa also warns that over-tight Nextruder bolts create forces that the load cell senses
    ([troubleshooting](https://cdn.help.prusa3d.com/article/loadcell-troubleshooting_815397)).
    So a holder screwed to the Nextruder body is very probably on the **sensed side**. This
    is consistent with the force path, but **not confirmed** by a Prusa drawing.
- **Firmware thresholds** (at commit `00cc7e1`):
  - `thresholdStatic = -125 g` and `thresholdContinuous = -40 g` (`-50 g` on INDX).
  - `hysteresis = 80 g`.
  - Separately, an XY-probe threshold of 40 g.
  - The load-cell load error enforcer defaults to 3000 g.
  - Source: [`loadcell.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/00cc7e1870e30f8b673d13220d7ab179c61e5754/src/common/loadcell.hpp).
- **Consequences for the holder:**
  1. **The pen tip must sit below the nozzle tip** by more than the compliant travel plus a
     margin. For example, 2.5 mm of spring travel gives a 4 mm drop. The nozzle then never
     reaches the paper, even with the spring fully compressed.
  2. **With a spring holder, the load cell cannot "feel" the paper at first contact.** It
     triggers at 40–125 g. That force is above a sensible pen force (about 20–60 g, see
     Softsolder above), so a soft spring compresses fully before the probe triggers.
     - Add a **rigid end stop**. Probing then means: the pen touches, the spring compresses,
       the stop hits, and the load cell triggers. The probed Z is the "spring fully
       compressed" height.
     - The plot height is that Z plus the chosen compression. For example, +1.5 mm leaves
       1.5 mm of compression, which gives about 1 mm of compliance in each direction.
     - Repeatability depends on the stop, not on the paper.
  3. As an alternative, use a **rigid pen mount** and let the load cell act as the spring.
     This is not recommended: 40–125 g is near the top of the pen-force range, and the
     probe "stop" behaviour is not meant for continuous drawing contact.
  4. **Homing:** `G28` on the MK4 probes Z with the nozzle (load cell), at a position chosen
     by the firmware.
     - With the pen fitted lower than the nozzle, the pen becomes the probe, at the nozzle XY
       plus the pen offset. The pen must land on the sheet, and on the card if you want the
       card surface as Z = 0.
     - Model 860311 avoids the problem: home first without the pen, then insert the pen at a
       known Z. The CORE One plotters (1451615, 1503460) use a pen spacer during homing, and
       ramity (1420683) warns that probing with the pen fitted can damage the printer. This is the safest first approach for plume. Probe-with-pen can come later,
       after tests.
  5. Do not run the stock start G-code. It contains preheat, nozzle cleaning, and mesh bed
     levelling with the nozzle at fixed points. Plume needs its own start G-code: heaters
     off, home, and optionally `G29` or single-point probing over the card area with the pen.
- **Mass and motion:** Plotting speeds are low, so input-shaper retuning is likely
  unnecessary for a holder of a few tens of grams (**unverified**, no data found). Keep the
  holder light, and keep the pen close to the nozzle so it adds little moment on the load
  cell.

### Offset and lost travel

- **Build volume:** The MK4 build volume is **250 × 210 × 220 mm**
  ([Tom's Hardware](https://tomshardware.com/news/prusa-mk4-announced),
  [TechRadar](https://techradar.com/news/the-prusa-mk4-might-be-the-fastest-and-most-efficient-3d-printer-out-there)).
- **Lost travel:** With a pen offset of (dx, dy) from the nozzle, the pen covers X ∈
  [dx, 250 + dx] ∩ sheet and Y ∈ [dy, 210 + dy] ∩ sheet. You lose about |dx| mm in X and |dy|
  mm in Y, on one edge each. Firmware soft limits and the actual axis travel past the print
  area are **unverified**. Read them from the printer: `M211` reports the soft endstop
  limits.
- **Examples:**
  - A 30 mm offset still leaves about 220 × 210 mm.
  - A folded A7 card (127 × 178 mm) or an unfolded A2 card (216 × 140 mm) fits with room to
    spare.
  - An **unfolded A7 card (254 × 178 mm) is wider than the 250 mm X travel**. Plot A7 cards
    folded, or write on one half only and let the other half lie flat outside the plot area.
- **Placement:** An offset along X only (beside the nozzle) is simplest for the G-code
  transform. Put the pen on the side that keeps the cable bundle and fans clear.

### Pens

Barrel diameters vary by model and within a model line. Treat the table as a guide and
**design an adjustable clamp for about 8–14 mm** (for example a V-block with a screw or a
TPU strap). Then measure each pen with calipers.

| Pen | Line width | Barrel diameter | Source / status |
|---|---|---|---|
| Pilot G2 (gel) | 0.38–1.0 mm | grip 10.5 mm, max 11.0–11.5 mm | [JetPens G2 1.0 set listing](https://www.jetpens.com/Pilot-G2-Gel-Pen-1.0-mm-4-Basic-Color-Set/pd/27918) (11.5 mm max); [Unsharpen](https://unsharpen.com/?p=1292) (11.0 mm) |
| Sakura Pigma Micron | 0.15–0.5 mm (003–05) | about 8.3 mm grip / 10 mm max | **Unverified.** From a JetPens gift-set listing that may not be the Micron itself. |
| Stabilo point 88 | 0.4 mm | hexagonal; diameter not found | **Unverified.** Measure it. Dedicated holders exist ([1292861](https://www.printables.com/model/1292861-slot-mount-force-limited-pen-plotter-attachment-fo)). |
| Sharpie Fine Point | about 1 mm | grip 10.0 mm, max 10.3 mm (JetPens); third-party sites say 11.2–12.7 mm | [JetPens Sharpie fine 6-set](https://www.jetpens.com/Sharpie-Standard-Marker-Pen-Fine-Point-6-Color-Set/pd/7469) (sources disagree) |
| Fountain pens | nib-dependent | varies | **Not researched.** The nib must stay at a fixed angle, so a fountain pen needs a holder that keeps the nib orientation fixed (no rotation about the barrel) and a near-vertical or tilted mount. Line quality depends on direction. |

Practical pen notes:

- Gel pens and rollerballs (G2) and fineliners (Micron, point 88) write at near-zero
  pressure and suit a 20–60 g spring.
- Ballpoints need more force.
- A Sharpie bleeds on uncoated card.

## Recommended approach for the plume holder

1. **Mount:**
   - Use a plate held by the **two hotend-fan M3 screws**, replacing them with screws about
     4–5 mm longer if the plate is thicker than a few mm. Model the plate against the
     official STEP of the fan cover (451501 / 451500), or against the
     [fan-grill base model](https://www.printables.com/model/952726-40mm-mk4-nextruder-fan-grill-cover-with-base-model).
   - Keep the grill open for airflow.
   - Make one MK4 variant and one MK4S variant if the fan faces differ.
2. **Compliance:** Use a printed **parallel-flexure** (two thin PETG blades, as in the Ender 5
   meander-spring idea) or a 2-rod linear guide with a small compression spring.
   - Target about 20–40 g/mm, with 2–3 mm of travel.
   - Add a **hard end stop**, so the load cell can still trigger a probe.
   - The Softsolder data shows that 100 g/mm is too stiff for 1 mm of over-travel.
3. **Pen clamp:** Use a V-groove plus a thumb screw or a TPU strap, for 8–14 mm barrels, with
   an adjustable Z stop collar. That gives a repeatable tip height when you change pens.
4. **Tip height:** Set the pen tip 3–5 mm below the nozzle tip at rest. Check with a feeler
   gauge or a printed gauge block.
5. **Offset:** Mount the pen beside the nozzle in X, as close as clearance allows. Record
   (dx, dy) in the plume config. Calibrate it by plotting a cross at a known nozzle position.
6. **Crash safety:** Make the clamp or the slot **break away** under a Z crash, as in the
   force-limited design 1292861. It is better that the holder pops off than that the load
   cell or the sheet is damaged.
7. **Material:** Use PETG or better near the hotend. The heatsink can be warm even when idle.
   PLA is acceptable if the heaters stay off (model 860311 uses PLA).
8. **Start G-code sequence (first version):**
   1. `M104 S0`, `M140 S0`.
   2. `G28` without the pen.
   3. Move to a safe Z.
   4. Prompt the user (`M0`) to insert the pen until it touches the card.
   5. Lock the clamp.
   6. Plot with pen-up as a Z lift of a few mm.

   Probing with the pen through the load cell is a later step.

## Paper and card holding

- **Card sizes** (US "A-" sizes are envelope-based, not ISO;
  [4over4 FAQ](https://www.4over4.com/.well-known/okf/faq/what-s-the-difference-between-a2-a6-and-a7-greeting-cards.md),
  [Gelato](https://www.gelato.com/blog/greeting-card-envelope-sizes)):

  | Card | Folded size | Unfolded (flat) | Fits 250 × 210 plot area? |
  |---|---|---|---|
  | US A2 | 4.25 × 5.5 in (108 × 140 mm) | 8.5 × 5.5 in (216 × 140 mm) | Yes, both |
  | US A6 | 4.5 × 6.25 in (114 × 159 mm). Some vendors say 4.625 in wide. | 9 × 6.25 in (229 × 159 mm) | Yes, but only small offsets fit flat |
  | US A7 / 5 × 7 | 5 × 7 in (127 × 178 mm) | 10 × 7 in (254 × 178 mm) | Folded only (254 > 250) |
  | ISO A6 | 105 × 148 mm | — | Yes |

- **Magnets:**
  - The Prusa removable sheet is spring steel held by magnets glued under the heatbed. Two
    pins locate a notch in the sheet
    ([Prusa steel sheets](https://help.prusa3d.com/article/flexible-steel-sheets-guidepost_2195)).
  - Small neodymium discs or flexible magnetic strip on top of the sheet hold paper well. An
    MK3 plotter holds paper with magnets on the bare bed
    ([MyMiniFactory 82098](https://www.myminifactory.com/object/3d-print-prusa-mk3-pen-plotter-82098)).
  - Keep the **bed cold**. Forum users say N-grade neodymium magnets can lose strength above
    about 60 °C
    ([forum](https://forum.prusa3d.com/forum/english-forum-general-discussion-announcements-and-releases/what-are-the-usual-measurements-of-neodymium-magnets-for-3d-printing/)),
    **unverified**.
  - Keep magnets outside the plot path, and set pen-up Z above the magnet height. Disc
    magnets are often 2–3 mm thick. Flexible magnetic sheet is lower.
- **Registration jig:** Print an L-shaped corner stop that locates on the sheet edges or on
  the bed's locating pins (the sheet is always in the same place). Add card-size pockets or
  stops for A2, A6 and A7, with magnets embedded in the jig. Plotting through a removable
  sheet means you can load cards off the printer.
- **Sheet surface:** Use the smooth or satin side. A textured PEI sheet will print its
  texture through thin card into the pen line (**expected, not tested**).
- **Flatness:** The spring compliance (±1 mm) absorbs card warp and bed variation. Optional
  `G29` mesh probing over the card area with the pen-and-stop method would correct the
  rest. Prusa's load-cell mesh normally uses the nozzle on bare steel, so paper thickness
  (about 0.2–0.4 mm for cardstock, **unverified**) adds a constant offset.

## Open questions

1. Is the Nextruder hotend-fan screw pattern, and the nozzle-to-screw offset, identical on
   MK4, MK4S and MK3.9? Measure it in the STEP files of 451501 and 451500, and on the
   printer.
2. ~~What is the license on the official Printables MK4 parts?~~ Resolved: GPL-2.0 for both
   451501 and 451500, so a remix of the fan cover must also be GPL-2.0.
3. Is the whole Nextruder, including the fan cover, on the load-cell sensed side? Test with
   the load-cell value in the LCD diagnostics while pressing on a fitted holder.
4. Can plume run `G28` or `G29` with the pen as the probe without firmware errors
   (for example, "loadcell measure failed")? Does the firmware tolerate the spring
   pre-travel?
5. Do the M2-screw clip-on (827264) and the fan-screw mount (860311) hold tip height within
   0.2 mm after pen changes? Download both and test-print them before designing from scratch.
6. What are the real barrel diameters of the owner's chosen pens? Measure with calipers.
7. Is a fountain pen in scope? It needs fixed nib orientation and possibly a tilt.
8. What are the soft-endstop limits and actual X/Y travel beyond 250 × 210 (`M211`), and how
   much card area is reachable with the final offset?
