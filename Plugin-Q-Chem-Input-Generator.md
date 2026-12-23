# Plugin: Q-Chem Input Generator

**Q-Chem Input Generator** writes [Q-Chem](https://www.q-chem.com/) input files from the molecule open in MoleditPy, with a live preview of the complete input.

> [!WARNING]
> **Upgrade to v0.1.4 if you used v0.1.3 or earlier.** Earlier versions wrote the ghost atoms of the XYZ Editor (`H:`, `H-Bq`, `Bq`) as real atoms with nucleus and electrons, without a warning. Redo counterpoise and NICS calculations made that way.
>
> **Upgrade to v0.1.3 if you used v0.1.2 or earlier.** In earlier versions, TDDFT in PCM had no optical dielectric constant, EOM-CC and ADC inputs of open-shell molecules asked for `EE_SINGLETS`, and correlated energies were calculated with a frozen core without saying so. Redo TDDFT in PCM and open-shell EOM-CC or ADC, and check energies that were meant to be all-electron.
>
> **Upgrade to v0.1.2 if you used v0.1.1 or earlier.** Earlier versions wrote wrong inputs without an error: after the first use in a session the window kept writing the first molecule, and iodine, Pd, Pt, Au and other heavy elements got a def2 or LANL2DZ basis without its effective core potential (ECP). Check the atom list of every input made after the first one in a session, and redo def2 inputs with Rb to Rn and LANL2DZ inputs with Na or heavier elements that have no `ECP` line.

| | |
| :--- | :--- |
| Repository | [`moleditpy_qchem_input_generator`](https://github.com/HiroYokoyama/moleditpy_qchem_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Q-Chem Input...` + Plugins menu |
| Extra dependencies | none (Q-Chem is needed only to run the input) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it writes

- **Jobs**: single point, optimization, frequencies, forces, transition-state search, NMR shifts. Q-Chem has no combined optimization + frequency job, so run `FREQ` separately on the optimized geometry.
- **Methods**: HF; common DFT functionals (B3LYP, PBE, PBE0, SCAN family, M06 family, MN15, B97M-V, B97-D, CAM-B3LYP, ωB97 family, LRC-ωPBE, ...); MP2, RI-MP2 with the matching auxiliary basis, CCSD, CCSD(T), EOM-CCSD and ADC(2); frozen core. **Core electrons** chooses the Q-Chem default (frozen), frozen, all electrons or a number (0.1.3).
- **Basis sets and ECPs**: Pople, def2, cc-pVXZ, aug-cc-pVXZ, LANL2DZ, Jensen pcseg, and user-defined `GEN` blocks. The ECP that belongs to the basis set is written automatically where an element needs it (0.1.2).
- **Charge and multiplicity** from the molecule, radical-aware (triplet O₂ is not written as a singlet); unrestricted SCF for open shells. Ghost atoms of the XYZ Editor cannot be written: the plugin says so and saves nothing (0.1.4).
- **Dispersion** D3, D3(0), D3(BJ), refused for functionals that already include one; **solvents** CPCM, IEFPCM and SMD; **TDDFT/TDA**; Mulliken populations, orbital printing and Molden output. For TDDFT in PCM the optical dielectric constant is written too; the default 1.78 is water, so set it for other solvents (0.1.3).

Only keywords checked against the program's official manual are written; the repository's `design.md` lists the verified keywords, their sources and what was deliberately left out.

-----

## 2. Typical workflow

1. Load or draw a molecule and open `File ▸ Export ▸ Q-Chem Input...`.
2. Pick the job settings; the preview updates live.
3. **Save Input File...** (the open file's name with `.in`). The input has not been run against a Q-Chem executable, as Q-Chem is commercial software.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — submit the saved input to a cluster or a Job Server

-----

*This page documents **Q-Chem Input Generator v0.1.4**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
