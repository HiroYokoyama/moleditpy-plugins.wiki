# Plugin: VDW Radii Overlay

**VDW Radii Overlay** adds a 3D style that draws one merged, translucent van der Waals surface over the model, to show molecular volume and crowding.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/VDW_Radii_Overlay`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | 3D style `vdw_overlay`; settings in `Plugin ▸ VDW Radii Overlay` |
| Extra dependencies | None (uses PyVista, NumPy, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Using the style

Select **vdw_overlay** in the 3D style selector. The base model is drawn, and over it one surface that encloses all van der Waals spheres. Each part of the surface has the color of the nearest atom, including colors set with [Atom Colorizer](./Plugin-Atom-Colorizer).

-----

## 2. Settings

`Plugin ▸ VDW Radii Overlay` opens the settings. Changes apply at once and are saved.

| Setting | Default | Notes |
| :--- | :--- | :--- |
| Occupancy | 0.3 | Opacity of the surface (0 to 1) |
| Resolution (Å) | 0.125 | Grid spacing, 0.05 to 0.50. Smaller is smoother and slower |
| Base model | Default | **Default** is ball and stick; **Stick** shows the surface more clearly |

**Reset to Defaults** restores these values.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full catalogue
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — high-end materials and depth peeling
- [Plugin: Atom Colorizer](./Plugin-Atom-Colorizer) — custom coloring for atomic spheres

-----

*This page documents **VDW Radii Overlay v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
