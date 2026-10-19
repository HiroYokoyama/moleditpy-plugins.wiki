# Plugin: Bond Colorizer

**Bond Colorizer** allows custom coloring of chemical bonds in MoleditPy's 3D viewport, selecting bonds by index or connecting atom pairs, with settings preserved in the project file.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Bond_Colorizer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugins ▸ Bond Colorizer...` |
| Extra dependencies | None (uses NumPy, PyVista, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Bond selection and coloring

- **Targeting bonds**: Select bonds by internal bond index or by specifying the two bonded atom indices ($A-B$).
- **Color choices**: Apply custom solid colors or highlight key linkages such as coordinating bonds, scissile bonds in reaction pathways, or hydrogen bonding contacts.
- **Resetting**: Revert colored bonds back to default half-and-half element colors.

-----

## 2. Project persistence

- **Saved state**: Bond color customizations are stored in the `.pme` / `.pmeraw` session file via registered save and load handlers.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Atom Colorizer](./Plugin-Atom-Colorizer) — custom coloring for atom spheres
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — advanced graphics and lighting

-----

*This page documents **Bond Colorizer v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
