# Plugin: NWChem Input Generator

**NWChem Input Generator** generates input files (`.nw`) for the high-performance computational chemistry software [NWChem](https://nwchemgit.github.io/) from 3D molecular structures in MoleditPy, supporting DFT, ab initio SCF, correlated methods, and heavy atom pseudopotential checks.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.11.14 or earlier.** def2 jobs with Rb or heavier elements had no effective core potential, so their results are wrong: write the input again and rerun it. `6-311G**` is now spherical, as in Psi4 and Gaussian; do not mix its old and new energies.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/NWChem_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugins ▸ NWChem Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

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
- **Heavy element detection**: Automatically scans molecular composition for transition metals or heavy post-transition elements ($Z > 36$), asking for a def2 basis set. With one, the matching effective core potential (`def2-ecp`) is written to the input. An element that NWChem does not have in the chosen basis set is refused (2026.12.24).

-----

## 3. Geometry block and memory options

- **`geometry ... end`**: Outputs C1 Cartesian coordinates in Angstroms (`units angstroms`), disabling automatic symmetry reorientation (`noautoz noautosym`) when exact coordinate preservation is desired.
- **`memory` directive**: Configurable total memory allocation across stack, heap, and global arrays.
- **User presets & preview**: Syntax-highlighted live preview pane and named preset management. No preset is applied when the dialog opens; choose one from the list (2026.12.24).

-----

## Usage notes

DFT choices generate the corresponding XC keywords. Correlated methods use the spin reference in the SCF block. Enter a nonempty `start` filename token without whitespace.

With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** appears beside Save. It saves the input file (asking for a name only when it has not been saved yet or the settings have changed since), hands it to Job Manager under the file's name, then closes the dialog. Without Job Manager the button is not shown.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) — GAMESS input generator
- [Plugin: PySCF Input Generator](./Plugin-PySCF-Input-Generator) — PySCF script generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit NWChem calculations to clusters

-----

*This page documents **NWChem Input Generator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
