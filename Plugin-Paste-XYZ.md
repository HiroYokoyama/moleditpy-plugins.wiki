# Plugin: Paste XYZ

**Paste XYZ** builds a 3D molecule from XYZ coordinate text that you paste into a dialog.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Paste_XYZ`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Paste XYZ...` |
| Extra dependencies | None (uses RDKit and PySide6 from the base MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Pasting coordinates

1. Copy XYZ coordinates to the clipboard.
2. Choose `File ▸ Paste XYZ...`.
3. Paste the text into the box (`Ctrl+V`) and press **Load**.

The new molecule replaces the current drawing and molecule. If there are unsaved changes, MoleditPy first asks whether to save them. The pasted molecule belongs to no file yet, so the next save asks for a name.

-----

## 2. What is read

- Rows of the form `Element X Y Z`. Header lines, comments, prose and blank lines are skipped. A row that looks like an atom but has unreadable or non-finite coordinates stops the import with a message.
- If the first line gives an atom count, only that many atoms are read, so only the first frame of multi-frame text is pasted. If fewer rows are found, you are asked whether to load them anyway.
- Ghost and unknown labels (for example `Bq` or `X`) become dummy atoms.

-----

## 3. Bonds and charge

Bonds and bond orders are determined from the geometry. As in **File > Open**, charge 0 is tried first and a charge prompt opens if it does not fit. The prompt's **Skip chemistry** button estimates bonds from distances only. Distances are also used for ghost atoms and for metals that RDKit cannot give bond orders. The app's XYZ import settings apply.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — direct in-app tabular and raw XYZ editing
- [Plugin: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw) — paste 2D/3D chemical drawings from ChemDraw
- [Plugin: OpenBabel Conversion Tool](./Plugin-OpenBabel-Conversion-Tool) — convert and import various molecular formats

-----

*This page documents **Paste XYZ v2026.12.26**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
