# Plugin: Atom Colorizer

**Atom Colorizer** applies custom user-defined colors to individual atoms or atom selections directly within MoleditPy's 3D PyVista viewport, with colors persisting across project save and load sessions.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Atom_Colorizer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugins ▸ Atom Colorizer...` |
| Extra dependencies | None (uses NumPy, PyVista, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Custom atom coloring and selection

- **Selection mechanisms**: Select atoms by atom index list, by chemical element, or by direct clicking in the 3D viewport.
- **Color picker**: Standard RGB/HSV color picker or quick palette buttons to tint specific functional groups, coordination centers, or isotopic labels.
- **Resetting**: Revert selected atoms or the entire molecule back to standard CPK element colors.

-----

## 2. Project persistence

- **Session persistence**: Custom atom color mappings are saved directly into the `.pme` / `.pmeraw` project file via registered save and load handlers. Reopening the project restores your exact visual presentation.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Bond Colorizer](./Plugin-Bond-Colorizer) — apply custom colors to individual bonds
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — physically based materials and lighting

-----

*This page documents **Atom Colorizer v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
