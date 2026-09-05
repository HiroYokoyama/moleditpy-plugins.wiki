# Plugin: NICS Placer

**NICS Placer** detects rings in 3D molecular structures and calculates optimal positions for Nucleus-Independent Chemical Shift (NICS) ghost atom probes (`Bq`), supporting standard NICS(0)/NICS(1) placements as well as 2D and 3D probe grids for spatial magnetic shielding studies.

| | |
| :--- | :--- |
| Repository | [`moleditpy_nics_placer`](https://github.com/HiroYokoyama/moleditpy_nics_placer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `3D Edit ▸ NICS Placer...` and `3D Edit ▸ NICS Grid (2D, 3D)...` |
| Extra dependencies | None (uses RDKit, PyQt6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview and placement types

NICS is a computational probe of aromaticity based on magnetic shielding tensors calculated at ghost atom sites. The plugin offers two dedicated modes:

### Single/Ring Probe Mode (`3D Edit ▸ NICS Placer...`)
- **NICS(0)**: Places a ghost probe at the geometric center (centroid) of the ring in the ring plane.
- **NICS(1)±**: Calculates probe positions displaced along the ring's surface normal above and below the ring plane. The normal is computed via Singular Value Decomposition (SVD) best-fit plane.
- **Adjustable probe offset**: Customize the probe height from the default $1.0\ \mathrm{\AA}$ (e.g. $0.5\ \mathrm{\AA}$, $1.5\ \mathrm{\AA}$, $2.0\ \mathrm{\AA}$) or adjust heights to clear bulky substituents on puckered or non-planar macrocycles.

### Grid Probe Mode (`3D Edit ▸ NICS Grid (2D, 3D)...`)
- **1D/2D planar grids**: Create a 2D rectangular grid of ghost probes across a molecular plane to generate 2D NICS contour maps.
- **3D spatial boxes**: Define a 3D bounding box of regularly spaced probes for Iso-Chemical Shielding Surfaces (ICSS).

-----

## 2. Ring detection and planar orientation

- **Automatic ring perception**: Identifies aromatic, antiaromatic, and non-aromatic rings (5-membered, 6-membered, and larger cycles) using RDKit's SSSR (Smallest Set of Smallest Rings).
- **Consistent face alignment**: Ring normal vectors are automatically aligned against a global molecular reference direction so that "NICS(1) above" refers to the identical face across all fused rings (e.g. naphthalene, anthracene, porphyrins).
- **Ring planarity column**: Reports the Root Mean Square (RMS) deviation of ring atoms from the SVD best-fit plane, alerting the user with a warning badge ($\Delta > 0.1\ \mathrm{\AA}$) when non-planarity makes a perpendicular distance ill-defined.

-----

## 3. Interactive 3D preview

In the 3D viewport, probes are rendered with interactive visual feedback:
- **Green spheres**: Active probes that will be committed to the molecular model.
- **Grey/Ghost spheres**: Deselected or inactive candidate positions.
- **Interactive selection**: Click probes in the 3D viewer or check/uncheck rows in the table to add or exclude specific probes.

-----

## 4. Integration with DFT input generators

Probes placed by the plugin are assigned ghost atom properties (`custom_symbol = "Bq"`).
When generating input files:
- **ORCA Input Generator Pro**: Ghost atoms are automatically translated into `Bq` entries in the coordinate block with `! NMR` keywords enabled.
- **Gaussian Input Generator Pro**: Exported as `Bq` ghost atoms with NMR shielding tensor calculation options.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer) — analyze NMR outputs and plot NICS curves/maps/ICSS
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — prepare ORCA NMR calculations with Bq probes
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) — prepare Gaussian NMR calculations

-----

*This page documents **NICS Placer v2.2.1**, and was last updated on 2026-09-05. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
