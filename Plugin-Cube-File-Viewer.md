# Plugin: Cube File Viewer

**Cube File Viewer** visualizes 3D volumetric scalar datasets from Gaussian Cube files (`.cube`, `.cub`), rendering positive and negative isosurfaces for molecular orbitals, electron densities, electrostatic potentials, and spin densities directly in MoleditPy's 3D viewer.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Cube_File_Viewer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.cube` / `.cub` files (drag-and-drop or `File ▸ Import`) + `Plugin ▸ Cube File Viewer` |
| Extra dependencies | None (uses RDKit, PyVista, NumPy from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening a cube file

Drop a `.cube` or `.cub` file on the window, open it from `File ▸ Import`, or choose the plugin in the `Plugin` menu. The atoms in the file header are shown with the isosurfaces. It works for molecular orbitals, electron densities, electrostatic potentials and spin densities.

The units and grid geometry are read from the header. The file needs complete atom and field data, finite coordinates and independent grid axes. It can be up to 256 MiB and 10,000,000 grid points. A file with several orbitals or data sets has a **Data set** selector. Opening a cube asks before it replaces an unsaved structure.

-----

## 2. Isosurface controls

- A positive and a negative isosurface are drawn, blue and red by default. **Pos Color** and **Neg Color** change them, and **Use complementary color for neg** derives the negative color from the positive one.
- Change **Isovalue** with the box or the slider.
- **Opacity** lets you see the molecule through the surfaces.
- **Style** is Surface, Smoothed Surface, Wireframe or Points. **Smooth Shading** can be turned off.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced) — PBR-shaded volumetric cube viewer
- [Plugin: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer) — map ESP onto density isosurfaces
- [Plugin: Orbital Comparator](./Plugin-Orbital-Comparator) — side-by-side comparison of multiple cube files

-----

*This page documents **Cube File Viewer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
