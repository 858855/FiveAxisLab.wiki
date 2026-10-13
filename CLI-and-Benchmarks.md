## Run the shared core

The portable folder contains `fiveaxis_cli.exe`. The source build writes it to `build/bin`; when running there, add `sdk/ucrt64/bin` to PATH for runtime DLLs.

```powershell
$env:PATH = "$PWD/sdk/ucrt64/bin;$env:PATH"
./build/bin/fiveaxis_cli.exe --help
```

For commands below, run in the extracted portable folder, or substitute `./build/bin/fiveaxis_cli.exe` from a source checkout.

## Reference checking and replay

```powershell
./fiveaxis_cli.exe --demo reference.5axis --report report.json --gcode reference.gcode --replay
./fiveaxis_cli.exe --validate examples/reference-bed.5axis --report report.json --gcode duet.gcode --replay
./fiveaxis_cli.exe --validate examples/reference-bed.5axis --klipper --replay --gcode klipper.gcode
./fiveaxis_cli.exe --fixtures fixtures
```

`--demo` creates the synthetic reference. `--fixtures` writes generated STEP fixtures. `--validate` opens an existing project for checking. `--repair` adds bounded avoidance. Reports describe the actual result, including blocked export.

## Generate and inspect

```powershell
./fiveaxis_cli.exe --slice part.stl --dummy-toolhead --orca-process process.json --supports reduced --output preview.5axis --plan-only
./fiveaxis_cli.exe --slice part.stl --toolhead toolhead.step --output sliced.5axis --report report.json
./fiveaxis_cli.exe --slice part.step --profile-guide profile.json --dummy-toolhead --output profile.5axis --plan-only
./fiveaxis_cli.exe --slice part.stl --three-axis --dummy-toolhead --output xyz.5axis --plan-only
./fiveaxis_cli.exe --slice part.stl --xyz-planar --dummy-toolhead --output planar.5axis --plan-only
```

CLI STEP import initially assumes zero CAD TCP; calibrate the assembly in the desktop profile before treating it as physical-machine geometry.

| Option | Meaning |
|---|---|
| `--supports normal\|reduced\|none` | Support generation mode |
| `--maximum-bridge mm` | Geometric deposition bridge heuristic |
| `--fem FILE --stress-array NAME` | Select a VTU field |
| `--stock-klipper` | Disable the optional five-axis flow extension |
| `--head` | Select tilting-head layout |
| `--head-motion` | Generate compensated head-motion fixture |
| `--profile FILE` | **Save** the machine profile; this is not a load option |
| `--marlin` | Generic/Marlin XYZ output |
| `--plan-only` | Save pending/unresolved motion for preview; block export |

`--three-axis` and `--xyz-planar` are mutually exclusive; so are `--marlin` and `--klipper`. XYZ modes reject rotary-head and profile-guide options.

## Demonstrations

```powershell
./fiveaxis_cli.exe --axis-demo bed --output axes-bed.5axis
./fiveaxis_cli.exe --axis-demo head --output axes-head.5axis
./fiveaxis_cli.exe --spiral-demo head --output spiral-head.5axis
./fiveaxis_cli.exe --nonplanar-demo --output nonplanar-xyz.5axis
```

These demonstration commands return 0 when generation/saving succeeds. Axis demos are non-printing; spiral/XYZ demos still require full checking. They do not authorize export.

## Exit codes and benchmarks

Normal checking returns 0 for passing configured checks, 2 for blocked collision/unresolved/deposition results, and 1 for input/operation failure. `--plan-only` saves pending motion and returns 2. Read the report; the demonstration exception above matters.

From the source root:

```powershell
python tools/benchmark.py
python tools/benchmark.py --case reference-bed
```

The runner uses a 180-second per-case limit and records explicit timeout results under `examples/reports`. A timeout is unqualified geometry.

For native Klipper host batches in a prepared WSL/Linux environment:

```bash
bash tools/build_klipper.sh
bash tools/test_klipper.sh
```

Use the pinned Klipper source/requirements and the documented Linux toolchain. Native batches provide virtual-MCU evidence, separately from semantic replay and physical printing.

