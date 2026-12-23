# Plugin: CFOUR Input Generator

**CFOUR Input Generator** writes [CFOUR](https://www.cfour.de/) input (`ZMAT`) from the molecule open in MoleditPy, with a live preview of the complete input. **Submit to Cluster...** hands the saved file to [Job Manager](./Plugin-Job-Manager) when it is installed.

> [!WARNING]
> **Upgrade to v0.2.0 if you used v0.1.3 or earlier.** Earlier versions wrote the ghost atoms of the XYZ Editor (`H:`, `H-Bq`, `Bq`) as real atoms with nucleus and electrons, without a warning. Redo counterpoise and NICS calculations made that way.
>
> **Upgrade to v0.1.3 if you used v0.1.2 or earlier.** In earlier versions, a window left open while the molecule was edited saved the old structure, and one that showed "No molecule is loaded" could save a water molecule. Check the atoms of such inputs.

| | |
| :--- | :--- |
| Repository | [`moleditpy_cfour_input_generator`](https://github.com/HiroYokoyama/moleditpy_cfour_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ CFOUR Input (ZMAT)...` + `Extensions ▸ CFOUR Input Generator` |
| Extra dependencies | none (CFOUR is needed only to run the input) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it writes

- **Jobs**: single point, geometry optimization (`GEO_METHOD`, `GEO_CONV`, `GEO_MAXCYC`, `GEO_MAXSTEP`) and harmonic frequencies (`VIB=ANALYTIC`, `EXACT` or `FINDIF` with the finite-difference options).
- **Methods (`CALC`)**: HF, MP2 to MP4, CCD, CCSD, CCSD(T), CCSD[T], CCSDT and the CCSDT-n family, CC2, CC3, QCISD(T), CID, CISD, LCCD, LCCSD, UCC(4).
- **Basis sets**: Pople, Dunning-Huzinaga, correlation-consistent (PVXZ, PCVXZ, AUG-PVXZ, D-AUG-PVXZ and the cc- spellings) and ANO sets. Another name can be typed if your `GENBAS` has it (0.1.3).
- **State**: charge and multiplicity from the molecule (UHF by default for open shells, ROHF selectable), `PROPS`, `FROZEN_CORE`, `SYMMETRY`, `SPHERICAL`.
- **Convergence and resources**: SCF and CC convergence and iterations, `LINEQ_CONV`, `ABCDTYPE`, `CC_PROGRAM`, `MEMORY_SIZE`.
- Coordinates are Cartesian in Ångström for single points. Optimizations and frequencies get a Z-matrix (`COORD=INTERNAL`) with `*` on the optimized variables, because CFOUR accepts Cartesian input for single points only (0.2.0). The conversion follows the manual and was not tested with CFOUR, so check the first output. Ghost atoms of the XYZ Editor cannot be written: the plugin says so and saves nothing (0.2.0).

Only keywords checked against the program's official manual are written; the repository's `design.md` lists the verified keywords, their sources and what was deliberately left out.

The Z-matrix follows the Molecular Geometry Input page of the manual, with dummy atoms `X` for linear groups. Equal coordinates of a symmetric molecule keep separate names.

-----

## 2. Typical workflow

1. Load or draw a molecule and open `File ▸ Export ▸ CFOUR Input (ZMAT)...`.
2. Choose job, method and basis; check the preview.
3. **Save Input...** (the default name is `ZMAT`, as CFOUR requires). A run also needs the basis-set file `GENBAS` in the same directory. A `ZMAT` written by a version before 0.1.2 lacks the blank line that ends the atom list, and CFOUR should stop on it: add an empty line before `*CFOUR(`, or write the file again.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — submit the saved input to a cluster or a Job Server

-----

*This page documents **CFOUR Input Generator v0.2.0**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
