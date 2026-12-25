# Plugin: Orbital Comparator

**Orbital Comparator** loads and compares up to four Gaussian Cube (`.cube`, `.cub`) files concurrently in MoleditPy's 3D viewport, providing independent color, isovalue, opacity, and visibility controls for multi-orbital or multi-state comparisons.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Orbital_Comparator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Orbital Comparator` |
| Extra dependencies | None (uses PySide6, NumPy, PyVista from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Loading cubes

Up to four cubes can be shown on one structure. Drop `.cube` or `.cub` files on the plugin window, several at once if you like, use **Open Files…**, or use **Load…** on a slot. Each slot shows its grid, atom count and units. **Clear** empties a slot and **Clear All** empties them all.

**Structure from** picks the cube whose atoms you want, and **Load Structure** brings that geometry into the 3D view. Opening a cube asks before it replaces an unsaved structure.

Files can be up to 256 MiB and 10,000,000 grid points. A file with several orbitals or data sets has a selector for the one to show.

-----

## 2. Slot settings

Each slot has its own settings, applied at once:

- **Show** hides or shows its lobes.
- **Pos (+)** and **Neg (-)** choose the lobe colors. The defaults differ between slots.
- **Iso** and **Opacity**. **Sync Iso from Cube 1** gives every slot the isovalue of Cube 1.
- **Style** (Surface, Wireframe or Points) and **Smooth**.

**Refresh** draws the lobes again after something else has rebuilt the 3D scene.

-----

## 3. Common uses

- Compare HOMO and LUMO to see their overlap and nodal planes.
- Compare donor and acceptor orbitals of interacting fragments.
- Compare a spin density with the SOMO.
- Compare natural transition orbitals or electron and hole densities of excited states.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — standard single-cube visualizer
- [Plugin: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer) — map scalar fields onto isosurfaces
- [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) — MO visualization from Gaussian output and `.fchk`

-----

*This page documents **Orbital Comparator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
