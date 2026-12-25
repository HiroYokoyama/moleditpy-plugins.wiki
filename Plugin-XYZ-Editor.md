# Plugin: XYZ Editor

**XYZ Editor** shows the atoms of the 3D structure in a table of symbols and X, Y, Z coordinates. You can edit them, and the table selection is linked to the 3D view.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/XYZ_Editor`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ XYZ Editor...` |
| Extra dependencies | None (uses RDKit, NumPy, PyVista, PySide6 from MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Selecting atoms

Open `3D Edit ▸ XYZ Editor...`.

- Click an atom in the 3D view to select its row, or select rows to highlight the atoms in yellow. Hold **Ctrl** to add to the selection.
- **Select whole molecule on 3D click**: one click selects the whole connected fragment, such as a ligand or a solvent molecule.
- **Box Selection**: drag a rectangle in the 3D view. Camera rotation is off while it is on.
- **Unselect** clears the selection.

-----

## 2. Editing the table

Table edits take effect only when you press **Apply to View**.

- Edit coordinates (finite numbers only) and symbols. A symbol that is not an element, such as `Ag*`, is kept as a custom label and saved with the project.
- **Add Atom** adds a row.
- **Remove Selected** (or the **Delete** key) removes rows.

If the molecule changes outside the editor, the table reloads and unapplied edits are lost.

-----

## 3. Editing the molecule

These act on the molecule immediately.

- **Adjust H**: adds missing hydrogens and removes excess ones, on the selected atoms or the whole molecule. It also gives a hydrogen back to a radical left by a deleted C-H bond, and removes a detached hydrogen still at bonding distance. All radicals in scope are saturated, so select only the atoms you want to change.
- **Duplicate**: copies the selected atoms (or the whole molecule) with the **Offset** in X, Y and Z.
- **Delete Atoms**: deletes the selected atoms and their bonds, together with any pending table edits.

-----

## 4. Export

- **Save as XYZ...** writes the table to a `.xyz` file.
- **Copy to Clipboard** copies the same XYZ text.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Paste XYZ](./Plugin-Paste-XYZ) — import Cartesian coordinates from clipboard
- [Plugin: Bond Editor](./Plugin-Bond-Editor) — table-based bond length and order editing
- [Plugin: Charge Editor](./Plugin-Charge-Editor) — assign per-atom formal charges and radical states

-----

*This page documents **XYZ Editor v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
