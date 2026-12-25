# Plugin: Step Optimizer

**Step Optimizer** is an interactive force-field optimizer that animates the minimization in MoleditPy's 3D view, so you can watch the structure relax and stop at any time.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Step_Optimizer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ Step Optimizer...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Step-by-step minimization

A normal optimization shows only the final structure. Step Optimizer redraws the 3D view while the minimization runs, so you can watch clashes release and stop early if the structure goes the wrong way. The molecule needs 3D coordinates.

-----

## 2. Controls

| Control | Notes |
| :--- | :--- |
| **Force Field** | MMFF94s, MMFF94 or UFF. Starts with MoleditPy's global setting |
| **Steps per frame** | Minimization steps between redraws (1–200, default 1) |
| **Max move/cycle (Å)** | Limits how far an atom moves between redraws (default 0.50; 0 is **Off**) |
| **Start** | Runs until you press **Stop**; it does not stop by itself at convergence |
| **Stop** | Stops and keeps the current structure as an undo step |
| **Close** | Closes the dialog and keeps the current structure |

The dialog shows the step count, the force-field energy in kcal/mol and the state.

**Esc** during a run, or before the result is stored, restores the coordinates from the last **Start**. After **Stop**, **Esc** keeps the result. Optimization also stops when the molecule is replaced or cleared.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Conformational Search](./Plugin-Conformational-Search) — automated conformer search
- [Plugin: Complex Molecule Untangler](./Plugin-Complex-Molecule-Untangler) — Monte Carlo clash resolution
- [Plugin: xTB Optimizer](./Plugin-xTB-Optimizer) — semi-empirical quantum optimization

-----

*This page documents **Step Optimizer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
