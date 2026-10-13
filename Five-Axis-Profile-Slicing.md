## Keep the nozzle perpendicular to the profile

Enable **Strength → Nozzle perpendicular to profile**. The slicer generates successive section planes along an explicit centerline. The nozzle axis follows each section's normal, the local growth direction of the swept profile. This mode needs no FEM and takes precedence over the stress-derived scalar field.

Open **Simulation → Open spiral five-axis test · rotary bed / tilting head**, then Play in Preview. A purple outline marks the active section and a green line shows the nozzle axis. The HUD reports nozzle-normal error during extrusion.

![Rotary-bed spiral preview](https://raw.githubusercontent.com/858855/FiveAxisLab/10e8423d87e1668f7c5d7dd667122e3a9b6b452b/examples/reports/spiral-bed-preview.png)

Bed A/C or head A/B and compensated XYZ come from the calibrated inverse kinematics. During extrusion within a section, both rotary positions remain fixed and the TCP stays in its plane. Travel changes orientation between sections without extrusion.

Generation, collision checking, and export enforce the profile constraint. Avoidance may choose an alternative inverse-kinematic solution, but it cannot rotate extrusion away from the required normal. Reach, tilt limits, support/deposition checks, and collision clearance still apply.

## Guide format

For your part, choose **Process → Import profile centerline guide JSON**, then slice again.

```json
{
  "units": "mm",
  "stations": [
    {"center": [0, 0, 0], "normal": [0, 0, 1]},
    {"center": [1, 0, 10], "normal": [0.2, 0, 0.98]},
    {"center": [4, 0, 20], "normal": [0.3, 0, 0.95]}
  ]
}
```

Centers and normals refer to the source model, before saved part placement. Import normalizes normals and applies the same placement as geometry. Zero normals, duplicate or reversed stations, non-numeric values, and unsupported units are rejected. Stations must progress along their normals within the permitted tilt.

Layer spacing follows the piecewise centerline arc with interpolated normals. Endpoints determine the sliced span. Guide detail and source tessellation control the approximation of a CAD sweep.

Automatic centerline extraction is not implemented. Branches need separate guides/decomposition; overlapping or sparse sections require additional checking. The included [S-curve guide](https://github.com/858855/FiveAxisLab/blob/main/examples/geometry/s-curve.profile.json) and [process preset](https://github.com/858855/FiveAxisLab/blob/main/examples/process/profile-s-curve.json) show a longer example. Its preset disables planar elephant-foot correction and brim because those operations split the inclined first section.

## CLI

```powershell
./fiveaxis_cli.exe --spiral-demo head --output spiral-head.5axis
./fiveaxis_cli.exe --spiral-demo bed --output spiral-bed.5axis
./fiveaxis_cli.exe --slice part.step --profile-guide profile.json --dummy-toolhead --output preview.5axis --plan-only
```

Demo exit 0 means generation and saving succeeded. It does not mean collision checking or export approval succeeded.

## Current qualification

The spiral bed/head examples contain 13,562 / 13,192 movements across 170 layers. Synthetic extrusion alignment errors are below 3e-13 degrees, and section-plane error below 1.3e-7 mm. Both retain four deposition violations and pending collision validation. Export is blocked.

The regenerated S-curve has 55,287 movements, 268 sections, approximately 97.65% sampled coverage, and 906 deposition violations. It is an orientation preview, not a qualified print. See [validation](Validation-and-Troubleshooting) before using these paths.

