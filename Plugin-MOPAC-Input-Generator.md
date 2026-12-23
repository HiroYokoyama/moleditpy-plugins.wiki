# Plugin: MOPAC Input Generator

**MOPAC Input Generator** prepares input files (`.mop` / `.dat`) for [MOPAC](http://openmopac.net/) semi-empirical calculations from 3D molecular structures in MoleditPy, featuring task templates, keyword management, and live input preview.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Mopac_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugins ▸ MOPAC Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Features and templates

- **Semi-empirical Hamiltonians**: Select from standard semi-empirical methods, including PM7, PM6-D3H4, PM6, PM3, AM1, RM1, and MNDO.
- **Task templates**:
  - **Single Point Energy**: `1SCF` single-point calculation.
  - **Geometry Optimization**: Standard BFGS or EF eigenvector following optimization.
  - **Vibrational Frequency Analysis**: `FORCE` keyword calculation to compute IR spectra and thermodynamic properties.
  - **Transition State Search**: `TS` saddle-point optimization.
  - **Thermochemistry**: Calculate zero-point energy, enthalpy, and free energies.
- **Charge and spin multiplicity**: Automatically calculates total molecular charge and spin multiplicity from the current RDKit molecule, formatting corresponding `CHARGE=n` and `SINGLET`/`DOUBLET`/`TRIPLET`/`MS=n` keywords.

-----

## 2. Keyword controls and presets

- **Custom keywords**: Free-text line to append site-specific or advanced MOPAC keywords (e.g. `EPS=78.4` for COSMO solvent models, `PULAY`, `GEO-OK`).
- **Preset management**: Save frequently used combinations of methods, keywords, and title blocks as named user presets, or delete outdated presets. No preset is applied when the dialog opens; choose one from the list (2026.12.24).
- **Live preview**: Real-time syntax-highlighted preview of the complete three-line header and Cartesian coordinates block before saving to disk.

-----

## Usage notes

The thermochemistry template writes two jobs: a PM7 optimization, then `PM7 PRECISE OLDGEO FORCE THERMO` on its result (2026.12.24; before, MOPAC stopped for most drawn geometries). A preset saved with the old `PM7 FORCE THERMO` keeps it. Set charge and spin through their controls. UHF/RHF/C.I. keywords must be compatible; high-spin RHF requires explicit C.I./open-shell settings.

With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** appears beside Save. It saves the input file (asking for a name only when it has not been saved yet or the settings have changed since), hands it to Job Manager under the file's name, then closes the dialog. Without Job Manager the button is not shown.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) — GAMESS input generation
- [Plugin: PySCF Input Generator](./Plugin-PySCF-Input-Generator) — PySCF script generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit MOPAC calculations to local queues or HPC clusters

-----

*This page documents **MOPAC Input Generator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
