# FiveAxisLab 0.4.3

**New in 0.4.3:** fixed closed STEP solids being rejected as open meshes at face seams during Slice + validate. Saved projects from earlier importers also receive seam normalization. Actual holes and non-manifold edges remain blocked. [STEP troubleshooting](Machine-Setup-and-STEP#step-solid-rejected-as-an-open-mesh) · [Fix and tests](https://github.com/858855/FiveAxisLab/blob/49da1b5bb788a7e3ad91bb60b5a72da9a6d41bf3/docs/RELEASE_0_4_3.md).

**New in 0.4.2:** an Orca-style Basic/Advanced printer editor with profiles, search, bed shapes/exclusions/textures, per-axis timing, per-tool retraction/wipe/Z-hop, modeled G-code hooks, STEP calibration and collision settings. [Machine setup guide](https://github.com/858855/FiveAxisLab/wiki/Machine-Setup-and-STEP).


**New in 0.4.1:** installed nozzle changes auto-fill both bead height and width with a minimum of half the diameter and a maximum of twice the diameter. For 0.8 mm this is 0.4–1.6 mm. All limits remain editable, and disabling auto-fill preserves custom limits through later changes. [Nozzle-limit controls](Plate-Jobs-and-Materials#automatic-bead-limits-041).

**[Download the Windows research build](https://github.com/858855/FiveAxisLab/releases/tag/v0.4.3)** — extract `FiveAxisLab-0.4.3-win64.zip` and run `FiveAxisLab.exe`. The release includes source and SHA-256 checksums.

FiveAxisLab is an independent C++17 / Qt 6 desktop research slicer for continuous five-axis FFF and fixed-nozzle three-axis non-planar printing. The new plate workflow supports multiple objects/materials, installed tools/nozzles, explicit changes, sequential printing and CPU/CUDA/Vulkan execution.

![Native plate simulation](https://raw.githubusercontent.com/858855/FiveAxisLab/main/examples/reports/plate-preview.png)

## Start with the new features

| Goal | Guide |
|---|---|
| Objects, material painting, volumes and per-object process settings | [Plate jobs and materials](Plate-Jobs-and-Materials) |
| STEP/dummy tools, nozzle changes, docking, purging and object order | [Tool changes and sequential printing](Tool-Changes-and-Sequential-Printing) |
| Bounded CPU threading, CUDA, Vulkan and measured fallback | [Compute and GPU](Compute-and-GPU) |
| Tests, actual hardware measurements and qualification boundaries | [Release 0.4.0](Release-0.4.0) |

The native Prepare/Preview workspace retains Orca-style Quality, Strength, Speed, Support and Other settings. Show complete/current toolpaths, material/tool/object colors, actual tilt/roll, progressively deposited geometry and parked tools. Backward scrubbing restores tool and material history. Only validated complete jobs can export.

## Existing workflows

- [Installation and quick start](Installation-and-Quick-Start)
- [Machine setup and STEP](Machine-Setup-and-STEP)
- [Five-axis profile-normal slicing](Five-Axis-Profile-Slicing)
- [Three-axis non-planar printing](Three-Axis-Non-Planar)
- [Simulation and axis preview](Simulation-and-Axis-Preview)
- [Process settings and supports](Process-Settings-and-Supports)
- [FEM and Autodesk Fusion](FEM-and-Fusion)
- [Controllers and export](Controllers-and-Export)
- [CLI and benchmarks](CLI-and-Benchmarks)

## Evidence

The current suites pass 55 core, 33 plate, 15 native desktop, 7 printer-settings, 18 STEP mesh and 11 Python entries (139 including Qt setup/cleanup). Sequential, shared-nozzle and two-tool jobs pass geometric checks and exported semantic replay. CUDA and Vulkan execute on an actual NVIDIA RTX 5090; current measurements favor CPU, so Auto retains CPU.

Geometric simulation, controller interpretation, native firmware tests and physical printing are separate evidence. The new native Klipper rerun timed out at startup. AMD hardware and physical printing have not been qualified. Read the [release evidence](Release-0.4.0) and [validation ledger](Validation-and-Troubleshooting).

The application uses a pinned Orca rounded-bead adapter and selected settings. Full Orca engine integration, IDEX, continuous mixing and proprietary feeder macros remain outside the research release. [Licensing and contributing](Licensing-and-Contributing).

[Source repository](https://github.com/858855/FiveAxisLab) · [Validation reports](https://github.com/858855/FiveAxisLab/tree/main/examples/reports)
