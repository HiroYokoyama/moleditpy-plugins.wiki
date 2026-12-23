# Plugin: Paste XYZ

**Paste XYZ** allows users to paste raw Cartesian XYZ coordinate text directly from the clipboard into MoleditPy to instantly construct a new 3D molecule or merge into the scene.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.12.23 or earlier.** Rows that could not be read, as in text copied from a PDF, were left out without a message, so atoms could be missing. Check the number of atoms.
>
> **Upgrade to v2026.12.23 if you used v2026.10.19 or earlier.** Earlier versions loaded pasted ions as neutral molecules with only single bonds, without asking for the charge. Check the charge and multiplicity of input files made from them.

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

## 1. Key Features

- **Tolerant text parsing**: Automatically skips header lines, atom counts, energy comments, and blank lines. It extracts any rows formatted as `Element X Y Z` (e.g. `C  0.000  0.000  0.000`).
- **Clipboard auto-fetch**: Opening the dialog automatically grabs text from the system clipboard and places it in the input editor.
- **Topology reconstruction**: Automatically assigns 3D conformer coordinates and determines chemical bonds using standard covalent radii connectivity thresholds. As in File > Open, charge 0 is tried first and the charge prompt opens when it does not fit; the app's XYZ import settings apply (2026.12.23).
- **Quick validation**: Displays atom counts, detected elements, and checks whether coordinates are valid before importing into the workspace.

-----

## 2. Typical Workflow

1. Copy XYZ coordinates from a research paper, computational output log, or web database to your clipboard.
2. Select `File ▸ Paste XYZ...`.
3. The dialog automatically populates with the clipboard contents.
4. Review the parsed lines and click **OK** to load the 3D molecular structure into MoleditPy.

-----

## Usage notes

For multi-frame XYZ clipboard text, the first frame is pasted. The declared atom count must match the coordinate records, and coordinates must be finite.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — direct in-app tabular and raw XYZ editing
- [Plugin: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw) — paste 2D/3D chemical drawings from ChemDraw
- [Plugin: OpenBabel Conversion Tool](./Plugin-OpenBabel-Conversion-Tool) — convert and import various molecular formats

-----

*This page documents **Paste XYZ v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
