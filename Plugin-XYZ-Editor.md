# Plugin: XYZ Editor

**XYZ Editor** provides a comprehensive table-based inspector and editor for Cartesian atomic coordinates, element symbols, custom labels, and ghost atoms, with interactive two-way synchronization with MoleditPy's 3D viewport.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.12.23 or earlier.** 3D constraints kept their old atom numbers after atoms were deleted, so a constrained optimization could hold the wrong atoms. Repeat such optimizations.
>
> **Upgrade to v2026.12.23 if you used v2026.12.10 or earlier.** In earlier versions **Adjust H** saturated complete rings with an aromatic N-H (indole became octahydroindole), and changing or deleting a ring atom could turn aromatic rings into single bonds with radicals. Load the original file again for such structures.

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

## 1. Key Features

- **Bidirectional 3D viewport selection**:
  - Clicking any atom in the 3D viewport highlights and scrolls to its corresponding row in the table.
  - Selecting rows in the table instantly places a visual halo/glyph over the atoms in the 3D viewport.
  - **Box selection mode**: Drag a rectangular marquee across the 3D viewport to select multiple atoms at once.
  - **Whole fragment selection**: Check "Select whole molecule on 3D click" to select entire covalently-bonded components (e.g. ligands, solvents, counter-ions) with a single click.
- **Coordinate & symbol editing**:
  - Edit X, Y, Z coordinates directly in the table with floating-point precision.
  - Modify element symbols or specify custom labels (e.g. ghost atoms, labeled dummy centers).
  - Click **Apply to View** to commit table modifications back to the active 3D model.
- **Immediate structural transformations**:
  - **Adjust H**: Intelligently adds missing hydrogens with realistic 3D geometries or removes excess hydrogens from selected atoms (or the whole structure). An atom left as a radical by a deleted C-H bond gets its hydrogen back, and the detached hydrogen still sitting at bonding distance is removed rather than duplicated. Note that any radical atom in scope is saturated, so select only the atoms you want adjusted.
  - **Duplicate with offset**: Clone selected atoms or the whole molecule with user-defined $\Delta X, \Delta Y, \Delta Z$ coordinate translations.
  - **Delete Atoms**: Immediately remove chosen atoms and clean up dangling bonds.
- **Import / Export**:
  - **Save as XYZ...**: Export the edited table directly as a standard `.xyz` file.
  - **Copy to Clipboard**: Quick tab-delimited copying for spreadsheets or script inputs.

-----

## 2. Typical Workflow

1. Open `3D Edit ▸ XYZ Editor...`.
2. Inspect the table listing atom index, symbol, and Cartesian coordinates $(X, Y, Z)$.
3. Select an atom directly in the 3D view or click rows in the table.
4. Tweak coordinates, adjust hydrogens, or duplicate fragments.
5. Click **Apply to View** to update the MoleditPy 3D scene.

-----

## Usage notes

Coordinate edits preserve the molecule’s atom properties and require finite values. Reload the table if atom indices change.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Paste XYZ](./Plugin-Paste-XYZ) — import Cartesian coordinates from clipboard
- [Plugin: Bond Editor](./Plugin-Bond-Editor) — table-based bond length and order editing
- [Plugin: Charge Editor](./Plugin-Charge-Editor) — assign per-atom formal charges and radical states

-----

*This page documents **XYZ Editor v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
