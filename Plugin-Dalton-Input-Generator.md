# Plugin: Dalton Input Generator

**Dalton Input Generator** writes the two files a [Dalton](https://gitlab.com/dalton/dalton) calculation needs, sharing one base name: `name.dal` (the keyword file) and `name.mol` (basis-set header and the geometry grouped by element, in Ångström). Both are previewed live.

> [!WARNING]
> **Upgrade to v0.1.4 if you used v0.1.3 or earlier.** Earlier versions wrote the ghost atoms of the XYZ Editor (`H:`, `H-Bq`, `Bq`) as real atoms with nucleus and electrons, without a warning. Redo counterpoise and NICS calculations made that way.
>
> **Upgrade to v0.1.3 if you used v0.1.2 or earlier.** Earlier versions calculated excitation energies in a PCM solvent with the equilibrium response, so vertical excitations should be run again. A window left open while the molecule was edited saved the old structure: check such inputs.

| | |
| :--- | :--- |
| Repository | [`moleditpy_dalton_input_generator`](https://github.com/HiroYokoyama/moleditpy_dalton_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Dalton Input (.dal/.mol)...` |
| Extra dependencies | none (Dalton is needed only to run the input) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it writes

- **Methods**: HF, DFT, MP2, and coupled cluster (CC2, CCSD, CCSD(T)).
- **DFT functionals** in Dalton's spellings: B3LYP, B3LYPg, B3P86, BLYP, BP86, BPW91, PBE, PBE0, CAMB3LYP, KT1-KT3, OLYP.
- **Basis sets** from Dalton's library: Pople, cc-pVXZ, cc-pCVXZ, aug-cc-pVXZ, Ahlrichs and Sadlej-pVTZ.
- **Jobs**: single point, optimization (`.OPTIMIZE`), frequencies (`.VIBANA`), optimization + frequencies. Frequencies are for closed-shell HF and DFT without a solvent, and not for CAMB3LYP, as Dalton has no analytic Hessian elsewhere (0.1.3).
- **Properties** for HF/DFT: NMR shielding, spin-spin coupling, magnetizability, polarizability, quadrupole moment, nuclear quadrupole coupling, dipole gradient.
- **Excitation energies** by linear response (singlet or triplet), **PCM solvent** (18 solvents or a custom one), `.DIRECT` and `.PARALLEL`. A custom solvent needs the dielectric constant, the optical one and the solvent radius (0.1.3).
- Charge goes into the `.mol` file and the multiplicity into `*SCF INPUT`, with an electron-count check. Combinations Dalton does not support (PCM with CC, properties with MP2, ...) are refused with an explanation. Charge and multiplicity come from the molecule. Radicals and triplets are written as high-spin restricted open-shell HF or DFT; MP2 and CC are refused for them (0.1.2). Versions before 0.1.2 could not write files from MoleditPy. Ghost atoms of the XYZ Editor cannot be written: the plugin says so and saves nothing (0.1.4).

Only keywords checked against the program's official manual are written; the repository's `design.md` lists the verified keywords, their sources and what was deliberately left out.

-----

## 2. Typical workflow

1. Load or build a molecule and open `File ▸ Export ▸ Dalton Input (.dal/.mol)...`.
2. Pick method, functional or CC model, basis and job; set charge, multiplicity and any properties, solvent or excitations.
3. **Save Input...** writes `name.dal` and `name.mol` side by side. Run with `dalton name`. It asks before replacing an existing file (0.1.3).

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — submit the saved input to a cluster or a Job Server

-----

*This page documents **Dalton Input Generator v0.1.4**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
