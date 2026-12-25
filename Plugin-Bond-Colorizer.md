# Plugin: Bond Colorizer

**Bond Colorizer** sets your own colors for selected bonds in MoleditPy's 3D view. The colors are saved in the project file.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Bond_Colorizer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Bond Colorizer` |
| Extra dependencies | None (uses NumPy, PyVista, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Coloring bonds

1. Open the window. It switches the 3D view to **3D Select** mode.
2. Click the atoms at both ends of each bond. The bonds appear as atom pairs such as `0-1, 2-3`. You can also enter bond IDs (starting at 0) in the first box.
3. Pick a color with **Choose Color** (red at first) and click **Apply Color**.

**Reset to Default Bond Color** removes the color from every bond. Closing the window clears the selection and restores the previous 3D mode.

-----

## 2. Saving

Colors are saved in the `.pmeprj` project file and restored when you reopen it. `File ▸ New` clears them.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Atom Colorizer](./Plugin-Atom-Colorizer) — custom coloring for atom spheres
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — advanced graphics and lighting

-----

*This page documents **Bond Colorizer v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
