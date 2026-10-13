## Play the planned trajectory

Select Preview and **Follow toolpath**. The viewport uses the actual interpolated carriage and rotary trajectory for the toolhead, bed, workpiece, deposited beads, and axis markers.

Use Play/Pause, speed control, movement stepping, horizontal timeline scrubbing, camera orbit/zoom, and nozzle-follow view. Backward scrubbing restores both the machine pose and deposited material prefix. Future unprinted geometry is a visual reference rather than a deposited obstacle.

![Toolpath preview](https://raw.githubusercontent.com/858855/FiveAxisLab/10e8423d87e1668f7c5d7dd667122e3a9b6b452b/examples/reports/toolpaths-preview.png)

**Toolpaths** supports Full job, Up to nozzle, Current layer, and Hidden. Toggle travel, deposited material, and individual roles. Two vertical sliders filter the layer range; the upper boundary seeks its last movement.

Outer walls are orange, inner walls yellow, infill red, solid fill purple, top surfaces cyan, supports violet, and travel blue. Completed paths are bright, future paths dimmed, and the current partial segment white. Collision/deposition events are highlighted.

Display filters, playback speed, and frame rate do not change geometric validation. Hiding the toolhead does not remove its collision geometry.

## Tilt and roll

The **Axis behavior** inspector offers:

| Mode | Behavior | Validation meaning |
|---|---|---|
| Follow toolpath | Recorded planned or replayed joint motion | Uses the selected trajectory/report |
| Manual tilt / roll | Enter angles or drag either slider; XYZ compensates to hold the TCP in the workpiece frame | Pose inspection only; export disabled |
| Animated tilt / roll | Sweep both joints within profile bounds | Pose illustration; export disabled |

The Rotary axes toggle shows red A and blue B/C rings, stems, pointers, and labels at calibrated pivots. Bed uses A/C; head uses A/B. Standard XYZ disables rotary controls.

Manual/animated modes pause deposition and preserve the original trajectory, settings, fingerprint, and prefix. Unreachable Cartesian poses retain the last reachable pose and show a message. Scrubbing returns to Follow toolpath and restores recorded motion. Saving the project retains its planned path; saving a preview retains the inspected pose.

**Simulation → Open rotary-bed / tilting-head axis demonstration** loads a synthetic non-printing sweep. These files contain travel with zero extrusion and blocked export. For the spiral's actual printing orientation, use [profile-normal slicing](Five-Axis-Profile-Slicing).

## Collision timeline and replay

Validation runs independently in a background worker. Use red timeline events, contact markers, minimum clearance, and **Jump to next collision** to inspect a report. The HUD includes joint positions, elapsed time, flow, and clearance when available.

**Planned motion** displays generation and repairs. **Exported G-code replay** parses the chosen controller's output and reconstructs the trajectory, then checks geometry again. It verifies the supported command semantics; it does not prove actual firmware blending, homing, macros, or hardware behavior.

The movement pane shows rounded controller coordinates, relative E, feed metric, and requested process speed. Manual/animated poses are explicitly unvalidated and suppress stale contact markers.

[Controller details](Controllers-and-Export) · [Validation boundaries](Validation-and-Troubleshooting)

