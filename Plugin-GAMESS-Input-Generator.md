# Plugin: GAMESS Input Generator

> **Retired.** This plugin is no longer listed in the Plugin Installer. Use [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) instead; for an existing installation, the Plugin Installer shows it as the migration target. The page below is kept for reference.

**GAMESS Input Generator** creates formatted input files (`.inp`) for the [GAMESS (US)](https://www.msg.chem.iastate.edu/gamess/) quantum chemistry package from 3D molecular structures in MoleditPy, supporting standard run types, SCF wavefunctions, DFT functionals, and Pople/Dunning basis sets.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Gamess_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugins ▸ GAMESS Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Run types and SCF controls

- **Run types (`RUNTYP` in `$CONTRL`)**:
  - `ENERGY`: Single point SCF / DFT energy.
  - `OPTIMIZE`: Equilibrium geometry optimization.
  - `HESSIAN`: Vibrational frequency analysis and thermodynamic properties.
  - `GRADIENT`: Nuclear energy gradient computation.
  - `SADPOINT`: Transition state saddle-point search.
- **Wavefunction types (`SCFTYP` in `$CONTRL`)**:
  - `RHF`: Restricted Hartree-Fock for closed-shell molecules.
  - `UHF`: Unrestricted Hartree-Fock for open-shell systems.
  - `ROHF`: Restricted Open-shell Hartree-Fock.
  - `GVB`: Generalized Valence Bond.
  - `MCSCF`: Multi-Configuration Self-Consistent Field.
- **DFT functionals (`DFTTYP` in `$DFT`)**: B3LYP, PBE, PBE0, BLYP, CAM-B3LYP, M06-2X, and standard pure and hybrid functionals.

-----

## 2. Basis sets ($BASIS)

Supports standard GAMESS internal basis sets:
- **Pople split-valence sets**: `N31` (e.g. 6-31G, 6-31G(d), 6-31+G(d,p)) and `N21` (e.g. 3-21G).
- **Slater & Minimal sets**: `STO` (STO-3G), `MINI`, `MIDI`.
- **Triple-zeta sets**: `TZV` (Triple-Zeta Valence).
- **Polarization and diffuse functions**: Readily configured diffuse (`NDFUNC`) and polarization (`NPFUNC`) exponents.

-----

## 3. Coordinate group ($DATA) and presets

- **Coordinate formatting**: Writes standard C1 symmetry `$DATA` blocks with atomic symbols, nuclear charges, and Cartesian coordinates in Angstroms (`COORD=CART`).
- **User presets**: Save preferred run types, functionals, and basis set combinations as persistent named presets.
- **Live input preview**: Dynamically updates the complete formatted GAMESS input deck in real time before writing to disk.

-----

## Usage notes

Use RHF for singlets and UHF or ROHF for open shells. GVB/MCSCF require additional wavefunction blocks. Export checks basis/NGAUSS combinations and polarization counts.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: MOPAC Input Generator](./Plugin-MOPAC-Input-Generator) — semi-empirical input generator
- [Plugin: NWChem Input Generator](./Plugin-NWChem-Input-Generator) — NWChem input generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit GAMESS calculations to HPC clusters

-----

*This page documents **GAMESS Input Generator v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
