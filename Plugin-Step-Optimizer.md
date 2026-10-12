# Plugin: Step Optimizer

**Step Optimizer** is an interactive, step-by-step force-field optimization tool that animates each individual minimization step directly inside MoleditPy's 3D viewport, allowing visual monitoring of molecular relaxation pathways and early intervention.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Step_Optimizer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `3D Edit ▸ Step Optimizer...` |
| Extra dependencies | None (uses RDKit, PyQt6 from the MoleditPy environment) |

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
- **Force field**: Uses MMFF94 or UFF according to MoleditPy's global setting.
- **Energy display**: Displays real-time force-field potential energy ($\mathrm{kcal/mol}$) at each step.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Conformational Search](./Plugin-Conformational-Search) — automated conformer search
- [Plugin: Complex Molecule Untangler](./Plugin-Complex-Molecule-Untangler) — Monte Carlo clash resolution
- [Plugin: xTB Optimizer](./Plugin-xTB-Optimizer) — semi-empirical quantum optimization

-----

## Current behavior and data handling

Optimization steps are tied to the molecule that started the operation. Replacing or clearing that molecule stops the step lifecycle instead of continuing to modify a new structure; closing the dialog also retires its update callbacks.

-----

*This page documents **Step Optimizer v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
