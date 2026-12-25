# Plugin: Molecule Comparator

**Molecule Comparator** overlays several 3D structures, aligns them to a reference and reports the Root Mean Square Deviation (RMSD) of each.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Molecule_Comparator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Molecule Comparator` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Loading structures

- **Add Current**: takes the molecule in the main window (it needs 3D coordinates; convert it first otherwise).
- **Load File...**: several files at once, as `.mol`, `.sdf`, `.pdb`, `.xyz` or `.mol2`. Every record of an SDF is loaded, and a file with an unfamiliar extension is tried as XYZ.
- **Drag and drop**: drop structure files onto the window.
- **XYZ**: read through the main window's own importer first, so headerless, commented, mis-counted, multi-frame and non-UTF-8 files it accepts load here too. Bonds are estimated from the geometry. Files that cannot be read are listed in one summary.

The first molecule in the list is the reference. **Set as Ref** makes the selected one the reference. **Remove** takes a molecule out of the list.

-----

## 2. Alignment and RMSD

Choose the **Method**, then press **Align & Calculate RMSD**. A running alignment can be stopped.

- **Substructure (MCS)** (default): matches atoms through the maximum common substructure and applies a rigid-body fit.
- **Atom IDs**: matches atoms by their index.
- **Ignore Hydrogens**: leaves hydrogens out of the RMSD.
- **Matched atoms**: With the Substructure (MCS) method, the results table, Copy Results and the CSV export show how many atoms the common substructure covers, for example `72/74`. The search first requires matching valences and bond orders. Structures without hydrogens (X-ray models before hydrogen placement, XYZ imports) come out of bond perception with radicals and different bond orders, and that strict search can shrink to a few atoms. When it covers less than half of the smaller molecule, the plugin searches again comparing only elements and connectivity and keeps the larger match, marked `(loose)`. A match below 50% is flagged with a warning mark and a dialog, because the RMSD of such a small fragment does not describe the whole molecule.

-----

## 3. Display

- Each molecule is drawn in its own color. Change it with **Pick Color...**, and set **Scope** to **Carbon Only** (default) or **All Atoms**.
- **Global Style** is CPK, Ball and Stick, Sticks (default) or Wireframe. **Enable Lighting in Wireframe** affects the Wireframe style. **Redraw** draws the overlay again.

-----

## 4. Results and export

- **Copy Results** copies the results table. **Save Results...** writes it as CSV or text.
- **Export as PNG...** saves the 3D view, with an optional transparent background.
- Right-click a row in the results table to export that molecule's aligned coordinates as MOL or XYZ.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Symmetry Analyzer](./Plugin-Symmetry-Analyzer) — molecular symmetry analysis
- [Plugin: Conformational Search](./Plugin-Conformational-Search) — generate conformer ensembles

-----

*This page documents **Molecule Comparator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
