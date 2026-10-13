## Normal printer, curved XYZ layers

Choose **Kinematics → Standard XYZ · 3-axis**. Under **Strength → Standard XYZ · non-planar**, enable **Conform layers to top surface**. XYZ follows curved layers while the nozzle stays upright at +Z. Both virtual rotary positions remain zero.

Choose **Generic / Marlin · XYZ**, Duet, or Klipper output. No rotary motors or rotary-aware Klipper extension are needed for this mode.

Open **Simulation → Open 3-axis non-planar test**, then Play in Preview. The HUD identifies Standard XYZ and the fixed nozzle. Rotary controls and markers are disabled. The movement pane displays XYZ/E.

![Fixed-nozzle conformal XYZ preview](https://raw.githubusercontent.com/858855/FiveAxisLab/10e8423d87e1668f7c5d7dd667122e3a9b6b452b/examples/reports/nonplanar-xyz-full-preview.png)

## Set the base and slope

**Planar base height** preserves flat bottom layers. Above the base, a scalar field progressively conforms layers toward the highest part surface at each XY position.

**Maximum surface slope** rejects deposition surfaces above the permitted slope. The nozzle cannot rotate to match them. Defaults are **2 mm** base and **20 degrees** maximum slope; these values are research settings, not a certificate of hardware clearance.

Disabling conformity produces planar XYZ paths. Tetrahedral cells intersecting the base remain fully planar, so a coarse mesh can extend the flat region. If those cells span the entire part, the result stays planar.

Surface normal and actual nozzle axis are stored separately. Local field spacing determines bead height and extrusion along the actual three-dimensional path. Beads, growing-material collision geometry, and deposition checking use that surface normal; the full toolhead stays upright.

## Configure the real printer

Set the actual XYZ travel minima/maxima in Machine setup and place the bed/fixtures in the same coordinates. New XYZ imports center within those XY bounds and start at Z=0. Reimport or reposition after changing travel limits. The bundled research fixture uses a centered XY origin.

Import the complete calibrated STEP toolhead or choose dummy geometry for synthetic exploration. Heater block, shroud, fixtures, and already deposited material remain collision-active. Slope alone cannot establish clearance.

Travel repair searches XYZ only. It cannot tilt the nozzle out of a collision. Normal, Reduced, and No supports modes retain the same deposition/export gates.

## CLI and output

```powershell
./fiveaxis_cli.exe --nonplanar-demo --output nonplanar-xyz.5axis
./fiveaxis_cli.exe --slice part.stl --three-axis --dummy-toolhead --output preview.5axis --plan-only
./fiveaxis_cli.exe --slice part.stl --xyz-planar --dummy-toolhead --output planar.5axis --plan-only
./fiveaxis_cli.exe --validate nonplanar-xyz.5axis --klipper --replay --report report.json
```

Native process JSON can set `nonPlanar3Axis`, `nonPlanarBase` (mm), and `nonPlanarSlope` (radians). Fixed-nozzle XYZ cannot combine with profile-normal five-axis generation.

Generic/Marlin output uses G21, G90, M83, G1 XYZ/E/F, and M400. Duet omits rotary mapping. XYZ Klipper uses stock Cartesian/extruder constraints with no MANUAL_STEPPER or FIVEAXIS extension commands. Replay rejects rotary commands in XYZ mode.

## Limits

The top-height-field method does not automatically qualify undercuts, cavities, branches, steep walls, coarse meshes, or thin regions. Adhesion, sagging, thermal behavior, and dimensions require physical evidence.

The supplied roof has 27,076 movements, 30 layers, zero rotary motion, up to 1.966 mm Z variation within a layer, and 14.259 degrees maximum sampled slope. It passes sampled deposition checks, but full collision validation was canceled before completion. The saved project remains unresolved and export blocked.

