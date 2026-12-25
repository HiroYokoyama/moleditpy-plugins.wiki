# Plugin: PubChem Name Resolver

**PubChem Name Resolver** looks up a structure by common name, IUPAC name or CAS number in [PubChem](https://pubchem.ncbi.nlm.nih.gov/) and loads it into MoleditPy. A SMILES string can also be entered.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/PubChem_Name_Ressolver`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ PubChem Name Resolver` |
| Extra dependencies | `requests` (uses RDKit and PySide6 from MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Searching

1. Open `Plugin ▸ PubChem Name Resolver`.
2. Choose the input type:
   - **Auto (Name/CAS)** (default): searches PubChem. Names with `/`, such as `(+/-)-menthol`, are found too.
   - **SMILES**: checks the SMILES on your computer. Nothing is sent to PubChem.
3. Type the query and press **Enter** (or **Search Online**).
4. Select a row in the table (**Name/Synonym**, **Formula**, **SMILES**) and press **Load to 2D Editor**.

-----

## 2. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PubChem Structure Identifier](./Plugin-PubChem-Structure-Identifier) — identify the currently open molecule and fetch properties
- [Plugin: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — offline IUPAC name-to-structure converter
- [Plugin: DECIMER Image Importer](./Plugin-DECIMER-Image-Importer) — optical chemical structure recognition

-----

*This page documents **PubChem Name Resolver v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
