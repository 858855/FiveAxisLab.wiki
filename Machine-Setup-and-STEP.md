# Printer settings and machine setup

## STEP solid rejected as an open mesh

The error **Volume slicing requires a closed manifold mesh; repair boundary edges first** could be caused by duplicate vertices along imported CAD face seams, even when the STEP body was a closed solid. The **0.4.3 source revision** stitches coincident seams in both collision/part and rendering meshes at 0.0000001 mm numerical precision. Earlier saved STEP projects receive the same normalization during volume meshing; their saved source geometry and painting IDs are preserved. Run **Slice + validate** again after updating.

This does not fill missing faces or close gaps at the STEP tessellation tolerance. If boundary or non-manifold edges remain after stitching, repair the source CAD solid or mesh; the error now lists both edge counts. Changing linear deflection is not a hole-repair operation.

Closed boxes, cylinders and curved pipe segments, nested/repeated assemblies, inch units, cached imports and legacy project round trips passed regression tests. Direct STEP meshes were sliced in XYZ, rotary-bed and tilting-head modes. Missing faces and real narrow gaps remained blocked. [Fix and validation evidence](https://github.com/858855/FiveAxisLab/blob/49da1b5bb788a7e3ad91bb60b5a72da9a6d41bf3/docs/RELEASE_0_4_3.md).


Open **Machine setup** from the top bar or Machine menu. The editor follows the supplied Orca printer-settings layout: a profile name, save/load buttons, search, an Advanced switch, and underlined tabs. English labels and the existing machine configuration are used; the Bambu example values and proprietary scripts in the screenshots are not installed as printer defaults.

Basic view shows **Basic information**, **Motion capability** and **Extruder**. Advanced adds **Machine G-code**, **Notes**, **Axes / STEP** and **Collision**, and reveals additional fields in the basic tabs. Settings and source assets travel with projects and `.5machine` profiles. Cancel discards the entire edit, including changes in nested bed, tool and calibration dialogs. Saving a legacy single-part setup migrates it into the existing one-object, one-material, one-tool plate model and requires fresh slicing and validation.

## Printable space

**Printable area → Set…** opens a bed editor with rectangular, circular and custom polygon shapes, dimensions, origin, a metric preview, texture import/removal and STEP/STL/OBJ bed geometry. The origin values specify the distance from the lower-left bed bounds to machine XY zero. A circular bed has one diameter; its X/Y dimensions stay equal. Custom polygons use `XxY, XxY, XxY` coordinates in millimetres, for example `0x0, 256x0, 256x256, 0x256`. Self-intersections and degenerate outlines are rejected.

Textures are embedded in the project and displayed on the plate in Prepare and Simulation. They are visual assets. Bed meshes are collision geometry; imported models must use calibrated plate coordinates. A generated bed replaces the existing named Bed fixture; other fixtures remain in the scene.

Enable **Enforce printable area** to constrain deposition to the outline and printable height. **Excluded bed area** accepts polygons in the same coordinate format, separated by semicolons. Interval checks include bead footprint and rotary motion and can detect a thin exclusion between movement endpoints. An interval that cannot be certified remains blocked. Printable height also sets the Z travel maximum. Preferred X/Y placement is normalized from 0 to 1 and affects newly imported objects; existing placements are preserved.

## Motion and extrusion

XYZ/E speed and acceleration limits affect planned durations. Extrusion and retraction acceleration limits constrain their corresponding moves. Rotary speed, acceleration, limits and pivots remain separate in **Axes / STEP**. Firmware configuration templates contain the saved limits: Duet M203/M566 values use mm/min; Marlin speed and classic jerk values use mm/s. Classic jerk is kept as a firmware setting and is not mapped to Klipper square-corner velocity.

Select the physical tool in **Extruder**. Each tool stores its extruder type, nozzle volume and retract settings. Nozzle diameter and local bead height/width limits refer to its installed nozzle. Diameter edits fill both minima at half the diameter and both maxima at twice the diameter when auto-fill is enabled. Limits remain editable; disabling auto-fill preserves overrides on later diameter edits. Imported CAD is not resized. Diameter or TCP changes require installation calibration.

TCP offsets are applied in the canonical carriage model, rather than duplicated in firmware tool offsets. **Tools, materials and change recipes…** opens the existing plate editor with per-tool assemblies, routes, installed-nozzle profiles, docks, material assignments and recipes.

Enable **planned retraction** to insert explicit E retraction, optional wipe, Z-hop, lifted travel, descent and recovery. Wipe distance and the percentage retracted before wiping are honored. Z-hop bounds are expressed in carriage Z. Hops follow machine Z in all layouts and receive the same complete-assembly collision checks as other travel. Retraction/recovery does not add deposited material or filament usage. Filament loading/unloading times and hotend/extruder change overheads contribute to corresponding scheduled events.

**Firmware retraction** remains unavailable: this release emits the explicit modeled E and hop sequence. It does not assume an unknown G10/G11 implementation or firmware-side Z-hop. Nozzle volume, air-filtration accessory and the traditional radius/rod/lid clearance dimensions are saved profile reference information. They do not replace the calibrated STEP or dimensioned dummy collision model, drive an unconfigured accessory, or automatically infer purge volume.

## Machine G-code

Separate editors store start, end, between-object, layer-change, timelapse, filament-change, pause and custom-template text. Scheduled hooks accept absolute `G0/G1` carriage travel with an optional positive `F` in mm/min, `G4 P…` milliseconds or `G4 S…` seconds, `M400` synchronization, and comments. The applicable rotary words are A/C for a bed or A/B for a head; XYZ mode rejects rotary commands.

Start, layer, object and filament hooks return to their recorded resume pose. End hooks may leave the machine at their final configured pose. These movements become trajectory samples and are collision checked, timed, simulated and exported through the controller adapter. Timelapse hooks run only when enabled. Pause and custom text are saved templates, not automatically scheduled actions.

Homing, heating/feeder macros, E words, expressions, Bambu proprietary commands and unsupported G-code are rejected during generation with the hook and line identified. Use the existing explicit tool/filament recipes for modeled state changes. No arbitrary hidden macro movement is silently certified. Relative E emits M83; absolute E emits M82/G92 E0 and accumulated E, with replay checking the same extrusion deltas.

## STEP and collision additions

**Axes / STEP** selects each physical assembly, imports STEP, switches its dummy option and opens the component/TCP/link/contact calibration preview. Calibration uses that tool's installed assembly, including a separately mounted nozzle. Rotary pivots, machine travel bounds and controller configuration share the same machine transforms as simulation.

**Collision** sets clearance, chord accuracy, angular subdivision accuracy and workpiece-versus-machine-body checks. Parked tools, docks, completed objects, supports, purge structures and accumulated material retain the existing collision rules. Changing any planning input invalidates motion certificates. Machine setup saves trigger a fresh slice when a trajectory already exists.

Geometric validation and controller replay remain distinct from native firmware and physical printer qualification.


![Native printer settings](https://raw.githubusercontent.com/858855/FiveAxisLab/649414d948025eb68aabd19d76b96476f7b7d8ee/examples/reports/machine-advanced.png)

## Assembly reference

## Select the machine layout

| Layout | Rotary behavior | Typical use |
|---|---|---|
| Tilting and rotating bed | A rotates about calibrated X; C rotates about the A stage's local Z | Five-axis workpiece motion |
| Tilting toolhead | A rotates about calibrated X; B rotates about the A stage's local Y | Five-axis nozzle motion |
| Standard XYZ · 3-axis | No rotary motion; nozzle stays upright at +Z | Planar or conformal printing on a normal printer |

All layouts enforce configured carriage limits. Rotary layouts also enforce joint and process orientation limits. Enter the real travel bounds, calibrated pivots, mounting offsets, and controller configuration. The bundled machine is a research fixture.

## Import the complete STEP assembly

Open **Machine setup → Axes / STEP** and import `.step` or `.stp`.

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

