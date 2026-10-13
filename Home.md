# FiveAxisLab

FiveAxisLab is an independent desktop research slicer for continuous five-axis FFF and fixed-nozzle three-axis non-planar printing. It combines STEP toolhead geometry, motion simulation, geometric collision checks, tetrahedral FEM fields, and controller adapters in a C++17 / Qt 6 application.

This wiki describes **version 0.3.3**, source revision [10e8423](https://github.com/858855/FiveAxisLab/commit/10e8423d87e1668f7c5d7dd667122e3a9b6b452b), reviewed on 13 October 2026. The examples use synthetic machines. Read [validation and troubleshooting](Validation-and-Troubleshooting) before interpreting a preview as a printable job.

![Five-axis spiral with the nozzle perpendicular to its profile](https://raw.githubusercontent.com/858855/FiveAxisLab/10e8423d87e1668f7c5d7dd667122e3a9b6b452b/examples/reports/spiral-head-preview.png)

## Choose a workflow

| Goal | Start here |
|---|---|
| Build and open the desktop app | [Installation and quick start](Installation-and-Quick-Start) |
| Configure a rotary bed, tilting head, or standard printer | [Machine setup and STEP](Machine-Setup-and-STEP) |
| Make the nozzle stay perpendicular to a spiral or swept profile | [Five-axis profile slicing](Five-Axis-Profile-Slicing) |
| Print curved layers on a normal XYZ printer | [Three-axis non-planar printing](Three-Axis-Non-Planar) |
| Show toolpaths, tilt, roll, and deposited material | [Simulation and axis preview](Simulation-and-Axis-Preview) |
| Use Orca-style settings, dummy geometry, or fewer supports | [Process settings and supports](Process-Settings-and-Supports) |
| Check clearance and repair a trajectory | [Collision checking and avoidance](Collision-Checking-and-Avoidance) |
| Import Autodesk Fusion stress results or solve FEA | [FEM and Fusion](FEM-and-Fusion) |
| Generate Duet, Klipper, or Generic/Marlin output | [Controllers and export](Controllers-and-Export) |

Further reference: [CLI and benchmarks](CLI-and-Benchmarks), [projects and architecture](Projects-and-Architecture), [licensing and contributing](Licensing-and-Contributing).

## What is available

The native Prepare / Preview workspace includes five process tabs, searchable settings, STEP tessellation controls, articulated machine preview, toolpath and layer filters, backward timeline scrubbing, and background validation. Generate with an imported assembly or an explicit synthetic dummy toolhead. Normal, Reduced, and No supports modes affect support extrusion while preserving deposition checks.

Five-axis layouts use A/C for a rotary bed and A/B for a tilting head. Profile-normal slicing follows an explicit centerline guide without requiring FEM. Standard XYZ mode keeps the nozzle upright while XYZ follows conformal layers, with a protected planar base and a slope limit.

OrcaSlicer reuse is currently a pinned rounded-bead flow/spacing adapter and selected settings. Full Orca slicing/configuration integration, tree supports, ironing, and several pictured advanced algorithms remain outstanding.

## How to read validation

A planned preview shows generated motion. A clear geometric report covers the modeled bodies and configured approximation bounds. Controller replay checks the generated command subset. Native firmware testing and physical printing are separate evidence.

The 0.3.3 functional suite reports **70 passing checks**. The large XYZ example has incomplete collision validation; the spiral examples retain deposition violations and pending collision checking. Their export remains blocked. No physical printer has been qualified.

[Source repository](https://github.com/858855/FiveAxisLab) · [Detailed validation ledger](https://github.com/858855/FiveAxisLab/blob/main/docs/VALIDATION.md)

