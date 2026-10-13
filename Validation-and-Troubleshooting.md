## Current 0.4.0 release

**55 core, 33 plate, 12 native desktop and 11 Python checks pass; zero failures or skipped rows.** Qt totals include initialization/cleanup. The schema-2 sequential, shared-nozzle and two-tool fixtures pass complete modeled geometry and exported controller-semantic replay. Backward attachment/material/deposition restoration, thin obstacles, final-bead birth, offset changes, failed scheduling and conservative GPU/CPU parity are covered.

Actual CUDA and Vulkan runs use an NVIDIA RTX 5090. Auto retains CPU because measured verified GPU execution adds cost. AMD hardware, induced driver/device reset and physical machine behavior remain unqualified. The new native Klipper rerun timed out at startup; historical native tests below do not establish toolchanger/feeder qualification.

[Release 0.4.0 evidence](Release-0.4.0) · [Whole-job reports](https://github.com/858855/FiveAxisLab/tree/main/examples/reports) · [Compute measurements](Compute-and-GPU). The large curved-stress benchmark still reaches its configured runtime budget and remains uncertified.

## Evidence levels

| Level | Meaning | Current boundary |
|---|---|---|
| Functional tests | Core algorithms, project I/O, native desktop workflows, adapter behavior | Synthetic fixtures |
| Geometric simulation | Modeled bodies, deposition order, trajectory, clearance/mesh budgets | No unmodeled geometry or material physics |
| Controller semantic replay | Supported generated commands interpreted by the core adapter | No unknown macros or firmware blending |
| Native firmware/host batches | Pinned Klipper host and Linux-MCU tests | Virtual hardware; Duet native testing outstanding |
| Physical printing | Calibrated machine and real material trials | **Not performed** |

Historical version 0.3.3 reported **53 core cases + 9 native desktop workflows + 8 Python flow cases = 70 functional checks**, excluding Qt setup/cleanup rows. Portable runtime hashes and ZIP CRC checks passed; the packaged CLI also passed the existing reference's geometry and Duet semantic replay. These results do not certify every saved example.

## Example status

| Example | What it demonstrates | Saved qualification |
|---|---|---|
| `reference-bed.5axis` / reference reports | Synthetic checked trajectory and semantic replay | Geometric/controller reference evidence |
| `axes-bed.5axis`, `axes-head.5axis` | Articulation/TCP compensation | Non-printing, unvalidated, export blocked |
| `spiral-bed.5axis`, `spiral-head.5axis` | Section-normal nozzle orientation | Four deposition violations each; collision pending; export blocked |
| `workspace-s-curve.5axis` | Guided profile slicing | 97.65% sampled coverage, 906 deposition violations; collision pending; export blocked |
| `nonplanar-xyz.5axis` | Fixed-nozzle varying-Z extrusion | Sampled deposition passes; full collision check canceled/incomplete; export blocked |
| Larger curved-stress / torus fixtures | Complex curved generation and limits | Consult individual reports; blocked/unqualified results remain |

The S-curve was regenerated in 0.3.2. Older 0.3.0 planar-preview measurements are archived and must not be applied to the current guided trajectory.

[Detailed ledger](https://github.com/858855/FiveAxisLab/blob/main/docs/VALIDATION.md) · [Reports and captures](https://github.com/858855/FiveAxisLab/tree/main/examples/reports)

## Troubleshooting

**Export is disabled.** Check unresolved collision intervals, deposition violations, coverage, stale fingerprints, motion limits, profile alignment, and active manual/animated pose mode. Return to Follow toolpath and validate the current inputs. Do not clear the report to bypass a failure.

**The nozzle/bed does not tilt during playback.** Follow toolpath uses recorded angles. A planar trajectory with zero rotary motion stays stationary. Open the spiral test or a coordinated axis demo. Standard XYZ intentionally disables rotation.

**A spiral nozzle loses perpendicular alignment.** Enable profile-normal mode, import an ordered guide in source-model coordinates, and reslice. Manual axis poses are separate inspection. Repair cannot relax the required extrusion normal.

**XYZ conformity stays planar.** Check that conformity is enabled. Coarse tetrahedra intersecting the protected base remain planar; if they span the part, no conformal region remains. Check mesh resolution and actual base height.

**STEP geometry collides at its own joint.** Verify component link assignments and calibration. Define an explicit bounded interface for a named articulated pair; do not exclude entire physical components to conceal unintended contact.

**Reduced/No supports still shows deposition errors.** Those options change support extrusion, not the validity checks. Adjust orientation/process geometry or retain support where needed, then recheck.

**Fusion data cannot optimize directions.** Confirm complete tensor components, matching mesh ordering/association, step, units, alignment, and coverage. Scalar-only fields are visualization data.

**Preset import fails.** Flatten inherited Orca presets. Check unsupported enum patterns/numeric formats and read diagnostics. Disabled GUI options have no generation effect.

**Build or runtime cannot find DLLs/plugins.** Inspect build logs and SDK PATH for a development run. Re-extract the complete portable folder rather than moving only its executable.

## Remaining research work

Full Orca engine integration, arbitrary-topology decomposition/global optimization, exact volumetric coverage, guaranteed removable supports, real Fusion reference studies, richer machine attachments/controller configuration, modeled machine-specific startup/shutdown, native Duet testing, and physical machine qualification remain outstanding.

