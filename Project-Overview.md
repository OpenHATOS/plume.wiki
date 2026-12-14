# Project overview

This page summarises the research pages and records the working decisions.
For details and sources, follow the links. Research date: 2026-12-10.
Nothing here has been tested on a printer yet.

## Pipeline

```
handwriting samples (tablet strokes)
        │  capture app (browser pointer events)
        ▼
single-stroke glyph set  ── several variants per letter, joins, ligatures
        │  plume layout engine: wrapping, kerning, seeded jitter (baseline, size, slant)
        ▼
SVG (mm, card coordinates)
        │  vpype: merge, sort strokes in reading order, simplify, page layout
        ▼
G-code (G1 only, no E moves)  ── pen up/down Z, pen-to-nozzle offset, card origin
        │  preview: NC Viewer / PrusaSlicer G-code viewer / "air" dry run
        ▼
PrusaLink PUT /api/v1/files/usb/<name>.gcode  ──►  MK4
```

## Decisions so far (proposed, to confirm by testing)

| Topic | Proposal | Why | Page |
|------|----------|-----|------|
| Firmware | Stay on **stock** Prusa firmware | Load-cell homing and probing need no hot nozzle; nozzle cleaning (`G29 P9`) is only in the start G-code and can be left out. Custom firmware means breaking the "appendix" seal for good. | [[Load-Cell-and-Firmware]] |
| File format | Send plain **ASCII `.gcode`**, not `.bgcode` | The MK4 accepts ASCII. Card plots are small. Prusa's converter (`libbgcode`, AGPL-3.0) only accepts files that look like PrusaSlicer output. | [[G-code-bgcode-and-PrusaLink]] |
| Metadata | Include `M862.3 P "MK4"` (or the matching model), `M862.6 P "Input shaper"`, a time estimate and QOI thumbnails; **leave out** the `filament used` and `filament_type` comments | Without `M862.6` the printer shows a warning that waits for a tap. Without filament metadata, the "no filament" prompt does not appear. | [[G-code-bgcode-and-PrusaLink]], [[Load-Cell-and-Firmware]] |
| Motion | Straight `G1` moves with 0.02–0.05 mm curve flattening; no G2/G3 at first | Arcs are supported but have reported problems with mesh levelling; G1 is predictable. | [[SVG-to-G-code]] |
| Handwriting | **Phase 1:** own single-line font captured on a tablet, 3–8 variants per letter, plume's own layout engine. **Phase 2:** ML synthesis (Graves RNN priming) as an experiment | A plotter needs stroke order. Scans and image-based ML lose it; outline fonts (Calligraphr) can't be drawn with a pen. | [[Handwriting-to-SVG]] |
| Software stack | Python, with vpype as a library, a custom G-code emitter and a PrusaLink upload (PrusaLinkPy or plain HTTP) | vpype (MIT) already handles path optimisation and layout; vpype-gcode has no Prusa profile and its last release is from 2022. | [[SVG-to-G-code]] |
| Paper | Folded card on the smooth side of a **cold** steel sheet, held by flat magnets or a printed corner jig. Keep the card clear of the homing points. | Homing and sheet detection put the nozzle at about X14/Y−4 and X−1/Y−4; the pen tip must land on bare sheet there. | [[Print-Head-Attachment]], [[Load-Cell-and-Firmware]] |

## The main open design question: pen as the probe

The goal is for the load cell to find the paper through the pen. The research
splits on how feasible that is:

- **Rigid pen, homing (G28):** likely works. Homing triggers at about 40 g with no extra checks. The pen must be the lowest point of the head, and it must land on the sheet at the homing points.
- **Rigid pen, mesh or point probing (`G29 P1`, `G30`):** triggers at about 125 g. Afterwards the firmware checks the force curve with a classifier tuned for a rigid nozzle. A rigid pen should pass; a ballpoint or gel pen tip should survive about 125 g, but the peak force has not been measured.
- **Spring-loaded pen:** will very likely **fail** the probe check. It also hides the contact, because a soft spring (20–60 g) compresses fully before the load cell triggers.
- **No published Nextruder plotter uses the pen as the probe** (checked on Printables, 2026-12-10). The CORE One plotters fit a spacer during homing, and ramity warns that probing with the pen fitted can damage the printer. The pen-as-probe test is new ground: start with low-risk steps (single `G30` at slow speed, a rigid or hard-stopped pen, hand on the power switch).
- **Fallback used by existing community mounts:** home without the pen, pause (`M0`), insert the pen at a known Z, then write. The trigger forces are fixed in the firmware.

**Preferred mount: [[Nozzle-Pen-Adapter]] (direct mount).** With the Prusa Nozzle removed, a bare BIC Round Stic refill fits the nozzle's bore. The **nozzle clamp screws on the heatsink** hold it (owner's fit test, 2026-12-10). The pen writes at the nozzle position, with no XY offset and a rigid probe path. A printed collet (rev A, `hardware/nozzle-pen-adapter/`) is the fallback. Next step: the pen-as-probe test (`G28`, then repeated `G30`).

**Proposed holder for the first test** (combines both pages): a holder that can be **locked rigid** for homing and probing, with a **stiff flexure** (about 20–40 g/mm, 2–3 mm travel, with a hard end stop) for writing. Fit it to the two M3 hotend-fan screws. Run the rigid-pen probe experiment first. The holder design depends on the result.

## Roadmap

| Phase | Deliverable | Done when |
|------|-------------|-----------|
| 0 | Pen holder v1 (CadQuery, printed). *Status 2026-12-11: the refill mounts directly in the nozzle position and probes with the load cell; a rigid pen tears paper, so a compliant mount is next. See [[Nozzle-Pen-Adapter]].* Hand-written test G-code: square, circles, text set in a stock Hershey font through vpype. Upload over PrusaLink. | A clean line on a card. The rigid-pen G28/G30 experiment is recorded. |
| 1 | `plume` CLI: text → layout → SVG → G-code → upload, with a preview. Stroke-capture web app. Font format with variants. | A card written in the owner's handwriting. |
| 2 | Realism: seeded variation, joins and ligatures, speed variation. Batch cards from a CSV of names and messages. Envelope layouts. | A batch of seasonal cards. |
| 3 | Optional: ML style synthesis, scan import. | Experiment report. |

## Licensing notes

- Prusa MK4/MK4S printable parts (Printables 451501/451500, STL + STEP): **GPL-2.0**. A holder remixed from them must be GPL-2.0. The CORE One full CAD (1520471) is under **OCL v1**. Community pen plotters vary: abikloro, Naigo and Shunky are CC BY; ramity is public domain; the mod M3 and MK4S magnet adapter are CC BY-NC-SA; the CORE One plotters are CC BY-NC.
- `libbgcode` / `bgcode`: AGPL-3.0. Run it as a separate program; never link it.
- Firmware: GPLv3, graphics CC BY-NC-SA.
- vpype, vpype-gcode, PrusaLinkPy: MIT. gcodeplot, Gcodetools, DrawingBotV3: GPL.
- `sjvasquez/handwriting-synthesis`: **no licence**, so it must not be copied. kurvengefahr: GPL-2.0.

## Test on the printer first

These items come from the open-question lists on each page:

1. Does G28 home correctly with a rigid pen below the nozzle? Does `G30` pass the probe check?
2. Do the pen tip and paper survive the probing force? Measure it with a kitchen scale under the pen.
3. Does the printer accept a G-code file with no filament metadata and no heating, without prompts? Does a remote start through `Print-After-Upload` still need a tap?
4. How does `M0` behave on the MK4 when it pauses to fit the pen?
5. Which firmware version does our printer run (MK4 or MK4S)?
6. Pen speed, pen-down Z, and dwell for each pen and paper.
