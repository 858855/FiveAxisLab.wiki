## Select the machine layout

| Layout | Rotary behavior | Typical use |
|---|---|---|
| Tilting and rotating bed | A rotates about calibrated X; C rotates about the A stage's local Z | Five-axis workpiece motion |
| Tilting toolhead | A rotates about calibrated X; B rotates about the A stage's local Y | Five-axis nozzle motion |
| Standard XYZ · 3-axis | No rotary motion; nozzle stays upright at +Z | Planar or conformal printing on a normal printer |

All layouts enforce configured carriage limits. Rotary layouts also enforce joint and process orientation limits. Enter the real travel bounds, calibrated pivots, mounting offsets, and controller configuration. The bundled machine is a research fixture.

## Import the complete STEP assembly

Open **Machine setup / toolhead STEP** and import `.step` or `.stp`.

1. Inspect units, component names, and repeated/nested instances. The importer normalizes length to millimetres and retains assembly identity and placement.
2. Select exactly one nozzle component. Pick or enter its CAD tip and nozzle axis.
3. Set the mounting frame and calibrated offsets.
4. Assign physical components to carriage, first rotary stage, or final nozzle assembly, as appropriate.
5. Enter the rotary pivots for the actual mechanism.
6. Define the limited nozzle deposition-contact region.
7. Inspect several poses in Preview and save through **File → Save machine profile**.

The CAD nozzle axis points from the tip into the toolhead. Setup aligns its zero-pose direction to +Z. Controller output compensates the mounted tip; [controller configuration](Controllers-and-Export) explains why additional firmware TCP compensation would change the intended motion.

Every imported physical component participates in collision checking by default. Mark a component visual-only explicitly when it should be excluded. Include the heater block, heat break, fans, shrouds, cables represented by rigid geometry, and modeled machine bodies.

## Meshing and clearance

STEP import exposes linear deflection in mm, angular deflection in radians, component splitting, and facet preview. Rendering and collision meshes are separate. Collision tessellation defaults to **0.02 mm** linear deflection; rendering uses a coarser mesh. Source hashes, meshing settings, and importer version identify cached geometry. Approximation uncertainty reduces the reported usable clearance.

![STEP import parameters](https://raw.githubusercontent.com/858855/FiveAxisLab/10e8423d87e1668f7c5d7dd667122e3a9b6b452b/examples/reports/step-import-parameters.png)

## Bed, fixtures, and assembly interfaces

Add primitive fixtures or import additional STEP bodies. Choose fixed machine-world or workpiece/rotary-bed attachment. Keep them in the same calibrated coordinate system as the printer. Bed body names currently include `Bed` for the limited first-layer contact rule.

For an intended interface between articulated components, enter:

```text
first component id | second component id | CAD center x,y,z | box size x,y,z
```

The box is in the first component's CAD frame and exempts only that bounded interface against the named partner. Other pairs and containment outside the box remain checked. Empty interface settings preserve designed rigid overlaps on the same link.

## Dummy toolhead

**Generate with dummy toolhead** selects a synthetic nozzle, heat break, heater block, and fan shroud. All four bodies are collision-active. The imported assembly and source STEP remain in the project and return when the option is cleared.

Dummy results cover the synthetic geometry, so use the full calibrated STEP model for conclusions about a real printer. Switching geometry, attachments, offsets, or tolerances invalidates the collision report.

