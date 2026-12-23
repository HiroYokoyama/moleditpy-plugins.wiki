# Plugin: PubChem Name Resolver

**PubChem Name Resolver** allows users to look up chemical structures by common name, IUPAC name, CAS registry number, or SMILES string via the [PubChem REST API](https://pubchem.ncbi.nlm.nih.gov/) and load them directly into MoleditPy.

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

## 1. Key Features

- **Multi-criteria compound search**:
  - **Auto (Name/CAS)**: Resolves trivial names (e.g. "Aspirin", "Caffeine"), IUPAC systematic nomenclature, and CAS numbers.
  - **SMILES**: Directly validates and resolves SMILES representations.
- **Candidate browser table**:
  - Displays returned results in a multi-column table showing Compound Name, Molecular Formula, and SMILES.
  - Allows selecting among matching isomers or related structures before importing.
- **Direct workspace import**:
  - Selecting a candidate loads it straight into MoleditPy's editor through the string importer pipeline.

-----

## 2. Typical Workflow

1. Open `Plugin ▸ PubChem Name Resolver`.
2. Type a chemical name or CAS number (e.g. `Ibuprofen`) into the search field and press **Enter** (or click **Search**). Names with `/`, such as `(+/-)-menthol`, are found too, and a server error is no longer shown as "Not found" (2026.12.24).
3. Review the candidate list in the table.
4. Select the desired compound and click **Load into MoleditPy**.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PubChem Structure Identifier](./Plugin-PubChem-Structure-Identifier) — identify the currently open molecule and fetch properties
- [Plugin: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — offline IUPAC name-to-structure converter
- [Plugin: DECIMER Image Importer](./Plugin-DECIMER-Image-Importer) — optical chemical structure recognition

-----

*This page documents **PubChem Name Resolver v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
