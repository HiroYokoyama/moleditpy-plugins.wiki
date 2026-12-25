# Plugin: ORCA NICS Analyzer

**ORCA NICS Analyzer** is the analysis counterpart to NICS placement, parsing chemical shielding tensors from ORCA NMR output files (`.out`) to generate tabular probe analyses, 1D height profiles, 2D contour maps, and 3D Iso-Chemical Shielding Surfaces (ICSS).

| | |
| :--- | :--- |
| Repository | [`moleditpy_orca_nics_analyzer`](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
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

The plugin reads the isotropic shielding $\sigma_{\mathrm{iso}}$ and, when ORCA printed it, the full shielding tensor, computing NICS values defined as the negative of the magnetic shielding ($\mathrm{NICS} = -\sigma$). $\mathrm{NICS}_{zz}$ is the tensor projected onto a chosen axis: the probe-grid normal by default (the ICSS convention), or the nearest ring normal, a lab axis, or a manual vector. Where the grid normal does not follow the ring normal, the normal of the ring nearest to each probe is used instead, and the summary says so.

-----

## 2. Analysis views based on probe layout

The plugin adapts its visualization based on probe distribution:

| Probe layout | Display mode | Details |
| :--- | :--- | :--- |
| Discrete probes | **Probes Table** | Sortable table of $\mathrm{NICS}_{\mathrm{iso}}$, $\mathrm{NICS}_{zz}$, height above and offset from the nearest ring, and a coarse aromatic/antiaromatic classification. The non-aromatic band is ±2 ppm for $\mathrm{NICS}_{\mathrm{iso}}$ and ±6 ppm for $\mathrm{NICS}_{zz}$, which reads about three times larger for the same ring current. |
| Collinear probes | **1D Scan Profile** | Line plot of NICS along the scan, marking the shielding extremum. A scan along the ring normal is plotted against height above the ring plane; a scan parallel to the ring (an XY-scan) against distance along the line. |
| Coplanar grid | **2D Contour Map** | Filled 2D isoline map projected onto a designated molecular plane, with color gradients illustrating aromatic shielding regions. |
| 3D spatial grid | **3D ICSS Surfaces** | Renders positive and negative 3D Iso-Chemical Shielding Surfaces directly inside MoleditPy's 3D PyVista viewport. |

A 1D scan is plotted against the height above one ring. The summary warns when the grid normal is tilted by more than 14° against the ring normal.

**Probe colours and spheres.** Below the Probes Table, a **Colour** row sets one colour scale: the component ($\mathrm{NICS}_{zz}$ or $\mathrm{NICS}_{\mathrm{iso}}$), the colormap and the range (± ppm, or **Auto** from the largest value of that component). It colours the table's NICS cells, with black or white text so dark colours stay readable. While the tab is open, each probe is also drawn in the 3D view as a semi-transparent sphere on the same scale, with a scale bar; the **3D spheres** box holds only what concerns the spheres (show, opacity, radius).

**NICS(iso) or NICS_zz.** The Probes, 2D Contour Map and 3D ICSS tabs each have a component selector: $\mathrm{NICS}_{zz}$ (the default, and the usual ICSS quantity) or $\mathrm{NICS}_{\mathrm{iso}}$. The choice is remembered between sessions, and the cube saved for the 3D view is written per component. The 1D Scan has a checkbox for each, so both curves can be plotted together, and the extremum is marked on each. The Probes Table always lists both. When the output has no shielding tensors, only $\mathrm{NICS}_{\mathrm{iso}}$ exists, so the selectors are disabled rather than guessing.

-----

## 3. Data export and formats

Each analysis tab saves its own data and plots, and **Export all...** writes the data files into one folder at once.

- **CSV files**: the probe table (**Export CSV...** or **Copy CSV**), the 1D scan (**Export scan CSV...**) and the 2D grid (**Export grid CSV...**).
- **Plot images**: **Save image...** on the 1D Scan and 2D Map tabs writes PNG, PDF or SVG.
- **Gaussian Cube format**: 3D grids can be saved as `.cube` files for other molecular graphics programs. The field drawn in the 3D view is also saved beside the output in a `<name>_nics_cubes` folder. A cube holds one step per axis, so an unevenly spaced grid can be mapped and drawn in 3D but not exported as a cube.
- **Text report**: the **Summary** tab lists the calculation settings and the results.

**Export all...** writes the probe CSV, the summary, the scan CSV (for a scan) and the cubes (for a grid). Plot images and the grid CSV are saved from their tabs.

-----

## 4. Integration with ORCA Result Analyzer

When this plugin is installed, **ORCA Result Analyzer** shows **Analysis ▸ NICS Analysis...**. It opens **ORCA NICS Analyzer** with the current output loaded.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NICS Placer](./Plugin-NICS-Placer) — place ghost probes at ring centroids and on spatial grids
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — main ORCA output inspection suite
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — configure ORCA NMR calculations

-----

*This page documents **ORCA NICS Analyzer v0.8.5**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
