# Plugin: Cube File Viewer

**Cube File Viewer** visualizes 3D volumetric scalar datasets from Gaussian Cube files (`.cube`, `.cub`), rendering positive and negative isosurfaces for molecular orbitals, electron densities, electrostatic potentials, and spin densities directly in MoleditPy's 3D viewer.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Cube_File_Viewer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | Associated with `.cube` and `.cub` files (drag-and-drop or `File ▸ Open`) |
| Extra dependencies | None (uses RDKit, PyVista, NumPy from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening and parsing Cube files

- **Automatic file association**: Automatically registers file openers for `.cube` and `.cub` extensions. Opening a cube file via `File ▸ Open` or dragging it into the 3D window parses the file immediately.
- **Embedded geometry**: Reads the atomic numbers and Cartesian coordinates stored in the cube file header, populating the molecular geometry alongside the volumetric grid.
- **Volumetric data support**: Handles molecular orbitals (signed wavefunctions), total electron density (positive-only), electrostatic potential (ESP), and spin density ($\alpha - \beta$).

-----

## 2. Isosurface controls

- **Dual-phase rendering**: For signed wavefunctions (molecular orbitals), renders paired positive (blue) and negative (red/orange) isosurfaces simultaneously.
- **Isovalue adjustment**: Interactive slider allows real-time adjustment of the contour threshold value.
- **Opacity and styling**: Adjust surface transparency to see the underlying ball-and-stick atomic skeleton through the volumetric cloud.
- **Solid, wireframe, and points**: Switch rendering representation between solid surfaces, wireframe meshes, and point clouds.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced) — PBR-shaded volumetric cube viewer
- [Plugin: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer) — map ESP onto density isosurfaces
- [Plugin: Orbital Comparator](./Plugin-Orbital-Comparator) — side-by-side comparison of multiple cube files

-----

## Current behavior and data handling

Cube loading validates finite coordinates, independent voxel axes, complete atom/data blocks and declared datasets. Files are limited to 256 MiB and grids to 2,000,000 points; malformed or oversized data is rejected. Units and grid geometry are read from the cube header. Closing or reloading a viewer cleans up its scene callbacks and pending work.

-----

*This page documents **Cube File Viewer v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
