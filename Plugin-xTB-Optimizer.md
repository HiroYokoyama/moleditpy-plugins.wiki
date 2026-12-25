# Plugin: xTB Optimizer

**xTB Optimizer** performs semi-empirical geometry optimizations using Grimme's extended tight-binding (xTB) methods (GFN2-xTB and GFN1-xTB) with the Python `tblite` library and ASE.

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

## 1. Settings

| Setting | Default | Notes |
| :--- | :--- | :--- |
| **Method** | GFN2-xTB | GFN2-xTB includes multipole electrostatics and D4 dispersion. GFN1-xTB is the earlier parametrization, useful for comparison |
| **Read charge and spin from the molecule** | On | Turn it off to set **Charge** and **Spin multiplicity** by hand |
| **Force threshold (eV/Å)** | 0.05 | The optimization has converged when the largest atomic force is below this |
| **Max steps** | 500 | Maximum number of LBFGS steps |

The molecule needs 3D coordinates and explicit hydrogens. Dummy atoms (`*`) are not accepted. XYZ files with metals, loaded without the chemistry check, can be optimized.

-----

## 2. Running an optimization

Press **Run**. The optimization runs in the background, and the dialog shows the energy and maximum force at each step, plus a log.

When it finishes, the optimized coordinates are written back to the molecule as an undo step. If it reaches **Max steps** without converging, the last coordinates are still written back; press **Run** again to continue. If you loaded another molecule in the meantime, the result is discarded.

**Cancel** stops the run at the next step and leaves the molecule unchanged. The current calculation step has to finish first.

-----

## 3. Installation notes

PyPI has no Windows wheels for `tblite`, so install it from conda-forge:
```bash
conda install -c conda-forge tblite-python ase
```
On Linux and macOS, you can also use pip:
```bash
pip install tblite ase
```

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PMEFF](./Plugin-PMEFF) — universal force-field covering Z=1–118
- [Plugin: Conformational Search](./Plugin-Conformational-Search) — ETKDG conformer generation
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — interactive frame-by-frame minimization

-----

*This page documents **xTB Optimizer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
