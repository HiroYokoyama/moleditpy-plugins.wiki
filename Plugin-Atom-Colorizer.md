# Plugin: Atom Colorizer

**Atom Colorizer** sets your own colors for selected atoms in MoleditPy's 3D view. The colors are saved in the project file.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Atom_Colorizer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Atom Colorizer` |
| Extra dependencies | None (uses NumPy, PyVista, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Coloring atoms

1. Open the window. It switches the 3D view to **3D Select** mode.
2. Click atoms in the 3D view. Their indices (starting at 0) appear in the **Selection** box. You can also type them there.
3. Pick a color with **Choose Color** (red at first) and click **Apply Color**.

**Reset to Element Colors** returns every atom to its element color. Closing the window clears the selection and restores the previous 3D mode.

-----

## 2. Saving

Colors are saved in the `.pmeprj` project file and restored when you reopen it. `File ▸ New` clears them.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Bond Colorizer](./Plugin-Bond-Colorizer) — apply custom colors to individual bonds
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — physically based materials and lighting

-----

*This page documents **Atom Colorizer v2026.12.26**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
