# Plugin: 3D Functional Group Replacer

**3D Functional Group Replacer** is an interactive 3D molecular editing plugin that allows substituting any selected atom (such as a hydrogen or terminal group) with common functional groups in 3D space with automatic bond alignment and constrained force-field relaxation.

| | |
| :--- | :--- |
| Repository | [`moleditpy_3d_functional_group_replacer`](https://github.com/HiroYokoyama/moleditpy_3d_functional_group_replacer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `3D Edit ▸ 3D Functional Group Replacer...` |
| Extra dependencies | `rdkit`, `PyQt6` |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Interactive 3D Picking by Default**:
  - Click any atom in the 3D viewport to select it as the target for replacement without needing to memorize atom index numbers.
- **Native 3D Selected Atom Label**:
  - Automatically displays a yellow point label (`"1"`) pinned to the selected atom in the 3D scene (identical to MoleditPy's native 3D geometry editing tools). Deselecting, replacing, or closing cleans up the label.
- **60+ Curated Functional Groups**:
  - Spans 7 categories: Alkyl & Aliphatic, Alkenyl & Alkynyl, Aryl & Heteroaryl, Oxygen & Carbonyl, Nitrogen & Amine, Halogen, and Sulfur, Phosphorus & Boron.
  - Attachment point `[*:1]` dynamically bonds to the target atom's neighbor while preserving all existing connectivity and remaining neighbors.
- **Real-Time Search by Name, Abbreviation or SMILES**:
  - Filter groups instantly by category dropdown or by typing in the search box (e.g. `phenyl`, `amino`, `nitrile`, shorthand like `CF3`, `COOH`, `OMe`, `tBu`, or SMILES like `c1ccccc1`, `C(=O)O`, `C#N`).
- **Constrained Force-Field Relaxation**:
  - Aligns the replacement group along the original bond vector at the group's own bond length, turns it to the orientation with the most clearance, and performs constrained **MMFF94 / UFF force field minimization**, optimizing the added group while holding the parent molecule rigid.
- **Full Undo/Redo & State Persistence**:
  - Pushes checkpoints to MoleditPy's undo stack (`Ctrl+Z`) and preserves settings between sessions.

-----

## 2. Typical Workflow

1. Open a molecule and choose `3D Edit ▸ 3D Functional Group Replacer...`.
2. Choose the desired group using the category and search controls.
3. **Replace terminal hydrogen** starts checked. Click an explicit hydrogen to choose its bond direction, or a heavy atom to target an attached terminal hydrogen. A missing explicit terminal hydrogen is reported.
4. Uncheck this option to replace the clicked atom itself; replacing a heavy atom removes its attached terminal hydrogens too.
5. In **Click to select**, pick the target and press **Replace Selected Atom**. In **Click to replace**, each viewport click immediately applies the chosen group.
6. Keep **Relax group 3D geometry (MMFF/UFF)** enabled for relaxation with the parent molecule fixed. Each replacement can be undone with **Ctrl+Z**.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Group Template](./Plugin-Group-Template) — 2D substituent abbreviations palette
- [Plugin: Bond Editor](./Plugin-Bond-Editor) — table-based bond length and order editing
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — Cartesian coordinate table editor

-----

## Current behavior and data handling

**Replace terminal hydrogen** is checked by default. Clicking a heavy atom targets its attached terminal hydrogen with the lowest atom index; the heavy atom stays in place. Click an explicit hydrogen to choose its bond direction, or uncheck the option to replace the clicked atom itself.

**Click to select** marks the target for **Replace Selected Atom**; **Click to replace** immediately applies the selected group on each viewport click. Changing the mode or hydrogen option clears the selection. Category/group, click mode, hydrogen targeting and relaxation preferences are saved in companion `settings.json`, preserved during plugin updates, and not overwritten by project loading or File > New.

-----

*This page documents **3D Functional Group Replacer v1.0.0**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
