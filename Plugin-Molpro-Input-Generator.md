# Plugin: Molpro Input Generator

**Molpro Input Generator** writes [Molpro](https://www.molpro.net/) input files (`.com`) for the molecule open in the editor. It follows the other non-Pro input generators (Psi4, NWChem, MOPAC): grouped settings, charge and multiplicity taken from the molecule, an editable preview, presets, **Save Input File...**, and **Submit to Cluster...** when [Job Manager](./Plugin-Job-Manager) is installed.

> [!WARNING]
> **Upgrade to v0.1.4 if you used v0.1.3 or earlier.** Earlier versions wrote the ghost atoms of the XYZ Editor (`H:`, `H-Bq`, `Bq`) as real atoms with nucleus and electrons, without a warning. Redo counterpoise and NICS calculations made that way.
>
> **Upgrade to v0.1.3 if you used v0.1.2 or earlier.** In earlier versions, CASSCF, MRCI and EOM-CCSD inputs of symmetric molecules made with `symmetry,nosym` switched off (it is on by default) put all orbitals and states in the first irrep. Redo such runs. A window left open while the molecule was edited saved the old structure: check such inputs.

| | |
| :--- | :--- |
| Repository | [`moleditpy_molpro_input_generator`](https://github.com/HiroYokoyama/moleditpy_molpro_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Molpro Input...` + Plugins menu |
| Extra dependencies | none (Molpro is needed only to run the input) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it writes

- **Methods**: HF, DFT (Kohn-Sham), MP2, CCSD, CCSD(T), MP2-F12, CCSD(T)-F12, CASSCF and MRCI with a basic active space. Open shells get the open-shell commands `uccsd`, `uccsd(t)`, `uccsd(t)-f12` and `df-rmp2-f12` (0.1.2); inputs of earlier versions named the closed-shell program there and have to be written again.
- **DFT functionals**: B3LYP, B3LYP3, BLYP, BP86, PBE, PBE0, TPSS, TPSSh, M06, M06-2X, M06-L. In Molpro, B3LYP uses VWN5; B3LYP3 is the VWN3 form that Gaussian calls B3LYP (0.1.3).
- **Basis sets**: cc-pVXZ, aug-cc-pVXZ, cc-pVXZ-F12, def2 (written under Molpro's short names SV(P), SVP, TZVP, ...) and Pople sets.
- **Jobs**: single point, optimization (`OPTG`), optimization + frequencies, transition-state search, EOM-CCSD excitations. EOM-CCSD is for closed shells only.
- **Options**: density fitting (`DF-`), COSMO (HF/DFT), Mulliken populations, dipole/quadrupole properties, `GPRINT`, memory, `symmetry,nosym`. Ghost atoms of the XYZ Editor cannot be written: the plugin says so and saves nothing (0.1.4).

Only keywords checked against the program's official manual are written; the repository's `design.md` lists the verified keywords, their sources and what was deliberately left out.

-----

## 2. Typical workflow

1. Load or draw a molecule and open `File ▸ Export ▸ Molpro Input...` (or the Plugins menu entry).
2. Choose method, basis and job; adjust the preview if needed. Edits made by hand are kept until **Reset/Refresh Preview** (0.1.3).
3. **Save Input File...**, or **Submit to Cluster...** to hand it to Job Manager.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — submit the saved input to a cluster or a Job Server

-----

*This page documents **Molpro Input Generator v0.1.4**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
