# CAD files

The CAD models are the main reference for dimensions and assembly. They are available in three forms:

| Form | What it is | Where |
|---|---|---|
| **SolidWorks (native)** | Complete table model: top assembly `ABC-Table-BG.SLDASM`, plus sub-assemblies and parts (SolidWorks 2026 pack) | [AC-Table_v1_SolidWorks2026.zip](https://github.com/mallemann/ac-rotary-table/releases/download/v1.0/AC-Table_v1_SolidWorks2026.zip) — GitHub release v1.0 |
| **Fusion 360 (native)** | Fusion 360 design archive of the same model | [AC-Table_v1_Fusion360.f3d](https://github.com/mallemann/ac-rotary-table/releases/download/v1.0/AC-Table_v1_Fusion360.f3d) — GitHub release v1.0 |
| **STEP (neutral)** | Neutral STEP export of the complete assembly (opens in most CAD tools), about 6 MB | [step/ABC-Table-BG.step](step/ABC-Table-BG.step) — in this repository; also [AC-Table_v1_STEP.step](https://github.com/mallemann/ac-rotary-table/releases/download/v1.0/AC-Table_v1_STEP.step) on the v1.0 release |
| **GrabCAD** | Published model page | [Table for 5 Axis CNC with 2 Rotary Axis](https://grabcad.com/library/table-for-5-axis-cnc-with-2-rotary-axis-1) |

The native files are large binary files, so they are published as downloads on the [v1.0 release](https://github.com/mallemann/ac-rotary-table/releases/tag/v1.0) and are not meant as new commits in the git history. The STEP export is kept in the repository for convenient cloning and linking.

## SolidWorks

1. Download [AC-Table_v1_SolidWorks2026.zip](https://github.com/mallemann/ac-rotary-table/releases/download/v1.0/AC-Table_v1_SolidWorks2026.zip) (about 9 MB).
2. Unzip it. All files are in one flat folder. Keep them together so that SolidWorks finds the references.
3. Open the top assembly **`ABC-Table-BG.SLDASM`**.

Sub-assemblies include `AAchseBG` (A axis), `CAchseBG` (C axis), `SAntriebA` / `SAntriebC` (drives) and `TischACHalterL` / `TischACHalterR` (table holders).

Part names are German (e.g. *Achse* = axis, *Lager* = bearing, *Welle* = shaft, *Halter* = holder, *Deckel* = cover, *Aufspannplatte* = clamping plate, *Antrieb* = drive, *Schnecke/Schneckenrad* = worm/worm wheel).

## Fusion 360

1. Download [AC-Table_v1_Fusion360.f3d](https://github.com/mallemann/ac-rotary-table/releases/download/v1.0/AC-Table_v1_Fusion360.f3d) (about 7 MB).
2. In Fusion 360, open the Data Panel and use **Upload** (or **File → Open → Open from my computer…**) to import the `.f3d` file into a project.
3. Open the uploaded design.

## STEP export

[`cad/step/ABC-Table-BG.step`](step/ABC-Table-BG.step) (about 6 MB) is a neutral STEP export of the complete assembly `ABC-Table-BG`. The same file is also available as [AC-Table_v1_STEP.step](https://github.com/mallemann/ac-rotary-table/releases/download/v1.0/AC-Table_v1_STEP.step) on the v1.0 release for a direct download without cloning.

STEP files open in practically every CAD program — FreeCAD, Onshape, Fusion 360, SolidWorks, Inventor and others. They contain geometry only, without the feature history; use the native SolidWorks or Fusion 360 files above if you want to edit the design parametrically.

## Third-party parts

Some purchased components in the model — for example bearings, the worm / worm wheel with catalog-style names, the NEMA 17 motor and other standard parts — are vendor models or models downloaded from other sources. They are included **for completeness only**, so that the assembly is complete. They **remain the property of their respective owners** and are **not covered by the CERN-OHL-S-2.0** licence of this project. Check the terms of the respective vendor before reusing them, and get the original models from the vendor where possible.

Files whose **names alone** indicate purchased / catalog parts in the SolidWorks pack (no vendor invented beyond what the file name shows):

| File | What the name shows |
|---|---|
| `320_007_00_schneckenraeder_a_17.SLDPRT` | Worm wheel with catalog-style number `320_007_00` |
| `320_107_00_schnecken_a_17.SLDPRT` | Worm with catalog-style number `320_107_00` |
| `16021200.SLDPRT` | Numeric catalog-style part number |
| `My Nema 17.SLDPRT` | NEMA 17 stepper motor |
| `SchraegLager10x30x14.3-Dold.SLDPRT` | Angular-contact / oblique bearing 10×30×14.3; name includes **Dold** |
| `AxialLager13x6x5.SLDPRT` | Axial bearing 13×6×5 |
| `RadialLager10x26x8.SLDPRT` | Radial bearing 10×26×8 |
| `RadialLager5x10x4.SLDPRT` | Radial bearing 5×10×4 |
| `T2.5B6x120.SLDPRT` | T2.5 timing belt 6×120 |

A short review note for the release pack is in the local assets folder (`actable-release assets/third-party-parts.md`).

## GrabCAD

Also on GrabCAD: [Table for 5 Axis CNC with 2 Rotary Axis](https://grabcad.com/library/table-for-5-axis-cnc-with-2-rotary-axis-1). The terms shown on GrabCAD apply to the files downloaded there.

Documentation: [docs/ac-rotary-table.md](../docs/ac-rotary-table.md)