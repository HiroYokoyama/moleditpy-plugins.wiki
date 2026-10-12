# Plugin: Orbital Comparator

**Orbital Comparator** loads and compares up to four Gaussian Cube (`.cube`, `.cub`) files concurrently in MoleditPy's 3D viewport, providing independent color, isovalue, opacity, and visibility controls for multi-orbital or multi-state comparisons.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Orbital_Comparator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugins ▸ Orbital Comparator...` |
| Extra dependencies | None (uses PyQt6, NumPy, PyVista from the MoleditPy environment) |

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

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — standard single-cube visualizer
- [Plugin: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer) — map scalar fields onto isosurfaces
- [Plugin: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer) — on-the-fly MO visualization from `.fchk`

-----

## Current behavior and data handling

A top-level slot selector chooses which loaded cube supplies the molecular structure; **Load Structure** imports that cube's geometry while keeping the comparator open. **Refresh** redraws the lobes and reframes the camera. Slots report header-derived grid, atom count and units. Invalid cube replacements preserve the previous slot's data, and cube loading uses finite-data checks plus the 256 MiB / 2,000,000-point bounds.

-----

*This page documents **Orbital Comparator v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
