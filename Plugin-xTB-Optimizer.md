# Plugin: xTB Optimizer

**xTB Optimizer** performs quantum semi-empirical geometry optimizations using Grimme's extended tight-binding (xTB) methods (GFN2-xTB and GFN1-xTB) via the Python `tblite` library and ASE, executed asynchronously on a background thread.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.10.19 or earlier.** A run that reached the step limit without converging was announced as "Optimization complete". Optimize again any structure whose run used all the steps.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/XTB_Optimizer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ xTB Optimizer…` |
| Extra dependencies | `tblite`, `ase` (on Windows, install via `conda install -c conda-forge tblite-python ase`) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Semi-empirical tight-binding methods

Provides fast, quantum-mechanical geometry optimization beyond classical force fields:
- **GFN2-xTB**: The default robust semi-empirical method incorporating anisotropic multipole electrostatics and D4 dispersion correction, accurate for broad organic and organometallic chemistries.
- **GFN1-xTB**: Earlier GFN parametrization, useful for comparative studies.
- **Charge and spin multiplicity**: Automatically determined from the RDKit molecular graph or user-specified.
- **Electronic temperature**: Adjustable Fermi smearing temperature (default 300 K).

-----

## 2. Background execution and responsive UI

- **Threaded optimization**: Geometry minimization runs on a dedicated background thread, preventing UI lockup during multi-step optimizations.
- **Live energy tracking**: Displays step-by-step electronic energy and maximum force convergence metrics.
- **Cancelable**: Stop button allows aborting long-running optimizations while retaining the lowest-energy intermediate geometry found so far.

-----

## 3. Windows installation notes

While `tblite-python` currently lacks prebuilt wheels on PyPI for Windows, precompiled binaries are available via Conda/Mamba:
```bash
conda install -c conda-forge tblite-python ase
```
On Linux and macOS, standard pip installation is supported:
```bash
pip install tblite ase
```

-----

## Usage notes

Use **Cancel** to request a stop. A backend calculation may finish before cancellation takes effect; the dialog shows the cancellation status while waiting. XYZ files with metals or dummy atoms, loaded without the chemistry check, can be optimized too (2026.12.24).

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PMEFF](./Plugin-PMEFF) — universal force-field covering Z=1–118
- [Plugin: Conformational Search](./Plugin-Conformational-Search) — ETKDG conformer generation
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — interactive frame-by-frame minimization

-----

*This page documents **xTB Optimizer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
