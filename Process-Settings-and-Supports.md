## Orca-style workspace

Prepare shows the source part and metric grid. Preview shows the articulated machine, deposited material, paths, and collision timeline. The left sidebar includes machine/controller selection, dummy-toolhead choice, one filament, presets, search, Advanced controls, and Quality / Strength / Speed / Support / Other tabs.

The **0.30 mm / 0.6 mm nozzle / screenshot reference** preset reproduces implemented values from the supplied Orca screenshots. It is a research preset rather than an X1 Carbon calibration. Machine motion and flow limits cap requested speeds.

![Quality settings](https://raw.githubusercontent.com/858855/FiveAxisLab/10e8423d87e1668f7c5d7dd667122e3a9b6b452b/examples/reports/workspace-quality.png)

## Implemented controls

| Tab | Generation controls |
|---|---|
| Quality | Default/first heights; nozzle diameter; role widths; seams; path simplification; XY contour/hole offsets; elephant-foot correction; precise final field height; wall order; infill-first scheduling |
| Strength | Wall count and alternating wall; shell count/minimum thickness/density; rectilinear, monotonic, concentric surfaces; stress-aligned, rectilinear, grid infill; direction; curved/profile-normal/XYZ modes and limits |
| Speed | Default, first, fill, wall, top, support, travel speeds; small-wall cap; sampled overhang slowdown; Z hop |
| Support | Normal/Reduced/No supports; column pitch; reduction multiplier; angle filtering; bed-only routing; isolated-column removal; maximum bridge span |
| Other | Skirt loops/layers/distance; automatic, outer, inner, combined brim; width and object gap |

Zero role widths/speeds inherit defaults; zero first height inherits nominal height. Minimum shell thickness rounds up to whole nominal field layers. Invalid widths/heights block generation and export. Settings changes invalidate the report and require slicing again.

Filament name, density (g/cm³), and cost (EUR/kg) affect estimates and are separate from structural material properties. Time estimates exclude warmup, cooling pauses, and calibrated firmware overhead.

## Import an Orca preset

Choose **Import Orca process JSON** or use `--orca-process FILE`. Import a flattened preset: inheritance is not resolved automatically. Supported numeric strings, percentage densities, and single-value nozzle arrays are accepted. Unsupported keys produce diagnostics; unsupported patterns, seam modes, wall sequences, or number formats can reject the import.

[The supported key inventory](https://github.com/858855/FiveAxisLab/blob/main/docs/PROCESS_SETTINGS.md#orca-process-json) is the compatibility reference. Native Save writes the complete FiveAxisLab process, rather than an Orca inheritance tree.

## Reduce or eliminate supports

**Normal** clusters candidate support points into columns. Base spacing plus nominal support width determines pitch.

**Reduced** multiplies pitch, producing fewer columns and less support extrusion. Increase the reduction multiplier only while checking the resulting deposition report.

**No supports** generates zero support extrusion. Unsupported deposition still appears and blocks export when unresolved. Maximum bridge span controls a geometric heuristic; it does not establish material-specific bridge capability.

Synthetic T-overhang measurements show 19.04 mm³ support in Normal, 4.95 mm³ in Reduced, and zero with supports disabled. All three saved fixtures retain deposition violations under their conservative bridge setting. They demonstrate control effects, not successful printing.

## Unavailable pictured options

Disabled fields explain their status in tooltips. Unimplemented algorithms include scarf/wipe, ironing, Arachne/adaptive widths, gyroid, tree supports, rafts/interfaces, mixed-color layers, multi-material prime towers, automatic hole correction, G2/G3 fitting, and several specialized bridge and regional speed controls.

Full Orca engine integration remains outstanding. [Workspace inventory](https://github.com/858855/FiveAxisLab/blob/main/docs/WORKSPACE.md) gives the detailed boundary.

