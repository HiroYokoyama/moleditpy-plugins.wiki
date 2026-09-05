# Plugin: ORCA NICS Analyzer

**ORCA NICS Analyzer** is the analysis counterpart to NICS placement, parsing chemical shielding tensors from ORCA NMR output files (`.out`) to generate tabular probe analyses, 1D height profiles, 2D contour maps, and 3D Iso-Chemical Shielding Surfaces (ICSS).

| | |
| :--- | :--- |
| Repository | [`moleditpy_orca_nics_analyzer`](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Extensions ▸ ORCA NICS Analyzer...` (also accessible via `Analysis ▸ NICS Analysis...` in ORCA Result Analyzer) |
| Extra dependencies | None (uses PyQt6, NumPy, Matplotlib, PyVista from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview and workflow

A typical NICS study workflow:
1. Place ghost atom probes (`Bq`) using **NICS Placer** (or custom coordinates).
2. Generate an ORCA NMR input using **ORCA Input Generator Pro** (`! NMR`).
3. Run ORCA to compute magnetic shielding tensors.
4. Open the resulting `.out` file in **ORCA NICS Analyzer** (or directly hand off from **ORCA Result Analyzer**).

The plugin reads the isotropic shielding $\sigma_{\mathrm{iso}}$ and tensor components $\sigma_{zz}$, computing NICS values defined as the negative of the magnetic shielding ($\mathrm{NICS} = -\sigma$).

-----

## 2. Analysis views based on probe layout

The plugin adapts its visualization based on probe distribution:

| Probe layout | Display mode | Details |
| :--- | :--- | :--- |
| Discrete probes | **Probes Table** | Tabular summary listing $\mathrm{NICS}_{\mathrm{iso}}$, $\mathrm{NICS}_{zz}$, distance from ring centroid, and aromatic/antiaromatic classification. |
| Collinear probes | **1D Scan Profile** | Line plot showing NICS variation as a function of vertical height ($z$) above the ring plane, identifying shielding extrema. |
| Coplanar grid | **2D Contour Map** | Filled 2D isoline map projected onto a designated molecular plane, with color gradients illustrating aromatic shielding regions. |
| 3D spatial grid | **3D ICSS Surfaces** | Renders positive and negative 3D Iso-Chemical Shielding Surfaces directly inside MoleditPy's 3D PyVista viewport. |

-----

## 3. Data export and formats

All analyzed data can be exported individually or in bulk (**Export all...**):
- **CSV files**: Raw numerical values for probe tables, 1D scans, and 2D grid coordinates.
- **Plot graphics**: Publication-ready plots exported as PNG, high-resolution PDF, or vector SVG.
- **Gaussian Cube format**: 3D spatial grids exported as `.cube` files for rendering in external molecular graphics software.
- **Text report**: Comprehensive plain-text summary of calculation parameters, tensor values, and aromaticity diagnostics.

-----

## 4. Integration with ORCA Result Analyzer

When **ORCA Result Analyzer** opens a finished calculation that contains `Bq` ghost atom shielding tensors, an **Analysis ▸ NICS Analysis...** entry becomes available in its menu. Clicking this automatically launches **ORCA NICS Analyzer** with the current output preloaded.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NICS Placer](./Plugin-NICS-Placer) — place ghost probes at ring centroids and on spatial grids
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — main ORCA output inspection suite
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — configure ORCA NMR calculations

-----

*This page documents **ORCA NICS Analyzer v0.5.2**, and was last updated on 2026-09-05. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
