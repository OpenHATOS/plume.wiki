# plume

**plume** turns an Original Prusa MK4 into a pen plotter that writes greeting and
thank-you cards in the owner's own handwriting.

Three parts make it work:

1. **Hardware.** A 3D-printed pen holder fits on the Nextruder print head. Magnets hold the card to a removable steel print sheet.
2. **Software.** It turns text into single-stroke SVG paths in the owner's handwriting, then into G-code with no extrusion, and sends the file to the printer over PrusaLink.
3. **Calibration.** The MK4 load cell finds the paper surface through the pen tip.

> Status: **research only** (2026-12-10). Nothing on these pages has been tested
> on a printer yet. Each page marks unverified claims as *(unverified)* and lists
> its open questions.

## Pages

| Page | What it covers |
|------|----------------|
| [[Project Overview|Project-Overview]] | Architecture, decisions so far, roadmap, how the research pages fit together |
| [[Print-Head Attachment|Print-Head-Attachment]] | Official MK4/Nextruder CAD, community pen mounts, holder design constraints, pens, holding cards with magnets |
| [[Nozzle Pen Adapter|Nozzle-Pen-Adapter]] | Preferred pen mount: a BIC Round Stic refill in place of the nozzle, held by the heatsink clamp screws. Fallback printed collet, Prusa Nozzle and refill dimensions, pen-as-probe test |
| [[Load Cell and Firmware|Load-Cell-and-Firmware]] | How the MK4 load cell homes and probes, trigger forces, G-code reference, using the pen as the probe, stock vs custom firmware |
| [[G-code, bgcode and PrusaLink|G-code-bgcode-and-PrusaLink]] | Binary G-code format, metadata the firmware reads, MK4 start/end G-code, plotting start/end G-code, uploading over PrusaLink |
| [[Handwriting to SVG|Handwriting-to-SVG]] | Single-line fonts, stroke capture, centerline tracing, ML handwriting synthesis, sample-collection protocol |
| [[SVG to G-code|SVG-to-G-code]] | vpype and other plotter toolchains, G-code practice for plotting, realism, ink and card handling, proposed stack |
