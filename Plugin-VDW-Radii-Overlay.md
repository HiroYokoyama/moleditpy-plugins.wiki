# Plugin: VDW Radii Overlay

**VDW Radii Overlay** renders a unified, merged van der Waals surface envelope around molecular models as a selectable 3D rendering style in MoleditPy's PyVista viewer, enabling immediate inspection of molecular volume and steric crowding.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/VDW_Radii_Overlay`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | Selectable via the **3D Rendering Style** dropdown |
| Extra dependencies | None (uses PyVista, NumPy, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Unified van der Waals surface envelope

Unlike space-filling CPK displays that draw disconnected, intersecting spheres:
- **Merged union mesh**: Evaluates a smooth union surface enclosing all atomic van der Waals spheres, producing a seamless molecular boundary.
- **Translucent overlay**: Rendered as a semi-transparent outer skin over the ball-and-stick model, allowing simultaneously viewing internal bond topology and external steric volume.

-----

## 2. Access and controls

- **3D style selector**: Available directly within the 3D rendering style dropdown on the main interface toolbar—no separate dialog needed.
- **Steric clash inspection**: Instantly reveals solvent-accessible crevices, binding pocket occupancy, and inter-ligand steric crowding.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full catalogue
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — high-end materials and depth peeling
- [Plugin: Atom Colorizer](./Plugin-Atom-Colorizer) — custom coloring for atomic spheres

-----

*This page documents **VDW Radii Overlay v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
