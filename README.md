# OrcaSlicer retraction check

Does an imported 3MF keep its own travel setting, or does the slicer's setting win? These two four-hole coupons make that visible in the sliced G-code. The Bambu Lab A1 mini and Prusa MK3S fixtures each include their printer, material and process presets.

## Results

| Windows x64 release | Printer | Project setting on | Project setting off | Project on, CLI forces off |
| --- | --- | ---: | ---: | ---: |
| 2.5.2 and 2.5.3 | Bambu Lab A1 mini | 373 | 560 | 560 |
| 2.5.2 and 2.5.3 | Prusa MK3S | 567 | 706 | 706 |

Counts cover negative extrusion moves from the first layer to the end of the last object. In every forced-off slice the entire sequence of object motion commands matched the project-off control byte for byte. The two JSON files record the SHA-256 digests, command counts and effective settings for all 24 slices. [2.5.2 measurements](results-2.5.2.json) · [2.5.3 measurements](results-2.5.3.json)

## Reproduce

Use Python 3.10 or newer and an OrcaSlicer executable. The script creates fresh temporary data directories, slices both imported projects and checks the output embedded in each sliced 3MF.

```powershell
python verify.py 'C:\OrcaSlicer\orca-slicer.exe' --json measurements.json
```

To override the setting for a single CLI slice, pass `--reduce-infill-retraction=0`.

```powershell
& 'C:\OrcaSlicer\orca-slicer.exe' --reduce-infill-retraction=0 --slice 1 --export-3mf result.3mf project.3mf
```

`--check-install-preference` adds a sixth slice per printer. It writes `print_config_overrides` in the temporary data directory, launches a new slicer process and checks whether that preference beats the imported project. Both tested releases kept the project's value. The extra check returns exit code 1 on those releases. All slices run locally. [Proposed installation setting](https://github.com/OrcaSlicer/OrcaSlicer/pull/18027)

The 40 × 40 × 4 mm mesh was generated for this test. The embedded presets come from OrcaSlicer 2.5.3. The Prusa preset's single empty post-processing entry was normalized to an empty list so the release CLI would accept the imported project. The upstream license is included alongside the fixtures. [Bambu presets](https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.3/resources/profiles/BBL) · [Prusa presets](https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.3/resources/profiles/Prusa) · [Download test package](downloads/OrcaSlicer-17866.zip)
