# Load cell and firmware (Prusa MK4 / MK4S / MK3.9)

This page covers two questions. Can plume use the MK4 load cell to find the paper surface through the pen? Which stock Prusa firmware behaviours matter for a pen plotter?

**How claims are marked**

- **[src]**: we read it in the Prusa-Firmware-Buddy source, release `v8.0.3`, commit [`7d9a6f1`](https://github.com/prusa3d/Prusa-Firmware-Buddy/tree/7d9a6f1e13e723d64ddd2cb475d33060731418a8) (2026-11-26). Line links point at that commit. A source read is not a hardware test.
- **[kb]**: stated in the Prusa knowledge base or G-code reference.
- **[slicer]**: taken from the official PrusaSlicer printer profile ([`PrusaResearch/2.5.19.ini`](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini)).
- **[community]**: forum posts or Printables pages. Not confirmed by Prusa.
- **[unverified]**: our inference or estimate. Test it on the printer before relying on it.

`FW` below means `https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8`.

Scope: the MK4, MK4S, MK3.9 and MK3.9S have the Nextruder load cell. The **MK3.5/S has no load cell** (it uses a SuperPINDA), so the pen-as-probe idea does not apply to it. The MK4 build is the one with `HAS_LOADCELL` ([`ProjectOptions.cmake`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/ProjectOptions.cmake#L458-L477)) [src]. That the MK3.9 runs the MK4 firmware build is [unverified] here.

---

## Summary

1. **Firmware probing does not need a hot nozzle.** G28 and G29 contain no temperature check [src]. Prusa's start G-code heats to 170 °C (175 °C for PET) only to soften oozed filament before it probes [slicer][community]. Nozzle cleaning is a separate command (`G29 P9 …`) in the start G-code. Leave it out and it never runs [src][slicer].
2. **Z homing (G28)** uses a plain force threshold on a band-pass-filtered signal: about **40 g** after a continuous tare. It does **not** use the force-curve classifier, so a rigid pen that is the lowest point of the head should home without problems [src][unverified on hardware].
3. **Mesh probing (G29 P1, G29 P10, G30)** triggers at about **125 g** after a static tare. A decision-tree classifier then checks each touch. The classifier was trained on a rigid nozzle on steel, and after a touch the head lifts only **0.09 mm** [src]. A **spring-loaded pen will very likely fail this check** ("low-precision" or "feature-out-of-range"). The firmware then retries the point up to 40 times and fails. A **rigid** pen mount may pass. This needs a test [unverified].
4. **Stock firmware is enough for a first version.** It has G2/G3 arcs, input shaping, M201/M203/M204 limits, G30 single-point probing, and print-area-limited MBL (M555 + G29 P1). The "filament not inserted" check can be avoided by leaving filament metadata out of the G-code [src]. No G-code reads the raw load-cell value. **M864 is "spool join", not a load-cell command** [kb][src].
5. **Custom firmware** (GPLv3) means breaking the xBuddy "appendix" seal. Prusa says this does not void the warranty, but it disclaims liability for damage [kb]. Do this only if the rigid-pen tests fail and plume needs a different threshold or classifier, or live load readings.

---

## Load cell hardware and probing sequence

### Hardware

- A strain-gauge load cell is built into the Nextruder heatsink. Prusa: "This component incorporated in the hotend heatsink detects if the nozzle is close enough to the steel sheet for printing." It also prevents "damage that would be caused by the nozzle digging into the steel sheet." ([Loadcell, MK4/S, MK3.9/S, XL](https://help.prusa3d.com/article/loadcell-mk4-s-mk3-9-s-xl_401253)) [kb]
- On the MK4 an HX717 ADC samples the cell at about 320 Hz (`initialFrequency = 320`) ([`probe_analysis.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/probe_analysis.hpp#L204)). The default scale is `0.0192` g per count ([`loadcell.hpp#L346`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/loadcell.hpp#L346)). The selftest stores a calibrated scale in the config store [src].
- **Thresholds are compile-time constants** ([`loadcell.hpp#L348-L354`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/loadcell.hpp#L348-L354)) [src]:
  - `thresholdStatic = -125 g`: used after a static tare. This is the mesh probing path (`run_z_probe`).
  - `thresholdContinuous = -40 g`: applied to the band-pass-filtered signal (about 2.4–19 Hz) after a continuous tare. This is the Z homing path.
  - `hysteresis = 80 g`.
  - The old config-store items for scale, threshold and hysteresis are marked deprecated. No user setting or G-code changes the thresholds [src].
- There is an overload check (`CreateLoadAboveErrEnforcer`, default 3000 g), but its enforcement is **compiled out** (`#if 0`, "temporarily disabled… until true overloads are resolved") ([`loadcell.cpp#L365`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/loadcell.cpp#L365)) [src]. **Do not rely on the firmware to stop at a force limit.**
- Selftest ("Loadcell test"): the firmware first lets the nozzle cool below **50 °C**. The user then taps the nozzle, and a tap must read **500–2000 g** ([`selftest_MK4.cpp#L163-L176`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/selftest/selftest_MK4.cpp#L163-L176)) [src]. You can run it from *Control → Calibration & Tests → Loadcell Test* [kb].
- The live tared load shows on the LCD (Sensor Info menu, `MItem_loadcell.cpp`). It can also be streamed as metrics (`loadcell`, `loadcell_hp`, `probe_z`, `probe_analysis`) with M331/M334 to a syslog/UDP host [src]. **No G-code prints the load-cell value to the serial port** [src].

### Z homing (G28)

Source: [`motion.cpp#L835-L861`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/module/motion.cpp#L835-L861) and [`#L1249-L1306`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/module/motion.cpp#L1249-L1306), with config from [`Configuration_MK4.h`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/include/marlin/Configuration_MK4.h#L949-L966) [src]:

1. X and Y home first (sensorless, "precise homing").
2. The nozzle moves to the Z safe-homing point **X=14, Y=−4**, which is the front-left strip of the steel sheet.
3. The firmware waits 300 ms, does a **continuous tare**, and arms the probe endstop. Z moves down at `HOMING_FEEDRATE_Z` = 1150 mm/min (about 19 mm/s) until the filtered load crosses −40 g.
4. It backs off `Z_HOME_BUMP_MM` = 3 mm and touches down twice more at `Z_PROBE_SPEED_SLOW` = **70 mm/min** (about 1.2 mm/s).
5. **Print-sheet detection** (MK4 only, `HAS_PRINT_SHEET_DETECTION`): the firmware probes at **X=−1, Y=−4** and expects contact. If it finds none after 3 attempts, it shows "Steel sheet not detected" and drops the bed to Z=100. `G28 P` skips this check ([`G28.cpp#L320-L372`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/gcode/calibrate/G28.cpp#L320-L372)) [src].

G28 runs no temperature check, no nozzle cleaning and no classifier [src].

### Mesh / point probing (`run_z_probe`, used by G29 P1, G29 P10, G30)

Source: [`probe.cpp#L471-L720`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/module/probe.cpp#L471-L720) [src]:

1. The firmware waits 300 ms and does a **static tare** (reference).
2. A fast approach at 600 mm/min runs to 5 mm above the expected Z.
3. For each try, up to `MULTIPLE_PROBING` = **40** per point:
   - The head moves a small XY offset from the previous try.
   - The firmware re-tares and descends at **70 mm/min** until the load reaches **−125 g**.
   - It holds 150 ms, then **lifts only 0.09 mm** at 20 mm/min.
   - It analyses about 0.3 s of force-vs-time data either side of the touch.
4. The analysis ([`probe_analysis.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/probe_analysis.cpp#L120-L180)) fits lines to the baseline, compression, compressed and decompression phases. It rejects a touch with `feature-out-of-range` if any feature falls outside fixed ranges (load means, slope angles, R² values, [L559](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/probe_analysis.cpp#L559)). Otherwise a hard-coded **decision tree** classifies it good or bad ([`Classify`, L495](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/probe_analysis.cpp#L495)). For a good touch, Z is interpolated from where compression starts, not from where the threshold fired.
5. Serial output for each good touch: `Probe n/m classified as clean and OK, Z: <z>` [src].

### Nozzle cleaning and heating in the stock start G-code

The PrusaSlicer MK4/MK4S start G-code ([profile 2.5.19](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini)) [slicer]:

```gcode
M17 ; enable steppers
M862.1 P[nozzle_diameter] A.. F.. ; nozzle check
M862.3 P "[printer_model]"        ; printer model check
M862.5 P2                          ; g-code level check (MK4S)
M862.6 P"Input shaper"             ; FW feature check (MK4S)
M115 U8.0.0+17068
M555 X.. Y.. W.. H..               ; print area (limits MBL)
G90
M83
M140 S[first_layer_bed_temperature]
M104 T0 S170   ; 175 for PET, first_layer-25 for PC/PA, 210 FLEX, 160 if "MBL160" in notes
M109 T0 R170   ; wait
M84 E
G28            ; "home all without mesh bed level"
G1 X42 Y-4 Z5 F4800
M302 S155      ; lower cold extrusion limit
G1 E-2 F2400   ; retraction
M84 E
G29 P9 X10 Y-4 W32 H4   ; nozzle cleaning (tap pattern on the front strip)
M106 S100      ; if bed <= 60 C
G0 Z40 F10000
M190 S[first_layer_bed_temperature]
M107
G29 P1                  ; invalidate mbl & probe print area
G29 P1 X0 Y0 W50 H20 C  ; probe near purge place
G29 P3.2                ; interpolate
G29 P3.13               ; extrapolate
G29 A                   ; activate mbl
...purge line...
```

- **Nozzle cleaning is `G29 P9 X Y W H`.** It taps the nozzle in a rectangle until 3 clean touches in a row ([`ubl_G29.cpp#L579-L603`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/feature/bedlevel/ubl/ubl_G29.cpp#L579-L603), [`cleanup_probe`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/module/probe.cpp#L771)) [src]. It is not part of G28 or G29 P1. **Leave it out and it does not run.** If it fails during a print, the user can abort, ignore or retry ([Nozzle cleaning failed](https://help.prusa3d.com/article/nozzle-cleaning-failed-mk4-mk3-9_689429)) [kb].
- **Heating is a slicer choice, not a firmware requirement.** We found no temperature check in G28 or G29 [src]. Forum users explain the 170 °C step as softening ooze without dripping it onto the PEI ([forum thread](https://forum.prusa3d.com/forum/english-forum-original-prusa-i3-mk4-general-discussion-announcements-and-releases/load-cell-sensor-and-oozing-filament)) [community]. Core One users report that heater PWM interferes with load-cell readings and that a fixed nozzle temperature reduces the problem ([forum thread](https://forum.prusa3d.com/forum/prusa-core-one-hardware-firmware-and-software-help/nozzle-cleaning-consistently-fails-with-petg/paged/5)). A search summary also mentioned a user who removed false triggers by turning off hotend heating during MBL, but we did not find the original post [community, unverified]. For plume (no filament, cold nozzle): **probe cold.**
- During G29 on boards with a "love board" (MK4 included), the firmware drives the heatbreak fan at a fixed full level instead of PWM, to reduce load-cell noise ([`ubl_G29.cpp#L335-L351`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/feature/bedlevel/ubl/ubl_G29.cpp#L335-L351)) [src]. Expect fan noise during probing.

---

## G-code reference for plume

| Command | Purpose for plume | Source | Verified? |
|---|---|---|---|
| `G28` | Home all. Z homes with the load cell at X14 Y−4 (nozzle coords), then sheet detection at X−1 Y−4. No heating or cleaning. | [`G28.cpp#L320`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/gcode/calibrate/G28.cpp#L320-L372), [Buddy G-codes](https://help.prusa3d.com/article/buddy-firmware-specific-g-code-commands_633112) | [src][kb] |
| `G28 X Y Z` / `I` / `O` / `P` / `R<mm>` / `N` / `D` / `C` | Axis flags; `I` = skip precise refinement; `O` = home only if not trusted; **`P` = skip print-sheet check**; `R` = raise before homing (default 4 mm); `D`/`C` = forbid/force homing self-calibration | `G28.cpp` doc comment | [src] |
| `G29 P1` | Invalidate mesh and probe the print area (set by M555) | [`ubl_G29.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/feature/bedlevel/ubl/ubl_G29.cpp), [slicer] | [src][slicer] |
| `G29 P1 X Y W H C` | Also probe a rectangle without invalidating (`C`) | slicer profile | [slicer] |
| `G29 P3.2` / `G29 P3.13` / `G29 A` | Interpolate / extrapolate / activate mesh | slicer profile | [slicer] (meaning of `.2`/`.13` subcodes not read in source) |
| `G29 P9 X Y W H` | Nozzle cleaning tap pattern. **Do not use with a pen.** | `ubl_G29.cpp#L579` | [src] |
| `G29 P10 X Y [E]` | Probe one point and store the result (Prusa addition) | `ubl_G29.cpp#L607` | [src] (output format not checked) |
| `G30 [X Y] [E]` | Single Z probe at XY (probe coords). Prints `Bed X: … Y: … Z: …` | [`G30.cpp#L50`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/lib/Marlin/Marlin/src/gcode/probe/G30.cpp#L38-L74) | [src]; the KB lists G30 with no details |
| `M555 X Y W H` | Set print area, which limits where MBL probes | slicer profile | [slicer] |
| `M114` | Report current position | Marlin dispatcher | [src] |
| `M851 Z` | Z probe offset (compiled when `HAS_BED_PROBE`) | dispatcher `gcode.cpp#L624` | [src] |
| `M290 Z` | Babystep Z (BABYSTEPPING enabled) | `gcode.cpp#L540` | [src] |
| `M211 S0/S1` | Software endstops; Z min is 0 | `gcode.cpp#L524`, `Configuration_MK4.h#L774,L823` | [src] |
| `M201 X Y` / `M203 X Y` / `M204 P T` / `M205` | Max accel / max feedrate / accel / advanced | [`Configuration_MK4.h#L455-L496`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/include/marlin/Configuration_MK4.h#L455-L496) | [src] |
| `M593 X/Y T F D …` | Input shaper type/frequency/damping (`F0` disables) | [Buddy G-codes](https://help.prusa3d.com/article/buddy-firmware-specific-g-code-commands_633112) | [kb] |
| `M74 W<g>` | Mass on bed for input-shaper weight adjust | Buddy G-codes | [kb] |
| `G2` / `G3` | Arcs (ARC_SUPPORT on; no `P` full circles) | [`Configuration_MK4_adv.h#L422-L429`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/include/marlin/Configuration_MK4_adv.h#L418-L430) | [src] |
| `G5` | Bézier. **Not available** (BEZIER_CURVE_SUPPORT off) | `Configuration_MK4_adv.h#L434` | [src] |
| `M862.1/.3/.5/.6` | Nozzle / model / G-code level / feature checks. Only run if present in the file; result severity is the user setting (default *Warning*) | [`gcode_info.cpp#L260`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/gcode/gcode_info.cpp#L260), `defaults.hpp` | [src][kb] |
| `M914` | StallGuard (crash) sensitivity | Buddy G-codes | [kb] |
| `M0` | Pause and wait for the user (e.g. "insert card") | `marlin_stubs/M0.cpp` | [src] (UI wording not checked) |
| `M18`/`M84`, `M17` | Disable/enable steppers. Idle timeout is 120 s, but Z is not disabled when idle | `Configuration_MK4_adv.h#L236-L239` | [src] |
| `M104 S0` / `M140 S0` / `M107` | Heaters off, part fan off | Marlin | [src] |
| `M331 <metric>` / `M334 <host> [port]` | Stream metrics (e.g. `loadcell`, `probe_z`, `probe_analysis`) to a syslog host | [`M330.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/marlin_stubs/M330.cpp) | [src] (whether a menu setting must allow metrics: [unverified]) |
| `M864` | **Spool join**, not load cell | [Buddy G-codes](https://help.prusa3d.com/article/buddy-firmware-specific-g-code-commands_633112) | [kb][src] |
| `M865` | Manage filament parameters, not load cell | `marlin_stubs/M865.cpp` | [src] |
| `M48` | Probe repeatability test. **Not compiled** for MK4 | `gcode.cpp#L427` | [src] |
| `M412` | Filament runout on/off. **Not in Buddy dispatcher.** Use the LCD setting. | grep of dispatcher | [src] |

---

## Using the pen as the probe

### Will a pen tip below the nozzle be detected?

Yes. The load cell measures the force on the whole hotend and heatsink assembly. It cannot tell which part touched. Anything rigidly fixed to the Nextruder that touches first will trigger it [kb, inferred from the heatsink placement]. Points to note:

- **XY offset.** Homing and sheet detection place the nozzle, not the pen, at X14/Y−4 and X−1/Y−4. The pen lands at those points plus its offset (dx, dy). If the pen offset puts the tip off the steel sheet (for example dy < about −5 mm in front of the nozzle), the pen misses the sheet. Then either the nozzle or a part of the mount touches first, or nothing does and homing fails [unverified]. **Design the mount so the pen lands on the sheet's front strip at both points, and keep the card away from that strip.** Or use `G28 P` to skip sheet detection [src].
- **Z origin.** After G28 with the pen, Z=0 is "pen tip pressed with the homing trigger force", not "nozzle touching". Every later Z is pen-relative. That is what we want. Software endstops then stop Z below 0 unless you send `M211 S0` [src].
- **Mesh with a pen.** Mesh points are stored at nozzle XY, but each one is a pen measurement taken at nozzle XY + offset. Because plume's toolpaths are also nozzle coordinates with the pen offset applied, the lookups stay consistent. Use `M555` to keep the probed area where the *pen* lands on the card or sheet [unverified].

### Force during probing (does the pen survive?)

- Trigger levels: about **40 g filtered** (homing) and **125 g static** (mesh) [src].
- Peak force is higher than the trigger. Z keeps moving until the stepper stops. At the 19 mm/s first homing touch, the overshoot can be large. Mesh touches use 1.2 mm/s and then hold for 150 ms. Our **estimate is 0.2–1 kg peak (about 2–10 N)** [unverified]. The selftest's 500–2000 g "tap" window hints at the force range Prusa treats as normal [src].
- The 3 kg overload guard is compiled out [src]. **Nothing in firmware caps the force.**
- Ballpoint and gel refills with metal tips should survive 1 kg axial load. Fibre-tip fineliners and brush pens may splay or push in [unverified]. Measure the peak force: put a kitchen scale on the bed, home onto it with a dummy rigid rod, and record the maximum.

### Spring-loaded pens

- **Homing.** A soft spring raises force slowly. The 2.4–19 Hz band-pass filter weakens a slow ramp, so the trigger may come only when the spring bottoms out, or Z may stop with an offset of about `(trigger − preload)/k`. That offset is repeatable only if the spring is [unverified].
- **Mesh / G30.** After the trigger the head lifts only **0.09 mm**, and the analysis expects a stiff compression and decompression. A compliant pen will not unload within 0.09 mm. Expect `feature-out-of-range` or `low-precision` rejections, then 40 retries per point, then failure [src for the mechanism; outcome unverified].
- **Workarounds:**
  1. **Rigid pen mount for probing.** Get line-width control from Z depth (tens of µm) instead of a spring.
  2. **Preloaded spring with a hard stop**, preload above the peak probe force (e.g. ≥ 300–500 g). The pen is rigid during probing and has compliance only beyond the preload. The catch: writing force can never be less than the preload [unverified].
  3. **Probe with the nozzle, then calibrate the pen offset.** Home and mesh with no pen or a raised pen. Then fit the pen and measure its Z offset once with a single `G30`, or with a paper-drag test at a known point. Plume adds the offset in its G-code. This is the most "stock" option, because the classifier sees what it was trained on.
  4. **Custom firmware** that skips the classifier or lowers thresholds (see below).

### Community reports

- Several Nextruder pen-plotter mounts exist on Printables (read in a browser on 2026-12-10; see [[Print-Head-Attachment]] for the full table). **None uses the pen as the probe.** ramity's [Nextruder Plotters](https://www.printables.com/model/1420683-nextruder-plotters) stays fitted for normal printing, but the page says the pen "be loaded into the adapter AFTER it has performed the probing sequence" or the adapter and printer may be damaged. The [mod M3 design](https://www.printables.com/model/860311-pen-plotter-for-prusa-mk4-mod-m3) homes, moves to Z 3 mm, and asks the user to insert the pen until it touches the paper. That is a manual depth calibration, not load-cell sensing. abikloro's [rubber-band design](https://www.printables.com/model/827264-pen-plotter-attachment-for-prusa-mk4) says to put `G28` first with the pen tip a couple of mm below the nozzle. That suggests G28 works with a soft-sprung pen fitted, but the page does not say so explicitly [community].
- **Correction:** an earlier draft said the [Core One Pen Plotter remix](https://www.printables.com/model/1503460-core-one-pen-plotter-remix) homes with the pen fitted. The page says the opposite: auto-home without the pen, then fit it. The [original Core One plotter](https://www.printables.com/model/1451615-core-one-pen-plotter-v11) uses a pen spacer, because without it "the z-axis home [will] fail as the printer detects the pen before the extruder nozzle" [community, verified on the pages].
- Forum reports of Z homing "in mid-air" blame filament drag on the Nextruder, which shows that external forces on the head affect the load cell ([thread](https://forum.prusa3d.com/forum/english-forum-original-prusa-i3-mk4-hardware-firmware-and-software-help/mk4-probing-for-plate-in-mid-air-issue-homing-z-axis-when-starting-a-print)) [community]. **Keep the pen and any cables from pulling on the head, and run with no filament loaded.**
- We found no published measurement of probe force with a pen.

### Proposed procedure (stock firmware, rigid pen)

```gcode
; plume start (draft, to be validated on hardware)
M17
M104 S0          ; hotend stays cold (no filament loaded)
M140 S0          ; bed off (heat would warp the card)
M107             ; part fan off
G90
G28              ; home; pen touches sheet strip at (14+dx, -4+dy) and (-1+dx, -4+dy)
M555 X.. Y.. W.. H..   ; card area in NOZZLE coords so that the PEN lands on the card
G29 P1           ; probe card area with the pen (expect classifier risk: see above)
G29 P3.2
G29 P3.13
G29 A
M0 Insert card   ; only if the card was not already in place (wording/UI unverified)
M204 P1500 T2500 ; example accel; tune
G0 Z2 F600
; ...pen-down at Z=0..-0.1 with M211 S0 if below 0 is needed, G1/G2/G3 strokes...
G0 Z10
M84 X Y
```

Fallback if G29 P1 fails with the pen: home only (G28), then probe 3–5 card points with `G30 X.. Y..` over USB serial and fit a plane in plume. Or use workaround 3 above.

---

## Firmware behaviours that affect plotting

| Behaviour | What stock firmware does | Impact / action | Status |
|---|---|---|---|
| Printer model check | `M862.3 P"MK4S"` etc. are checked only if present in the file. Severity (None/Warning/Strict) is a user setting; the default is Warning | Emit `M862.3 P "MK4"`/`"MK4S"` to catch wrong-printer jobs, or leave it out | [src] [gcode_info.cpp#L260](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/gcode/gcode_info.cpp#L260) |
| "Filament not inserted" prompt | Print preview asks only if the G-code metadata says the extruder is used (`filament used [g]` > 0.0003 g) and a sensor reports no filament | **Leave out** `; filament used [g]` and `; filament_type` comments. Or disable the sensor in the menu | [src] [gcode_info.hpp#L95-L104](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/gcode/gcode_info.hpp#L95-L104), [marlin_print_preview.cpp#L210-L275](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/common/marlin_print_preview.cpp#L210-L275) |
| Runout during job | The filament sensor can trigger M600 on a runout event. No M412 | Disable the sensor in *Settings* for plotting, or test whether a never-loaded sensor triggers | [unverified] |
| Cold extrusion | `PREVENT_COLD_EXTRUSION`, `EXTRUDE_MINTEMP 170` | Irrelevant: plume emits no E moves | [src] |
| Heaters | No heater needed for homing or probing | `M104 S0`, `M140 S0`. A cold nozzle also removes heater PWM noise | [src][community] |
| Fans | Part fan follows M106/M107. The heatbreak fan is automatic, and forced fully on during G29 | Expect brief fan noise during MBL | [src] |
| Crash detection | **Default off** on MK4 (`crash_enabled = false`). When on, it uses StallGuard (`M914`) and has a recovery counter | Keep it off. Light pen drag will not cause stalls | [src] [defaults.hpp#L101](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/src/persistent_stores/store_instances/config_store/defaults.hpp#L101) |
| Feedrate / accel limits | Default max feedrate X/Y 400 mm/s, Z 40; **HW limits 300 mm/s (normal), 160 mm/s (stealth)**. Default max accel 1250, HW limit 7000 (normal) / 2500 (stealth). PrusaSlicer emits 4000 accel and 300 mm/s for MK4S, and 2500 accel and 200 mm/s for MK4 | Handwriting needs about 30–100 mm/s and 1000–3000 mm/s². Send M201/M203/M204 in plume's start code | [src] [Configuration_MK4.h#L455-L496](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/include/marlin/Configuration_MK4.h#L455-L496), [slicer] |
| Cornering | `CLASSIC_JERK` off. Junction deviation 0.01 mm with `JD_SMALL_SEGMENT_HANDLING` | Dense G1 polylines are fine. Corners slow down automatically | [src] |
| Input shaper | MZV, X 50.7 Hz, Y 40.6 Hz default, damping 0.1; Y weight adjust on (M74) | Keep it on for smooth strokes. The stock end G-code sends `M593 X T2 F0`, which disables it | [src][slicer] |
| Phase stepping | Not on MK4 (only XL/Core One family) | n/a | [src] |
| Arcs | G2/G3 with segments 0.1–2.0 mm, max deviation 0.02 mm | Fine for letter curves. Plume may emit arcs or polylines | [src] |
| G-code "whitelist" | None found. All compiled commands run from file or serial. Unknown commands are ignored with an error echo (Marlin) | Use only the commands in the table | [src for no whitelist; echo behaviour unverified] |
| Z offset | `NOZZLE_TO_PROBE_OFFSET {0,0,0}`. M851 and M290 exist. No Live-Z or sheet profiles on MK4 | The pen's Z reference comes from homing/probing, or an explicit offset in plume's G-code | [src][kb] |
| Z software endstop | Z_MIN_POS 0, MIN_SOFTWARE_ENDSTOP_Z on | Use `M211 S0` if writing needs Z < 0 | [src] |
| Z-axis calibration | The wizard's Z alignment step runs from the menu, not during jobs | Not needed for plotting | [kb] |
| Stepper idle | 120 s timeout; Z is not disabled when idle | X/Y homing may be lost if the job pauses for more than 2 min (e.g. on M0). Re-home after long pauses | [src] |
| File format | Plain `.gcode` and binary `.bgcode` are both accepted. PrusaSlicer defaults to bgcode for MK4 | Plain `.gcode` is fine for plume | [slicer][src] |

---

## Stock vs custom firmware

**Custom firmware facts**

- Source: [Prusa-Firmware-Buddy](https://github.com/prusa3d/Prusa-Firmware-Buddy). The code is **GPLv3**. Graphics and design assets are **CC BY-NC-SA 4.0** ([LICENSE.md](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/LICENSE.md)). A modified binary that is given to others must come with its source [src].
- Build: `python utils/build.py --preset mk4` (presets, `--build-type`, `--final`; see [README](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/7d9a6f1e13e723d64ddd2cb475d33060731418a8/README.md#L23-L46)) [src].
- Flashing: xBuddy boards accept only Prusa-signed firmware from the factory. "To flash any unofficial firmware to a printer with the xBuddy board, it is necessary to break the appendix seal." Prusa also says: "Breaking the appendix seal won't void your warranty", "we disclaim liability for any kind of damage or harm a printer with a broken seal may cause", and staff "do not encourage breaking this seal" ([Flashing custom firmware – MK4/S, MK3.9/S, MK3.5/S, Core One](https://help.prusa3d.com/article/flashing-custom-firmware-core-one-l-core-one-mk4-s-mk3-9-s-mk3-5-s_814967)) [kb]. One translated copy of the article says breaking the seal is irreversible and voids the electronics warranty, so the language versions disagree. Treat the break as **permanent**.

**What custom firmware would buy**

- Changeable load-cell thresholds and hysteresis, or a "pen mode" that skips the classifier, or a deeper lift.
- A G-code that reports the tared load to the serial port, for pen-pressure feedback.
- Removing print-preview prompts outright.

**Recommendation: stay on stock firmware.** The plan:

1. Rigid pen mount, cold nozzle, no filament, stock `G28`.
2. Try `G29 P1` over the card area with the pen. If the classifier rejects pen touches, use `G30` points or nozzle-probe plus a pen offset (workaround 3).
3. Choose writing force by Z depth.

Reconsider custom firmware (clearly named, e.g. "plume-buddy", source published under GPLv3) only if tests show the stock thresholds damage the pen or the classifier rejects every workable mount.

---

## Open questions to test on the real printer

1. **Peak force.** Measure peak force during G28 (first touch at 19 mm/s, then 70 mm/min bumps) and during G29/G30 touches. Use a kitchen scale or a load cell on the bed with a rigid dummy pen.
2. **Classifier with a rigid pen.** Does `G30` with a rigid pen return `classified as clean and OK` on paper over steel? How many retries per point? Compare with paper thickness and card stock.
3. **Spring pen.** Does a spring-loaded holder fail as predicted? What preload makes it behave rigidly?
4. **Z repeatability.** Measure the spread of 10× `G30` at one point with the pen compared with the nozzle.
5. **Pen XY offset and home points.** Does the pen land on the sheet at X14/Y−4 and X−1/Y−4? Does `G28 P` avoid the sheet check cleanly?
6. **Z after G28.** What does `M114` report right after homing with the pen? Is there a hidden offset (stored home calibration)?
7. **Software endstop.** Is `M211 S0` accepted in a file print, and does it allow Z < 0 with the mesh active?
8. **Filament sensor.** With metadata omitted, does a job start with no prompts and run to the end with the sensor enabled and no filament?
9. **Cold probing noise.** Does probing with a cold hotend (heaters off) give fewer rejects than at 170 °C?
10. **Metrics streaming.** Can `M331 loadcell` and `M334 <host>` stream live load to a PC on stock firmware, or must a menu setting allow metrics first?
11. **MK3.9.** Confirm the MK3.9/S behaves the same (same firmware build, same thresholds).
12. **Input shaper and speed.** Find the speed and acceleration at which handwriting strokes look smooth on card stock (ink bleed vs speed).
