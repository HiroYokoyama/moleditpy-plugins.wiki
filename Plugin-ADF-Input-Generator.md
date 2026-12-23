# Plugin: ADF Input Generator

**ADF Input Generator** writes AMS input files for the [ADF](https://www.scm.com/product/adf/) engine from the molecule open in MoleditPy, with a live preview of the complete input. It uses the AMS driver format required since AMS2020: a `Task` line, a `System` block with the atoms and total charge, and an `Engine ADF` block with the basis set and XC functional.

> [!WARNING]
> **Upgrade to v0.1.3 if you used v0.1.2 or earlier.** Earlier versions wrote the ghost atoms of the XYZ Editor as real atoms. Redo counterpoise calculations made that way. For HF and hybrid results with a frozen core, check whether all-electron basis sets were intended.
>
> **Upgrade to v0.1.2 if you used v0.1.1 or earlier.** Earlier versions wrote every ion and radical as a neutral, closed-shell molecule unless charge and multiplicity were set by hand, and kept a frozen core with TPSS, TPSSh and SSB-D optimizations, for which the ADF manual does not allow one. Redo such inputs.

| | |
| :--- | :--- |
| Repository | [`moleditpy_adf_input_generator`](https://github.com/HiroYokoyama/moleditpy_adf_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ ADF Input (AMS)...` + Plugins menu |
| Extra dependencies | none (AMS/ADF (licensed from SCM) is needed only to run the input) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it writes

- **Jobs**: single point, geometry optimization and frequencies. Frequencies are written the documented way, `Task SinglePoint` plus `Properties NormalModes Yes`; AMS has no `Task Frequencies`.
- **Basis sets**: the documented Slater-type list (SZ to QZ4P and the AUG/, ET/, Corr/ and POLTDDFT/ families) with the frozen-core setting. Choosing Hartree-Fock or a hybrid sets the frozen core to None (0.1.4); do not compare energies with and without a frozen core.
- **XC functionals**: Hartree-Fock, LDA, the documented GGAs, hybrids, TPSS/TPSSh and a LibXC subset (M06 family, CAM-B3LYP, HSE06, ωB97X, ...); a LibXC choice switches to an all-electron basis, as the manual requires. TPSS, TPSSh and SSB-D optimizations are all-electron too (0.1.2).
- **Dispersion**: D3, D3-BJ, D4, dDsC, UFF, MBD or the old DFT-D.
- **Charge and multiplicity** from the molecule; open shells get `Unrestricted` and `SpinPolarization`. Impossible combinations are refused, and ghost atoms of the XYZ Editor are written as `Gh.C` (0.1.3).
- **Advanced**: numerical quality, relativity (ZORA scalar by default), SCF and optimization convergence, TDDFT excitations. X2C and RA-X2C are written with all-electron basis sets and for single points only (0.1.3).
- The atom list stays editable in the dialog, so an input can be written or fixed without a loaded molecule.

Only keywords checked against the program's official manual are written; the repository's `design.md` lists the verified keywords, their sources and what was deliberately left out.

-----

## 2. Typical workflow

1. Load or draw a molecule and open `File ▸ Export ▸ ADF Input (AMS)...`.
2. Pick job, basis set and XC functional, and adjust charge/multiplicity if needed.
3. Check the preview and save (the current file's name with `.in`, or `adf_job.in`). Run it with AMS, for example `$AMSBIN/ams < adf_job.in`.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — submit the saved input to a cluster or a Job Server

-----

*This page documents **ADF Input Generator v0.1.4**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
