## Built-in linear static analysis

Select fixed and loaded faces, open **Loads, fixtures and material**, configure fixtures/forces and material properties, then solve tetrahedral linear static FEA.

Length is mm, force N, and stress/elastic modulus MPa. The solver supports dense isotropic/oriented material behavior. It has an analytic constant-strain tetra compression reference and singular-fixture rejection tests.

This model does not resolve sparse printed infill, nonlinear plasticity, fracture, thermal deformation, sagging, or adhesion. Structural comparison against a planar reference is an anisotropic dense-material surrogate, not a guarantee of printed strength.

## Import Autodesk Fusion results

Choose **Import FEM · Autodesk Fusion** and use exported VTU result data. [Autodesk's result-export instructions](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/How-to-export-Fusion-360-simulation-results.html) describe the Fusion export workflow. Exporting a scalar plot alone does not provide all directional tensor components.

The importer accepts VTK XML unstructured tetrahedral grids with 4-node linear or 10-node quadratic cells, including binary/compressed data. Choose point or cell association.

| Input | Directional optimization |
|---|---|
| Symmetric 9-component stress tensor | Available after mapping/validation |
| 6-component tensor in XX, YY, ZZ, XY, YZ, ZX order | Available after mapping/validation |
| Six named component arrays in one file | Available after explicit mapping |
| Six scalar component files | Available after correspondence checks |
| Scalar-only result, such as von Mises stress | Visualization only |

## Import procedure

1. Export the intended result step and identify its mesh, association, stress units, and length units.
2. Select the tensor array or map XX, YY, ZZ, XY, YZ, and ZX sources explicitly.
3. For separate files, confirm identical mesh ordering and complete point/cell result coverage.
4. Enter the length-to-mm and stress-to-MPa multipliers.
5. Supply study/result-step labels and rigid coordinate alignment.
6. Inspect the field over the placed part and compare known points with Fusion.
7. Enable directional slicing only after the complete tensor is accepted.

Embedded step mismatches, incomplete tuples, incompatible meshes, or invalid mapping reject directional import. If the export lacks step metadata, the label requires user confirmation rather than automatic provenance inference.

Source part placement is retained so FEM and geometry can share alignment. A rotated field requires both geometric placement and tensor transformation; changing units alone is insufficient.

## Stress-guided slicing

Qualified tensor fields provide principal stress directions for a stress-weighted scalar-field solve and tangent infill. Build progression, tilt, reach, deposition, and collision constraints take precedence over structural objectives. Lowest-stress seams fall back to aligned placement when no tensor exists.

The curved solver uses bounded tetrahedral diffusion and connected isosurface charts. It does not globally optimize arbitrary topology. [Profile-normal slicing](Five-Axis-Profile-Slicing) and [XYZ conformity](Three-Axis-Non-Planar) can operate without FEM.

## Evidence

Tests cover synthetic tensors, six-component mapping, rotated units, mesh correspondence, result-step rejection, scalar-only gating, and quadratic tetra mapping. A real Fusion static study with exported metadata and known reference values has not yet been supplied and qualified.

[Stress/import implementation](https://github.com/858855/FiveAxisLab/blob/main/src/core/stress.cpp) · [Validation](Validation-and-Troubleshooting)

