# SVG to G-code

This page covers how plume turns single-stroke SVG handwriting into G-code that a
Prusa MK4 runs with a pen in place of the hotend. It covers existing tools, plotting
G-code practice, making the output look handwritten, card handling, and a proposed
software stack.

Research date: 2026-12-10. Repository facts (licence, last push, latest release)
come from the GitHub, PyPI and crates.io APIs on that date. Items marked
**(unverified)** are reasonable starting points that no source confirmed. Measure
them on the printer before relying on them.

---

## 1. Existing SVG to G-code tools

### 1.1 Comparison

| Tool | Language | Licence | Latest release / last push | Pen-plotter fit | Configurability | Notes |
|---|---|---|---|---|---|---|
| [vpype](https://github.com/abey79/vpype) | Python (3.11 to 3.13) | MIT | 1.15.0 (2025-08-04) / pushed 2026-12 | Excellent: built for plotters | CLI pipeline + Python API (`vpype.Document`, `vpype.LineCollection`, `vpype_cli.execute`) ([API](https://vpype.readthedocs.io/en/latest/api.html)) | Has no G-code output of its own. Needs vpype-gcode or vpype-gscrib. |
| [vpype-gcode](https://github.com/plottertools/vpype-gcode) (`gwrite`) | Python | MIT | 0.13.0 (2022-10-17) / pushed 2025-09 | Good: template-based output | TOML profiles with `document_start`, `line_start`, `segment_first`, `offset_x`, `vertical_flip` and so on | No bundled Marlin or Prusa profile. Slow release cadence. The README expects it to merge into vpype eventually. |
| [vpype-gscrib](https://github.com/joansalasoler/vpype-gscrib) | Python | **GPL-3.0** | pushed 2025-11 | Good (CNC, laser and plotter G-code) | Built on [gscrib](https://github.com/joansalasoler/gscrib) | Newer than vpype-gcode. Options not reviewed in detail **(unverified)**. The GPL matters if plume links it. |
| [svg2gcode](https://github.com/sameer/svg2gcode) | Rust (CLI, library crate, web UI) | MIT | cli-v0.0.19 (2026-11-01); crate 0.4.1 / pushed 2026-11 | Good | `--on/--off`, `--begin/--end`, `--tolerance` (mm), `--feedrate`, `--origin`, `--dimensions`, `--circular-interpolation` (G2/G3), `--settings` JSON | Active. Has no path optimisation (sorting or merging), so it converts paths in document order. |
| [juicy-gcode](https://github.com/domoszlai/juicy-gcode) | Haskell | MIT | v1.0.0.0 (2023-05-29) | Fair | YAML flavour file (begin/end, tool on/off, per-colour feed); `--tolerance` default 0.1 mm; output as biarc G2/G3, linear G1 or cubic G5 | No commits since 2023. Biarc output is its main feature. |
| [gcodeplot](https://github.com/arpruss/gcodeplot) (arpruss) | Python + Inkscape `.inx` | **GPL** (LICENSE is GNU GPL; version not checked) | 0.12 (2022-11-21) / pushed 2025-04 | Good: written for "3-axis machine as a pen plotter" | `--work-z`, `--lift-delta-z`, `--safe-delta-z`, `--pen-up-speed`, `--pen-down-speed`, `--z-speed`, `--tool-offset`, `--sort`, `--optimization-time`, `--lift-command/--down-command`, `--init-code/--end-code`, shading (from the source's option parser) | Targets 3D printers and Z-lift directly. Old codebase. Does not render SVG text. |
| [Inkscape Gcodetools](https://github.com/cnc-club/gcodetools) | Python (Inkscape extension) | GPL-2.0+ | no releases; GitHub mirror pushed 2026-01 | Poor to fair (CNC milling oriented) | Many dialogs; orientation points required | Inkscape split it out into [its own repository](https://gitlab.com/inkscape/extensions/-/merge_requests/402), whose MR describes it as **unmaintained**. |
| [J Tech Photonics Laser Tool](https://github.com/JTechPhotonics/J-Tech-Photonics-Laser-Tool) | Python (Inkscape ≥ 1.0 extension) | MIT | v2.5.1 (2022-07-08) / pushed 2026-02 | Fair: laser M3/M5 on/off by default; you can replace these with Z moves | UI around [PadLex/SvgToGcode](https://github.com/PadLex/SvgToGcode) (MIT, last push 2023-12) | Uses the document units (mm or in). Has no path sorting. |
| [DrawingBotV3](https://github.com/SonarSonic/DrawingBotV3) | Java (desktop GUI) | GPL-3.0 (free edition; a paid Premium edition also exists) | v1.6.25-stable-free (2025-10-08) | Fair for G-code | Start/End/Pen Up/Pen Down/Layer commands, X/Y offset, curve flatness in mm, comment style ([docs](https://docs.drawingbotv3.com/en/latest/exportsettings.html)) | Built to turn images into drawings. Its docs say G-code export "is not as reliable as SVG export and has only been added for convenience". |
| [Polargraph controller](https://github.com/euphy/polargraphcontroller) | Processing (Java) | GPL (inferred from `gpl.txt`) | 2017 release / pushed 2020-03 | **Not applicable** | n/a | Drives hanging wall plotters with a custom serial command language, not G-code. |
| [Saxi](https://github.com/alexrudd2/saxi) | TypeScript | AGPL-3.0 | pushed 2026-12 | Reference only | n/a | Drives AxiDraw (EBB protocol), not G-code. Its motion planner is a useful reference. |

Useful vpype plugins (all MIT unless noted):

- [occult](https://github.com/LoicGoulefert/occult) does hidden-line removal (pushed 2025-10). Handwriting rarely needs it.
- [deduplicate](https://github.com/LoicGoulefert/deduplicate) removes duplicate or overlapping lines (0.1.0, 2022; pushed 2026-08). Use it when glyphs overlap at joins.
- [vpype-ttf](https://github.com/johnbentcope/vpype-ttf) renders TTF text (pushed 2024-12). It produces outlines, so it is not suitable for single-stroke writing.
- The [vpype README](https://github.com/abey79/vpype) lists more plugins, such as vpype-gscrib, deoverlap and vsketch.

Built-in vpype commands that plume needs ([reference](https://vpype.readthedocs.io/en/latest/reference.html)):

| Command | Purpose for plume | Default |
|---|---|---|
| `read -q` | SVG curve flattening (quantization) | 0.1 mm. Use 0.02 to 0.05 mm for small letters. |
| `linemerge -t` | Join paths whose ends lie within a tolerance. This removes pen lifts inside a glyph. | 0.05 mm |
| `linesort [-t/--two-opt] [-f/--no-flip]` | Reorder and flip paths to cut pen-up travel | flipping on, two-opt off, 250 passes |
| `linesimplify -t` | Drop redundant points | 0.05 mm |
| `reloop` | Randomise the seam of closed paths | 0.05 mm |
| `layout SIZE` / `pagesize` | Place on a page such as `5x7in` or `108x140mm`, with `--align`, `--valign`, `--fit-to-margins` | centred |
| `text -f cursive\|scripts\|futural…` | Built-in Hershey single-stroke text | size 18 |
| `filter -m` | Drop tiny fragments | — |

### 1.2 vpype-gcode profile for the MK4 (proposed, untested)

vpype-gcode ships only generic profiles. Its `gcodemm` profile is `G21/G17/G90`,
`G00`/`G01` and `vertical_flip = true`
([bundled_configs.toml](https://github.com/plottertools/vpype-gcode/blob/main/vpype_gcode/bundled_configs.toml)).
Profile keys from `gwrite.py`: `document_start`, `document_end`, `layer_start`,
`layer_end`, `layer_join`, `line_start`, `line_end`, `line_join`, `segment_first`,
`segment`, `segment_last`, `unit`, `scale_x/y`, `offset_x/y`, `vertical_flip`,
`horizontal_flip`, `invert_x/y`, `info`. Templates use Python `.format()`, so
literal braces must be doubled.

The profile below is a starting point for plume only. Its Z heights and speeds are
**unverified** and need calibration.

```toml
[gwrite.plume_mk4]
unit = "mm"
vertical_flip = true          # SVG y-down -> printer y-up
offset_x = 60.0               # card origin on bed minus pen-to-nozzle offset (calibrate)
offset_y = 40.0
document_start = """M862.3 P "MK4" ; optional model check (Buddy fw)
M104 S0
M140 S0
M107
G21
G90
M204 P800 T1500          ; draw/travel accel, mm/s^2 (unverified)
G0 Z8 F900
"""
segment_first = "G0 X{x:.3f} Y{y:.3f} F9000\nG1 Z0.0 F900\nG4 P150\n"
segment       = "G1 X{x:.3f} Y{y:.3f} F1800\n"
line_end      = "G1 Z1.5 F900\n"
document_end  = "G0 Z15 F900\nG0 X0 Y200 F9000\nM84\n"
```

This writes at F1800 (30 mm/s). Between strokes it lifts the pen 1.5 mm, not a
full lift, because most travel is within a word.

---

## 2. Plotter G-code practice for the MK4

### 2.1 MK4-specific constraints

- **Homing and probing use the nozzle.** The MK4 homes Z and probes the bed mesh
  through the nozzle load cell. A pen tip below the nozzle collides during `G28`
  or `G29`. The [Printables MK4 M3 pen plotter](https://www.printables.com/model/860311-pen-plotter-for-prusa-mk4-mod-m3)
  design ships start G-code that tells the user to remove the pen before homing
  (from the listing as summarised by search; the page blocked direct fetch). plume
  should home and position with the pen out or raised, then pause with `M0` so the
  user can insert or lower the pen. On Buddy firmware, `M0` "pauses the print and
  waits for user interaction"
  ([Buddy G-codes](https://help.prusa3d.com/article/buddy-firmware-specific-g-codes_633112)).
- **G-codes documented for Buddy firmware** (MINI, MK4, MK3.5, XL) in the same
  article:
  - G2/G3 and G4 (link only).
  - `G28` with X/Y/Z/C.
  - `G29`, which starts mesh bed levelling.
  - `M555 X Y W H` to limit the area that MBL probes.
  - `M862.x` print checks (for example `M862.3 P "MK4"`).
  - `M593` input shaper and `M74` bed mass.
  - `M84`.
  - M201, M203, M204 and M205 are link-only, so their behaviour on Buddy
    firmware is **unverified**.
- **Arcs (G2/G3)** are implemented on Buddy firmware, and PrusaSlicer 2.7+ can emit
  them ([forum thread](https://forum.prusa3d.com/forum/english-forum-original-prusa-i3-mk4-hardware-firmware-and-software-help/g2-and-g3-arcs-dont-work-properly-on-mk4)).
  One MK4 user on firmware 4.7.1 reported arc problems. The i3 firmware docs say
  G2/G3 "don't properly work with MBL enabled"
  ([i3 G-codes](https://help.prusa3d.com/article/prusa-firmware-specific-g-code-commands_112173)).
  **Recommendation:** emit G1 segments only, with a flattening tolerance of
  0.02 to 0.05 mm. The files are larger, but handwriting is small and bgcode
  compresses well. Arcs can come back later behind a flag once tested.
- **Binary G-code**: the MK4 needs firmware ≥ 5.1.0-alpha2 to print `.bgcode`.
  Convert with the `bgcode` CLI from [libbgcode](https://github.com/prusa3d/libbgcode)
  (`bgcode file.gcode` writes `file.bgcode`; [man page](https://manpages.ubuntu.com/manpages/plucky/man1/bgcode.1.html)).
  You can also use PrusaSlicer's File → Convert
  ([Prusa help](https://help.prusa3d.com/article/binary-g-code_646763)).
  libbgcode is **AGPL-3.0**: calling the CLI as a separate process keeps plume's
  licence independent. The repository also contains `pybgcode` Python bindings,
  which are not on PyPI. The Rust crate [binarygcode](https://crates.io/crates/binarygcode)
  (MIT, 0.0.3) is immature.
- **Upload**: PrusaLink's OpenAPI spec defines `PUT /api/v1/files/{storage}/{path}`
  with the headers `Print-After-Upload: ?1`, `Overwrite: ?1` and `Content-Length`,
  and **HTTP Digest** auth. It returns 201, 401, 404 or 409
  ([openapi.yaml](https://github.com/prusa3d/Prusa-Link-Web/blob/master/spec/openapi.yaml)).
  [PrusaLinkPy](https://github.com/guillaume-rico/PrusaLinkPy) (MIT, 2.2.1) wraps
  it for firmware ≥ 5.1.0.

### 2.2 Recommended parameters (starting values; all need calibration)

| Parameter | Start value | Rationale / source |
|---|---|---|
| Pen-down Z | the Z where the tip just touches, minus 0.2 to 0.5 mm of spring preload | Spring holders should sit 1 to 2 mm into their travel at contact, with "as little preload as you can without the pen skipping" ([holder survey](https://forum.v1engineering.com/t/softer-pen-flexure/10620)) **(unverified numbers)** |
| Pen-up Z (within a word) | +1 to 2 mm | Keeps Z travel short. Most lifts are between strokes of one word. |
| Safe Z (long travel or card change) | +8 to 15 mm | Clears the card edge and any clips |
| Z speed | F600 to F1200 (10 to 20 mm/s) | The MK4 Z axis is a leadscrew. Fast drops stab the paper. **(unverified)** |
| Writing speed | 20 to 40 mm/s for fineliners and rollerballs; 15 to 25 mm/s for gel pens | AxiDraw defaults to pen-down at 25 % and pen-up at 75 % of maximum ([AxiDraw CLI](https://axidraw.com/doc/cli_api/)). Gel ink "needs a moment to flow", so slow down ([Austin Gallery blog](https://www.austingallery.org/blog/best-pens-for-pen-plotters-2026)). |
| Travel speed | 100 to 150 mm/s | Pen up, so quality does not matter |
| Pen-down dwell | `G4 P100` to `P250` | AxiDraw has `pen_delay_down` (default 0 ms). Gel pens benefit from "a short pause after each pen-down" ([blog](https://www.austingallery.org/blog/best-pens-for-pen-plotters-2026)). |
| Acceleration while drawing | 500 to 1000 mm/s² (`M204 P`); keep input shaper on | Lower acceleration and jerk reduce wobble and ringing ([V1E forum](https://forum.v1engineering.com/t/stuttering-and-slow/10413)). The pen holder sticks out from the toolhead, which adds compliance. **(unverified values)** |
| Curve flattening | 0.02 to 0.05 mm chord error | Below pen line width (about 0.3 to 0.5 mm). vpype `read -q` defaults to 0.1 mm. |
| Merge tolerance | 0.05 to 0.2 mm | vpype `linemerge` default 0.05 mm. Larger values join cursive strokes but can bridge real gaps. |

Restore motion settings at the end of the job. The printer goes back to printing
afterwards, and plume should not leave non-default acceleration in RAM (`M204`
is not saved without `M500`).

### 2.3 Path ordering

- Merge first (`linemerge`), then sort (`linesort --two-opt`). The AxiDraw
  `reordering` levels are 0 (join adjoining paths), 1 (reorder), 2 (allow
  reversal) and 4 (strict file order) ([AxiDraw CLI](https://axidraw.com/doc/cli_api/)).
- **For handwriting, do not globally optimise across the card.** Sort *within* a
  word or line and keep lines in reading order. Section 4.1 explains why.
- Pen lifts within a glyph are expensive: each Z cycle plus dwell takes about
  0.3 to 0.5 s. Prefer stroke fonts whose glyphs are drawn in one stroke.

### 2.4 Coordinate transforms

SVG units are px at 96 per inch, or explicit mm. Y points down, with the origin at
top-left. The printer uses mm, Y points toward the back, and the origin is at
front-left. For a card placed with its bottom-left corner at bed position
(`cx`, `cy`) and a pen offset of (`px`, `py`) from the nozzle:

```
x_bed = cx + x_svg_mm            - px
y_bed = cy + (card_h - y_svg_mm) - py
```

vpype-gcode does this with `vertical_flip` plus `offset_x/offset_y`. svg2gcode
uses `--origin` and `--dimensions`. Clip every coordinate against the reachable
area for the pen, which is the bed rectangle shifted by the pen offset. Reject the
job if any point falls outside the card, because gcodeplot notes that it "doesn't
check for clipping".

Common card sizes fit the 250 × 210 mm bed: US A2 cards are 108 × 140 mm, A7
cards are 127 × 178 mm, and #10 envelopes are 241 × 105 mm. A #10 envelope is
near the X limit once you subtract the pen offset, so check it per printer.

### 2.5 Bed unevenness

- Card stock is about 0.3 to 0.5 mm thick and lies on a textured PEI sheet. Height
  varies by a few tenths of a millimetre.
- A compliant holder makes mesh compensation unnecessary in practice. Compliant
  holders use a spring, a printed flexure or a free-floating weighted pen
  ([search summary](https://forum.v1engineering.com/t/softer-pen-flexure/10620),
  [OSE pen holder](https://wiki.opensourceecology.org/wiki/Pen_Holder)). The
  AxiDraw itself lets "the pen rest on its own weight"
  ([EMS pens wiki](https://wiki.evilmadscientist.com/Pens_for_AxiDraw)).
- Mesh probing needs the nozzle, with the pen removed. Whether a stored mesh stays
  active after `G28` without re-probing on Buddy firmware is **unverified**.
  **Recommendation:** use a spring or floating holder and skip MBL.

---

## 3. Making machine writing look handwritten

- **Glyph variants matter most.** EMS staff and users note that identical repeated
  letters give the output away. EMS knows of only one single-stroke
  handwriting font with automatic letter variants. They also point out that with
  direct handwriting capture, "no two letters are ever exactly the same"
  ([EMS forum](https://www.evilmadscientist.com/?p=28198)). plume should store 3
  to 5 variants per glyph, for example captured from the user's own handwriting on
  a tablet, and pick them at random, never using the same variant twice in a row.
- **Per-glyph perturbation**: apply small random rotation (±2°), scale (±3 %),
  shear, baseline offset (±0.2 mm) and kerning jitter. The `jitter` Rust crate
  does exactly this, with a `bake` mode that makes variants
  ([docs.rs](https://docs.rs/crate/jitter/0.2.0/source/README.md)). Hershey Text
  Advanced (EMS, commercial) adds baseline jitter and spacing variation
  ([EMS forum](https://www.evilmadscientist.com/?p=28198)). A 2007 synthesis
  paper describes the same approach: sample several glyph shapes, perturb each,
  then align them with varied spacing
  ([Pattern Recognition 40](https://zhouchenlin.github.io/Publications/2007-PR-Handwriting_Synthesis.pdf)).
- **Line-level drift**: let the baseline wander slowly (a low-frequency noise
  term), let the left margin drift, and let lines slope slightly. Real writers are
  not perfectly horizontal.
- **Low-frequency path noise**: add smooth noise of about 0.05 to 0.1 mm to the
  points. vpype `squiggles` does this at larger amplitudes (default 0.5 mm
  amplitude, 3 mm period).
- **Speed and pressure**: a 3D printer cannot vary pressure much, but plume can:
  - vary feed rate per stroke (±15 %);
  - slow down at stroke starts and ends;
  - with a spring holder, vary pen-down Z slightly to change pressure and,
    for fountain pens and brush pens, line width.

  The EMS pens wiki notes that some pens' ink flow varies with speed
  ([EMS pens wiki](https://wiki.evilmadscientist.com/Pens_for_AxiDraw)).
- **Fonts**:
  - Hershey fonts are built into vpype `text` (`cursive`, `scripts`, `scriptc`).
  - EMS single-stroke SVG fonts ship with Inkscape's Hershey Text extension,
    under Extensions → Text, since Inkscape 1.0
    ([EMS wiki](https://wiki.evilmadscientist.com/Hershey_Text)). Check each
    font's licence before bundling **(unverified)**.
  - [Relief SingleLine](https://github.com/isdat-type/Relief-SingleLine) is
    OFL-1.1, but it is a sans font, not a script.
  - [Inkscape stroke-font extensions](https://github.com/Shriinivas/inkscapestrokefont)
    (GPL-2.0) can author SVG stroke fonts.
  - Commercial multi-variant stroke fonts cost about $130 each, per the EMS
    forum thread above.
- **ML synthesis** (optional, later): [sjvasquez/handwriting-synthesis](https://github.com/sjvasquez/handwriting-synthesis)
  is a Graves-style RNN that outputs stroke sequences. It has **no licence
  file** and its last push was 2024-01, so do not vendor it.

---

## 4. Practical card concerns

### 4.1 Drying and smear

- The pen does not drag on the card while it is up. Smears come from pen-down
  strokes that cross wet ink, such as t-bars and i-dots added at the end, and
  from the user's hand when the card comes off the bed.
- Order output so ink has time to dry:
  - write in reading order, line by line, top to bottom of the card as seen by
    the reader;
  - do deferred strokes (crossbars, dots) per *word*, not per page;
  - never sort strokes across lines in a way that returns to an area that is
    still wet.
- Gel ink "stays wet longer", so avoid dragging across fresh lines
  ([Austin Gallery](https://www.austingallery.org/blog/best-pens-for-pen-plotters-2026)).
  Jackson's Art used a 30 s drying benchmark when it tested for smudging
  ([Jackson's](https://www.jacksonsart.com/blog/?p=19097)).
- Let the card rest about 30 to 60 s before removing it, or more for gel pens on
  coated stock **(unverified)**.

### 4.2 Pen choice by paper

- **Uncoated or textured cardstock**: fineliners (Pigma Micron, Staedtler) and
  rollerballs (Pilot Precise V5) do well. Gel pens "may skip on certain paper
  textures". The fix is to plot each path in both directions
  ([EMS pens wiki](https://wiki.evilmadscientist.com/Pens_for_AxiDraw)). Fountain
  pens such as the Lamy Safari give "extraordinarily consistent ink flow at a
  variety of speeds".
- **Coated, glossy or silk stock**: water-based ink beads and smears. Use a
  pigment gel pen or a paint marker (Uni Posca), and allow long drying times.
  No controlled source covers coated stock, so **test first**.
- Use light pressure and gentle speeds for longer pen life
  ([EMS pens wiki](https://wiki.evilmadscientist.com/Pens_for_AxiDraw)).

### 4.3 Envelopes and fixturing

- Envelopes have a raised flap and seams, so the surface is uneven. A spring holder
  and a raised safe Z are essential. Write on the front, away from the flap.
- Fix cards with a printed corner jig (registration stops) clipped to the steel
  sheet, or with low-tack tape. Use magnets only outside the travel path, and keep
  plume's clipping box clear of them.
- Calibrate the pen offset once per holder. Plot a crosshair, measure it, and store
  `px` and `py` in the config.

### 4.4 Templating and batches

- Input is a CSV with columns such as `name`, `message`, `address_line1…` and
  `template`. Templates are text with `{name}` placeholders, and each also stores
  the card size, margins, font, size and line spacing.
- Each row produces one job. Use a per-row random seed (for example a hash of the
  row) so that a re-run gives the same output, while different cards differ.
- Name output files after the row (`0007-smith.bgcode`) and add `M117` or
  `M0` "insert card 7" prompts. Because each card is placed by hand, upload jobs
  one at a time.

---

## 5. Recommended stack and architecture

### 5.1 Language

**Recommendation: Python for v1, with vpype as a library.** Keep the pipeline
stages pure so you can port hot paths to Rust later if they need it.

| | Python + vpype | Rust |
|---|---|---|
| Path optimisation | `linemerge`, `linesort --two-opt`, `linesimplify`, `reloop` all exist and are tested | Must be written by hand. [vsvg](https://crates.io/crates/vsvg) (MIT, 0.5.0, 2024-09) is vpype's author's Rust port but is early and quiet. |
| SVG parsing / flattening | vpype `read` (quantization) | [usvg](https://crates.io/crates/usvg) 0.51 + [kurbo](https://crates.io/crates/kurbo) / [lyon_geom](https://crates.io/crates/lyon_geom) (MIT/Apache) are excellent |
| G-code emit | Own emitter (about 100 lines), or vpype-gcode templates | [svg2gcode](https://crates.io/crates/svg2gcode) crate (MIT, 0.4.1) or own emitter |
| bgcode | `bgcode` CLI (AGPL, run as a subprocess) | Same CLI; `binarygcode` crate is 0.0.3 |
| PrusaLink | PrusaLinkPy (MIT) or `requests` + digest auth | `reqwest` + a digest auth crate |
| Preview | vpype `show` / vpype-viewer, matplotlib | egui or SVG rendering |
| Iteration speed on visual tuning | High | Lower |

vpype requires Python ≥ 3.11 and < 3.14 (PyPI metadata). Pin it.

### 5.2 Pipeline

```
CSV row + template + style
   │
   ▼
[1] text layout        wrap, justify, line spacing; per-row RNG seed
   │
   ▼
[2] glyph synthesis    pick glyph variant, jitter (rotate/scale/shear/baseline),
   │                   kerning noise, baseline drift   -> list of polylines (mm, y-down)
   ▼
[3] SVG (artifact)     write card-sized SVG for review/archive
   │
   ▼
[4] optimise           linemerge (per word) -> deduplicate -> linesort within word
   │                   -> linesimplify; keep line/word order for drying
   ▼
[5] place & transform  y-flip, card origin on bed, pen offset, clip to card + bed
   │
   ▼
[6] G-code emit        G1-only; Z up/down/safe; G4 dwell; feed variation;
   │                   start: model check, heaters off, home with pen out, M0 insert pen
   │                   end: safe Z, park, restore M204, M84
   ▼
[7] validate           bounds, max Z, no extrusion (E) words, no heater commands,
   │                   estimated time
   ▼
[8] bgcode             `bgcode out.gcode` (subprocess)
   │
   ▼
[9] upload             PrusaLink PUT /api/v1/files/usb/<name>.bgcode (digest auth,
                       Print-After-Upload optional)
```

Stages 1 to 5 work in mm with no printer knowledge. Only stage 6 knows the MK4,
and it reads a `printer.toml` that holds Z heights, offsets, speeds and the bed
size. That split keeps the layout, rendering and machine code separate.

### 5.3 Preview and testing

- **Unit tests** (pytest):
  - golden G-code for fixed seeds;
  - property tests: all points inside the card, pen down only inside the card,
    every pen-down followed by a dwell, no `E`, `M104` or `M109` with non-zero
    temperatures;
  - the transform round trip.
- **Visual preview**:
  - render the post-optimisation paths with pen-up moves in a separate colour
    (vpype `show`, or matplotlib to PNG);
  - also render the emitted G-code back to an image by parsing G0, G1 and Z
    transitions, which catches emitter bugs.
- **External viewers**:
  - [NC Viewer](https://ncviewer.com) (browser, renders G0, G1 and Z moves);
  - PrusaSlicer's G-code viewer (File → G-code preview, or the standalone
    `prusa-gcodeviewer`). PrusaSlicer shows non-extruding moves only as
    "travel", so turn on travel display **(unverified for G-code without
    extrusion)**.
- **Dry run on the printer**:
  - run the first job with the pen raised 5 mm (an `air` mode that sets
    pen-down Z = safe Z);
  - then on scrap card;
  - plot a calibration sheet of a crosshair, a 50 mm square, circles and the test
    phrase at three speeds.

---

## Sources

The sources are linked inline. Key primary sources:

- [vpype](https://github.com/abey79/vpype), [vpype reference](https://vpype.readthedocs.io/en/latest/reference.html), [vpype-gcode](https://github.com/plottertools/vpype-gcode)
- [svg2gcode](https://github.com/sameer/svg2gcode), [juicy-gcode](https://github.com/domoszlai/juicy-gcode), [gcodeplot](https://github.com/arpruss/gcodeplot), [DrawingBotV3 export docs](https://docs.drawingbotv3.com/en/latest/exportsettings.html), [J Tech laser tool](https://github.com/JTechPhotonics/J-Tech-Photonics-Laser-Tool)
- [Prusa Buddy firmware G-codes](https://help.prusa3d.com/article/buddy-firmware-specific-g-codes_633112), [Prusa binary G-code](https://help.prusa3d.com/article/binary-g-code_646763), [libbgcode](https://github.com/prusa3d/libbgcode), [PrusaLink OpenAPI](https://github.com/prusa3d/Prusa-Link-Web/blob/master/spec/openapi.yaml)
- [AxiDraw CLI API](https://axidraw.com/doc/cli_api/), [EMS Pens for AxiDraw](https://wiki.evilmadscientist.com/Pens_for_AxiDraw), [EMS handwriting font thread](https://www.evilmadscientist.com/?p=28198)
