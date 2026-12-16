### [paperlesspaper](https://paperlesspaper.de/en) e-Paper Photo Frame Hardware

Here you will find all source files of our PCB design and hardware CAD files used for the [paperlesspaper](https://paperlesspaper.de/en) ePaper photo frame which has a Spectra 6 color EInk display.

[Documentation about manufacturing the parts](https://docs.paperlesspaper.de/manufacturing/overview)

<a href="https://www.youtube.com/shorts/_s4ODb-LQBI" target="_blank"><img src="images/paper7/sequence.gif" width="180" /></a>

There is also a short [blog post](https://paperlesspaper.de/en/blog/open-hardware) available.

[![pcb side by side](images/paper7/photo-frames.jpg)](https://paperlesspaper.de/en)

### Technical drawings

Each PDF contains two A4 sheets with dimensions in millimetres. Print at 100% to preserve the scale marked on each view.

| Component | Both sheets | Sheet 1 (PNG) | Sheet 2 (PNG) |
| --- | --- | --- | --- |
| OpenPaper Kit 7 | [PDF](./paper7/drawings/openpaper-kit-7-en.pdf) | [Front and side](./paper7/drawings/openpaper-kit-7-en-front.png) | [Board and mounting holes](./paper7/drawings/openpaper-kit-7-en-back.png) |
| 7.3″ Spectra 6 panel | [PDF](./paper7/drawings/7-3-inch-spectra-6-panel-en.pdf) | [Front and side](./paper7/drawings/7-3-inch-spectra-6-panel-en-front.png) | [Flex cable and contacts](./paper7/drawings/7-3-inch-spectra-6-panel-en-back.png) |
| OpenPaper Kit L | [PDF](./paperl/drawings/openpaper-kit-13-en.pdf) | [Front and side](./paperl/drawings/openpaper-kit-13-en-front.png) | [Board and mounting holes](./paperl/drawings/openpaper-kit-13-en-back.png) |
| 13.3″ Spectra 6 panel | [PDF](./paperl/drawings/13-3-inch-spectra-6-panel-en.pdf) | [Front and side](./paperl/drawings/13-3-inch-spectra-6-panel-en-front.png) | [Flex cable and contacts](./paperl/drawings/13-3-inch-spectra-6-panel-en-back.png) |
| OpenPaper L replacement frame | [PDF](./paperl/drawings/wechselrahmen-openpaper-l-en.pdf) | [Front and side](./paperl/drawings/wechselrahmen-openpaper-l-en-front.png) | [Rebate and rail section](./paperl/drawings/wechselrahmen-openpaper-l-en-back.png) |

### What you need

Software:

- [Autodesk Fusion 360](https://www.autodesk.com/de/education/edu-software/fusion) (free version is good enough, for everything except PCB)
- Adobe Illustrator (only for the laser of the backside)

![pcb side by side](images/paper7/pcb-side-by-side.jpg)

Manufacture:

- 3D printer (for battery holder and for fixtures/carriers)
- laser cutter (or CNC) for back panel of the photo frame
- manufacturer like JLCPCB for the PCB (more info soon)

Hardware:

- Standard picture-frame with turn buttons or spring clips

### Source files

| Model | Hardware files |
| --- | --- |
| Paper 7 / OpenPaper 7 | [paper7/](./paper7/) — PCB, Fusion CAD, fixtures, laser-cut files and STL parts |
| OpenPaper L (13.3-inch) | [paperl/](./paperl/) — Fusion assembly, PCB sources, manufacturing archive, laser-cut files and STL parts |

### OpenPaper L (13.3-inch)

Get the [Bambu Studio project](./paperl/print/OpenPaper-L.3mf) or open the [print profile on MakerWorld](https://makerworld.com/de/models/3836602-openpaper-l-epaper-frame-replacement-parts#profileId-4430947) to print all eight pieces for one frame. For a single replacement, see the [individual STLs and quantities](./paperl/README.md#3d-print). The [assembly guide](https://docs.paperlesspaper.de/manufacturing/pcb-montage) shows where each part goes.

### Paper 7 / OpenPaper 7

The following files can be found inside [/paper7](./paper7/).

![detail image of the pcb](images/paper7/pcb-detail.png)

#### [pcb/](./paper7/pcb/)

PCB design source files and manufacturing exports for the Paper 7 board.

- [EPAPER73_V2.fsch](./paper7/pcb/EPAPER73_V2.fsch) and [EPAPER73_V2.fbrd](./paper7/pcb/EPAPER73_V2.fbrd): schematic and board source files for Autodesk Fusion Electronics.
- [EPAPER73_V2_sch.jpg](./paper7/pcb/EPAPER73_V2_sch.jpg) and [EPAPER73_V2_pcb.jpg](./paper7/pcb/EPAPER73_V2_pcb.jpg): preview images of the schematic and PCB layout.
- [paper7_v2_gerber.zip](./paper7/pcb/paper7_v2_gerber.zip): Gerber and drill files for PCB fabrication, including copper, soldermask, silkscreen, solderpaste, profile and drill layers.
- [epaper-bom-V2.xlsx](./paper7/pcb/epaper-bom-V2.xlsx): bill of materials for PCB assembly.
- [epaper-pp-V2.xlsx](./paper7/pcb/epaper-pp-V2.xlsx): pick-and-place / component placement file for PCB assembly.
- [EPAPER73_V2.3mf](./paper7/pcb/EPAPER73_V2.3mf): 3D export of the PCB for mechanical checks and fit validation.

Use the Gerber zip together with the BOM and pick-and-place spreadsheet when ordering an assembled PCB. Use the `.fsch` and `.fbrd` files if you want to inspect or modify the design.

#### [paper-7-inside.f3z](./paper7/paper-7-inside.f3z)

![detail image of the pcb](images/paper7/pcb-and-3d-print.png)

The inner carrier (sub-frame) that the PCB attaches to. Contains the PCB and 3D printed parts for USB connector, battery holder and distance elements.

#### [paper-7-picture-frame.f3z](./paper7/paper-7-picture-frame.f3z)

![detail image of the pcb](images/paper7/picture-frame.png)

The picture frame. Used to create the laser cut on the backside. Fits the "inside".

#### [paper-7-passepartout-appliance-fixture.f3z](./paper7/paper7-passepartout-applicance-fixture.f3z)

![detail image of the pcb](images/paper7/pcb-passepartout-applicance.png)

A slimmer jig for aligning the display with a passe-partout / mat.
Ensures the visible window is perfectly centered and parallel.

#### [paper7-display-appliance-fixture.f3z](./paper7/paper7-display-appliance-fixture.f3z)

![detail image of the pcb](images/paper7/pcb-display-applicance.png)

A jig to hold the display/appliance while you bond it. Keeps the panel centered relative to the frame opening.

#### [lasercut/Lasercut-back-generic.ai](./paper7/lasercut/Lasercut-back-generic.ai) and [.svg](./paper7/lasercut/Lasercut-back-generic.svg)

The lasercut source files to create the backside of the picture frame.

Color mapping: `red: cut`, `black: mark`, `green: ignore`

#### 3D print (battery compartment & spacers)

For the 3D printed files you can find the replacement parts also at [Makerworld](https://makerworld.com/de/models/1668788-paper-7-battery-compartment#profileId-1766474).
The recommended material is PETG. There are no screws needed. Only the battery cover needs to be glued for better durability. Use regular superglue to glue it.
