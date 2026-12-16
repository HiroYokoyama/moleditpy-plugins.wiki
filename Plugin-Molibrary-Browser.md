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

Install `molibrary_plugin.py`, start the Molibrary server and configure its URL (default `http://127.0.0.1:5000`). Choose text, substructure or similarity search and import a result. Network searches run in worker threads. Closing the browser cancels delayed requests and waits for active requests to finish before their widgets are destroyed.

Search terms and query structures are sent to the configured server. Check the endpoint and data handling when using a shared server. See [compatibility and security](./Compatibility-and-Security).

-----

*This page documents **Molibrary Browser v2.0.1**, and was last updated on 2026-12-16. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
