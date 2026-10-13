## Schema 2 plates and events (0.4.0)

Projects store stable `PlateObject`, `MaterialProfile`, `ToolDefinition`, `NozzleProfile`, `MaterialAssignment`, `ToolChangeRecipe`, `JobEvent` and `ComputeSettings` identities. Every tool has its own CAD/dummy assembly and calibrated installed nozzle; identical source STEP assets are embedded once by SHA-256. Schema-1 projects migrate to one object/tool/material and require fresh validation. Changing material also invalidates structural results.

Plate job events keep canonical physical carriage/joint coordinates. The active tool derives its TCP from its calibration; attachment changes do not move the carriage or apply offsets twice. Empty carriage, parked tools, docks, purge history and completed objects are explicit scene state. Backward scrubbing restores the full event prefix. Legacy single-part trajectories retain their TCP coordinate representation described below.

Plate generation, scheduling/collision and export/replay live in [plate.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/plate.cpp), [plate_collision.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/plate_collision.cpp) and [plate_controllers.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/plate_controllers.cpp). The bounded task pool and versioned plain-buffer GPU ABI are in [compute.h](https://github.com/858855/FiveAxisLab/blob/main/src/core/compute.h) and [compute_abi.h](https://github.com/858855/FiveAxisLab/blob/main/src/core/compute_abi.h). Final certification remains CPU-owned.

[Plate model and controls](Plate-Jobs-and-Materials) · [Tool-change state and collision](Tool-Changes-and-Sequential-Printing) · [Compute and GPU](Compute-and-GPU)

## Save the whole research project

A `.5axis` file is a versioned ZIP archive containing project JSON and embedded assets. It preserves geometry and placement, original toolhead STEP, assembly identities/meshes, machine setup and bodies, FEM fields/loads/material, process settings, profile guide, motion, and reports. Fixture CAD is embedded in the manifest.

Machine profiles use the same project serialization for machine/toolhead/fixture data. Save calibration with **File → Save machine profile**. CLI `--profile FILE` saves a profile.

Changing geometry, calibration, process/controller configuration, or motion changes the SHA-256 validation fingerprint. A stored report only authorizes export when it matches the current inputs and deposition planning is complete. Imported assets and settings remain available when changing controllers or switching to dummy geometry.

Switching XYZ versus rotary layout clears stale paths. Manual axis inspection preserves the underlying planned project. [Simulation](Simulation-and-Axis-Preview) explains timeline and pose restoration.

## Independent core and desktop

`fiveaxis_core` has no Qt Widgets dependency. [src/core/types.h](https://github.com/858855/FiveAxisLab/blob/main/src/core/types.h) defines the shared contracts, including ToolheadAssembly, CollisionScene, CollisionReport, and SimulationState.

Geometry import, structural analysis, curved slicing, kinematics, repair, collision, project I/O, and controller adapters operate on project snapshots. The Qt desktop sends snapshots to background workers and discards results after input fingerprints change. The CLI uses the same core.

| Responsibility | Source |
|---|---|
| Assembly import/tessellation | [step_import.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/step_import.cpp) |
| Stress import and FEA | [stress.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/stress.cpp) |
| Scalar-field slicing | [slicing.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/slicing.cpp) |
| Profile and XYZ modes | [profile.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/profile.cpp), [nonplanar.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/nonplanar.cpp) |
| Collision and repair | [collision.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/collision.cpp) |
| Controllers/project persistence | [controllers.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/controllers.cpp), [project.cpp](https://github.com/858855/FiveAxisLab/blob/main/src/core/project.cpp) |

## Coordinate and unit contract

Frames are right-handed. CAD length is mm, time seconds, joints radians internally, force N, stress MPa, and E filament millimetres. G-code rotary coordinates use degrees.

Stored `joint.xyz` is the world-space TCP. `controller_axes` converts it to physical carriage coordinates, compensating mounted tip and head pivots. Simulation and interval checking interpolate carriage axes plus rotary joints, then reconstruct TCP. Bead length/extrusion comes from workpiece-frame TCP motion.

Rotary-bed transformation is `T(pivot) Rx(A) Rz(C) T(-pivot)`. Tilting-head motion applies calibrated A and B pivot rotations plus compensation translation. Workpiece-attached fixtures/material move with the bed; fixed bodies stay in world coordinates.

STEP cache keys include source hash, meshing tolerance, and importer version. Rendering buffers and collision checking share transforms, while display filters and deposited-prefix rendering remain independent of validation.

The [architecture reference](https://github.com/858855/FiveAxisLab/blob/main/docs/ARCHITECTURE.md) records contact handling, adaptive bounds, scalar-field approximations, and controller semantics in greater detail.

