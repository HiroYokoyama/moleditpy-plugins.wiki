# Plugin: Mapped Cube Viewer

**Mapped Cube Viewer** maps scalar property data from one Gaussian Cube file (such as Electrostatic Potential, ESP) onto the 3D geometric isosurface generated from a second Cube file (such as Total Electron Density), producing classic ESP-mapped molecular surface plots.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Mapped_Cube_Viewer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Mapped Cube Viewer` |
| Extra dependencies | None (uses NumPy, PyVista, PySide6, RDKit from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Mapping two cube files

Choose the two files with **Browse**:

1. **Surface (Density)**: the cube that gives the shape, typically the total electron density.
2. **Property (Color)**: the cube whose values color that surface, typically the electrostatic potential.

The property is interpolated onto the surface. **Surface Isovalue** sets the surface, usually 0.001 or 0.002 a.u. for a density.

The units and grid geometry are read from the headers. A file needs complete atom and field data, finite coordinates and independent grid axes, and can be up to 256 MiB and 10,000,000 grid points. A file with several orbitals or data sets has a selector for the one to use. Opening asks before it replaces an unsaved structure.

-----

## 2. Color and export

- **Style** chooses the colormap: jet, rainbow, bwr, seismic, coolwarm, viridis, plasma, magma or inferno, each also reversed (`_r`). The default is `jet_r`.
- **Min** and **Max** fix the color range, in the units of the property cube, so different molecules can be compared. **Fit Range to Surface** takes the range from the values on the surface.
- **Opacity** sets the transparency of the surface.
- **Export View** saves the 3D view as PNG, and **Export Color Bar** saves the color bar as PNG. **Transparent Background** applies to both.

-----

## 3. Reading an ESP map

With the default `jet_r`, negative potential is red and positive is blue.

- Red regions are electron-rich and prone to electrophilic attack. Blue regions are electron-poor.
- The same map shows hydrogen bond donors and acceptors, π faces of aromatic rings and σ-holes on halogens.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — single-cube volumetric visualizer
- [Plugin: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced) — PBR-enhanced cube visualizer
- [Plugin: Orbital Comparator](./Plugin-Orbital-Comparator) — side-by-side multi-cube inspection

-----

*This page documents **Mapped Cube Viewer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
