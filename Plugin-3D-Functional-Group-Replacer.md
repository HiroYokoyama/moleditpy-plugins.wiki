# Plugin: 3D Functional Group Replacer

**3D Functional Group Replacer** is an interactive, high-precision 3D molecular editing plugin that allows substituting any selected atom (such as a hydrogen or terminal group) with common functional groups in 3D space with automatic bond alignment and constrained force-field relaxation.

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
- **Physically Realistic 3D Conformation**:
  - Aligns the replacement group along the original bond vector at the group's own bond length, turns it to the orientation with the most clearance, and performs constrained **MMFF94 / UFF force field minimization**, optimizing the added group while holding the parent molecule rigid.
- **Full Undo/Redo & State Persistence**:
  - Pushes checkpoints to MoleditPy's undo stack (`Ctrl+Z`) and preserves settings between sessions.

-----

## 2. Typical Workflow

1. Open a molecule in MoleditPy and enter the **3D View**.
2. Open `3D Edit ▸ 3D Functional Group Replacer...`.
3. Click an atom in the 3D viewport (e.g., a hydrogen atom). Selecting a heavy atom, such as the carbon of a methyl group, replaces it together with its hydrogens.
4. Select a category or search for the desired functional group in the dropdown list.
5. Keep **Relax group 3D geometry (MMFF/UFF)** enabled for optimized geometry.
6. Click **Replace Selected Atom**.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Group Template](./Plugin-Group-Template) — 2D substituent abbreviations palette
- [Plugin: Bond Editor](./Plugin-Bond-Editor) — table-based bond length and order editing
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — Cartesian coordinate table editor

-----

*This page documents **3D Functional Group Replacer v0.9.0**, and was last updated on 2026-09-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
