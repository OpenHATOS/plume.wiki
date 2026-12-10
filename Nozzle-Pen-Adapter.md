# Nozzle pen adapter (concept)

**Idea (from the owner, 2026-12-10):** remove the MK4's Prusa Nozzle and screw in a
printed "dummy nozzle" that holds a BIC Round Stic M refill. The ballpoint sits where the
nozzle tip was, and the ink tube runs up the hotend like filament does.

Status: concept only. Nothing printed or tested.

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
