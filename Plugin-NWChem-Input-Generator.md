# Plugin: NWChem Input Generator

**NWChem Input Generator** generates input files (`.nw`) for the high-performance computational chemistry software [NWChem](https://nwchemgit.github.io/) from 3D molecular structures in MoleditPy, supporting DFT, ab initio SCF, correlated methods, and heavy atom pseudopotential checks.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/NWChem_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugins ▸ NWChem Input Generator...` |
| Extra dependencies | None (uses RDKit, PyQt6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Modules and task directives

- **Computation modules**:
  - `dft`: Density Functional Theory (LDA, GGA, meta-GGA, hybrid functionals such as B3LYP, PBE96, PBE0, M06, CAM-B3LYP).
  - `scf`: Restricted (RHF), Unrestricted (UHF), or Restricted Open-shell (ROHF) Hartree-Fock.
  - `mp2`: Møller-Plesset perturbation theory.
  - `ccsd`: Coupled cluster methods.
  - `tce`: Tensor Contraction Engine for high-level correlated calculations.
- **Task directives**: `task <theory> energy`, `task <theory> optimize`, `task <theory> freq`, `task <theory> gradient`, or `task <theory> saddle`.

-----

## 2. Basis sets and heavy atom awareness

- **Standard basis sets**: 6-31G, 6-31G*, 6-311G**, cc-pVDZ, cc-pVTZ, def2-SVP, def2-TZVP, STO-3G.
- **Heavy element detection**: Automatically scans molecular composition for transition metals or heavy post-transition elements ($Z > 36$), notifying the user if Effective Core Potentials (ECPs) or relativistic pseudopotential basis sets (e.g. `lanl2dz` or `def2-ecp`) are required.

-----

## 3. Geometry block and memory options

- **`geometry ... end`**: Outputs C1 Cartesian coordinates in Angstroms (`units angstroms`), disabling automatic symmetry reorientation (`noautoz noautosym`) when exact coordinate preservation is desired.
- **`memory` directive**: Configurable total memory allocation across stack, heap, and global arrays.
- **User presets & preview**: Syntax-highlighted live preview pane and named preset management.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: GAMESS Input Generator](./Plugin-GAMESS-Input-Generator) — GAMESS input generator
- [Plugin: PySCF Input Generator](./Plugin-PySCF-Input-Generator) — PySCF script generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit NWChem calculations to clusters

-----

## Current behavior and data handling

DFT functional choices produce the corresponding NWChem XC keywords. Correlated methods obtain their spin reference from the SCF block. The `start` name must be a nonempty filename token without whitespace; export reports invalid choices before writing.

-----

*This page documents **NWChem Input Generator v2026.10.12**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
