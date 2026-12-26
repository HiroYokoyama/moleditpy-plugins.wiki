# Plugin: Symmetry Analyzer

**Symmetry Analyzer** finds the point group of a molecule with `pymatgen` and symmetrizes slightly distorted 3D structures to that group.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Symmetry_Analyzer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ Symmetrize...` |
| Extra dependencies | `pymatgen` (`pip install pymatgen`) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Point group analysis

Open **3D Edit ▸ Symmetrize...** with a molecule that has 3D coordinates and only real elements.

1. Set **Min Tol (Å)** (default 0.01) and **Max Tol (Å)** (default 0.5). The plugin tests tolerances in this range. Above about 0.7 Å, distinct atoms merge and the results are not meaningful.
2. Press **Analyze (Scan)**. The button becomes **Stop** during the scan; stopping still reports what was found.
3. **Likely Point Groups** lists each group with the tolerance range that gives it, such as $C_{2v}$ or $T_d$. A nearly symmetric structure shows its higher group at looser tolerances.
4. **Symmetry Operations** lists the operations of the selected group. Select one or more to draw the axes, planes or inversion center in the 3D view. **Operation Details** shows the matrix.

-----

## 2. Symmetrizing the structure

Select a group and press **Symmetrize Detected**. The atoms are averaged over the group's operations, and the result can be undone. There is no preview. Symmetrizing before a quantum chemistry calculation lets the program use the symmetry.

If you change the molecule after a scan, run **Analyze (Scan)** again. If some atoms cannot be matched to a symmetry partner, the plugin asks before applying, because the result may scramble the geometry.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Molecule Comparator](./Plugin-Molecule-Comparator) — structural alignment and RMSD calculation
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — axis and isometric views, rotation, zoom and saved views

-----

*This page documents **Symmetry Analyzer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
