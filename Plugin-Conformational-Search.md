# Plugin: Conformational Search

**Conformational Search** searches the conformations of flexible molecules with RDKit's ETKDG method, optimizes them with a force field and ranks them by energy, with a 3D preview.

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

## 1. Sampling and minimization

The plugin searches the molecule that is in the editor when you press **Run Search**. It needs 3D coordinates and should have explicit hydrogens. Molecules made of separate fragments (salts, complexes, dimers) are refused.

| Setting | Notes |
| :--- | :--- |
| **Force Field** | MMFF94 or UFF. Starts from MoleditPy's global setting |
| **Conformers** | Number of conformers to generate (1–1000, default 30) |

Conformers are generated with ETKDG, which uses experimental torsion-angle preferences. Each is then optimized until it converges (up to 10000 steps). Large molecules take a while.

-----

## 2. Running and stopping

The search runs in the background with a progress bar. **Stop** keeps the conformers optimized so far. It may wait for the current generation step to finish.

-----

## 3. Results and 3D preview

The table lists **Rank** and **Energy (kcal/mol)**, lowest first. A conformer that did not converge is listed last as "(not converged)", without a rank. Conformers with nearly equal energies are shown once; turn on **Show All Conformers (ignore energy redundancy)** to see all of them.

Select a row to preview that conformer in the 3D view. **Close** keeps the previewed conformer as an undo step. **Esc** restores the geometry from before the search.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: All-Trans Optimizer](./Plugin-All-Trans-Optimizer) — straighten aliphatic chains
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — frame-by-frame interactive relaxation
- [Plugin: xTB Optimizer](./Plugin-xTB-Optimizer) — semi-empirical quantum geometry optimization

-----

*This page documents **Conformational Search v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
