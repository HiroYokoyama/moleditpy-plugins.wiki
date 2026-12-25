# Plugin: GAMESS Input Generator

> **Retired.** This plugin is no longer listed in the Plugin Installer. Use [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) instead; for an existing installation, the Plugin Installer shows it as the migration target. The page below is kept for reference.

**GAMESS Input Generator** creates formatted input files (`.inp`) for the [GAMESS (US)](https://www.msg.chem.iastate.edu/gamess/) quantum chemistry package from 3D molecular structures in MoleditPy, with common run types, SCF types, DFT functionals and GAMESS built-in basis sets.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/_old/Gamess_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ GAMESS Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Run types and SCF controls

- **Run type (`RUNTYP`)**: `ENERGY`, `OPTIMIZE` (default), `HESSIAN`, `SADPOINT`, `GRADIENT`.
- **SCF type (`SCFTYP`)**: `RHF`, `UHF`, `ROHF`. Use `RHF` for singlets and `UHF` or `ROHF` for open shells. GVB and MCSCF are not offered, as they need more input blocks.
- **DFT functional (`DFTTYP`)**: none (Hartree-Fock), B3LYP, PBE0, PBE, BLYP, SVWN, M06, M06-2X.
- **NOSYM=1** (on by default), memory in `MWORDS`, charge and multiplicity.

-----

## 2. Basis sets ($BASIS)

- **GBASIS**: `N31` (default), `N21`, `STO`, `TZV`, `MINI`, `MIDI`. `NGAUSS` is set for `N31`, `N21` and `STO`.
- **Polarization functions**: `NDFUNC` (d functions, heavy atoms) and `NPFUNC` (p functions, hydrogen), 0 to 3 each.

-----

## 3. Coordinates, preview and presets

- `$DATA` is written under C1 symmetry with element symbols, nuclear charges and Cartesian coordinates in Ångström.
- The preview is editable, and **Save Input File...** writes its text (`.inp`). Changing a setting or pressing **Reset/Refresh Preview** rebuilds it.
- **User Presets** store combinations of settings under a name.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: MOPAC Input Generator](./Plugin-MOPAC-Input-Generator) — semi-empirical input generator
- [Plugin: NWChem Input Generator](./Plugin-NWChem-Input-Generator) — NWChem input generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit GAMESS calculations to HPC clusters

-----

*This page documents **GAMESS Input Generator v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
