# Handwriting to single-stroke SVG

This page compares ways to turn typed text into **single-stroke (centerline) SVG paths** that look like the owner's handwriting, so that plume can draw them on cards with a pen on a Prusa MK4.

Research date: 2026-12-10. Repository facts (license, last push, stars, archived flag) come from the GitHub API on that date. Items marked **(unverified)** could not be confirmed from a primary source.

## The core constraint

A pen draws a line along a path. It cannot fill an outline. Fonts made with Calligraphr and similar tools are TTF/OTF **outline** fonts: each stroke is a closed contour around the ink. If you plot an outline font, the pen draws both edges of every stroke, which gives "hollow" letters. Outline fonts must have closed contours, so a normal TTF cannot hold a true single line ([TypeDrawers discussion](https://typedrawers.com/discussion/comment/24173)). The plotter needs **open paths along the centre of each stroke**, in the order a person writes them.

Two kinds of handwriting data exist:

- **Online handwriting**: a time-ordered sequence of pen points `(x, y, t, pressure, pen-up/down)`, captured with a tablet or stylus. This is what a plotter needs.
- **Offline handwriting**: a raster image of ink, from a scan or a photo. To plot it, you must recover the centerline and the stroke order.

## Comparison table

| Approach | Input from owner | Output | Looks like owner? | Natural variation | Effort | Main risk |
|---|---|---|---|---|---|---|
| 1. Own single-line SVG font (Hershey Text format) + plume layout engine | About 1-2 h of glyph drawing (tablet or traced scan) | Open SVG paths, exact | High: it *is* their letterforms | Good, if you capture 3-5 alternates per glyph and add jitter in the layout engine | Medium (glyph capture plus a small renderer) | Joins in cursive; looks repetitive without alternates |
| 2. Direct stroke capture (tablet, pointer events) | Tablet session: alphabet, words, phrases | Online strokes (best possible data) | Highest | Natural, because each sample is real | Low to medium (one web page) | Needs a stylus device; data feeds approach 1 or 4 |
| 3. Centerline extraction from scans | Scans of existing handwriting | Raster to centerline paths | High shape, poor stroke order | As good as the samples | Medium to high, with manual clean-up | Loops and crossings break; wrong order and direction; EMS calls the results "somewhat unpleasant" |
| 4a. ML online synthesis (Graves RNN, SDT, DSD) | Some online strokes of the owner (priming or few-shot) | Stroke sequences, so SVG directly | Medium: style transfer is approximate | Very high (every word differs) | High (old TF1 code, GPU, research code) | Style drift, glitches, misspellings; licenses |
| 4b. ML offline synthesis (HWT, WordStylist, DiffusionPen, One-DM) | 1-5 images of handwriting | Raster images | Medium | Very high | High, plus approach 3 to vectorize | Output is images: you still need centerline and stroke order |
| 5. Commercial service (Handwrytten, Bond) | Paid digitization of handwriting | Finished cards | Medium to high | Done for you | None (but you lose control) | Cost; not self-hosted; background only |
| 6. Reuse plotter projects (Kurvengefahr, vpype, 3DWriter) | n/a | G-code / SVG pipeline | n/a | n/a | Low | Must be combined with 1, 2 or 4 for *own* handwriting |

## 1. Single-line fonts made from your own handwriting

### The Hershey Text SVG font format

Inkscape's **Hershey Text** extension (Extensions > Text > Hershey Text) renders text with stroke ("engraving") fonts. It ships with Inkscape since 0.91, and version 3.0 ships with Inkscape 1.0 and later ([EMS wiki: Hershey Text](https://wiki.evilmadscientist.com/Hershey_Text); [EMS 2011 announcement](https://www.evilmadscientist.com/2011/hershey-text-an-Inkscape-extension-for-engraving-fonts)). Since 1.0 it reads **SVG 1.1 fonts** (`<font>`, `<font-face>`, `<glyph unicode="a" horiz-adv-x="..." d="..."/>`). The `d` attribute holds the glyph as *open* path data. You can point it at your own SVG font file by full path ([Inkscape gallery: Stroke Font extensions](https://inkscape.org/gallery/item/18808/view)). The renderer source is `hershey.py` in Inkscape's extensions ([Debian source](https://sources.debian.org/src/inkscape/1.4.2-3/share/extensions/hershey.py)).

This format is a good **storage format for plume glyphs** even if plume uses its own renderer: it is plain XML, it is easy to parse, and Inkscape can preview it. Plume can extend it, for example with extra `<glyph>` elements that share a `unicode` value but have a `glyph-name` like `a.alt2`.

Known issues: a user on Inkscape 1.3.2 reported very large word spaces ([forum](https://inkscape.org/forums/questions/how-to-fix-word-spacing-with-hershey-text)). Another user had a font made in Inkscape that worked in FontLab Pad but failed in Hershey Text ([forum](https://inkscape.org/forums/questions/error-when-trying-to-use-a-custom-svg-font-in-hershey-text-extension)). Hershey Text has no built-in glyph randomization or contextual joins.

### Tools to build the font

- **Inkscape SVG Font Editor** (Text > SVG Font Editor). It can make single-stroke SVG fonts that Hershey Text reads ([Inkscape forum](https://inkscape.org/forums/beyond/single-line-font)). It is clumsy for many glyphs.
- **Inkscape Stroke Font extensions** by Shriinivas ([github.com/Shriinivas/inkscapestrokefont](https://github.com/Shriinivas/inkscapestrokefont), GPL-2.0, last push 2025-08-28). They create, edit and render stroke fonts in the Hershey Text 1.0 format, with flow-in-rectangle and justification ([gallery page](https://inkscape.org/gallery/item/18808/view)). Users report that the menu was greyed out on Inkscape 1.0.2 when files were missing. This is the most direct open-source way to make a Hershey-format font from your own strokes. A Fedora Magazine walk-through exists ([Make More with Inkscape: Stroke Fonts](https://fedoramagazine.org/make-more-with-inkscape-stroke-fonts/)).
- **FontForge / UFO open-path route.** The Relief SingleLine project documents this: open a skeletal UFO in FontForge, generate an SVG font, then remove the closing path commands in a text editor ([Relief-SingleLine README](https://github.com/isdat-type/Relief-SingleLine)). The same group publishes `SingleLine_otf-svgMaker`, a RoboFont script that exports open-path OpenType-SVG ([isdat-type](https://github.com/isdat-type)).
- **Relief SingleLine** ([isdat-type/Relief-SingleLine](https://github.com/isdat-type/Relief-SingleLine), OFL-1.1, last push 2025-02-18). It is a monoline *sans* (not handwriting). It is useful as a reference for file formats: OTF-SVG, Hershey SVG font, UFO source, and alternates for g, l and y.
- **EMS Hershey Advanced / AxiDraw Merge.** Commercial software that replaced computer fonts with stroke lettering, added "handwriting-like" defects, and supported Quantum Enterprises "Scriptalizer" fonts for "variation between multiple font glyphs". It is now **"an old software product, no longer available"**. EMS points to Bantam Tools NextDraw Merge instead ([EMS shop page](https://shop.evilmadscientist.com/productsmenu/956)). A 2020 forum thread says its defects (baseline jitter, variable spacing) still looked uniform without multiple glyphs per letter. Quantum Enterprises handwriting stroke fonts cost from about $130 each ([EMS forum, 2020](https://www.evilmadscientist.com/?p=28198)). Use this only as background; it is not reusable.
- **Calligraphr** makes *outline* fonts. It supports randomized variants (2 per character on the free plan, 15 on Pro) and ligatures on Pro ([Calligraphr pricing](https://www.calligraphr.com/en/pricing/), [features](https://www.calligraphr.com/en/features/)). The *design ideas* (variants, ligatures) transfer to plume, but the TTF output does not. The EMS wiki suggests Calligraphr for AxiDraw users, and EMS warns that "automatic tracing of scanned handwriting creates a somewhat unpleasant imitation of handwriting" (per search summary of [EMS AxiDraw wiki](https://wiki.evilmadscientist.com/AxiDraw), **unverified wording**).
- **Outline-to-single-line converters**, for example [Single Line Font Maker](https://www.pirillo.com/arcade/single-line-font-maker.html) (browser-based, converts any font for engraving). Skeletons of outline fonts are approximate and lose stroke order. They are a fallback only.
- **"OneLineFont"**: **(unverified)** no product or project with this name was found.
- **Paid stroke fonts**: [singlelinefonts.com](https://singlelinefonts.com) **(not checked)**, Quantum Enterprises (above).

### Making a font look natural

A fixed font with one glyph per letter looks machine-made because "individual glyphs may always be printed with identical geometry". Patents describe rendering different variants at different occurrences of a character to simulate handwriting ([US 9,230,514 "Simulating variances in human writing with digital typography"](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9230514)). Plume should do this in its own layout engine:

1. **Alternates per glyph.** Capture 3-5 versions of each lowercase letter and more for very common letters (e, a, t, o, n). Choose one at random, but never use the same alternate twice in a row for a letter. Use a seeded PRNG so that a card can be reproduced.
2. **Positional forms.** Capture initial, medial, final and isolated forms where the owner's hand differs, for example a final "s", or "e" and "d" with an exit tail.
3. **Contextual ligatures and joins.** For cursive, store common pairs and trigrams as one glyph ("th", "he", "in", "er", "an", "ing", "ll", "oo", "ss"). For other pairs, store per-glyph *entry* and *exit* anchor points, and join with a short Bezier from the exit of letter *n* to the entry of letter *n+1*. Fall back to a pen lift when the gap is too large.
4. **Jitter** (small and correlated, not white noise): baseline drift along a line, which Handwrytten says it uses ("bends each line of text, very subtly", [Handwrytten](https://handwrytten.com/resources/handwriting-improvements), page now returns 404, quoted from a search snippet, **unverified**). Also size ±3-5 %, slant ±2°, letter spacing ±5-10 %, word spacing ±15 %, and a tiny affine warp per glyph instance.
5. **Kerning.** Use per-pair advance adjustments (for example "To", "Wa", "ry"), plus advance widths measured from the samples.
6. **Line layout.** Use ragged-right lines with a slight downward or upward drift across a card, and imperfect left margins.
7. **Pen behaviour.** Order strokes as a human would. Dot i and j and cross t *after the word* (as people do), not straight after the letter.

## 2. Capturing strokes directly (online handwriting)

This is the **best data source** for a plotter. It gives true centerlines, real stroke order and direction, and timing, with no image processing.

- **Web canvas with Pointer Events.** `PointerEvent` gives `x`, `y`, `pressure`, `tiltX`/`tiltY`, `pointerType` ("pen", "touch", "mouse") and timestamps. `getCoalescedEvents()` returns the high-rate points between frames. This works with an iPad with Apple Pencil (Safari), Android tablets with a stylus, Wacom tablets on desktop browsers, and Surface pens. (MDN: [Pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events), [getCoalescedEvents](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/getCoalescedEvents).) Set `touch-action: none` on the canvas.
- **Store** each sample as JSON: `{text, strokes: [[{x, y, t, p}, ...], ...], device, dpi}`. Keep the raw data, and smooth or resample only when you render.
- **Data standards**: InkML (W3C) exists if interchange is needed. The IAM-OnDB and BRUSH datasets use `(x, y, end-of-stroke)` sequences ([BRUSH in DSD repo](https://github.com/brownvc/decoupled-style-descriptors)).
- **Caveat**: writing on glass with a stylus is a little different from pen on paper. Letters are often larger and looser. Use a matte screen protector and a guide grid at the real card size.
- The same capture tool produces both the **glyph alternates** for approach 1 and **priming/fine-tune data** for approach 4.

## 3. Centerline extraction from scanned handwriting

Use this when the owner can only provide paper samples, or for old letters.

- **Skeletonization**: `skimage.morphology.skeletonize` (Zhang-Suen-style thinning) and `medial_axis` ([scikit-image skeleton example](https://scikit-image.org/docs/stable/auto_examples/edges/plot_skeleton.html)). Zhang and Suen, "A fast parallel algorithm for thinning digital patterns", CACM 1984. Skeletons give pixel graphs. Then you must prune spurs, fit curves, and break the graph into strokes.
- **AutoTrace `--centerline`** ([autotrace/autotrace](https://github.com/autotrace/autotrace), GPL-2.0, active in 2026). Inkscape 1.x exposes it as Path > Trace Bitmap > *Centerline tracing (autotrace)*. Users report coarse results, sparse docs, and crashes on large images, for example 2000×2000 px on Windows ([Inkscape issue #3997](https://gitlab.com/inkscape/inkscape/-/issues/3997), [forum](https://inkscape.org/forums/questions/how-to-choose-settings-for-trace-bitmap-single-scan-centerline-tracing-autotrace)).
- **Inkscape Centerline Trace extension** ([fablabnbg/inkscape-centerline-trace](https://github.com/fablabnbg/inkscape-centerline-trace), GPL-2.0, **archived**, last push 2020). It wraps `autotrace -centerline` with an automatic threshold. Its README says the feature is built into Inkscape since 1.0.1. A fork exists at [Moini/inkscape-centerline-trace](https://github.com/Moini/inkscape-centerline-trace) (last push 2019).
- **Potrace** (Inkscape's default Trace Bitmap) traces **edges only**, which gives double lines around each stroke. It is not usable for pen plotting without centerline post-processing.
- **The stroke-order problem**: a skeleton has no time. Crossings, loops ("l", "e", "o"), retraced strokes and pen lifts are ambiguous. Diaz et al. (2024) say there is "no general approach for recovering the trajectory of complex and long handwriting from static images" ([arXiv 2406.03194](https://arxiv.org/abs/2406.03194)). Deep-learning recovery exists, for example TRACE for line-level offline text ([arXiv 2105.11559](https://arxiv.org/abs/2105.11559), **title not opened**), but it is research-grade.
- **Practical use**: scan at 600 dpi, write with a fine pen (0.3-0.5 mm) so that skeletons are clean, trace per glyph (not whole lines), then **fix the order and direction by hand** in an editor. For a 60-150 glyph font this is feasible. For free text it is not.

## 4. ML handwriting synthesis that imitates a style

### Online (stroke) models: directly plottable

| Model | Paper | Code | License | Output | Style input | Notes |
|---|---|---|---|---|---|---|
| Graves RNN (LSTM + MDN, attention over characters) | A. Graves, "Generating Sequences With Recurrent Neural Networks", 2013, [arXiv 1308.0850](https://arxiv.org/abs/1308.0850). Trained on IAM-OnDB | [sjvasquez/handwriting-synthesis](https://github.com/sjvasquez/handwriting-synthesis) | **No license file** (all rights reserved by default) | SVG strokes | **Priming** with stroke data plus text. The repo ships 13 styles as `styles/style-N-strokes.npy` + `style-N-chars.npy` | Pinned to `tensorflow==1.6.0` ([requirements.txt](https://github.com/sjvasquez/handwriting-synthesis/blob/master/requirements.txt)). Last push 2024-01. Issue #62 says it is hard to use today. A TF2 port, [otuva/handwriting-synthesis](https://github.com/otuva/handwriting-synthesis), is **archived**. "Bias" controls neatness. Powers the [calligrapher.ai](https://www.calligrapher.ai) demo |
| Kurvengefahr's Rust/WASM Graves model | n/a | [tibordp/kurvengefahr](https://github.com/tibordp/kurvengefahr) | GPL-2.0 | G-code/SVG | Seed + neatness; **no own-style priming documented** | Active (push 2026-08). See section 6 |
| DeepWriting (C-VRNN) | Aksan, Pece, Hilliges, CHI 2018, [arXiv 1801.08379](https://arxiv.org/abs/1801.08379) | [emreaksan/deepwriting](https://github.com/emreaksan/deepwriting) | MIT | Online ink | Latent style from a sample | Last push 2023. No demo planned. Dataset JSON released in 2021 |
| Decoupled Style Descriptors (DSD) | Kotani, Tellex, Tompkin, ECCV 2020, [arXiv 2008.11354](https://arxiv.org/abs/2008.11354) | [brownvc/decoupled-style-descriptors](https://github.com/brownvc/decoupled-style-descriptors) | Brown CS copyright notice, **non-commercial** | Online strokes, SVG export in demo | Writer-level + character-level style from samples | BRUSH dataset: 27,649 samples, 170 writers. [Demo](https://dsd.cs.brown.edu/) |
| SDT (Style-Disentangled Transformer) | Dai et al., CVPR 2023, [arXiv 2303.14736](https://arxiv.org/abs/2303.14736) | [dailenson/SDT](https://github.com/dailenson/SDT) | MIT | **Online** trajectories (plus an offline mode) | Few-shot reference samples of the writer | Mainly **per-character** (Chinese CASIA-OLHWDB, Japanese, and an English set built from CASIA). The released checkpoint's language is not stated. Generates characters, not connected cursive words. Last push 2025-06 |
| TrInk | Jin et al., EMNLP 2025, [arXiv 2508.21098](https://arxiv.org/abs/2508.21098) | **No code link found** | n/a | Stroke points (IAM-OnDB) | Not described in the abstract | Research only |
| DiffInk | Pan et al., ICLR 2026, [arXiv 2509.23624](https://arxiv.org/abs/2509.23624) | **No code link found** | n/a | Online pen trajectories | Glyph- and style-aware | Language not stated in the abstract; same lab as SDT (Lianwen Jin) |

### Offline (image) models: need step 3 afterwards

| Model | Paper | Code | License | Style input |
|---|---|---|---|---|
| Handwriting Transformers (HWT) | Bhunia et al., ICCV 2021, [arXiv 2104.03964](https://arxiv.org/abs/2104.03964) | [ankanbhunia/Handwriting-Transformers](https://github.com/ankanbhunia/Handwriting-Transformers) | MIT | Few-shot word images (IAM) |
| WordStylist | Nikolaidou et al., ICDAR 2023, [arXiv 2303.16576](https://arxiv.org/abs/2303.16576) | [koninik/WordStylist](https://github.com/koninik/WordStylist) | MIT | Writer ID (closed set, IAM) |
| DiffusionPen | Nikolaidou et al., ECCV 2024, [arXiv 2409.06065](https://arxiv.org/abs/2409.06065) | [koninik/DiffusionPen](https://github.com/koninik/DiffusionPen) | MIT | 5 style images (few-shot) |
| One-DM | Dai et al., ECCV 2024, [arXiv 2409.04004](https://arxiv.org/abs/2409.04004) | [dailenson/One-DM](https://github.com/dailenson/One-DM) | MIT | **One** reference image |
| Calliffusion | Liao, Xia, Wang, 2023, [arXiv 2305.19124](https://arxiv.org/abs/2305.19124) | not checked | n/a | Chinese calligraphy; LoRA one-shot transfer |

These produce **raster images**. To plot them you need centerline extraction and stroke-order recovery (section 3), which loses most of their benefit. Do not use them in plume except as an experiment.

### Datasets

- **IAM On-Line Handwriting Database (IAM-OnDB)**: English sentences written on a whiteboard (Liwicki and Bunke, ICDAR 2005). Free for **non-commercial research**, and you must register ([FKI page](https://fki.tic.heia-fr.ch/databases/iam-on-line-handwriting-database)). Graves and most English online models train on it.
- **BRUSH**: 170 writers, online, in the DSD repo (non-commercial).
- **CASIA-OLHWDB**: online Chinese handwriting (CASIA/NLPR). SDT uses CASIA-derived sets. Not useful for English cursive.
- **IAM Handwriting Database** (offline images): used by HWT, WordStylist, DiffusionPen and One-DM.

### Can a model be fine-tuned on one person?

- **Priming (no training)**: with the Graves model you feed the owner's strokes and their transcript as a prefix, and the network continues in that style. In the sjvasquez repo this means adding a `style-N-strokes.npy` / `style-N-chars.npy` pair from tablet capture (section 2). This is the cheapest test. Style match is usually "similar slant and size", not "indistinguishable".
- **Few-shot encoders** (SDT, DSD) take a handful of samples at inference time. DSD was designed for this, and its paper shows new-writer generation.
- **Fine-tuning** a pretrained online model on a few hundred of the owner's words (about 1-2 hours of tablet writing) is plausible on one consumer GPU for small RNNs. Over-fitting and mode collapse are the risks. Nothing found documents a turnkey recipe for this. **(unverified, needs an experiment)**
- **Common failure modes**: wrong or missing letters (needs a check, for example by running handwriting recognition on the output), scribbles at high temperature, and drift over long lines. Generate per word or short line, check the result, and retry with a new seed.

## 5. Commercial robotic handwriting services (background)

- **Handwrytten**: robots with real pens. The company says its engine "bends each line of text, very subtly" and has features to pass a "does this look robotic?" test ([Handwrytten resource page](https://handwrytten.com/resources/handwriting-improvements). The page now returns 404, so this is quoted from a search snippet).
- **Bond** (New York, coverage mostly 2015): pen-holding robots write on chosen stationery. Custom handwriting digitization cost $199, notes from $2.99, and "Bond Black" cost $1,500 ([Entrepreneur](https://www.entrepreneur.com/article/244183), [NYU Engineering](https://engineering.nyu.edu/news/note-writing-robots-pen-letters-your-handwriting), [New Atlas](https://newatlas.com/bond-handwriting-robot/36083)). Current status not checked.
- **What makes it look real**: multiple glyph variants per character (patents: [US 9,230,514](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9230514), [US 8,699,794 "Variable glyph system"](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8699794), [US 11,257,267 "Method for generating a handwriting vector"](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11257267), owners not checked). Also line bend, real ink pens (real ink texture, though without pressure variation), and real stationery. Check these patents before you copy a specific patented method in a product. Personal use is low risk.

## 6. Existing open-source projects worth reusing

| Project | What it gives plume | License / status |
|---|---|---|
| [tibordp/kurvengefahr](https://github.com/tibordp/kurvengefahr) | Browser CAD/CAM for pen plotters. Graves-RNN handwriting in Rust/WASM. Exports G-code and SVG/PNG/PDF. **Sends directly to PrusaLink printers** (through a bridge extension). Web Serial to AxiDraw/GRBL | GPL-2.0, last push 2026-08-30, 24 stars. Small project: check how it holds the pen on a Prusa |
| [abey79/vpype](https://github.com/abey79/vpype) | CLI for plotter SVG: line merge, sort (minimizes pen-up travel), simplify, layout, scaling | MIT, active (2026-12) |
| [plottertools/vpype-gcode](https://github.com/plottertools/vpype-gcode) | vpype to G-code with configurable pen-up/down (use Z moves on the MK4) | MIT, last push 2025-09 |
| [Shriinivas/inkscapestrokefont](https://github.com/Shriinivas/inkscapestrokefont) | Build and edit Hershey-format stroke fonts from drawn strokes | GPL-2.0, 2025-08 |
| [evil-mad/axidraw](https://github.com/evil-mad/axidraw) | Reference for Hershey Text and plotting code | GPL-2.0, last push 2024-04 |
| [boy1dr/3DWriter](https://github.com/boy1dr/3DWriter) | Hershey text to G-code for a pen on a **3D printer**, with pen offsets and a dry-run mode ([Hackaday 2017](https://hackaday.com/2017/01/17/good-penmanship-with-a-3d-printer)) | No license, C#/Windows, last push 2019. Ideas only |
| [Backalla/Dinho](https://github.com/Backalla/Dinho) | GRBL plotter "in my handwriting" (per-letter G-code) | No license, last push 2015. Not reusable |
| [cod-ed/handwrite](https://github.com/cod-ed/handwrite) | Handwriting sample to *outline* font | MIT, **archived** |

No maintained open-source project was found that does the full plume pipeline: **own handwriting -> single-line font with alternates and joins -> layout -> pen G-code**. Plume should build the font and layout layer and reuse vpype (and possibly parts of Kurvengefahr) for path optimization and G-code.

## Recommended phased approach for plume

### Phase 0: pipeline with a stock font (1-2 days)

Render text with a stock Hershey SVG font (Inkscape ships them; Relief SingleLine is OFL). Then run vpype (`linemerge`, `linesort`) and vpype-gcode with MK4 pen-up/down Z moves, and send through PrusaLink. This proves pen height, speed, card registration and ink on card stock. Try Kurvengefahr's PrusaLink export as a reference.

### Phase 1: own single-line font with alternates, captured on a tablet (main deliverable)

1. Build a small **capture web app** (Pointer Events, pen-only, guide lines at real card scale, prompts from the protocol below). Store raw online JSON.
2. **Normalize** each sample: fix baseline and x-height from guide lines, resample, light smoothing (for example Ramer-Douglas-Peucker plus a Catmull-Rom or Bezier fit). Record the advance width, entry/exit anchors and the stroke order.
3. **Write a plume font file** in Hershey/SVG-font format (or JSON) with alternates (`a.alt1..a.alt5`), positional forms and ligatures (`t_h`, `i_n_g`, ...). Preview it in Inkscape's Hershey Text for a sanity check.
4. **Write the plume layout engine**: seeded random alternate choice with no repeats, ligature substitution (longest match first), cursive joins between anchors, jitter (baseline drift, size, slant, spacing), kerning, line breaking to the card text box, deferred i-dots and t-crosses. Output open-path SVG.
5. **Write tests**: golden SVGs with fixed seeds; a check that no output path is closed unless the glyph is closed; a check that the box limits are kept.

Quality expectation: for print-style or semi-joined handwriting, this can look convincing on a card. For fully joined cursive, the joins are the hard part. Ligatures for frequent pairs cover most of it.

### Phase 2: ML synthesis as an option (experimental)

1. Prime the Graves model (sjvasquez, in a pinned TF 1.x container, or a port) with 5-20 of the owner's captured lines from Phase 1. Compare the output with Phase 1 output in a blind A/B test with family members.
2. If it is promising, evaluate DSD (few-shot writer style) for personal non-commercial use, and watch for code releases of DiffInk and TrInk.
3. Use ML output per word or line with a recognition check, and fall back to the Phase 1 font. Keep the SVG output contract the same, so the plotting pipeline does not change.
4. Check licenses: sjvasquez has no license, and DSD is non-commercial. These are fine for private use but block redistribution.

### Phase 3 (optional): scan import

Import scanned samples (old cards) through skeletonize or autotrace centerline, with a manual stroke-order editor. Use this only to add glyphs that are missing, not as the main path.

## Sample-collection protocol

Use the real pen size and a guide box the size of the card text area. Write naturally at normal speed. Split capture into sessions of 15-20 minutes on different days, because variation across days is valuable. Discard visibly bad samples but keep normal untidiness.

| Set | Content | Repeats | Notes |
|---|---|---|---|
| Lowercase | a-z | **5 each** (8 for e, t, a, o, i, n, s, r, h) | Write each letter inside short words too, for example "xax", so that you get entry/exit strokes |
| Uppercase | A-Z | 3 each (5 for D, H, M, T, J, L, C, G, B: common greeting initials) | |
| Digits | 0-9 | 4 each | Dates, years, house numbers |
| Punctuation | `. , ! ? ' " - : ; ( ) & @ / #` and `$ % +` | 3 each | Apostrophes and exclamation marks are frequent in cards |
| Positional forms | word-final s, e, d, t, y, n, r, h; word-initial forms if they differ | 3 each | Capture inside words, then segment |
| Bigrams | th, he, in, er, an, re, on, at, en, nd, ou, ea, ha, to, or, it, is, hi, es, ng, ll, ss, ee, oo, tt, ck, wh, ch, sh, nk | 3 each | The most frequent English letter pairs, plus doubles |
| Trigrams / suffixes | the, ing, and, ion, ent, ere, her, tha, ove, you, ank, ful, ays, ish | 3 each | |
| Card vocabulary (whole words) | Dear, Thank, Thanks, thank you, you, your, love, Love, with, for, the, and, Happy, Merry, Christmas, Holidays, Birthday, New Year, Easter, Season's Greetings, wishes, Best, Warm, Cheers, Hope, all, family, much, so, gift, lovely, wonderful, kind, Sincerely, xo, xoxo | 3 each | Whole-word glyphs are used verbatim when they match (most natural) |
| Signatures | Owner's sign-offs and names of the household, common recipient names | 5 each | Use as atomic glyphs |
| Free text | 10-20 typical card messages, pangrams ("The quick brown fox jumps over the lazy dog", "Pack my box with five dozen liquor jugs") | 1-2 each | Measures natural spacing, slant, baseline drift and line spacing. Gives priming data for Phase 2 |

Approximate total: about 600-900 short items, or about 2-3 hours of writing over several sessions. With fewer repeats (3 per lowercase letter, no trigrams), the minimum useful set is about 45-60 minutes.

Record also: pen-up gaps, timing (for speed and pressure realism, if pen speed is ever modulated), and device metadata. Keep the raw captures under version control, because they are the owner's biometric-like data. Do not publish them.

## Open questions / to verify

- Whether Kurvengefahr's pen-holder and Z-lift handling fit the MK4 pen attachment, and whether its Graves model can take custom priming strokes.
- Hershey Text behaviour with very many alternates (it ignores them). Plume will use its own renderer anyway.
- Real-world quality of Graves priming with tablet strokes from one person (needs an experiment).
- Code release status of DiffInk and TrInk.

<!-- Sources are cited inline. Repository metadata from the GitHub API, 2026-12-10. -->
