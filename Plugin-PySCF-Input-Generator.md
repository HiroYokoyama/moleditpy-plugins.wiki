# Plugin: PySCF Input Generator

**PySCF Input Generator** writes standalone, executable Python scripts for the [PySCF](https://pyscf.org/) (Python-based Simulations of Chemistry Framework) package from the molecule in MoleditPy, for Hartree-Fock, DFT and post-HF calculations. It does not run them: run the script wherever PySCF is installed, such as a cluster. To run PySCF inside MoleditPy, use [PySCF Calculator](./Plugin-PySCF-Calculator).

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/PySCF_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ PySCF Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Settings

- **Category**: Hartree-Fock, DFT or Post-HF (MP2, CCSD, CCSD(T)).
- **Functional (DFT)**: B3LYP, PBE, BP86, BLYP, PW91, PBE0, B3PW91, HSE06, TPSS, TPSSh, SCAN, r2SCAN, M06-L, M06, M06-2X, M11, ωB97X-V, ωB97M-V, CAM-B3LYP, LRC-ωPBE, LRC-ωPBEh, LDA, SVWN.
- **Reference**: RHF, UHF or ROHF for Hartree-Fock and post-HF; RKS, UKS or ROKS for DFT. For an open shell, RHF and RKS are written as UHF and UKS.
- **Basis Set**: Pople, cc-pVXZ, aug-cc-pVXZ, def2, ma-def2 and LANL2DZ sets. ECPs are written for def2 sets beyond Kr and for LANL2DZ beyond Ne.
- **Charge and multiplicity** are taken from the molecule. **Use Symmetry** is off by default.
- **Calculation options**: memory (MB, default 4000), threads (0 = automatic), SCF cycles, DFT grid level and SCF tolerance.
- **Solvent (ddCOSMO)**: water, ethanol, methanol, acetone, THF, chloroform, dichloromethane, toluene or benzene.
- **Dispersion**: D3(BJ), D3(zero) or D4, for HF and DFT only, and not with the VV10 functionals (ωB97X-V, ωB97M-V). The script then needs `pyscf-dispersion`.

The script writes a checkpoint file named after the script and stops with an error if the SCF or CCSD does not converge. PySCF prints the SCF, MP2 and CCSD energies as it runs; the script adds the CCSD(T) correction and total energy. Geometry optimization is not offered.

-----

## 2. Preview, presets and saving

- The preview is editable Python. Changing a setting or pressing **Reset/Refresh Preview** rebuilds it, so edit by hand last.
- **Save New...** stores the method, basis and calculation options under a name; **Delete** removes a preset. No preset is applied when the dialog opens.
- **Save Python Script...** suggests `<open file name>_pyscf.py`, or `pyscf_job.py`.
- With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** saves the script if needed, hands it to Job Manager and closes the dialog.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PySCF Calculator](./Plugin-PySCF-Calculator) — run PySCF calculations directly inside MoleditPy
- [Plugin: Psi4 Input Generator](./Plugin-Psi4-Input-Generator) — Psi4 input generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit PySCF Python scripts to remote clusters

-----

*This page documents **PySCF Input Generator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
