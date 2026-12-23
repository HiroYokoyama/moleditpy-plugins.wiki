# Plugin: PubChem Structure Identifier

**PubChem Structure Identifier** identifies the currently open molecule by computing its standard InChIKey and querying the [PubChem REST API](https://pubchem.ncbi.nlm.nih.gov/) to retrieve common names, IUPAC names, molecular formulas, and molecular weights.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.10.19 or earlier.** After a 2D edit without a new 3D conversion, the old compound was identified. The result window now shows which structure was used.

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

## 1. Key Features

- **InChIKey-based molecular identification**:
  - Automatically calculates the standard InChIKey locally via RDKit from the 2D drawing, or from the 3D structure when there is no readable drawing.
  - Queries PubChem's PUG-REST web service to find matching compound records.
- **Detailed property display dialog**:
  - Displays Common / Trivial Name, IUPAC Systematic Name, Molecular Formula, Exact Molecular Weight, and InChIKey in a clean dialog.
  - One-click **Copy Details** button formats all fields for research notes or lab notebooks.

-----

## 2. Typical Workflow

1. Draw or load any molecular structure in MoleditPy.
2. Select `Plugin ▸ PubChem Structure Identifier`.
3. The plugin calculates the InChIKey and queries PubChem in the background.
4. A details window displays the identified compound name, IUPAC name, formula, and weight.
5. Click **Copy Details** to paste the metadata into your report or lab notebook.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: PubChem Name Resolver](./Plugin-PubChem-Name-Resolver) — search PubChem by name or CAS number
- [Plugin: Compound Info Report](./Plugin-Compound-Info-Report) — local calculation of physicochemical properties
- [Plugin: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — resolve systematic chemical names

-----

*This page documents **PubChem Structure Identifier v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
