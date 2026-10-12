# Plugin: Conformational Search

**Conformational Search** samples the potential energy surface of flexible molecules using RDKit's Distance Geometry with Experimental Torsion-Angle Preferences (ETKDG) method, minimizing and ranking low-energy conformers in an interactive results table with synchronized 3D preview.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Conformational_Search`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `3D Edit ▸ Conformational Search...` |
| Extra dependencies | None (uses RDKit, PyQt6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. ETKDG sampling and force field minimization

- **ETKDG method**: Generates diverse molecular conformers incorporating experimental torsion-angle knowledge extracted from the Cambridge Structural Database (CSD).
- **Force field minimization**: Each generated conformer is optimized using either MMFF94 or UFF (following MoleditPy's global Optimize 3D force field setting).
- **Conformer pool count**: User-configurable target conformer count (default: 30 conformers).
- **Energy ranking**: Automatically calculates relative energies ($\Delta E$ in $\mathrm{kcal/mol}$) relative to the global lowest-energy conformer found.

-----

## 2. Background execution and interactive controls

- **Threaded execution**: The search algorithm runs in an independent background worker thread with a live progress bar, keeping the UI fully responsive.
- **Stop button**: Long-running conformational searches can be halted at any time. Clicking **Stop** safely preserves and displays all conformers that have already been generated and optimized up to that point.

-----

## 3. Results table and 3D preview

- **Energy-ranked table**: Displays conformer index, absolute energy, relative energy ($\Delta E$), and RMSD differences.
- **Live 3D inspection**: Selecting any row in the table instantly updates the 3D PyVista viewport with that specific conformer.
- **Apply to canvas**: Select the preferred low-energy conformer and apply it back to MoleditPy's active molecular model.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: All-Trans Optimizer](./Plugin-All-Trans-Optimizer) — straighten aliphatic chains
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — frame-by-frame interactive relaxation
- [Plugin: xTB Optimizer](./Plugin-xTB-Optimizer) — semi-empirical quantum geometry optimization

-----

## Current behavior and data handling

The search owns a snapshot of the submitted molecule. Cancellation waits for native embedding to return, and late results cannot overwrite a different molecule loaded while the search was running. Nonfinite energies are not accepted as valid conformer rankings.

-----

*This page documents **Conformational Search v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
