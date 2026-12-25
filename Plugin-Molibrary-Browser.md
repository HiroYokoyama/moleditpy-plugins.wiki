# Plugin: Molibrary Browser

Search a local Molibrary server by text/name, substructure or similarity and import a selected compound into MoleditPy. The plugin and separate server communicate over HTTP.

| | |
| :--- | :--- |
| Repository | [chem_db_web](https://github.com/HiroYokoyama/chem_db_web) |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| Supported Python | `>=3.9, <3.15` (the separate server requires Python 3.10+) |
| Menu location | `Database ▸ Molibrary` |
| Extra dependencies | Host PySide6 and RDKit; run the separate server |
| First-party plugin license | LGPL-3.0-or-later; the separate server remains GPLv3 |

Install `molibrary_plugin.py` and start the Molibrary server. Enter its URL in the **Server** box (default `http://127.0.0.1:5000`); it is saved between sessions.

- **Search Mode**: **Text**, **Exact (InChI Key)**, **Substructure / Fragment** or **Similarity** (with a **Threshold**, default 0.50). **Current Molecule** searches with the molecule open in MoleditPy, and **All** lists every compound.
- **Load into MoleditPy** imports the selected compound's structure into the 2D editor. **Open in Browser** (or double-click) shows its page on the server.
- **Add New Entry** adds a compound to the server, pre-filled with the current molecule.

Search terms and query structures are sent to the configured server. Check the endpoint and data handling when using a shared server. See [compatibility and security](./Compatibility-and-Security).

-----

*This page documents **Molibrary Browser v2.0.1**, and was last updated on 2026-12-16. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
