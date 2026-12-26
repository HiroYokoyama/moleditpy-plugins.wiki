# Plugin: PubChem Structure Identifier

**PubChem Structure Identifier** identifies the currently open molecule by computing its standard InChIKey and querying the [PubChem REST API](https://pubchem.ncbi.nlm.nih.gov/) to retrieve common names, IUPAC names, molecular formulas, and molecular weights.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/PubChem_Structure_Identifier`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ PubChem Structure Identifier` |
| Extra dependencies | None (uses standard Python library, RDKit, and PySide6 from MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Identifying a molecule

1. Draw or load a structure in MoleditPy.
2. Select `Plugin ▸ PubChem Structure Identifier`.

The InChIKey is calculated on your computer from the 2D drawing, or from the 3D structure when there is no readable drawing. It is then sent to PubChem.

A window shows the common name, IUPAC name, formula, molecular weight, InChIKey and which structure was used (**Identified From**). **Copy Info** copies the names, formula, weight and InChIKey to the clipboard.

-----

## 2. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PubChem Name Resolver](./Plugin-PubChem-Name-Resolver) — search PubChem by name or CAS number
- [Plugin: Compound Info Report](./Plugin-Compound-Info-Report) — local calculation of physicochemical properties
- [Plugin: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — resolve systematic chemical names

-----

*This page documents **PubChem Structure Identifier v2026.12.27**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
