# Nozzle pen adapter

**Idea (from the owner, 2026-12-10):** remove the MK4's Prusa Nozzle and screw in a
printed "dummy nozzle" that holds a BIC Round Stic M refill. The ballpoint sits where the
nozzle tip was, and the ink tube runs up the hotend like filament does.

Status: **direct mount works as a probe; a rigid pen does not write well (2026-12-11).**
The pen homes and probes on mk4-3. Without a mesh it did not mark the paper. With a
pen-probed mesh it dug in and tore the paper. The next step is a compliant mount: see
[Next: a compliant mount](#next-a-compliant-mount). The printed collet (rev A, below) is
the fallback.

## Preferred: direct mount, no adapter

**Owner's fit test (2026-12-10):** with the Prusa Nozzle removed, the bare refill slides
into the nozzle's place. Its ink tube fits "almost perfectly" in the bore where the
nozzle's heatbreak tube sits, and the **nozzle clamp screws on the heatsink** hold it.

This matches the dimensions: the ink tube is 3.0 mm OD (GrabCAD STEP), and the Prusa
Nozzle heatbreak tube is ≈ 3.0 mm OD (scaled from E3D's drawing). The bore centres the
refill on the nozzle axis, so the pen writes at the nozzle XY position. Nothing to print.

### Mounting procedure (proposed)

**WARNING:** Do not heat the hotend while the refill is installed. The refill melts. Do not
preheat from the LCD or PrusaLink, and do not send `M104` or `M109`.

1. Remove the Prusa Nozzle. Follow Prusa's MK4 nozzle-change guide.
2. Push the refill up into the bore until the **top of the blue nose touches the bottom of
   the heater block**. The nose top then takes the probe and writing force, not the screw
   friction on the soft ink tube.
3. Tighten the heatsink clamp screws only enough to hold the refill. **Do not crush the
   ink tube.** A flat tube can stop the ink flow.
4. Check the top of the ink tube. About 83 mm of tube is above the nose (STEP model). In the
   CORE One CAD the tube goes through the gear cavity and stops about 1.5 mm below the
   Ø 2.2 mm bore under the filament sensor (see [the pen inside the Nextruder](#the-pen-inside-the-nextruder-core-one-cad)).
   The idler gear presses on it there. The owner confirmed this on mk4-3: the tube reaches
   the bottom of the filament sensor part. Open the idler, or cut the tube.
5. Expected ball position: about **33 mm below the heater block bottom** (13.0 mm nose +
   19.7 mm shoulder-to-ball). Measure it.

### Pen-as-probe test: first result (2026-12-10, printer mk4-3, firmware 8.0.3)

**Passed.** With the refill in the heatsink clamp: `G28` homed with the pen on the bare
sheet, then four `G30 X125 Y105` probes on paper ran with **no errors**, and the refill
**did not move** in the clamp. The probe classifier accepts the rigid refill.
PrusaLink does not show the `G30` Z values, so repeatability is not measured yet.
Measure it later over a serial console (USB) or with a dial gauge.

Safety notes from this test:
- The MK4 firmware lifts only `Z_HOMING_HEIGHT` = 4 mm before it homes X and Y. Raise Z to
  20 mm or more before a pen job, so the pen cannot hit the sheet magnets.
- plume G-code travels at Z 15 for every move longer than 6 mm, and keeps magnets out of
  the writing area.

### Writing tests: hello world (2026-12-10/11, mk4-3)

Files and generator: [`tests/hello-world`](https://github.com/OpenHATOS/plume/tree/main/tests/hello-world).
All runs use the refill in the heatsink clamp, no heating, Hershey "cursive" text, 25 mm/s.

| Run | Z reference | Pen-down rows | Result |
|---|---|---|---|
| v1 | `G28` only (front-left corner) | +0.05, −0.05, −0.15 | **No marks.** The paper surface is not at the homing-point height. |
| v2 | Mesh probed with the pen over the writing area (`M555` + `G29 P1`, `G29 A`) | 0.00, −0.10, −0.20, −0.30 | Mesh probing on paper worked with the pen. **The pen dug in and tore the paper from about the −0.10 row.** |
| v1 again | `G28` only | as v1 | Paused at 4 % (ATTENTION) before any writing, with the head partly disassembled. Cause not recorded. |

What this shows:
- The load cell and the pen together give a usable Z 0 on paper (the mesh run).
- **A rigid pen has a working depth range smaller than 0.1 mm.** This is less than the
  mesh interpolation error and the lift of loose paper. Real pen plotters use a light
  spring or a weight for this reason.
- The ball point catches and tears thin loose-leaf paper. Use card stock for tests.

The first upload showed a compatibility warning at each start. Copying the PrusaSlicer
2.9.7 MK4 Input Shaper 0.4 start checks (`M862.1 P0.4 A0 F0`, `M862.3 P "MK4"`,
`M862.5 P2`, `M862.6 P"Input shaper"`, `M115 U8.0.0+17068`) and its end metadata
(`printer_model = MK4IS`, `nozzle_diameter = 0.4`, `filament_type = PLA`,
`filament used [g] = 0.00`) removed the warning. See [[G-code-bgcode-and-PrusaLink]].

### Next: a compliant mount

Requirements:
- A light, nearly constant pen force while writing (start at 30–60 g).
- A **hard stop** for probing, so the load cell feels a rigid pen. The nose top against the
  heater block bottom is that stop: the pen floats down a little (about 1.5 mm), and the
  paper pushes it back up to the stop only during probing.
- Temporary and small changes to the printer.

| Option | How | Notes |
|---|---|---|
| Weight | A printed ring with M3 nuts (about 30 g) clamped on the blue nose. Thumb screws loose so the tube slides. | Constant force at any height error. Nothing inside the head. |
| Pen spring | The spring of a click pen over the ink tube, between the heater block and the nose. | Costs nothing, comes off in seconds. Coil-bind is a second stop. |
| Magnets outside the head | Repelling ring magnets (about 8 × 3.2 × 3 mm): one in a clip under the heater block, one on the nose top. | Owner's idea, moved outside. No steel near, about 85 mm from the filament-sensor Hall sensor. Force rises steeply as the gap closes. |
| Magnets in the gear cavity | One magnet on the ink tube top, one under the filament sensor. | **Does not fit** with the idler levers installed (see below). The steel motor face is 3.4 mm from the axis and pulls the magnet sideways. The Hall-effect filament sensor sits directly above. |

All options need a stop that keeps the pen from falling out, for example a small collar on
the ink tube in the gear cavity. The ink tube is a close fit in the Ø 3.0 mm heatsink bore:
check that it slides freely with the thumb screws loose, because friction adds hysteresis.

### The pen inside the Nextruder (CORE One CAD)

Prusa publishes no full MK4 assembly. The
[CORE One full CAD assembly](https://www.printables.com/model/1520471-prusa-core-one-full-cad-assembly)
(Prusa Research, OCL v1) contains the MK4S version of the Nextruder: heatsink with the load
cell, motor, idler levers, swivels, thumb screws, fan and thermistor. It has **no nozzle,
heater block, gears or MK4 filament sensor**. Scripts:
[`hardware/nextruder-cad`](https://github.com/OpenHATOS/plume/tree/main/hardware/nextruder-cad)
(the STEP is downloaded separately, not stored in the repo).

![Half section of the Nextruder with the BIC refill (blue) in the nozzle position](images/nextruder-pen-section.png)

*Section rendered from the Prusa CORE One CAD (OCL v1, Prusa Research) and the GrabCAD BIC
Round Stic model (Stefano Gaivota). The heater block is not in the model: the gap above the
blue nose is its place.*

Channel along the filament axis, measured in the model (heights above the heatsink bottom):

| Height | Channel | Notes |
|---|---|---|
| 0.9 – 8.9 mm | Ø 4.0 | Nozzle sleeve. Thumb screws clamp the split heatsink at 3–19 and 26–42 mm. |
| 8.9 – 48.4 mm | Ø 3.0 | The 3.0 mm ink tube fits with almost no clearance. |
| 50.9 – 76.4 mm | gear cavity, 25 mm tall | With the gears out it is open, but the idler levers are 1.2–1.6 mm from the axis, and the motor face is 3.4–5 mm away. |
| 76.9 – 89.4 mm | Ø 2.2 | The ink tube stops below this. |

- With the nose top at the heater block bottom (estimated 8.3 mm below the heatsink, from
  the E3D nozzle drawing), the ink tube top is 1.5 mm below the Ø 2.2 bore. This agrees with
  the owner's test.
- The ink tube overlaps the idler levers where the idler gear presses filament.

### Pen-as-probe test procedure

Do this with no paper on the sheet, and keep a hand near the power switch.

1. `G28`: the pen must touch the bare sheet at the homing point (nozzle position about
   X14/Y−4, see [[Load-Cell-and-Firmware]]).
2. `G30 X125 Y105`: one probe at the bed center. Look for movement of the refill in the
   clamp, and for a probe error on the LCD.
3. Do step 2 three more times. Record the reported Z values. If they agree within
   0.02 mm, the mount is rigid enough for load-cell probing.
4. Measure the refill position against the heater block after the test. If it moved, the
   nose did not seat, or the screws slip on the tube.

### Risks of the direct mount

- The clamp holds a polypropylene tube, not a steel heatbreak. Screw force can deform it,
  and the grip can relax over time. Check the ball height at the start of each session.
- If the nose does not seat flat against the heater block (for example, the sock or the
  block shape is in the way), the force goes through the screw friction. Then the refill
  can move up during probing. Use the collet below, or add a printed spacer ring between the
  nose and the block.
- The heater block may be less secure with the nozzle out. Check that it does not move.

## Fallback: printed collet

## Why it is attractive

- **No XY offset.** The pen writes at the nozzle position, so the whole 250 × 210 mm
  area is usable. The firmware's homing and sheet-detection points (nozzle at about X14/Y−4
  and X−1/Y−4, see [[Load-Cell-and-Firmware]]) land the *pen* exactly where the firmware
  expects.
- **The pen becomes a rigid load-cell probe.** Probe force follows the same path as with
  the nozzle (tip → nozzle seat → hotend → load cell). The firmware's probe classifier is
  tuned for a rigid nozzle, which this resembles far more than any side-mounted, sprung pen.
  The trigger force (about 40 g for homing, about 125 g for probing) is within normal
  handwriting force for a ballpoint (unverified; test it).
- **No clamp or fan-screw mount**, and nothing hangs off the side of the Nextruder.

## Prusa Nozzle (MK4) dimensions

From E3D's dimensioned drawing on its
[Prusa brass Nextruder nozzle support page](https://e3d-online.com/pages/prusa-support-brass-nextruder-nozzles)
(the brass MK4/XL nozzle). Values marked ≈ were scaled from the drawing, not dimensioned
on it. **Check them with calipers.**

| Feature | Value | Source |
|---|---|---|
| Thread into heater block | **M6 × 1.0** | dimensioned |
| Hex across flats | **7 mm** | dimensioned |
| Tip to top of threaded body (shoulder) | **20.9 mm** | dimensioned |
| Heatbreak tube above the shoulder | **56.7 mm** | dimensioned |
| Total length | ≈ 77.6 mm | sum |
| Filament bore | 2 mm | dimensioned |
| Heatbreak tube OD (upper sections) | ≈ 3.0 mm | scaled |
| Thermal-break necks in the tube | ≈ 2.6 mm OD | scaled |
| Sleeve on the lower tube (copper-coloured in the owner's photo) | ≈ 4.0 mm OD × 8.4 mm long | scaled |
| Smooth body between thread and sleeve | ≈ 5.0 mm OD | scaled |
| Mass | 5.32 g | E3D page |

The nozzle and heatbreak are **one part**, so the 2 mm bore does not constrain the
adapter. With the nozzle out, the hotend has an M6 threaded hole in the heater block and a
bore of about 3 mm up into the heatsink. The ink tube goes up that bore.

## BIC Round Stic M refill

The owner's photos put the refill next to the nozzle. They suggest:

- The **blue tip collar** is about the diameter of the nozzle's threaded body.
- The **ink tube** is about the diameter of the heatbreak tube (≈ 3 mm).

That makes the concept plausible, but **every refill dimension must be measured.** No
published refill drawing was found. BIC gives only the pen body: about 8 mm diameter and
150 mm long ([BIC Graphic spec](https://www.bicgraphic.com/lv/bic-round-stic-ballpen-3460001010.html)).

**Measure these** (calipers, to 0.05 mm):

1. Ink tube OD and wall (does it slide into the heatsink bore after the nozzle is removed?)
2. Blue collar: OD of each step and the length of each step
3. Tip cone: length from the collar shoulder to the ball, and the OD where it leaves the collar
4. Total refill length, and how far the ink column extends
5. Heater block hole and heatsink bore, with the nozzle removed (pin gauges or drill shanks)

### Existing CAD models of the Round Stic

| Model | Formats | Notes |
|---|---|---|
| [Bic Round Stic pen (Stefano Gaivota, GrabCAD, 2017)](https://grabcad.com/library/bic-round-stic-pen-1) | STEP / IGES | "Based on measurements from a Bic Round Stic separated into component parts." Cap clip simplified. Free GrabCAD login needed to download. |
| [BIC Round Stic Pen (Daniel L., GrabCAD, 2020)](https://grabcad.com/library/bic-round-stic-pen-2) | Inventor `.ipt`/`.iam`, STL | Parts of a "generic" Round Stic, with an exploded view. GrabCAD login needed. |
| [Custom pen shell for BIC Round Stic (Thingiverse 4278089)](https://www.thingiverse.com/thing:4278089) | STL | Vase-mode grip shell, CC BY. Only gives the outer barrel fit. |
| [Finned cap for Bic Round Stick (Printables 976881)](https://www.printables.com/model/976881-finned-cap-for-bic-round-stick-ink-pen) | STL | Cap only |

Neither GrabCAD model says it was measured to refill precision. Use them for layout, and
take the critical fits from your own calipers.

## Rev A model (2026-12-10)

A parametric CadQuery model is in the repository at
[`hardware/nozzle-pen-adapter/`](https://github.com/OpenHATOS/plume/tree/main/hardware/nozzle-pen-adapter)
(`nozzle_pen_adapter.py`, with STEP and STL exports). Untested.

**Refill dimensions from the GrabCAD STEP model** (Stefano Gaivota, 2017). The diameter
profiles were measured from the STEP solids:

| Part (STEP name) | Dimensions |
|---|---|
| CARTRIDGE (ink tube) | OD 3.0, ID 1.2, 111.5 long |
| INSERT (blue nose) | OD 6.3 × 13.0, then a shoulder ring OD 7.8 × 1.0, then a cone 7.8 → 6.3 (3.4 long) and a taper 6.3 → 5.7 (6.0 long). ID 3.0 |
| HOUSING (tip cone) | OD 4.7 for 2.0, then a taper to 3.0. 6.8 long |
| SOCKET (point) | OD 2.2 → 1.2, 2.4 long |
| BALL | Ø 1.0 |
| Shoulder ring top to ball tip | 19.7 |

**Design decisions:**

- The blue nose (6.3 mm) is wider than the M6 thread core (≈ 4.8 mm). So the nose sits in
  a slotted **collet below the heater block**, and only the ink tube goes through the
  threaded stem (bore 3.3 mm, wall 0.74 mm).
- The shoulder ring bears on the collet bottom face. This face takes the probe and writing
  force. The nose bore is 0.4 mm deeper than the nose, so the nose top does not bear.
- The collet is a 10 mm hex with 3 slots and an O-ring or rubber-band groove for retention.
- **Cut the ink tube flush with the adapter top.** The uncut tube would reach 81 mm above
  the heater block, past the top of the nozzle channel (≈ 73 mm). About 40 mm of ink
  remains, which is far more than a card needs.
- The ball tip is 34.6 mm below the heater block bottom, about 30 mm lower than the nozzle
  tip. That costs 30 mm of Z travel, which does not matter for plotting.
- Fit check: the refill STEP parts placed in the adapter show no interference (0.06 mm³ of
  edge contact at the shoulder).

## Adapter design sketch

```
        ink tube (cut to length) ──► up the heatsink bore (≈3 mm), stays below the drive gears
             │
   ┌─────────┴─────────┐  printed adapter (PETG / PA / PC)
   │  M6×1.0 external  │  screws into the heater block like the nozzle
   │  thread, bored    │  bore = collar OD + 0.1 mm; shoulder seats the collar
   ├───────────────────┤
   │  7 mm hex         │  same wrench as the nozzle
   └──────┬─────┬──────┘
          └──●──┘        tip cone and ball protrude below, like the nozzle tip
```

- **Seat the collar on a shoulder** inside the adapter, so the probe and writing force goes
  tip → collar → adapter → heater block → load cell. Retain it from above with a light press
  fit or a printed collet, so the refill doesn't drop out when the head lifts.
- **Thread:** M6 × 1.0 printed upright, with 0.1 mm layers and a slightly undersized model
  (or chase it with an M6 die). The axial load is small, at most a few hundred grams. A
  plastic thread can't damage the heater block thread.
- **Wall thickness is the tight constraint.** M6 minor diameter ≈ 4.9 mm. If the collar is
  about 5 mm, the collar can't sit inside the threaded section. Then put the collar seat
  *below* the thread, in the hex/cone part, and run only the ink tube (≈ 3 mm) through the
  threaded section (wall ≈ 0.9 mm). This is the design the measurements decide.
- **Ink tube length:** the nozzle is ≈ 77.6 mm long. Above it are the extruder drive gears.
  Cut the ink tube so it ends below the gears (≲ 70 mm above the collar, verify in the
  CORE One CAD or on the printer). BIC tubes are open at the top, so cutting them is fine.
  The remaining ink is still plenty for cards.
- **Hex:** 7 mm across flats, so the Prusa nozzle wrench fits.
- Get the hotend geometry (heater-block hole depth, heatsink bore) from the
  [CORE One full CAD (OCL)](https://www.printables.com/model/1520471-prusa-core-one-full-cad-assembly),
  whose Nextruder is similar, and confirm it on the MK4 itself.

## Risks and open questions

1. **Heat.** The thermistor and heater stay in place. Any preheat (the LCD menu, PrusaLink,
   a stray `M104` or `M109`) will melt the adapter and the refill. plume's G-code must never
   heat. Label the printer while it is in pen mode.
2. **Is the heater block held when the nozzle is out?** On the Nextruder, the nozzle may help
   clamp the heater block to the heatsink (see the
   [heater block clamp tool, Printables 624027](https://printables.com/model/624027-mk4-nextruder-nozzle-change-heater-block-clamp)).
   Check Prusa's MK4 nozzle-change guide, and make sure the block stays put and its wires
   are not strained with the adapter fitted.
3. **Wear from frequent swaps.** Each pen change means unscrewing the adapter. Follow
   Prusa's nozzle-change procedure for removing the real nozzle (once). After that, adapter
   swaps are plastic-on-metal and cold.
4. **No compliance.** A rigid pen needs accurate Z. Use load-cell probing (`G30` / `G29`)
   over the card area, then write slightly below the probed surface (start about −0.1 mm,
   which needs `M211 S0` to go below Z 0). If that proves too fussy, add a small spring
   *inside* the adapter with a hard stop, so it stays rigid during probing.
5. **Ink flow.** A ballpoint writes tip-down with an open-topped tube, as it does in a
   hand, so flow should be normal. Ink viscosity changes with temperature, which is another
   reason to keep the hotend cold.
6. **MK4S:** it uses a different nozzle and hotend generation. This page covers the MK4
   brass Prusa Nozzle only.
