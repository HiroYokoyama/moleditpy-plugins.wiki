# Plugin: Vector Viewer

**Vector Viewer** renders 3D directional vectors—such as molecular dipole moments, vibrational displacements, or custom electric field vectors—anchored directly onto molecular coordinates in MoleditPy's 3D viewport, with high-resolution image export.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Vector_Viewer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugins ▸ Vector Viewer...` |
| Extra dependencies | None (uses NumPy, PyQt6, PyVista from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. 3D vector rendering and anchoring

- **Vector origins**: Anchor 3D arrow shafts at the molecular center of mass, nuclear coordinates, or custom origin offsets.
- **Components and magnitude**: Input Cartesian components ($v_x, v_y, v_z$) or spherical polar directions with explicit length scaling.
- **Arrow styling**: Customize arrow head radius, cone tip angle, shaft thickness, and color.

-----

## 2. Common applications

- **Molecular dipole moments**: Display calculated dipole vectors ($\vec{\mu}$) with appropriate Debye scaling to visualize charge polarization.
- **External electric fields**: Illustrate the direction and magnitude of applied electric or magnetic fields.
- **Force vectors**: Visualize atomic gradient forces during non-equilibrium dynamics.

-----

## 3. Exporting

- Export vector-annotated 3D scenes directly to PNG graphics at custom pixel resolutions.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — high-resolution viewport capture
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — align camera angles with vector axes

-----

## Current behavior and data handling

Vectors require exactly three finite components. The arrow is centered at the molecule's mass-weighted center of mass; invalid coordinates or atomic masses are reported. Replacing the molecule updates the viewer's ownership instead of leaving an arrow attached to a stale structure.

-----

*This page documents **Vector Viewer v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
