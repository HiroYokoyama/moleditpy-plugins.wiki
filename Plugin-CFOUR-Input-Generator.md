# Plugin: CFOUR Input Generator

**CFOUR Input Generator** writes [CFOUR](https://www.cfour.de/) input (`ZMAT`) from the molecule open in MoleditPy, with a live preview of the complete input.

| | |
| :--- | :--- |
| Repository | [`moleditpy_cfour_input_generator`](https://github.com/HiroYokoyama/moleditpy_cfour_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ CFOUR Input (ZMAT)...` + Plugins menu |
| Extra dependencies | none (CFOUR is needed only to run the input) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it writes

- **Jobs**: single point, geometry optimization (`GEO_METHOD`, `GEO_CONV`, `GEO_MAXCYC`, `GEO_MAXSTEP`) and harmonic frequencies (`VIB=ANALYTIC`, `EXACT` or `FINDIF` with the finite-difference options).
- **Methods (`CALC`)**: HF, MP2 to MP4, CCD, CCSD, CCSD(T), CCSD[T], CCSDT and the CCSDT-n family, CC2, CC3, QCISD(T), CID, CISD, LCCD, LCCSD, UCC(4).
- **Basis sets**: Pople, Dunning-Huzinaga, correlation-consistent (PVXZ, PCVXZ, AUG-PVXZ, D-AUG-PVXZ and the cc- spellings) and ANO sets. Another name can be typed if your `GENBAS` has it.
- **State**: charge and multiplicity from the molecule (UHF by default for open shells, ROHF selectable), `PROPS`, `FROZEN_CORE`, `SYMMETRY`, `SPHERICAL`.
- **Convergence and resources**: SCF and CC convergence and iterations, `LINEQ_CONV`, `ABCDTYPE`, `CC_PROGRAM`, `MEMORY_SIZE`.
- Coordinates are Cartesian in Ångström for single points. Optimizations and frequencies get a Z-matrix (`COORD=INTERNAL`) with `*` on the optimized variables, because CFOUR accepts Cartesian input for single points only. The conversion follows the manual and was not tested with CFOUR, so check the first output. The Z-matrix uses dummy atoms `X` for linear groups, and equal coordinates of a symmetric molecule keep separate names. Ghost atoms of the XYZ Editor cannot be written: the plugin says so and saves nothing.

Only keywords checked against the program's official manual are written; the repository's `design.md` lists the verified keywords, their sources and what was deliberately left out.

-----

## 2. Typical workflow

1. Load or draw a molecule and open `File ▸ Export ▸ CFOUR Input (ZMAT)...`.
2. Choose job, method and basis; check the preview.
3. **Save Input...** (the default name is `ZMAT`, as CFOUR requires). A run also needs the basis-set file `GENBAS` in the same directory. With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** hands the saved file to it.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — submit the saved input to a cluster or a Job Server

-----

*This page documents **CFOUR Input Generator v0.2.0**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
