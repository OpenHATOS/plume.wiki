# G-code, binary G-code (.bgcode) and PrusaLink

How plume's generated plot files have to look so a Prusa MK4/MK4S accepts them, and how to
get them onto the printer.

Researched 2026-12-10. Sources are primary where possible:

- [libbgcode](https://github.com/prusa3d/libbgcode) `main`.
- [Prusa-Firmware-Buddy](https://github.com/prusa3d/Prusa-Firmware-Buddy) `master`. This is
  the MK4 firmware.
- PrusaSlicer at tag [`version_2.9.8`](https://github.com/prusa3d/PrusaSlicer/tree/version_2.9.8).
  It was released 2026-12-10 and bundles `PrusaResearch.ini` `config_version = 2.4.14`.
  `master` is a restructured 3.0 alpha.
- The [PrusaLink OpenAPI spec](https://github.com/prusa3d/Prusa-Link-Web/blob/master/spec/openapi.yaml).
- The Prusa Knowledge Base.

Firmware statements come from reading `master` source. They are **not tested on a printer**
yet. Check them against the tag that matches the firmware on our MK4.

Items marked **(unverified)** have no primary source, or the source is ambiguous.

---

## Summary

- **The MK4 accepts plain ASCII G-code.** File names ending in `.g`, `.gc`, `.gco` and
  `.gcode` are plain G-code. Names ending in `.bgcode` and `.bgc` are binary
  ([`filename_type.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/common/filename_type.cpp)).
  Binary G-code is optional and only makes files smaller. Plot files for cards are small,
  so **plume should emit ASCII `.gcode` first.**
- **None of the start "checks" is required.** The firmware reads the first 200 G-code
  commands of the file for these:
  - `M862.x`
  - `M115 U`
  - `M555`
  - `M140`/`M190`/`M104`/`M109`

  A check only *fails* when it is present and does not match. There is **one exception**:
  if `M862.6 P "Input shaper"` is missing, the MK4 shows a "Not sliced for Input Shaping"
  warning. The user must then tap *Ignore* on the printer.
- **Pre-print screen.** It shows the thumbnail and the estimated time when we provide them.
  Thumbnails must be **QOI**, at 313×173 and 480×240 (or 440×240). The estimated time comes
  from `; estimated printing time (normal mode) = …`.
  - Leave out `filament used [g]`. Then the filament-sensor and filament-type checks do not
    run, so there is no "filament not loaded" warning for a pen plot.
- **Sending files.** Use PrusaLink on the printer:
  `PUT http://<printer>/api/v1/files/usb/<path>`.
  - Authenticate with `X-Api-Key: <password>` or HTTP Digest (`maker` / `<password>`). Both
    use the password from *Settings > Network > PrusaLink*.
  - To print at once, add `Print-After-Upload: ?1`.
  - To overwrite, add `Overwrite: ?1`.
  - A USB stick must be inserted, because the upload is stored on it.
- **Binary later, if ever.** The official tools are the libbgcode `bgcode` CLI and the
  `pybgcode` bindings. Both are AGPL-3.0. `pybgcode` is **not on PyPI** (404 on 2026-12-10).
  - The ASCII→binary converter only accepts files that look like PrusaSlicer output.
  - Writing our own minimal writer is simple. Use: no compression on metadata and
    thumbnails, CRC32, and uncompressed or Heatshrink 12/4 G-code blocks. The format is
    small; see below.
- **PrusaSlicer.** It is not a pen-plotting tool. It is useful to us as a **G-code viewer**
  for checking plume output, and as the reference for the start/end G-code and metadata
  conventions.

---

## Binary G-code (.bgcode) format

Spec: [`libbgcode/doc/specifications.md`](https://github.com/prusa3d/libbgcode/blob/main/doc/specifications.md).
All integers are little-endian.

### File layout (order is mandatory)

1. File header
2. File Metadata block (optional)
3. Printer Metadata block
4. Thumbnail blocks (optional, one block per image)
5. Print Metadata block
6. Slicer Metadata block
7. G-code blocks (one or more)

### File header (10 bytes)

| Field | Type | Value |
| --- | --- | --- |
| Magic | uint32 | `GCDE` |
| Version | uint32 | `1` (current, [`core.cpp`](https://github.com/prusa3d/libbgcode/blob/main/src/LibBGCode/core/core.cpp) `VERSION = 1`) |
| Checksum type | uint16 | `0` none, `1` CRC32 |

### Block structure

Each block has this structure:

`header` + `parameters` + `data` + optional `checksum`

The checksum is present when the file checksum type is not 0. For CRC32 it is 4 bytes.

**Block header:** 8 bytes when uncompressed, 12 bytes when compressed.

| Field | Type | Notes |
| --- | --- | --- |
| Type | uint16 | 0 File metadata, 1 G-code, 2 Slicer metadata, 3 Printer metadata, 4 Print metadata, 5 Thumbnail |
| Compression | uint16 | 0 none, 1 Deflate, 2 Heatshrink (window 11, lookahead 4), 3 Heatshrink (12, 4) |
| Uncompressed size | uint32 | size of the data |
| Compressed size | uint32 | **only present if Compression ≠ 0** |

**Parameters per block type:**

- Metadata blocks (file, printer, print, slicer): `uint16 encoding`. `0` means INI, which
  is `key=value` lines.
- Thumbnail: `uint16 format`, `uint16 width`, `uint16 height`. Format `0` is PNG, `1` is
  JPG and `2` is QOI.
- G-code: `uint16 encoding`:
  - `0` is none.
  - `1` is MeatPack.
  - `2` is MeatPack that keeps comment lines.

**Checksum coverage:** the CRC32 covers the block header plus the payload (parameters and
data), but not the checksum itself (`verify_block_checksum` in
[`core.cpp`](https://github.com/prusa3d/libbgcode/blob/main/src/LibBGCode/core/core.cpp)).
Which CRC32 polynomial is used was **not checked**. The expected value is the standard
zlib/IEEE CRC32. Confirm it against a PrusaSlicer file **(unverified)**.

**Not yet in the spec:** libbgcode `main` also has a `Slicer3MetadataBlock` with JSON
encoding ([`binarize.hpp`](https://github.com/prusa3d/libbgcode/blob/main/src/LibBGCode/binarize/binarize.hpp)).
It appears to be for PrusaSlicer 3.x. The spec does not describe it yet. The firmware also
handles encrypted/signed blocks for Prusa Connect "e2ee"
([`gcode_reader_binary.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/common/gcode/gcode_reader_binary.cpp)).
Plume does not need either.

### Compression and encoding

| Algorithm | Where | Notes |
| --- | --- | --- |
| Deflate | any block in the spec | **MK4 firmware does not decode Deflate.** PrusaSlicer uses it only for print/slicer metadata, which the firmware does not read. |
| Heatshrink 11/4, 12/4 | G-code blocks (firmware) | LZSS for embedded systems, [atomicobject/heatshrink](https://github.com/atomicobject/heatshrink) |
| MeatPack | G-code encoding | packs common G-code characters into 4 bits, from [scottmudge/OctoPrint-MeatPack](https://github.com/scottmudge/OctoPrint-MeatPack). libbgcode changed its MeatPack writer in Sept–Oct 2026, "compact only G0–G3" ([commits](https://github.com/prusa3d/libbgcode/commits/main)). |

### What PrusaSlicer writes

PrusaSlicer 2.9.8 uses these settings
([`GCodeProcessor.cpp`](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/GCode/GCodeProcessor.cpp),
`s_binarizer_config`):

- File metadata and printer metadata: none.
- Print metadata and slicer metadata: Deflate.
- G-code: Heatshrink 12/4 with MeatPack-with-comments.
- Checksum: CRC32.

Printer Metadata keys come from
[`GCode.cpp`](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/GCode.cpp)
and `GCodeProcessor.cpp`:

- `printer_model`, `filament_type`, `filament_abrasive`, `nozzle_diameter`,
  `nozzle_high_flow`, `bed_temperature`, `brim_width`, `fill_density`, `layer_height`,
  `temperature`, `ironing`, `support_material`, `extruder_colour`
- `max_layer_z`, `objects_info`
- `filament used [mm]`, `filament used [g]`, `filament cost`, `filament used [cm3]`,
  `total filament used for wipe tower [g]`
- `estimated printing time (normal mode)` (and silent mode)

File Metadata holds `Producer`, `Produced on` and `Prepared by`.

### What the MK4 firmware actually uses in a .bgcode

All points below come from
[`gcode_reader_binary.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/common/gcode/gcode_reader_binary.cpp),
`master`.

- **Metadata:** only the **Printer Metadata** block is read. It must be INI-encoded and
  **uncompressed** ("no compression supported on metadata"). File, print and slicer
  metadata are skipped.
- **Thumbnails:** they must be **uncompressed** in the block ("no compression supported on
  images"). The firmware looks for QOI images of exactly these sizes (MK4 large display,
  [`thumbnail_sizes.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/common/thumbnail_sizes.hpp)):
  - **313×173**: the preview on the "print this file?" screen.
  - **480×240**, or the older **440×240**: the progress screen while printing.
- **G-code blocks:** these combinations are accepted:
  - compression: none, Heatshrink 11/4 or Heatshrink 12/4
  - encoding: none, MeatPack or MeatPack-with-comments

  **Deflate makes `init_decompression()` fail.**
- **CRC:** the firmware verifies the CRC unless it is told to ignore it.

PrusaSlicer's MK4 profile also asks for a 16×16 QOI and a 380×285 PNG (`thumbnails = …`
below). They are probably for PrusaLink/Connect file lists **(unverified)**. The firmware
display does not use them.

### Size argument

Prusa reports binary G-code makes files about 70% smaller on average
([KB: Binary G-code](https://help.prusa3d.com/article/binary-g-code_646763)). The MK4 needs
firmware ≥ 5.1.0 for binary files.

A handwritten card is a few thousand short `G1` moves, roughly 100–500 kB of ASCII
(estimate). That is far below anything that would make binary worthwhile.

---

## Tooling

| Tool | Lang / license | Read | Write | Notes |
| --- | --- | --- | --- | --- |
| [libbgcode](https://github.com/prusa3d/libbgcode) `core`/`binarize`/`convert` | C++ / AGPL-3.0 | yes | yes | Reference implementation, used by PrusaSlicer and the firmware. Builds with CMake presets ([building.md](https://github.com/prusa3d/libbgcode/blob/main/doc/building.md)). |
| `bgcode` CLI (in libbgcode) | C++ / AGPL-3.0 | yes | yes | `bgcode file.bgcode` gives `file.gcode`. `bgcode file.gcode [--gcode_compression=3 --gcode_encoding=2 --checksum=1 …]` gives `file.bgcode` ([bgcode.md](https://github.com/prusa3d/libbgcode/blob/main/doc/bgcode.md)). |
| `pybgcode` (in libbgcode) | Python/pybind11 / AGPL-3.0 | yes | via convert only | `pyproject.toml` says `pybgcode 0.3.0`. Install with `pip install ./` from a checkout. **Not on PyPI** (`pypi.org/pypi/pybgcode/json` returns 404, 2026-12-10). openSUSE packages it as `python-pybgcode`. API: `open`, `memopen`, `get_config`, `from_ascii_to_binary`, `from_binary_to_ascii`, `is_valid_binary_gcode`, block-level readers ([pybgcode.cpp](https://github.com/prusa3d/libbgcode/blob/main/pybgcode/pybgcode.cpp)). No direct block-writer API is exposed. |
| PrusaSlicer GUI | C++ / AGPL-3.0 | yes | yes | *File > Convert > Convert ASCII G-code to binary* (and back) ([MainFrame.cpp](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/slic3r/GUI/MainFrame.cpp)). Has a G-code viewer mode (`--gcodeviewer`). |
| PrusaSlicer CLI | C++ / AGPL-3.0 | – | when slicing | **No convert action** in the 2.9.8 CLI option list ([PrintConfig.cpp](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/PrintConfig.cpp)). When slicing, it writes `.bgcode` if the printer config has `binary_gcode = 1` ([Print.cpp](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/Print.cpp), `GCode.cpp`). The GUI-only preference `use_binary_gcode_when_supported` is applied in `Plater.cpp`. A KB commenter mentions `--binary-gcode` **(unverified)**. |
| [`binarygcode`](https://crates.io/crates/binarygcode) ([repo](https://github.com/jamesgopsill/binarygcode)) | Rust, `no_std`+alloc / MIT | yes | yes | v0.0.3, last updated 2025-05. Calls itself "A Rust implementation of libbgcode". Early-stage; check its Heatshrink/MeatPack write coverage before use. |
| [`gcode-nom`](https://crates.io/crates/gcode-nom) | Rust / MIT | yes | no | v0.7.0 (2026-04). Viewer/parser with a bgcode parser module. |
| [`gcode-lib`](https://pypi.org/project/gcode-lib/) ([repo](https://github.com/hyiger/gcode-lib)) | pure Python (stdlib) / GPL-3.0 | yes | yes | v1.8.0 (2026-11). Reads None/Deflate/Heatshrink and MeatPack. `write_bgcode()` by default writes "a BGCode v2 file with a single uncompressed G-code block". The current spec and libbgcode only know **version 1**, so check what it writes before use **(unverified)**. Also has a PrusaLink client. |

**License note:** libbgcode and pybgcode are AGPL-3.0. Calling the `bgcode` CLI as a separate
process keeps plume's code separate. Linking or importing it makes plume a combined work.
A small writer of our own (MIT or whatever plume uses) avoids the question.

### Using `bgcode` / `pybgcode` on plume's ASCII output

`convert::from_ascii_to_binary`
([`convert.cpp`](https://github.com/prusa3d/libbgcode/blob/main/src/LibBGCode/convert/convert.cpp))
only converts PrusaSlicer-shaped files:

- It returns `InvalidAsciiGCodeFile` unless a line contains `generated by PrusaSlicer`.
  That line becomes the `Producer`.
- It needs at least one printer-metadata key (`MissingPrinterMetadata`).
- It needs at least one print-metadata key, for example
  `; estimated printing time (normal mode) = …` (`MissingPrintMetadata`).
- It needs a `; prusaslicer_config = begin` … `; prusaslicer_config = end` block with at
  least one `key = value` line (`MissingSlicerMetadata`).
- Thumbnails in `; thumbnail_QOI begin WxH LEN` … `; thumbnail_QOI end` comments become
  thumbnail blocks.
- Metadata keys are matched as **prefixes** of the uncommented line.

So we could convert with the official tool only by faking a PrusaSlicer producer line. That
is misleading. The better options are to stay ASCII, or to write `.bgcode` directly.

---

## ASCII vs binary on the MK4, and the metadata it reads

### Plain ASCII is supported

The firmware has a `PlainGcodeReader` next to the binary reader. The KB article only says how
to turn binary *off* in PrusaSlicer. It does not say ASCII is deprecated.

### How the firmware reads an ASCII file

Sources: [`gcode_reader_plaintext.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/common/gcode/gcode_reader_plaintext.cpp),
[`.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/common/gcode/gcode_reader_plaintext.hpp),
[`gcode_info.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/common/gcode/gcode_info.cpp)
and [`.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/common/gcode/gcode_info.hpp).

1. **Metadata pass.**
   - It reads comment lines from the start of the file until the **first G-code command**.
   - Then it seeks to the **last 75,000 bytes** and reads the comments there. PrusaSlicer
     puts its statistics at the end of the file.
   - A metadata comment is `; key = value`.
   - Recognised keys:

     | Key | Effect |
     | --- | --- |
     | `estimated printing time (normal mode)` | time shown before printing |
     | `filament_type` | `;`-separated list, compared with the loaded filament |
     | `filament used [mm]` | per-extruder, `,`-separated |
     | `filament used [g]` | per-extruder, `,`-separated. **> 0.0003 g marks the extruder as "used"** |
     | `extruder_colour` | |
     | `total filament used for wipe tower [g]`, `total toolchanges` | multi-tool only |

   - `printer_model` is defined as a constant (`gcode_info::printer`), but this version of
     `parse_comment` does not read it. Prusa Connect/Link may read it **(unverified)**.
2. **Thumbnails.**
   - `; thumbnail_QOI begin 313x173 <len>` sets the preview thumbnail.
   - `480x240` or `440x240` QOI sets the progress thumbnail.
   - `; thumbnail begin …` (PNG) is recognised by the reader but is **not** used for these
     two images.
3. **G-code pass.** The firmware reads the first **200** G-code commands (`M486` does not
   count). See the next table.

**Download note:** a file counts as printable while still downloading when the first 1 MiB
and the last 75 kB are present. This matters for Print-After-Upload.

### Checks in the first 200 commands

Parsed in `gcode_info.cpp`. Severities are in
[`gcode_compatibility.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/feature/compatibility_checks/gcode_compatibility.cpp).

| Command | Meaning | If missing | If mismatched |
| --- | --- | --- | --- |
| `M862.3 P "MK4"` | printer model by name | nothing | "Incompatible printer model". User-configurable severity, default **Warning**. A compatible model may only trigger "G-code compatibility mode". |
| `M862.2 P<code>` | printer model by number (MK4 = 130, MK4S = 260) | nothing | same as above |
| `M862.1 P0.4 A0 F0` | nozzle diameter / hardened / high-flow | nothing | nozzle warnings (default Warning) |
| `M862.4 P<ver>` | minimum firmware version | nothing | "Firmware update required" |
| `M862.5 P2` | G-code level. The firmware level is 2. | nothing | fails if P > 2 |
| `M862.6 P "Input shaper"` | the file was sliced for input shaping (matched without case) | **"Not sliced for Input Shaping" warning on MK4** (default Warning) | an unknown feature name gives "unsupported features" |
| `M115 U6.5.3+12780` | newest firmware the slicer knows | nothing | if U is newer than the installed firmware: "new firmware available" notice only |
| `M555 X Y W H` | bed preheat area | – | – |
| `M140/M190 S`, `M104/M109 S` | preheat temps shown in the UI | – | – |

**Model IDs** come from
[`printer_model_data.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/include/common/printer_model_data.hpp).
Some notes:

- The PrusaSlicer MK4 Input Shaper profile uses `printer_model = MK4IS` but hard-codes
  `M862.3 P "MK4"`.
- **Tested on mk4-3 (firmware 8.0.3, 2026-12-10):** a file with `M862.3 P "MK4IS"` gave a
  compatibility warning at each start. The exact PrusaSlicer 2.9.7 start checks plus the end
  metadata (`printer_model = MK4IS`, `nozzle_diameter = 0.4`, `filament_type = PLA`,
  `filament used [g] = 0.00`) started with no warning. See
  [`tests/hello-world/make_gcode.py`](https://github.com/OpenHATOS/plume/blob/main/tests/hello-world/make_gcode.py).
- The MK4S profiles emit `M862.3 P "MK4S"`.

**Severities.** Default `HWCheckSeverity::Warning`
([`defaults.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/persistent_stores/store_instances/config_store/defaults.hpp)).
The user can set each check to Ignore, Warning or Abort. A Warning shows a message box with
*Abort / Ignore*
([`compatibility_checks_common.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/src/feature/compatibility_checks/compatibility_checks_common.cpp)).
**So a remote Print-After-Upload stops on the printer screen until someone taps Ignore.**

**Filament checks.** The "filament not loaded" (filament sensor) and filament-type checks run
only for extruders marked *used*. "Used" means `filament used [g]` > 0.0003. If plume
leaves out `filament used [g]`, the checks are skipped. If it writes `0`, they are also
skipped.

### Recommended metadata header for plume (ASCII)

This header is not tested yet.

```gcode
; generated by plume 0.1.0
; plume card = thank-you-aunt-may
; estimated printing time (normal mode) = 4m 12s
;
; thumbnail_QOI begin 313x173 <base64-length>
; <base64, 78 chars per line>
; thumbnail_QOI end
;
; thumbnail_QOI begin 480x240 <base64-length>
; ...
; thumbnail_QOI end
;
M862.3 P "MK4S"          ; printer model check (make configurable: MK4 / MK4S)
M862.6 P "Input shaper"  ; avoid the "Not sliced for Input Shaping" prompt
...
```

Format notes:

- PrusaSlicer's ASCII thumbnail format is a blank `;` line, then
  `; thumbnail_QOI begin {w}x{h} {base64_len}`, then base64 in `; ` lines of up to 78
  characters, then `; thumbnail_QOI end`
  ([`Thumbnails.hpp`](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/GCode/Thumbnails.hpp)).
  The tag is `thumbnail` for PNG, `thumbnail_JPG` for JPG and `thumbnail_QOI` for QOI.
- Time format: PrusaSlicer writes `get_time_dhms`, for example `1h 2m 3s`. The firmware
  copies the string verbatim for display.
- Progress: PrusaSlicer MK4 profiles set `remaining_times = 1`, which makes it emit
  `M73 P<percent> R<minutes>` lines. The firmware uses these for progress and time-left
  **(firmware handling of M73 not checked in source)**. Plume should emit `M73` too.

---

## MK4 / MK4S start and end G-code reference (PrusaSlicer 2.9.8)

From [`resources/profiles/PrusaResearch.ini`](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/resources/profiles/PrusaResearch.ini),
`config_version = 2.4.14`. The live profile repo is
[PrusaSlicer-settings](https://github.com/prusa3d/PrusaSlicer-settings); it was not checked
separately. `[...]`/`{...}` are PrusaSlicer placeholders.

### Shared printer settings `[printer:*commonMK4*]` (excerpt)

```ini
bed_shape = 0x0,250x0,250x210,0x210
max_print_height = 220
printer_model = MK4
machine_max_feedrate_x = 200,160
machine_max_feedrate_y = 200,160
machine_max_feedrate_z = 40,40
machine_max_acceleration_z = 200,200
remaining_times = 1
thumbnails = 16x16/QOI, 313x173/QOI, 480x240/QOI, 380x285/PNG
gcode_flavor = marlin2
binary_gcode = 1
```

The MK4 Input Shaper and MK4S profiles raise the limits:

- XY acceleration: 4000 normal / 2500 silent.
- XY feed rate: 300 / 160 mm/s.

### Start G-code: `Original Prusa MK4S HF0.4 nozzle` (MK4S 0.4 inherits it)

```gcode
M17 ; enable steppers
M862.1 P[nozzle_diameter] A{(filament_abrasive[0] ? 1 : 0)} F{(nozzle_high_flow[0] ? 1 : 0)} ; nozzle check
M862.3 P "[printer_model]" ; printer model check
M862.5 P2 ; g-code level check
M862.6 P"Input shaper" ; FW feature check
M115 U6.5.3+12780

M555 X{(min(print_bed_max[0], first_layer_print_min[0] + 32) - 32)} Y{(max(0, first_layer_print_min[1]) - 4)} W{((min(print_bed_max[0], max(first_layer_print_min[0] + 32, first_layer_print_max[0])))) - ((min(print_bed_max[0], first_layer_print_min[0] + 32) - 32))} H{((first_layer_print_max[1])) - ((max(0, first_layer_print_min[1]) - 4))}

G90 ; use absolute coordinates
M83 ; extruder relative mode

M140 S[first_layer_bed_temperature] ; set bed temp
M104 T0 S{((filament_notes[0]=~/.*MBL160.*/) ? 160 : (filament_notes[0]=~/.*HT_MBL10.*/) ? (first_layer_temperature[0] - 10) : (filament_type[0] == "PC" or filament_type[0] == "PA") ? (first_layer_temperature[0] - 25) : (filament_type[0] == "FLEX") ? 210 : (filament_type[0]=~/.*PET.*/) ? 175 : 170)} ; set extruder temp for bed leveling
M109 T0 R{...same expression...} ; wait for temp

M84 E ; turn off E motor

G28 ; home all without mesh bed level

G1 X42 Y-4 Z5 F4800

M302 S155 ; lower cold extrusion limit to 155C

{if filament_type[initial_tool]=="FLEX"}
G1 E-4 F2400 ; retraction
{else}
G1 E-2 F2400 ; retraction
{endif}

M84 E ; turn off E motor

G29 P9 X10 Y-4 W32 H4

{if first_layer_bed_temperature[initial_tool]<=60}M106 S100{endif}

G0 Z40 F10000

M190 S[first_layer_bed_temperature] ; wait for bed temp

M107

;
; MBL
;
M84 E ; turn off E motor
G29 P1 ; invalidate mbl & probe print area
G29 P1 X0 Y0 W50 H20 C ; probe near purge place
G29 P3.2 ; interpolate mbl probes
G29 P3.13 ; extrapolate mbl outside probe area
G29 A ; activate mbl

; prepare for purge
M104 S{first_layer_temperature[0]}
G0 X0 Y-4 Z15 F4800 ; move away and ready for the purge
M109 S{first_layer_temperature[0]}

G92 E0
M569 S0 E ; set spreadcycle mode for extruder

;
; Extrude purge line
;
G92 E0 ; reset extruder position
G1 E{(filament_type[0] == "FLEX" ? 4 : 2)} F2400 ; deretraction after the initial one before nozzle cleaning
G0 E7 X15 Z0.2 F500 ; purge
G0 X25 E4 F500 ; purge
G0 X35 E4 F650 ; purge
G0 X45 E4 F800 ; purge
G0 X48 Z0.05 F8000 ; wipe, move close to the bed
G0 X51 Z0.2 F8000 ; wipe, move quickly away from the bed

G92 E0
M221 S100 ; set flow to 100%
```

Differences in other profiles:

- `Original Prusa MK4 Input Shaper 0.4 nozzle` has the same text, but uses
  `M862.3 P "MK4"` (literal).
- The old non-IS `*commonMK4*` start G-code has no `M862.5`/`M862.6` lines. Its order is
  `M17`, `M862.3`, `M862.1`, `M115`, then the rest.

### End G-code (MK4 Input Shaper / MK4S)

```gcode
{if layer_z < max_print_height}G1 Z{z_offset+min(max_layer_z+1, max_print_height)} F720 ; Move print head up{endif}
M104 S0 ; turn off temperature
M140 S0 ; turn off heatbed
M107 ; turn off fan
G1 X241 Y170 F3600 ; park
{if layer_z < max_print_height}G1 Z{z_offset+min(max_layer_z+23, max_print_height)} F300 ; Move print head up{endif}
G4 ; wait
M572 S0 ; reset PA
M593 X T2 F0 ; disable IS
M593 Y T2 F0 ; disable IS
M84 X Y E ; disable motors
; max_layer_z = [max_layer_z]
```

### Proposed minimal plotting start/end G-code (UNTESTED)

> **UNTESTED. Do not run unattended.**
>
> - This sketch assumes the "home first, then fit the pen" workflow from
>   [Print-Head Attachment](Print-Head-Attachment.md#the-load-cell-and-the-pen-below-nozzle-rule).
> - `G28` on the MK4 probes Z with the nozzle through the load cell. A pen below the nozzle
>   becomes the probe.
> - All Z values are placeholders that plume fills in from calibration.
> - Coordinates assume the 250×210 bed. Check the card position and the park position
>   (X241 Y170, taken from Prusa's end G-code) against the holder geometry.

Start:

```gcode
; generated by plume <version>
; estimated printing time (normal mode) = <t>
; (QOI thumbnails here: 313x173 and 480x240)
M862.3 P "MK4S"          ; model check; must match the printer (MK4 or MK4S), else a warning
M862.6 P "Input shaper"  ; suppresses the "Not sliced for Input Shaping" prompt
M115 U6.5.3+12780        ; optional; copied from PrusaSlicer, only drives the "new FW" notice
M104 S0                  ; hotend heater off (never heat with a pen attached)
M140 S0                  ; bed heater off
M107                     ; part fan off
G90                      ; absolute XYZ
M83                      ; relative E (we never move E)
M84 E                    ; E motor off
G28                      ; home all; see the warning above
G0 Z<travel_z> F600      ; lift to the pen-up height first
M400                     ; finish moves
M0 Insert pen, then click ; optional pause so the pen can be fitted after homing (unverified on MK4 UI)
M73 P0 R<minutes>
; --- plot body: G0 travel at pen-up Z, G1 Z<down_z> F<plunge>, G1 X.. Y.. F<draw>, G1 Z<up_z> ...
```

End:

```gcode
G1 Z<travel_z + 10> F600 ; pen up and clear
G0 X241 Y170 F3600       ; park, as Prusa's end G-code does
M73 P100 R0
M84 X Y E                ; release XY and E; keep Z held so the pen does not drop
```

Notes on these choices:

- **Left out from the stock start:** preheat, `M555`, `G29` mesh levelling, purge, `M302`
  and all `E` moves. None of them applies to a pen.
  - Mesh levelling over the card area with the pen as the probe may come later; see the
    attachment page.
- **`M862.1` is left out on purpose.** A wrong nozzle value would only add a warning.
- **`M0`.** `M0`/`M1` with a message is standard Marlin. Its behaviour on the MK4 touch UI
  was **not checked**.
- **Speeds:** keep draw moves well below the profile limits (200–300 mm/s XY, 40 mm/s Z).
  Pen quality, not the printer, will set the speed.

### Is PrusaSlicer useful for pen plotting?

Not as a path generator:

- It slices 3D meshes into extrusion layers.
- It has no "follow this SVG stroke with the tool tip" mode.
- Every move it makes is tied to extrusion widths and perimeters.

What helps plume:

- `prusa-slicer --gcodeviewer file.gcode` previews and sanity-checks plume's moves.
- The MK4 profile in `PrusaResearch.ini` is the reference for limits and conventions.
- The GUI can convert ASCII↔binary if we ever want a `.bgcode` produced by Prusa's own
  code, for testing.

Typical plotting toolchains are vpype or Inkscape G-code plugins. They are outside the scope
of this page.

---

## Sending files to the printer

### Option 1: PrusaLink (local HTTP, built into the MK4 firmware)

**Credentials.**

- On the printer go to *Settings > Network > PrusaLink*. It shows the username and
  password ([KB: Wi-Fi and Prusa Connect/Link setup, step 11](https://cdn.help.prusa3d.com/wp-content/uploads/generated/prusa-connect-prusalink_1636_guide_413293_en_2026-05-13.pdf)).
  Community and KB snippets give the username as `maker`. **That exact string was not
  confirmed in a primary source.**
- The firmware accepts either form:
  - **HTTP Digest** with that user and password.
  - An **`X-Api-Key`** header. Its value is compared with the *same* password
    (`api_key = server->get_password()` in
    [`req_parser.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/lib/WUI/nhttp/req_parser.cpp)).
- PrusaSlicer does the same: `X-Api-Key` for "key" auth, Digest for "user/password"
  ([`OctoPrint.cpp`, `PrusaLink::set_auth`](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/slic3r/Utils/OctoPrint.cpp)).
- Home Assistant's `pyprusalink` patches httpx Digest auth to leave out `algorithm=`. That
  works around a Buddy firmware issue
  ([client.py](https://github.com/home-assistant-libs/pyprusalink/blob/main/pyprusalink/client.py),
  referencing [Buddy PR #3665](https://github.com/prusa3d/Prusa-Firmware-Buddy/pull/3665)).
  curl's `--digest` sends `algorithm=MD5`. Whether current firmware accepts that is
  **unverified**, so prefer `X-Api-Key` in plume.

**Upload endpoint**
([OpenAPI](https://github.com/prusa3d/Prusa-Link-Web/blob/master/spec/openapi.yaml), "1.0.0-draft"):

`PUT /api/v1/files/{storage}/{path}`

- Body: the raw file.
- Headers:
  - `Content-Length`
  - `Content-Type` (default `application/octet-stream`; PrusaSlicer sends `text/x.gcode`)
  - `Print-After-Upload: ?1`
  - `Overwrite: ?1`
- Responses: `201 Created`, `401`, `404`, `409 Conflict`.
- Storage on the MK4 is **`usb`**. Buddy's integration tests use `/usb/…`
  ([test_prusa_link.py](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/tests/integration/test_prusa_link.py)).
- Header values the firmware's header parser accepts
  ([gen-automata/http.py](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/master/utils/gen-automata/http.py)):
  - `Print-After-Upload`: `?1`, `1` or `true`
  - `Overwrite`: `?1`
  - `Create-Folder`: `?1`
- **Only send `Print-After-Upload` when you want to print.** PrusaSlicer's code says:
  "There was an error at PrusaLink side that accepts any string at Print-After-Upload as
  true, thus False was also triggering print after upload." So it sends the header only
  for StartPrint.

**Other useful endpoints** (same spec):

| Request | Purpose |
| --- | --- |
| `GET /api/version` | version and capabilities |
| `GET /api/v1/info` | printer info |
| `GET /api/v1/status` | state, job progress |
| `GET /api/v1/storage` | storages |
| `GET /api/v1/job` | current job |
| `PUT /api/v1/job/{id}/pause` | pause |
| `PUT /api/v1/job/{id}/resume` | resume |
| `DELETE /api/v1/job/{id}` | stop |
| `POST /api/v1/files/{storage}/{path}` | start printing an existing file |
| `HEAD /api/v1/files/{storage}/{path}` | check that a file exists |
| `DELETE /api/v1/files/{storage}/{path}` | delete a file |
| `GET /api/v1/transfer` | upload progress |

**Prerequisites** (KB guide, step 12):

- A USB drive must be inserted.
- The printer must be on the home screen. "If there's a prompt on the LCD, it may reject
  remote commands."

**Examples.** These are built from the spec and the firmware/PrusaSlicer code. Prusa's docs
do not give curl lines.

```bash
PRINTER=192.168.1.50
PL_PASS='xxxxxxxxxxxxxxx'          # Settings > Network > PrusaLink on the printer

# Is it there / idle?
curl -s -H "X-Api-Key: $PL_PASS" "http://$PRINTER/api/v1/status"

# Upload only (overwrite if present)
curl -s -X PUT -H "X-Api-Key: $PL_PASS" \
     -H "Content-Type: text/x.gcode" -H "Overwrite: ?1" \
     --data-binary @card.gcode \
     "http://$PRINTER/api/v1/files/usb/plume/card.gcode"

# Upload and start immediately
curl -s -X PUT -H "X-Api-Key: $PL_PASS" \
     -H "Content-Type: text/x.gcode" -H "Overwrite: ?1" -H "Print-After-Upload: ?1" \
     --data-binary @card.gcode \
     "http://$PRINTER/api/v1/files/usb/plume/card.gcode"

# Start a file already on the USB stick
curl -s -X POST -H "X-Api-Key: $PL_PASS" "http://$PRINTER/api/v1/files/usb/plume/card.gcode"

# Digest variant (see the algorithm caveat above)
curl -s --digest -u "maker:$PL_PASS" -X PUT -H "Overwrite: ?1" \
     --data-binary @card.gcode "http://$PRINTER/api/v1/files/usb/plume/card.gcode"
```

If the `plume/` folder does not exist, the upload may need `Create-Folder: ?1`. That header
is in the firmware parser but not in the OpenAPI spec **(unverified)**. Uploading to the USB
root avoids the question.

**File names.** Buddy tests show long names exposed as FAT 8.3 aliases in some responses,
for example `/usb/BOX~1.GCO`. Plume should keep names short and ASCII, and read back paths
from the API instead of assuming them.

**Python options:**

| Library | Status | Upload? | Auth |
| --- | --- | --- | --- |
| [PrusaLinkPy](https://github.com/guillaume-rico/PrusaLinkPy) (`pip install prusalinkpy`) | v2.2.1, MIT, last PyPI upload 2024-05 | yes: `put_gcode(local, remote, printAfterUpload=False, overwrite=False)`, `post_print_gcode`, pause/resume/stop | `X-Api-Key` ("The API key is the same as the printer password.") |
| [pyprusalink](https://github.com/home-assistant-libs/pyprusalink) | v3.1.0, Apache-2.0, 2026-07 (Home Assistant) | **no upload method found**; status, job control and file download/metadata only | Digest, with the workaround above |
| [gcode-lib](https://github.com/hyiger/gcode-lib) | v1.8.0, GPL-3.0 | has a "PrusaLink client" (README); not examined | – |
| [`prusalink`](https://pypi.org/project/prusalink/) / [Prusa-Link](https://github.com/prusa3d/Prusa-Link) | 0.8.1 | this is the **PrusaLink server** for MK3/MK2.5 on a Raspberry Pi, not a client | – |
| [`prusa.connect.sdk.printer`](https://github.com/prusa3d/Prusa-Connect-SDK-Printer) | 0.8.1 | **printer-side** SDK, used by Prusa-Link to talk to Connect; not a client for sending jobs | – |

The API is a handful of requests. Plume can use `requests`/`httpx` directly and skip all of
these. The only fiddly part is Digest, and `X-Api-Key` avoids it.

### Option 2: Prusa Connect (cloud)

- `connect.prusa3d.com` lets a user upload a G-code and print it on a linked printer from
  the browser. The printer must be registered there (KB guide, step 13).
- **No public, documented REST API for third-party uploads to the cloud service was found
  (unverified).** The OpenAPI above is the local PrusaLink API. Its `externalDocs` simply
  points to connect.prusa3d.com.
- **New, self-hosted "Prusa Connect".** On 2026-11-17 Prusa published
  [prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect).
  - It is "a server for your 3D printers that you run yourself", a single Go binary with a
    REST API, SSE and MQTT.
  - It lists MK4/MK4S as supported.
  - It is in **public beta** (0.x). The README warns that "the API and the extension SDK can
    still change".
  - License: OCL v1.1 + "Micro + NoSaaS + SWAtt" terms, not OSI.
  - Not evaluated here. It could become a later integration point, but PrusaLink is enough
    for a single printer.

### Option 3: USB stick

Copy `card.gcode` (or `.bgcode`) to the stick, insert it, and pick the file on the printer.
This is always available, needs no network, and is good for the first manual tests.

---

## Recommendations for plume's pipeline

1. **Emit ASCII `.gcode`.** Comments are allowed, and the file is easy to diff and test.
   Put the metadata and thumbnails **before the first command**, so the firmware's first
   metadata pass finds them. Include:
   - `; generated by plume <ver>` (do **not** claim PrusaSlicer)
   - `; estimated printing time (normal mode) = Xh Ym Zs`, computed by plume from path
     length and feed rates
   - QOI thumbnails at **313×173** and **480×240**, rendered from the card SVG. Optionally
     add 16×16 QOI and 380×285 PNG to match PrusaSlicer for PrusaLink/Connect lists.
   - No `filament_*` keys. They would turn on the filament checks.
2. **Start block.** Use `M862.3 P "<model>"` and `M862.6 P "Input shaper"` within the first
   200 commands. Heaters off, `G28`, then lift to pen-up Z. Make the model string a config
   value (MK4 vs MK4S).
3. **Body.** Only G0/G1 XYZ moves. No `E`, no arcs at first, so every parser agrees. Emit
   `M73 P/R` every few percent.
4. **Validate before sending.** Run unit tests on the header and thumbnail format. Open the
   file in `prusa-slicer --gcodeviewer` by hand. Check bounds: bed 250×210, max Z 220. Add
   plume's own card-area limits.
5. **Send over PrusaLink.**
   - `PUT /api/v1/files/usb/<short>.gcode` with `X-Api-Key` and `Overwrite: ?1`.
   - Send `Print-After-Upload: ?1` only when the user asks to plot now.
   - Poll `GET /api/v1/status` for state and progress.
   - Keep the password out of logs and the repo, and load it from config or env.
6. **Binary: defer.** If we ever need it, write `.bgcode` directly with:
   - CRC32 checksums
   - uncompressed Printer Metadata with INI `key=value` lines
   - uncompressed QOI thumbnail blocks
   - one or more G-code blocks with no encoding and no compression. Heatshrink 12/4 is
     optional and would need a Heatshrink encoder in our language. Python and Rust ports
     were not checked **(unverified)**.

   Validate it with libbgcode's `bgcode` (binary→ASCII round trip, which checks the CRC)
   and on the printer. Never use Deflate for any block the firmware reads.

---

## Open questions

- [ ] Does the MK4 accept curl's `--digest` (with `algorithm=MD5`) on current firmware, or
  is the `pyprusalink` workaround still needed? (We plan to use `X-Api-Key`, so this is low
  priority.)
- [ ] Is the PrusaLink username always `maker` on MK4? Read it off our printer.
- [ ] What does the MK4 do with `M0 <message>` mid-file: a touch prompt with a continue
  button? This is needed for "home, then insert pen".
- [ ] After a remote Print-After-Upload, does the printer still show the pre-print
  confirmation screen? This is apart from compatibility warnings. Test with a fully
  "compatible" file.
- [ ] Do `M73 P/R` values drive the MK4 progress and time display as expected? (PrusaSlicer
  relies on this; not checked in firmware source.)
- [ ] Which thumbnail sizes do PrusaLink's web UI and Prusa Connect show (16×16 QOI,
  380×285 PNG)?
- [ ] Is `printer_model` in comments used anywhere (Connect/Link), given that firmware
  `master` does not parse it?
- [ ] Does `Create-Folder: ?1` work on `PUT /api/v1/files/usb/<dir>/<file>`, or must folders
  be made first?
- [ ] Which firmware version is on our MK4? Re-check the cited source files at that tag.
  The latest Buddy releases on GitHub (2026-12) are v8.0.3 and v9.0.0/v9.1.0; which
  printers each covers was not checked.
- [ ] `gcode-lib`'s "BGCode v2" claim: is there a version-2 format Prusa has not
  documented, or is it a naming quirk?
- [ ] The CRC32 variant used by bgcode: confirm against a PrusaSlicer-generated file before
  writing our own writer.
