# Plugin: Paste from ChemDraw

**Paste from ChemDraw** enables direct copying and pasting of chemical structures from PerkinElmer ChemDraw directly into MoleditPy via the system clipboard using native ChemDraw clipboard formats (`MDLCT` / `MDLSK`).

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.12.23 or earlier.** Radicals were lost, and some charges could be skipped. Check pasted radicals and molecules with several charges.
>
> **Upgrade to v2026.12.23 if you used v2026.10.19 or earlier.** In earlier versions two or more charges could land on the wrong atoms when the clipboard text had no line breaks (nitrobenzene became N(+1) O(+1)). Check the charges of pasted nitro compounds, zwitterions and salts.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Paste_from_ChemDraw`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL (requires ChemDraw on clipboard source) |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Edit ▸ Paste from ChemDraw` (`Ctrl+Shift+V`) |
| Extra dependencies | None (uses RDKit, PySide6 from base MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Direct ChemDraw clipboard integration**: Intercepts ChemDraw's binary/text clipboard MIME formats (`MDLCT`, `application/x-qt-windows-mime;value="MDLCT"`, `MDLSK`) to faithfully import 2D chemical drawings.
- **Convenient keyboard shortcut**: Bound to `Ctrl+Shift+V` so you can copy in ChemDraw and immediately paste in MoleditPy.
- **2D-to-3D automatic translation**: Translates ChemDraw 2D coordinates and bond stereo configurations into MoleditPy's internal RDKit representation and generates initial clean 3D conformers ready for optimization.
- **Atom and bond property preservation**: Preserves formal charges, bond orders (single, double, triple, aromatic), and heteroatom identity.

-----

## 2. Typical Workflow

1. In ChemDraw, select any molecule or reaction fragment and press `Ctrl+C`.
2. Switch to MoleditPy and press `Ctrl+Shift+V` (or select `Edit ▸ Paste from ChemDraw`).
3. The chemical structure appears instantly in MoleditPy, converted into a clean editable 3D structure.

-----

## Usage notes

Pasting preserves wedge and hashed-bond stereochemistry from ChemDraw.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Paste XYZ](./Plugin-Paste-XYZ) — paste Cartesian coordinate text from clipboard
- [Plugin: DECIMER Image Importer](./Plugin-DECIMER-Image-Importer) — recognize chemical structures from bitmap images
- [Plugin: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — resolve chemical names into structures

-----

*This page documents **Paste from ChemDraw v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
