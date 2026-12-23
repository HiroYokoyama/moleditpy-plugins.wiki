# Plugin: Vector Viewer

**Vector Viewer** renders 3D directional vectors—such as molecular dipole moments, vibrational displacements, or custom electric field vectors—anchored directly onto molecular coordinates in MoleditPy's 3D viewport, with high-resolution image export.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Vector_Viewer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugins ▸ Vector Viewer...` |
| Extra dependencies | None (uses NumPy, PySide6, PyVista from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. 3D vector rendering and anchoring

- **Components**: Paste three Cartesian components ($v_x, v_y, v_z$), separated by spaces or commas. Fortran exponents such as `1.5D-01` are accepted. **Reverse Vector** draws it pointing the other way.
- **Anchor**: Center of mass (default), geometric centroid, center of nuclear charge, or the coordinate origin. Ghost and dummy atoms do not count; before 2026.12.24 no arrow was drawn when there were any.
- **Position**: The arrow's middle (default), tail or head sits on the anchor. Reversing a centered arrow keeps its middle in place.
- **Arrow styling**: Scale (arrow length per unit of the vector), shaft **Width** in Å (constant however long the arrow is), resolution, opacity and color.

-----

## 2. Common applications

- **Molecular dipole moments**: Display calculated dipole vectors ($\vec{\mu}$) with appropriate Debye scaling to visualize charge polarization.
- **External electric fields**: Illustrate the direction and magnitude of applied electric or magnetic fields.
- **Force vectors**: Visualize atomic gradient forces during non-equilibrium dynamics.

-----

## 3. Exporting

- Export vector-annotated 3D scenes directly to PNG graphics at custom pixel resolutions.

-----

## Usage notes

Enter three finite vector components. By default the arrow is centered on the molecule's mass-weighted center of mass; it follows the active molecule and is cleared when another molecule is loaded. For a charged molecule the dipole depends on the origin it was computed about, so choose the anchor that matches your program's origin.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — high-resolution viewport capture
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — align camera angles with vector axes

-----

*This page documents **Vector Viewer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
