## License and attribution

FiveAxisLab is **AGPL-3.0-or-later**. Read the [full LICENSE](https://github.com/858855/FiveAxisLab/blob/main/LICENSE) and [third-party inventory](https://github.com/858855/FiveAxisLab/blob/main/THIRD_PARTY.md) for the actual terms and notices.

OrcaSlicer reuse is limited to rounded-bead cross-section, spacing, and width math in the pinned adapter. Original Flow sources and attribution are retained. The pinned Orca revision is `f0e9cdc470f3eba904a9a6cc2109e3793522b103`. Orca ancestry includes Bambu Studio, PrusaSlicer, and Slic3r; this application does not incorporate the full Orca engine.

Open CASCADE supplies STEP assembly/tessellation, FCL collision/distance, OMPL travel repair, Eigen linear algebra, VTK result reading, TetGen volume meshing, Qt the desktop, and libzip project archives. [dependencies.lock.json](https://github.com/858855/FiveAxisLab/blob/main/dependencies.lock.json) records SDK versions/checksums; [upstream.lock.json](https://github.com/858855/FiveAxisLab/blob/main/upstream.lock.json) pins vendor sources.

Portable packages include dependency notices and matching source archives. Modified vendor compatibility changes are reproduced by `tools/patch_vendor.py`. Keep attribution, licenses, and corresponding source when distributing modified packages, consistent with the applicable licenses.

Autodesk Fusion, OrcaSlicer, Duet, RepRapFirmware, and Klipper names identify compatibility targets; no affiliation or endorsement is claimed.

## Contribute a reproducible change

1. Start from the current source, read [architecture](Projects-and-Architecture), and keep planning/analysis independent of Widgets.
2. Describe the concrete failing input or desired workflow.
3. Include a small fixture, its units/calibration, expected result, and relevant test.
4. Run the appropriate core/native/flow checks using [build instructions](Installation-and-Quick-Start).
5. Record geometric, semantic, native firmware, and physical evidence separately.
6. Preserve blocked status for incomplete or failed validation; do not turn a timeout into success.
7. Submit a focused pull request with behavior and validation details.

Use [GitHub issues](https://github.com/858855/FiveAxisLab/issues) for reproducible bugs and requested features. Include version/revision, machine layout, relevant settings, minimal geometry/STEP/FEM assets you are authorized to share, and the report/log. Synthetic fixtures are useful; real vendor CAD/Fusion studies require known reference values for qualification.

## Maintain the wiki

GitHub stores the wiki in a separate repository:

```powershell
git clone https://github.com/858855/FiveAxisLab.wiki.git
Set-Location FiveAxisLab.wiki
# Edit Markdown pages; preserve internal links and the validation boundaries.
git add .
git commit -m "Update FiveAxisLab documentation"
git push
```

Publishing needs normal GitHub write authentication. The main source checkout and wiki have separate histories. Update the Home version/revision and example status when adding evidence; keep older reports clearly labeled as archived.

