# Plugin: Paste from ChemDraw

**Paste from ChemDraw** pastes a structure copied in ChemDraw into MoleditPy's 2D editor, using ChemDraw's clipboard formats (`MDLCT` / `MDLSK`).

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

## 1. Pasting

1. In ChemDraw, select the structure and press `Ctrl+C`.
2. In MoleditPy, press `Ctrl+Shift+V` or choose `Edit ▸ Paste from ChemDraw`.

The structure is added to the 2D drawing at the center of the view, next to what is already there. Atoms, formal charges, radicals, bond orders (aromatic rings are drawn with alternating bonds) and wedge and hashed bonds are kept. No 3D structure is made; convert it in MoleditPy as usual. Clipboard text that contains a MOL block is also accepted.

The plugin was developed with ChemDraw 25.5.

-----

## 2. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Paste XYZ](./Plugin-Paste-XYZ) — paste Cartesian coordinate text from clipboard
- [Plugin: DECIMER Image Importer](./Plugin-DECIMER-Image-Importer) — recognize chemical structures from bitmap images
- [Plugin: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — resolve chemical names into structures

-----

*This page documents **Paste from ChemDraw v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
