## Plate jobs and explicit changes (0.4.0)

Plate export/replay reconstructs active tool, material, carriage coordinates, calibrated TCP, relative E, heating/waits, purge and every declared change movement. Duet selects tools with `Tn P0` so firmware does not repeat the already planned pickup/drop-off motion. Klipper maps explicit tool attachment, extruder activation, sensor confirmation and configured filament-slot I/O to the supplied `fiveaxis_tools.py` helper; `fiveaxis_flow.py` follows the active extruder. Generic/Marlin changes require a configured replay-supported profile. Unmodeled movement hidden in arbitrary macros blocks complete-job verification.

Unload the old filament at its material temperature, select and heat the incoming route, then load, recover retraction and purge. Per-tool drive/heater mappings and nozzles are calibrated setup data. Pressure advance remains disabled in the research presets. Controller switching preserves geometry, materials and structural inputs while invalidating the affected trajectory/certificate.

See [tool changes and sequential printing](Tool-Changes-and-Sequential-Printing) for the empty-carriage state, calibrated recipe examples, sensors, dock interfaces and purge geometry. [Release evidence](Release-0.4.0) separates semantic replay, historical firmware runs and physical-machine qualification; the new native Klipper startup rerun timed out.

## Select the output adapter

| Machine mode | Supported output |
|---|---|
| Rotary bed A/C | Duet/RepRapFirmware or synchronized-axis Klipper |
| Tilting head A/B | Duet/RepRapFirmware or synchronized-axis Klipper |
| Standard XYZ | Generic/Marlin, Duet, or stock Cartesian Klipper |

Controller switching preserves project geometry, loads, FEM, and process data, but invalidates affected motion/report results. Generate and validate the selected configuration before export. Changing XYZ versus rotary layout clears stale paths and requires slicing again.

## Export gate

Export requires a clear report whose fingerprint matches the current project, completed deposition planning, motion/process feasibility, and valid profile-normal constraints where enabled. Collisions, unresolved clearance, canceled checking, unsupported deposition, and incomplete coverage keep export blocked.

Select the controller, run **Slice + validate**, inspect/repair conflicts, then use **Exported G-code replay** before exporting the validated job. Replay checks the supported generated subset and runs geometric validation again.

## Duet / RepRapFirmware

Five-axis output coordinates carriage XYZ, A and C for bed or A and B for head, plus relative E. Rotary output units are degrees; internal joint units are radians. The postprocessor compensates mounted TCP and head pivots.

Configure motor axes as expected by the adapter and avoid additional firmware TCP compensation that would apply the transform twice. Configuration templates distinguish Cartesian and angular feed metrics. Extrusion comes from actual workpiece-frame nozzle motion.

XYZ Duet output omits rotary mapping. Initial presets disable pressure advance. Real motor mapping, homing, heaters, calibrated offsets, and startup pose remain machine-specific.

Evidence is semantic replay through the core adapter. Native RepRapFirmware and physical Duet testing remain outstanding.

## Klipper five-axis

The pinned Klipper version uses native synchronized extra axes through `MANUAL_STEPPER ... GCODE_AXIS=...`. See [official MANUAL_STEPPER documentation](https://www.klipper3d.org/G-Codes.html#manual_stepper) and [the pinned revision](https://github.com/858855/FiveAxisLab/blob/main/upstream.lock.json).

The optional [fiveaxis_flow.py](https://github.com/858855/FiveAxisLab/blob/main/controllers/klipper/fiveaxis_flow.py) evaluates workpiece TCP travel for extrusion-distance checking while retaining heat, retraction, and native motion checks. Copy it into `klippy/extras`, add `[fiveaxis_flow]`, and use the generated configuration template.

Stock mode is selectable and keeps stock Cartesian extrusion constraints. Pressure advance remains disabled in the initial five-axis presets. Validate native synchronized-axis availability on the intended firmware before hardware use.

Native host/Linux-MCU batch tests cover synchronized stock/extension modes and expected flow rejection. Batch execution bypasses heater readiness; the cold guard has unit-test evidence. These tests do not qualify a real machine.

## Standard XYZ output

Generic/Marlin emits G21, G90, M83, G1 XYZ/E/F, and M400. XYZ Klipper uses stock Cartesian/extruder motion with no rotary mapping or FIVEAXIS extension. Replay rejects rotary words/extension commands in this mode.

Generated research motion is not a complete printer-specific heat/home/startup macro package. Model any required movements and configure the actual printer procedures. Unknown macros, firmware acceleration blending, backlash, compliance, and physical extrusion require separate qualification.

[Three-axis workflow](Three-Axis-Non-Planar) · [CLI replay](CLI-and-Benchmarks) · [Evidence boundaries](Validation-and-Troubleshooting)

