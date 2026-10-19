# Plugin: Dummy Atom Mode

**Dummy Atom Mode** introduces a dedicated dummy atom (`*` / wildcard, atomic number 0) tool to the 2D molecular editor and registers a toolbar action to place dummy atoms and anchor points.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Dummy_Atom_Mode`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | Registered on the plugin toolbar as `Dummy Atom *` |
| Extra dependencies | None (uses RDKit and PySide6 from MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Wildcard / dummy atom support**: Seamlessly maps `*` to RDKit atomic number 0, allowing users to draw attachment points, generic R-groups, polymer connection sites, or ghost-atom reference positions in 2D sketches.
- **Dedicated toolbar button**: Adds a toggleable `Dummy Atom *` action to MoleditPy's plugin toolbar that synchronizes with the 2D scene edit mode.
- **Custom CPK coloring**: Renders dummy atoms with a distinctive neutral gray color (`#808080`) in both 2D sketches and 3D PyVista viewports to differentiate them from standard elements.
- **Safe RDKit integration**: Wraps RDKit's C++ atom constructors safely to ensure dummy atoms do not crash downstream valence checkers.

-----

## 2. Typical Workflow

1. Click the **Dummy Atom \*** button on the toolbar (or press its associated shortcut if configured).
2. Click in the 2D sketcher to place dummy atoms or connect them to existing scaffolds.
3. Use the dummy atoms as connection anchors for templates, polymer repeating units, or quantum chemistry ghost centers.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Group Template](./Plugin-Group-Template) — attach predefined functional groups to anchors
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — assign custom labels and ghost atoms in 3D
- [Plugin: NICS Placer](./Plugin-NICS-Placer) — place ghost Bq atoms for NMR shielding tensors

-----

*This page documents **Dummy Atom Mode v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
