# Plugin: Psi4 Input Generator

**Psi4 Input Generator** writes input files (`.dat` or `.in`) for the open-source quantum chemistry package [Psi4](https://psicode.org/) from the molecule in MoleditPy.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Psi4_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Psi4 Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Settings

- **Task**: `energy`, `optimize`, `frequency` or `gradient`.
- **Method**: scf (Hartree-Fock), b3lyp (default), pbe, mp2, ccsd(t), wB97X-D, m06-2x.
- **Basis Set**: cc-pVDZ, cc-pVTZ, aug-cc-pVDZ, def2-SVP (default), def2-TZVP, 6-31G*, 6-311G**.
- **Reference**: rhf, uhf, rohf, rks or uks. It follows the method and multiplicity. An open-shell job needs uhf, rohf or uks; scf, mp2 and ccsd(t) need rhf, uhf or rohf.
- **Charge and multiplicity** are taken from the molecule.
- **Memory** (GB) and **Threads**.

The input has a `molecule` block in Ångström, a `set` block with the basis and reference, and the task line. It sends the output to `<file name>.out`. For other options, such as `scf_type df`, add them to `set` in the preview.

-----

## 2. Preview, presets and saving

- The preview is editable. Changing a setting or pressing **Reset/Refresh Preview** rebuilds it, so edit by hand last.
- **Save New...** stores the task, method, basis, reference, memory and threads under a name; **Delete** removes a preset. No preset is applied when the dialog opens.
- **Save Input File...** suggests the open file's name with `.dat`, or `psi4_job.dat`.
- With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** saves the file if needed, hands it to Job Manager and closes the dialog.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PySCF Input Generator](./Plugin-PySCF-Input-Generator) — PySCF script generator
- [Plugin: NWChem Input Generator](./Plugin-NWChem-Input-Generator) — NWChem input generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit Psi4 calculations to clusters

-----

*This page documents **Psi4 Input Generator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
