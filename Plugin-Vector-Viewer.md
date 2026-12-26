# Plugin: Vector Viewer

**Vector Viewer** draws a vector you enter, such as a dipole moment or an electric field, as an arrow on the molecule in the 3D view.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Vector_Viewer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Vector Viewer` |
| Extra dependencies | None (uses NumPy, PySide6, PyVista from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Entering a vector

Paste three components ($v_x, v_y, v_z$), separated by spaces or commas, and click **Update View** or press Enter. Fortran exponents such as `1.5D-01` are accepted. **Reverse Vector** draws the arrow the other way.

The arrow belongs to the current molecule. Loading another molecule removes it and empties the box.

-----

## 2. Placement and appearance

- **Anchor**: Center of mass (default), geometric centroid, center of nuclear charge, or the coordinate origin. Ghost and dummy atoms do not count. The dipole of a charged molecule depends on the origin it was computed about, so choose the anchor that matches your program's origin.
- **Position**: the arrow's middle (default), tail or head sits on the anchor.
- **Scale**: arrow length per unit of the vector (0.1 to 10). The plugin does not convert units.
- **Width**: shaft thickness in Å, the same however long the arrow is.
- **Resolution**, **Opacity** (0.5 by default) and **Color** (green by default).

-----

## 3. Exporting

**Export to PNG** saves the 3D view at its current size. **Transparent Background** is on by default.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — high-resolution viewport capture
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — axis and isometric views, rotation, zoom and saved views

-----

*This page documents **Vector Viewer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
