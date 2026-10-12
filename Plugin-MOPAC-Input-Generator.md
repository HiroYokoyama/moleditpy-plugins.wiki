# Plugin: MOPAC Input Generator

**MOPAC Input Generator** prepares input files (`.mop` / `.dat`) for [MOPAC](http://openmopac.net/) semi-empirical calculations from 3D molecular structures in MoleditPy, featuring task templates, keyword management, and live input preview.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Mopac_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugins ▸ MOPAC Input Generator...` |
| Extra dependencies | None (uses RDKit, PyQt6 from the MoleditPy environment) |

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
- **Preset management**: Save frequently used combinations of methods, keywords, and title blocks as named user presets, or delete outdated presets.
- **Live preview**: Real-time syntax-highlighted preview of the complete three-line header and Cartesian coordinates block before saving to disk.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: GAMESS Input Generator](./Plugin-GAMESS-Input-Generator) — GAMESS input generation
- [Plugin: PySCF Input Generator](./Plugin-PySCF-Input-Generator) — PySCF script generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit MOPAC calculations to local queues or HPC clusters

-----

## Current behavior and data handling

The thermochemistry template writes `PM7 FORCE THERMO`. Charge and spin controls supply the state keywords without conflicting duplicates in free-text keywords. Conflicting UHF/RHF/C.I. choices are rejected; high-spin RHF needs explicitly configured C.I./open-shell input.

-----

*This page documents **MOPAC Input Generator v2026.10.12**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
