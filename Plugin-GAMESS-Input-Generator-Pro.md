# Plugin: GAMESS Input Generator Pro

**GAMESS Input Generator Pro** writes GAMESS (US) input files from the molecule on screen and reads them back: a group builder for method, basis, job and properties, an editable live preview, presets, and warnings for inputs GAMESS would refuse. The inputs behind every claim were run with GAMESS 2024 R2.

This plugin is an independent project, not affiliated with or endorsed by the Gordon Group at Iowa State University. It writes text files; you need your own copy of GAMESS to run them.

> [!WARNING]
> **Upgrade to v1.0.3 if you used v1.0.2 or earlier.** In earlier versions, changing only the basis set in the group builder kept `NGAUSS=6 NDFUNC=1` of the set before: `STO` was written as STO-6G, `N21` as 6-21G, and correlation-consistent or PCseg sets carried an extra `NDFUNC=1`. **Apply** also removed options of a loaded input that nobody had touched. Check inputs made this way.
>
> **Upgrade to v1.0.2 if you used v1.0.1 or earlier.** A molecule changed while the window was open could be saved or submitted with its old coordinates, atoms and charge. Check inputs made that way and write them again.

| | |
| :--- | :--- |
| Repository | [`moleditpy_gamess_input_generator_pro`](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Export ▸ GAMESS Input...` + `File ▸ Import ▸ GAMESS Input...` + `.inp` opener |
| Extra dependencies | none |

See [Official Plugins](./Official-Plugins) for the full catalogue. It replaces the retired legacy GAMESS Input Generator.

![Main window](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gamess_input_generator_pro/main/img/main.png)

-----

## 1. Features

- **Group builder**: tabs for method, basis, job and properties. It reads the groups you already have, changes only what you pick, and keeps every keyword it has no control for.
- **Run types**: `ENERGY`, `GRADIENT`, `OPTIMIZE`, `HESSIAN`, `SADPOINT`, `NMR`, `RAMAN`.
- **Methods**: RHF, UHF and ROHF; 27 DFT functionals with D3 or D3(BJ); MP2; coupled cluster from LCCD to CR-CC(Q); TD-DFT.
- **Basis sets**: 34 built-in sets; `ISPHER=1` is added for the ones that need it (correlation-consistent, PCseg, Sapporo, KTZV). Picking another set also adjusts `NGAUSS` and the added polarization and diffuse functions beside it (1.0.3).
- **Solvent**: PCM with 17 named solvents, and SMD.
- **Coordinates**: Cartesian under C1, Z-matrix, or Z-matrix with variables, in Angstrom or `UNITS=BOHR`. A ghost atom keeps its element's basis through a negative nuclear charge. A linear reference or a ghost in a Z-matrix falls back to Cartesian, and the window says so.
- **Memory**: `MWORDS` and `MEMDDI`, with the size in GB beside them.
- **Extra groups**: `$HESS`, `$DIPDR` and `$VEC` from a punch file go in as written, so Raman, a read Hessian and `MOREAD` work.
- **Live preview** that you can edit; **Recover Conditions from Text** brings an edited or loaded input back into the controls. It follows the molecule, which is read again before saving and submitting (1.0.2); text edited by hand is kept.
- **Loading** through File ▸ Import, File ▸ Open or a drop. `.inp` is ORCA's extension too, so the file's groups are checked first and anything else goes on to the plugin that handles it. Loading asks before it replaces the molecule of a project with unsaved changes, and can be undone (1.0.3).
- **Presets**, an automatic file-name suffix by run type, session persistence, and **Submit to Cluster** when [Job Manager](./Plugin-Job-Manager) is installed.

-----

## 2. What GAMESS refuses, and the window warns about

| Input | GAMESS 2024 R2 prints |
| :--- | :--- |
| `SCFTYP=RHF` with `MULT` above 1 | `SCFTYP=RHF MUST HAVE MULT=1` |
| Electron count that cannot have the multiplicity | `CHECK YOUR INPUT CHARGE AND MULTIPLICITY` |
| `CCSD` or `CCSD(T)` with `MEMDDI=0` | `INSUFFICIENT DISTRIBUTED MEMORY` |
| Any other `CCTYP` in parallel | `ONLY CCTYP=CCSD OR CCTYP=CCSD(T) CAN RUN IN PARALLEL` |
| More than one of `DFTTYP`, `MPLEVL`, `CCTYP` | `AT MOST ONE CORRELATION METHOD` |
| `RUNTYP=NMR` with DFT, an open shell, `DIRSCF` or more than one core | `INCOMPATIBLE OPTION CHOSEN WITH RUNTYP=NMR` |
| A correlation-consistent or PCseg set without `ISPHER=1` | `PLEASE SET ISPHER=1` |
| `RUNTYP=SADPOINT` with neither `$HESS` nor `HESS=CALC` | `DID NOT SUPPLY A $HESS GROUP` |
| `RUNTYP=RAMAN` without `$HESS` and `$DIPDR` | `RAMAN SPECTRUM REQUIRES` |

Opening a molecule with unpaired electrons, or raising the multiplicity, turns RHF into ROHF. The builder writes `HESS=CALC` for a saddle point.

-----

## Usage notes

- Input is written under C1; the plugin does not look for symmetry.
- A note appears for combinations the manual does not list: `TDDFT=EXCITE` with ROHF, coupled cluster with UHF, and ROHF coupled cluster other than CCSD and CR-CCL. Saving stays possible (1.0.4).
- A loaded input with other symmetry, `COORD=HINT`, `ZMTMPC`, `PRINAXIS` or `FRAGONLY` stays editable as text but draws no structure.
- GAMESS has no scan keyword and the plugin has no constraint table, so neither is offered; there are no NBO controls, since the standard build has no NBO.
- `$DATA` with per-atom basis sets loads, but the window writes `$BASIS` only.
- The core count is not part of a GAMESS input; set it where you run the job.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer), [Job Manager](./Plugin-Job-Manager)

-----

*This page documents **GAMESS Input Generator Pro v1.0.4**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
