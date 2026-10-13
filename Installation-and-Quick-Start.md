**0.4.1:** installed nozzle changes can auto-fill editable bead height/width limits. See [the plate controls](Plate-Jobs-and-Materials#automatic-bead-limits-041).

## Version 0.4 plate workflow

Open **Plate / tools** to configure multiple objects, material assignments, per-tool CAD/dummies, installed nozzles, change recipes, purge structures and complete-object order. Start with `examples/plate/sequential.5axis`, `shared-nozzle.5axis` or `two-tools.5axis`. These synthetic fixtures pass whole-job geometry and semantic replay, with native printer qualification still pending. [Plate jobs](Plate-Jobs-and-Materials) · [Tool changes](Tool-Changes-and-Sequential-Printing) · [Compute](Compute-and-GPU) · [Release evidence](Release-0.4.0).

## Windows source build

The verified build is Windows x64 using the workspace-local MSYS2 UCRT64 SDK. Install Git and Python 3.14, provide internet access for the initial dependency fetch, and allow roughly 5 GB for the SDK and caches.

Run from PowerShell:

```powershell
git clone https://github.com/858855/FiveAxisLab.git
Set-Location FiveAxisLab
python tools/bootstrap.py
python tools/fetch_sources.py
./tools/build.ps1 -Test
python -m unittest discover -s tests -p 'test_klipper*.py'
python tools/package.py
```

Bootstrap uses checksum-locked official packages without modifying a system SDK. The build script applies the recorded Eigen/MinGW compatibility edits and builds with CMake/Ninja. Inspect `configure.log` and `build.log` if it fails.

Packaging produces `dist/FiveAxisLab-0.4.1-win64.zip` and the matching source archive. Extract the portable ZIP, then run `FiveAxisLab.exe`. The portable folder includes `fiveaxis_cli.exe`, runtime DLLs, Qt plugins, examples, controller integration, and notices. Python and the SDK are unnecessary for the packaged runtime. Keep the extracted folder intact.

Check [GitHub Releases](https://github.com/858855/FiveAxisLab/releases) for the packaged research build. The GitHub automatic source ZIP needs the build steps above; the attached source package also includes the pinned dependency sources.

For a development run, the SDK's `bin` directory must be on PATH so the built executables can find their DLLs. The portable package resolves its bundled runtime instead.

## First preview

1. Open the desktop app. The initial machine and trajectory are synthetic.
2. Open `examples/reference-bed.5axis` for a checked reference, or use the Simulation menu to open a spiral or three-axis non-planar test.
3. Select Preview, enable toolpath lines and deposited material, then press Play.
4. Scrub backward and step through movements. The deposited prefix restores with the timeline.
5. Read the report status before attempting export.

The spiral and XYZ demonstrations are useful for inspecting motion; their saved large-job examples remain blocked. [Simulation controls](Simulation-and-Axis-Preview) explain the difference between recorded motion and manual axis poses.

## Slice your own part

Import STL, OBJ, 3MF, or STEP. Choose and calibrate the machine layout, complete toolhead geometry, bed, fixtures, and travel limits. XYZ imports are centered within the configured XY travel limits and placed at Z=0; rotary imports use centered XY placement. Confirm placement visually.

Choose process settings and the appropriate planar, conformal XYZ, profile-normal, or stress-guided workflow. Run **Slice + validate**, inspect deposition and collision events, attempt bounded avoidance where appropriate, then run controller replay before exporting.

Follow [machine setup](Machine-Setup-and-STEP) and [controllers/export](Controllers-and-Export) for the required configuration.

## Other platforms

Source is maintained across platforms, but only the Windows build has local qualification. A non-Windows developer needs equivalent Qt 6, Open CASCADE, Eigen, VTK, Boost, TetGen, and libzip development dependencies, the pinned vendor sources, and CMake/Ninja. Apply `tools/patch_vendor.py` before configuring. MSVC, Linux desktop, macOS, signing, and installer workflows are not qualified releases.

