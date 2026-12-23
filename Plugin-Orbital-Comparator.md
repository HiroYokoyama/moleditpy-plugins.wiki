# Plugin: Orbital Comparator

**Orbital Comparator** loads and compares up to four Gaussian Cube (`.cube`, `.cub`) files concurrently in MoleditPy's 3D viewport, providing independent color, isovalue, opacity, and visibility controls for multi-orbital or multi-state comparisons.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.11.05 or earlier.** A file with several orbitals always showed the first one. After **Cancel** at the unsaved-changes question, or **File > New**, orbitals could be drawn over another molecule. Check such pictures.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Orbital_Comparator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugins ▸ Orbital Comparator...` |
| Extra dependencies | None (uses PySide6, NumPy, PyVista from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Multi-orbital comparison workspace

- **Simultaneous four-file loading**: Load up to four distinct `.cube` files (Slots 1 to 4) into a unified 3D rendering session.
- **Independent rendering parameters**: Each slot maintains dedicated settings:
  - Custom positive and negative lobe colors (e.g. blue/red, cyan/magenta, orange/violet).
  - Independent isovalue threshold sliders.
  - Independent opacity/transparency controls.
  - Visibility checkboxes to toggle individual orbitals on or off instantly.

-----

## 2. Common use cases

- **HOMO vs. LUMO comparison**: Overlay the highest occupied and lowest unoccupied molecular orbitals to examine spatial overlap and nodal planes during photochemical or charge-transfer events.
- **Donor-Acceptor interaction**: Visualize interacting fragment orbitals in transition-state or coordination complexes.
- **Spin density vs. radical SOMO**: Compare total spin density clouds directly against the spatial shape of the Singly Occupied Molecular Orbital (SOMO).
- **Excited states**: Compare Natural Transition Orbitals (NTOs) or electron-hole densities.

-----

## 3. Controls and synchronization

- **Synchronized camera**: All loaded surfaces share the same 3D coordinate system, camera orientation, and zoom, eliminating manual alignment issues.
- **Surface representations**: Toggle solid, wireframe, or translucent mesh styles per slot.

-----

## Usage notes

Use the slot selector to choose a cube’s molecular structure. **Load Structure** imports its geometry; **Refresh** redraws the lobes and fits the camera. Each slot shows grid, atom count and units. Cube loading supports up to 256 MiB and 10,000,000 points. A file with several orbitals or data sets has a selector for the one to show, and opening a cube asks before it replaces an unsaved structure (2026.12.24).

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — standard single-cube visualizer
- [Plugin: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer) — map scalar fields onto isosurfaces
- [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) — MO visualization from Gaussian output and `.fchk`

-----

*This page documents **Orbital Comparator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
