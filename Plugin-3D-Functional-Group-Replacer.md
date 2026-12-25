# Plugin: 3D Functional Group Replacer

**3D Functional Group Replacer** is an interactive 3D molecular editing plugin that allows substituting any selected atom (such as a hydrogen or terminal group) with common functional groups in 3D space with automatic bond alignment and constrained force-field relaxation.

| | |
| :--- | :--- |
| Repository | [`moleditpy_3d_functional_group_replacer`](https://github.com/HiroYokoyama/moleditpy_3d_functional_group_replacer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ 3D Functional Group Replacer...` |
| Extra dependencies | `rdkit`, `PySide6` |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Interactive 3D Picking by Default**:
  - Click any atom in the 3D viewport to select it as the target for replacement without needing to memorize atom index numbers.
- **Native 3D Selected Atom Label**:
  - Automatically displays a yellow point label (`"1"`) pinned to the selected atom in the 3D scene (identical to MoleditPy's native 3D geometry editing tools). Deselecting, replacing, or closing cleans up the label.
- **70+ Curated Functional Groups**:
  - Spans 7 categories: Alkyl & Aliphatic, Alkenyl & Alkynyl, Aryl & Heteroaryl, Oxygen & Carbonyl, Nitrogen & Amine, Halogen, and Sulfur, Phosphorus & Boron.
  - Attachment point `[*:1]` dynamically bonds to the target atom's neighbor while preserving all existing connectivity and remaining neighbors.
- **Real-Time Search by Name, Abbreviation or SMILES**:
  - Filter groups instantly by category dropdown or by typing in the search box (e.g. `phenyl`, `amino`, `nitrile`, shorthand like `CF3`, `COOH`, `OMe`, `tBu`, or SMILES like `c1ccccc1`, `C(=O)O`, `C#N`).
- **Constrained Force-Field Relaxation**:
  - Aligns the replacement group along the original bond vector at the group's own bond length, turns it to the orientation with the most clearance, and performs constrained **MMFF94 / UFF force field minimization**, optimizing the added group while holding the parent molecule rigid. Other molecules in the structure repel the group.
- **Full Undo/Redo & State Persistence**:
  - Pushes checkpoints to MoleditPy's undo stack (`Ctrl+Z`) and preserves settings between sessions.

-----

## 2. Typical Workflow

1. Open a molecule and choose `3D Edit ▸ 3D Functional Group Replacer...`.
2. Choose the group with **Category**, **Search** and **Group**.
3. Choose the target. **Replace terminal hydrogen** is on by default. Click a hydrogen to choose its bond direction, or click a heavy atom to target its terminal hydrogen with the lowest atom index. If the heavy atom has no terminal hydrogen but a free valence (for example a radical left after deleting its C-H bond in the Bond or XYZ Editor), the group is bonded to it, pointing away from its neighbors. If it has neither, the status bar says so.
4. To replace the clicked atom itself, turn **Replace terminal hydrogen** off. Replacing a heavy atom removes its terminal hydrogens too.
5. With **Click mode** set to **Click to select**, click the target and press **Replace Selected Atom**. With **Click to replace**, each click applies the group at once. Changing the click mode or the hydrogen option clears the selection.
6. Keep **Relax group 3D geometry (MMFF/UFF force field)** on to relax the new group. Each replacement can be undone with **Ctrl+Z**.

The group, click mode, hydrogen and relaxation settings are saved in `settings.json`.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Group Template](./Plugin-Group-Template) — 2D substituent abbreviations palette
- [Plugin: Bond Editor](./Plugin-Bond-Editor) — table-based bond length and order editing
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — Cartesian coordinate table editor

-----

*This page documents **3D Functional Group Replacer v2.1.3**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
