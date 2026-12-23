# Plugin: Conformational Search

**Conformational Search** samples the potential energy surface of flexible molecules using RDKit's Distance Geometry with Experimental Torsion-Angle Preferences (ETKDG) method, minimizing and ranking low-energy conformers in an interactive results table with synchronized 3D preview.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.12.23 or earlier.** A salt, complex or dimer was searched with its fragments placed on top of each other. Discard those results; the search now asks for one fragment at a time.
>
> **Upgrade to v2026.12.23 if you used v2026.10.19 or earlier.** Earlier versions stopped optimizing each conformer after 200 steps. From about 50 atoms on, most were unfinished, energies were up to 35 kcal/mol too high and rank 1 was not always the best conformer. Repeat searches on such molecules.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Conformational_Search`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ Conformational Search...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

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

## Usage notes

The search uses the molecule selected at launch and ranks conformers by finite energies. Cancellation may wait for conformer generation to finish. Each conformer is optimized until it converges (up to 10000 steps); one that does not is listed last as "(not converged)", without a rank (2026.12.23). Large molecules take longer than before.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: All-Trans Optimizer](./Plugin-All-Trans-Optimizer) — straighten aliphatic chains
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — frame-by-frame interactive relaxation
- [Plugin: xTB Optimizer](./Plugin-xTB-Optimizer) — semi-empirical quantum geometry optimization

-----

*This page documents **Conformational Search v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
