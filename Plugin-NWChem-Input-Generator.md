# Plugin: NWChem Input Generator

**NWChem Input Generator** generates input files (`.nw`) for the high-performance computational chemistry software [NWChem](https://nwchemgit.github.io/) from 3D molecular structures in MoleditPy, for DFT, Hartree-Fock and correlated calculations.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/NWChem_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ NWChem Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Settings

- **Theory Module**: `dft`, `scf` (Hartree-Fock), `mp2`, `ccsd` or `tce` (CCSD through the Tensor Contraction Engine). NWChem's `ccsd` is for closed shells only, so an open-shell `ccsd` job is written as `tce`.
- **DFT Functional**: b3lyp, pbe0, pbe96, blyp, lda, tpss, m06, m06-2x.
- **Task Operation**: energy, optimize (default), freq, gradient, saddle. `numerical` is added where NWChem has no analytic derivative.
- **Basis Set**: 6-31G*, 6-311G**, cc-pVDZ, cc-pVTZ, def2-SVP, def2-TZVP. An element that NWChem does not have in the chosen set is refused.
- **Heavy elements**: for elements beyond Kr the dialog asks for a def2 set and writes the matching effective core potential (`def2-ecp`).
- **Charge and multiplicity** are taken from the molecule. The correlated methods take the spin state from the `scf` block.
- **Title** and **Start/Scratch Name**: the start name must not contain spaces. Saving replaces it with the file name, so the file name must not contain spaces either.

Coordinates are written in Ångström with `noautosym`. No `memory` line is written; add one in the preview if you need it.

-----

## 2. Preview, presets and saving

- The preview is editable. Changing a setting or pressing **Reset/Refresh Preview** rebuilds it, so edit by hand last.
- **Save New...** stores the calculation settings, title and start name under a name; **Delete** removes a preset. No preset is applied when the dialog opens.
- **Save Input File...** suggests the open file's name with `.nw`, or `nwchem_job.nw`.
- With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** saves the file if needed, hands it to Job Manager and closes the dialog.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) — GAMESS input generator
- [Plugin: PySCF Input Generator](./Plugin-PySCF-Input-Generator) — PySCF script generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit NWChem calculations to clusters

-----

*This page documents **NWChem Input Generator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
