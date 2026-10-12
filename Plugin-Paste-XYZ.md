# Plugin: Paste XYZ

**Paste XYZ** allows users to paste raw Cartesian XYZ coordinate text directly from the clipboard into MoleditPy to instantly construct a new 3D molecule or merge into the scene.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Paste_XYZ`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `File ▸ Paste XYZ...` |
| Extra dependencies | None (uses RDKit and PyQt6 from the base MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Tolerant text parsing**: Automatically skips header lines, atom counts, energy comments, and blank lines. It extracts any rows formatted as `Element X Y Z` (e.g. `C  0.000  0.000  0.000`).
- **Clipboard auto-fetch**: Opening the dialog automatically grabs text from the system clipboard and places it in the input editor.
- **Topology reconstruction**: Automatically assigns 3D conformer coordinates and determines chemical bonds using standard covalent radii connectivity thresholds.
- **Quick validation**: Displays atom counts, detected elements, and checks whether coordinates are valid before importing into the workspace.

-----

## 2. Typical Workflow

1. Copy XYZ coordinates from a research paper, computational output log, or web database to your clipboard.
2. Select `File ▸ Paste XYZ...`.
3. The dialog automatically populates with the clipboard contents.
4. Review the parsed lines and click **OK** to load the 3D molecular structure into MoleditPy.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — direct in-app tabular and raw XYZ editing
- [Plugin: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw) — paste 2D/3D chemical drawings from ChemDraw
- [Plugin: OpenBabel Conversion Tool](./Plugin-OpenBabel-Conversion-Tool) — convert and import various molecular formats

-----

## Current behavior and data handling

For a multi-frame XYZ clipboard entry, only the first frame is pasted. Atom-count declarations and finite Cartesian coordinates are validated before importing; malformed or negative counts do not replace the current structure.

-----

*This page documents **Paste XYZ v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
