## What enters the scene

The collision scene includes every collision-active toolhead component, modeled bed, fixtures, machine bodies, and previously deposited part/support material. It grows in print order. Future geometry remains a visual reference.

FCL provides mesh BVHs, broad-phase filtering, collision/distance queries, and containment checks. Deposited rounded beads use conservative oriented boxes. CAD tessellation uncertainty is subtracted from available clearance. Default non-contact clearance is **0.5 mm**, configurable in the machine profile.

Reports identify component pairs, movement IDs, contact locations, clearance, and validation status. Reports cover only the modeled geometry, calibration, and accuracy bounds.

## Check the entire interval

Checking movement endpoints would miss thin obstacles and rotary sweeps. The core evaluates the actual joint interpolation and adaptively subdivides using conservative displacement bounds that include Cartesian travel, rotary motion, pivots, and mounted lever arms.

Extrusion is split into deposition increments so later portions see material already printed. Travel, extrusion, rotary changes/unwinding, and start/end motion represented in the trajectory remain subject to checking. Rendering speed does not control detection.

When clearance cannot be established within the accuracy budget, the interval stays **unresolved** and blocks export. A timeout or canceled worker never becomes a clear certificate.

## Intended contact

The selected nozzle-tip region permits local intended contact near active deposition. It does not exempt the heater block, fan, shroud, neighboring part, or the whole nozzle.

Non-extruding approach/lift may allow positive tip separation below ordinary clearance, while penetration remains blocked. Bed approach does not permit bed penetration. Bounded assembly interfaces exempt only named component pairs in a defined CAD-frame region. See [STEP setup](Machine-Setup-and-STEP).

## Try to avoid, then block

Choose **Try collision avoidance** after inspecting conflicts.

1. Search alternative inverse-kinematic solutions and orientations within the allowed deposition cone.
2. Repair travel with deterministic, bounded OMPL RRT-Connect in joint space.
3. Validate the repaired intervals and recheck deposition/coverage.
4. For ordinary five-axis generation, allow one bounded region-orientation retry, accepting it only after the checks pass.
5. Retain blocked export when a collision, unresolved interval, invalid deposition, or lost coverage remains.

Profile-normal extrusion must keep its required normal. XYZ repair is Cartesian-only and cannot rotate a fixed nozzle. Retraction is preserved during repaired travel.

The implementation uses bounded region retries and connected surface charts. Full arbitrary decomposition regeneration and global strength optimization remain research work.

## What invalidates a report

Geometry, STEP source/meshing, physical/visual classification, attachments, mounting offsets, pivots, fixtures, clearance, controller settings, process settings, and trajectory changes affect the validation fingerprint. A matching clear report and completed deposition plan are required at export.

A dummy toolhead report is valid for the selected synthetic geometry. Replace it with the real calibrated assembly and validate again for physical-machine conclusions.

[Collision implementation](https://github.com/858855/FiveAxisLab/blob/main/src/core/collision.cpp) · [Validation ledger](Validation-and-Troubleshooting)

