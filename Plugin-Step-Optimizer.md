# Plugin: Step Optimizer

**Step Optimizer** is an interactive, step-by-step force-field optimization tool that animates each individual minimization step directly inside MoleditPy's 3D viewport, allowing visual monitoring of molecular relaxation pathways and early intervention.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.10.19 or earlier.** Forces between separate molecules were left out, so fragments could move through each other. Optimize complexes and dimers again. The default force field now follows the main window.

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

## 1. Visual step-by-step minimization

Standard 3D optimization algorithms run behind the scenes and update the display only after completing hundreds of iterations. Step Optimizer instead exposes the inner minimization loop:
- **Frame-by-frame animation**: Updates atom coordinates in the 3D viewport after each optimization step (or batch of steps).
- **Observe relaxation pathways**: Watch rings unfold, steric clashes release, and hydrogen bonds form in real time.
- **Early termination**: If the structure begins distorting toward an undesired local minimum or planar inversion, stop the calculation immediately and adjust the starting geometry.

-----

## 2. Controls and options

- **Step size and batches**: Configure how many force-field gradient steps are calculated between frame updates (e.g. 1 step, 5 steps, 10 steps).
- **Play / Pause / Step**:
  - **Play**: Continuously steps forward with adjustable animation playback speed.
  - **Pause**: Halts relaxation at any point to inspect intermediate geometries.
  - **Step**: Manually advance by exactly one iteration.
- **Force field**: MMFF94s, MMFF94 or UFF; starts with MoleditPy's global setting.
- **Energy display**: Displays real-time force-field potential energy ($\mathrm{kcal/mol}$) at each step.

-----

## Usage notes

Optimization stops when its molecule is replaced or cleared, or when the dialog closes. **Esc** after **Stop** keeps the result (2026.12.24).

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Conformational Search](./Plugin-Conformational-Search) — automated conformer search
- [Plugin: Complex Molecule Untangler](./Plugin-Complex-Molecule-Untangler) — Monte Carlo clash resolution
- [Plugin: xTB Optimizer](./Plugin-xTB-Optimizer) — semi-empirical quantum optimization

-----

*This page documents **Step Optimizer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
