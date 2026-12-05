# Plugin: ORCA NICS Analyzer

**ORCA NICS Analyzer** is the analysis counterpart to NICS placement, parsing chemical shielding tensors from ORCA NMR output files (`.out`) to generate tabular probe analyses, 1D height profiles, 2D contour maps, and 3D Iso-Chemical Shielding Surfaces (ICSS).

| | |
| :--- | :--- |
| Repository | [`moleditpy_orca_nics_analyzer`](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ ORCA NICS Analyzer...` (also accessible via `Analysis ▸ NICS Analysis...` in ORCA Result Analyzer) |
| Extra dependencies | None (uses PySide6, NumPy, Matplotlib, PyVista from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview and workflow

A typical NICS study workflow:
1. Place ghost atom probes (`Bq`) using **NICS Placer** (or custom coordinates).
2. Generate an ORCA NMR input using **ORCA Input Generator Pro** (`! NMR`).
3. Run ORCA to compute magnetic shielding tensors.
4. Open the resulting `.out` file in **ORCA NICS Analyzer** (or directly hand off from **ORCA Result Analyzer**).

The plugin reads the isotropic shielding $\sigma_{\mathrm{iso}}$ and, when ORCA printed it, the full shielding tensor, computing NICS values defined as the negative of the magnetic shielding ($\mathrm{NICS} = -\sigma$). $\mathrm{NICS}_{zz}$ is the tensor projected onto a chosen axis: the probe-grid normal by default (the ICSS convention), or the nearest ring normal, a lab axis, or a manual vector.

-----

## 2. Analysis views based on probe layout

The plugin adapts its visualization based on probe distribution:

| Probe layout | Display mode | Details |
| :--- | :--- | :--- |
| Discrete probes | **Probes Table** | Sortable table of $\mathrm{NICS}_{\mathrm{iso}}$, $\mathrm{NICS}_{zz}$, height above and offset from the nearest ring, and a coarse aromatic/antiaromatic classification. The non-aromatic band is ±2 ppm for $\mathrm{NICS}_{\mathrm{iso}}$ and ±6 ppm for $\mathrm{NICS}_{zz}$, which reads about three times larger for the same ring current. While this tab is open, each probe is also drawn in the 3D view as a semi-transparent sphere coloured by its NICS value ($\mathrm{NICS}_{zz}$, or $\mathrm{NICS}_{\mathrm{iso}}$ without tensors), with a scale bar; colormap, opacity, radius and colour range are adjustable. |
| Collinear probes | **1D Scan Profile** | Line plot of NICS along the scan, marking the shielding extremum. A scan along the ring normal is plotted against height above the ring plane; a scan parallel to the ring (an XY-scan) against distance along the line. |
| Coplanar grid | **2D Contour Map** | Filled 2D isoline map projected onto a designated molecular plane, with color gradients illustrating aromatic shielding regions. |
| 3D spatial grid | **3D ICSS Surfaces** | Renders positive and negative 3D Iso-Chemical Shielding Surfaces directly inside MoleditPy's 3D PyVista viewport. |

-----

## 3. Data export and formats

All analyzed data can be exported individually or in bulk (**Export all...**):
- **CSV files**: Raw numerical values for probe tables, 1D scans, and 2D grid coordinates.
- **Plot graphics**: Publication-ready plots exported as PNG, high-resolution PDF, or vector SVG.
- **Gaussian Cube format**: 3D spatial grids exported as `.cube` files for rendering in external molecular graphics software. The field drawn in the 3D view is also saved beside the output in a `<name>_nics_cubes` folder. A cube holds one step per axis, so an unevenly spaced grid can be mapped and drawn in 3D but not exported as a cube.
- **Text report**: Comprehensive plain-text summary of calculation parameters, tensor values, and aromaticity diagnostics.

-----

## 4. Integration with ORCA Result Analyzer

When **ORCA Result Analyzer** opens a finished calculation that contains `Bq` ghost atom shielding tensors, an **Analysis ▸ NICS Analysis...** entry becomes available in its menu. Clicking this automatically launches **ORCA NICS Analyzer** with the current output preloaded.

-----

## Usage notes

Shielding tensors and NICS data use the corresponding ORCA calculation. Cube input requires finite field values, independent axes, matching atom coordinates and complete data counts. Use supported single-field cubes.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NICS Placer](./Plugin-NICS-Placer) — place ghost probes at ring centroids and on spatial grids
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — main ORCA output inspection suite
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — configure ORCA NMR calculations

-----

*This page documents **ORCA NICS Analyzer v0.8.0**, and was last updated on 2026-12-05. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
