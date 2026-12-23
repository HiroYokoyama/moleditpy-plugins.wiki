# Plugin: Psi4 Input Generator

**Psi4 Input Generator** generates structured input decks (`.in`) for the open-source quantum chemistry package [Psi4](https://psicode.org/) directly from 3D molecular structures in MoleditPy.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.11.14 or earlier.** The reference saved in a preset, for example ROHF, was replaced by UHF when the dialog opened or a setting changed. Check the `reference` line of such inputs.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Psi4_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugins ▸ Psi4 Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Tasks and quantum methods

- **Task directives**:
  - `energy('method')`: Single-point energy calculation.
  - `optimize('method')`: Equilibrium molecular geometry optimization.
  - `frequency('method')`: Harmonic vibrational frequencies, IR intensities, and thermochemistry.
  - `gradient('method')`: First derivatives of potential energy.
- **Methods**:
  - **Hartree-Fock & DFT**: HF, B3LYP, PBE, PBE0, B97-D, $\omega\mathrm{B97X-D}$, M06-2X, revPBE-D3.
  - **Post-HF Wavefunction Methods**: MP2, SCS-MP2, DF-MP2, CCSD, CCSD(T).
  - **SAPT (Symmetry-Adapted Perturbation Theory)**: SAPT0 for non-covalent interaction energy decomposition.
- **Reference wavefunctions**: Auto-selects or allows explicit choice of `rhf`, `uhf`, `rohf`, `rks`, or `uks` based on molecular open-shell status.

-----

## 2. Basis sets and memory allocation

- **Basis sets**: Pre-configured standard basis sets including Dunning sets (`cc-pVDZ`, `cc-pVTZ`, `aug-cc-pVDZ`), Pople split-valence sets (`6-31G(d)`, `6-311+G(d,p)`), and Karlsruhe def2 sets (`def2-SVP`, `def2-TZVP`).
- **Memory & Threads**: Direct control over `memory` directives (e.g. `memory 8 GB`) and OpenMP thread settings (`set_num_threads(n)`).

-----

## 3. Molecule syntax and presets

- **`molecule {...}` block**: Formats standard Psi4 molecular geometry blocks including explicit charge, spin multiplicity, and Cartesian coordinates in Angstroms or Bohrs.
- **`set {...}` block**: Appends global configuration options (e.g. `scf_type df`, `guess sad`, `e_convergence 1e-8`).
- **User presets**: Save and reload custom calculation templates. No preset is applied when the dialog opens; choose one from the list (2026.12.24).
- **Live preview**: Interactive syntax preview pane.

-----

## Usage notes

Choose an open-shell reference for open-shell jobs. HF and correlated methods require an HF reference. Export checks method/reference compatibility and uses the selected output destination.

With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** appears beside Save. It saves the input file (asking for a name only when it has not been saved yet or the settings have changed since), hands it to Job Manager under the file's name, then closes the dialog. Without Job Manager the button is not shown.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PySCF Input Generator](./Plugin-PySCF-Input-Generator) — PySCF script generator
- [Plugin: NWChem Input Generator](./Plugin-NWChem-Input-Generator) — NWChem input generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit Psi4 calculations to clusters

-----

*This page documents **Psi4 Input Generator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
