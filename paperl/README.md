# OpenPaper L hardware

Hardware files for the 13.3-inch OpenPaper L e-Paper photo frame. This directory follows the [Paper 7 hardware](../paper7/) structure, with Fusion CAD, printable replacement parts, PCB sources and back-panel laser templates.

## Technical drawings

Each PDF contains two A4 sheets with dimensions in millimetres. Print at 100% to preserve the scale marked on each view.

| Component | Both sheets | Sheet 1 (PNG) | Sheet 2 (PNG) |
| --- | --- | --- | --- |
| OpenPaper Kit L | [PDF](./drawings/openpaper-kit-13-en.pdf) | [Front and side](./drawings/openpaper-kit-13-en-front.png) | [Board and mounting holes](./drawings/openpaper-kit-13-en-back.png) |
| 13.3″ Spectra 6 panel | [PDF](./drawings/13-3-inch-spectra-6-panel-en.pdf) | [Front and side](./drawings/13-3-inch-spectra-6-panel-en-front.png) | [Flex cable and contacts](./drawings/13-3-inch-spectra-6-panel-en-back.png) |
| OpenPaper L replacement frame | [PDF](./drawings/wechselrahmen-openpaper-l-en.pdf) | [Front and side](./drawings/wechselrahmen-openpaper-l-en-front.png) | [Rebate and rail section](./drawings/wechselrahmen-openpaper-l-en-back.png) |

## Fusion CAD

| Front                                                                                          | Back (battery cover hidden)                                                                             |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| [![OpenPaper L front](../images/paperl/picture-frame.png)](../images/paperl/picture-frame.png) | [![OpenPaper L back](../images/paperl/picture-frame-back.png)](../images/paperl/picture-frame-back.png) |

- [paper-l-picture-frame.f3z](./paper-l-picture-frame.f3z): complete **OpenPaper L Bilderrahmen** assembly, including the wooden frame, glass, passe-partout, back panel, internal carrier, PCB and display references.

Upload the `.f3z` archive through Fusion's data panel to import its linked designs together. The inner assembly is named **OpenPaper L inside 3**. It contains the battery compartment, cover, corner spacer, spring and USB holder. The display reference retains its original Fusion name, **DEK 13.3 inch panel**.

The archive was exported on **2026-09-14** after updating and saving the linked Fusion references:

| Fusion design            | Version in the archive |
| ------------------------ | ---------------------- |
| OpenPaper L Bilderrahmen | 11                     |
| OpenPaper L inside 3     | 10                     |
| EPAPER133_V2 (3D PCB)    | 8                      |
| DEK 13.3 inch panel      | 4                      |

## 3D print

[![OpenPaper L inner assembly](../images/paperl/inside.png)](../images/paperl/inside.png)

One 13.3-inch frame takes **eight pieces**. The [Bambu Studio project](./print/OpenPaper-L.3mf) includes all eight on one plate. The [MakerWorld profile](https://makerworld.com/de/models/3836602-openpaper-l-epaper-frame-replacement-parts#profileId-4430947) is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

For a replacement, choose an STL below. Each file contains one part in its print orientation. Import it in millimetres at 100% scale.

| Part (STL) | Per frame | Size in print orientation (X × Y × Z, mm) | Supports |
| --- | ---: | --- | --- |
| [Battery compartment](./print/OpenPaper-L-Battery-compartment.stl) | 1 | 82.199 × 70.000 × 19.500 | Yes |
| [Battery cover](./print/OpenPaper-L-Battery-cover.stl) | 1 | 65.284 × 64.699 × 3.200 | Yes |
| [Battery-cover latch](./print/OpenPaper-L-Cover-latch.stl) | 1 | 15.500 × 9.500 × 19.800 | No |
| [USB-C support](./print/OpenPaper-L-USB-C-support.stl) | 1 | 14.300 × 20.080 × 6.500 | No |
| [Corner spacer](./print/OpenPaper-L-Corner-spacer.stl) | 4 | 6.605 × 6.605 × 10.000 | No |

The profile uses black PETG HF, a 0.4 mm nozzle, 0.2 mm layers, two walls and 15% infill. Print the cover face down. Remove the supports from the compartment and cover, then [glue the latch into the cover](https://docs.paperlesspaper.de/manufacturing/3d-print#glue-the-battery-cover). Keep the flexible arm free. See [Display and PCB](https://docs.paperlesspaper.de/manufacturing/pcb-montage) for the four spacer positions and USB-C support.

### Fusion assembly exports

The [print files](./print/) come from the production print plates. For the battery compartment, use the 70 mm version above. The compartment in the September Fusion archive has a different mounting foot and measures 71.7 mm along Y.

The [stl/](./stl/) files were exported from the above picture-frame assembly in **millimetres**, using binary STL and Fusion's high mesh refinement. Each file contains one part, without the hidden battery-compartment context body.

| File                                                        | Fusion component | Bounding box in mm (X × Y × Z) |
| ----------------------------------------------------------- | ---------------- | ------------------------------ |
| [Battery compartment](./stl/paper-l-BatteryCompartment.stl) | Batteriefach v2  | 82.196 × 71.700 × 19.500       |
| [Battery cover](./stl/paper-l-BatteryCover.stl)             | Deckel           | 65.284 × 64.699 × 3.200        |
| [Corner spacer](./stl/paper-l-Corner.stl)                   | Corner           | 6.605 × 6.605 × 10.000         |
| [Spring](./stl/paper-l-Spring.stl)                          | Spring           | 15.500 × 19.800 × 9.500        |
| [USB holder](./stl/paper-l-USBHolder.stl)                   | USB holder       | 14.300 × 20.080 × 6.500        |

These dimensions follow the Fusion assembly axes. Use the [print table above](#3d-print) for slicer dimensions and quantities.

## PCB

[![OpenPaper L PCB](../images/paperl/pcb.png)](../images/paperl/pcb.png)

- [EPAPER133_V2.fsch](./pcb/EPAPER133_V2.fsch): native Fusion Electronics schematic, version 5.
- [EPAPER133_V2.fbrd](./pcb/EPAPER133_V2.fbrd): native Fusion Electronics board, version 13, matching the 2D-board reference recorded in the exported 3D PCB.
- [EPAPER133_V2.3mf](./pcb/EPAPER133_V2.3mf): 3D PCB mesh exported from the updated picture-frame assembly (PCB version 8).
- [Schematic preview](../images/paperl/fsch.png) and [board preview](../images/paperl/fbrd.png): embedded previews from the respective native source files.
- [manufacturing-2026-08-17/](./pcb/manufacturing-2026-08-17/): the existing fabrication batch, containing [Gerber/drill files](./pcb/manufacturing-2026-08-17/paper-l-v2-gerber.zip), [BOM](./pcb/manufacturing-2026-08-17/EPAPER133_V2.csv) and [front-side pick-and-place data](./pcb/manufacturing-2026-08-17/PnP_EPAPER133_V2_front.csv).

## Laser-cut back panel

The [lasercut/](./lasercut/) directory contains the existing production templates, with separate machine layouts:

| Layout    | Illustrator source                                    | SVG                                                     | SVG canvas      |
| --------- | ----------------------------------------------------- | ------------------------------------------------------- | --------------- |
| Zing      | [AI](./lasercut/zing/Lasercut-back-zing.ai)           | [SVG](./lasercut/zing/Lasercut-back-zing.svg)           | 610 × 400.54 mm |
| Lasersaur | [AI](./lasercut/lasersaur/Lasercut-back-lasersaur.ai) | [SVG](./lasercut/lasersaur/Lasercut-back-lasersaur.svg) | 1100 × 570 mm   |

Color mapping: **red = cut**, **black = mark**, **green = ignore / alignment**. These layouts position cutouts and markings on existing frame backs; the canvas size is the machine layout size, not the size of a single back panel. Preserve the SVG's physical units when importing.

The laser files are the existing May 2026 production files. Check the battery and USB openings against your frame back before cutting. Machine power/speed presets are not included.

## Source provenance

| Repository files                            | Original source                                                                                                     |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| [Print files](./print/) | OpenPaper L production plates for the P2S (battery compartment, cover and clip), P1S (spacer) and A1 mini (USB-C support) |
| Fusion archive and [CAD STLs](./stl/) | Autodesk Fusion: `OpenPaper L Bilderrahmen`, exported 2026-09-14 after reference update                             |
| PCB `.fsch` / `.fbrd`                       | Fusion's local native source snapshots, schematic v5 and board v13; the latter is referenced by the archived 3D PCB |
| August Gerber, BOM and pick-and-place files | `Hardware/PCB/CAM133/V2/EPAPER133_V2_2026-08-17.zip`                                                                |
| Zing AI                                     | `OpenPaper L/Aktuell Zing/OpenPaper L Rückseite-Zing2.ai` (2026-05-28)                                              |
| Zing SVG                                    | `OpenPaper L/Aktuell Zing/OpenPaper L Rückseite-Zing.svg` (2026-05-26)                                              |
| Lasersaur AI                                | `OpenPaper L/Aktuell Lasersaur/Laservorlage-Saur3.ai` (2026-05-28)                                                  |
| Lasersaur SVG                               | `OpenPaper L/Aktuell Lasersaur/Laservorlage-Saur2.svg` (2026-05-26)                                                 |

For the existing manufacturing overview, see the [project documentation](https://docs.paperlesspaper.de/manufacturing/overview).
