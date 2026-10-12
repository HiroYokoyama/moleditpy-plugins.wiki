# Plugin: Gaussian FCHK Loader

**Gaussian FCHK Loader** is a background file dispatcher that inspects the contents of Gaussian Formatted Checkpoint files (`.fchk`, `.fch`, `.fck`) when opened in MoleditPy, automatically delegating to either the Gaussian Freq Analyzer or the Gaussian MO Analyzer.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Gaussian_FCHK_Loader`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | None (automatic file-association handler registered at priority 100) |
| Extra dependencies | None (uses PyQt6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Role as an intelligent dispatcher

Rather than presenting its own graphical window, Gaussian FCHK Loader acts as an intelligent traffic controller for Gaussian checkpoint files:
- Registers file openers for `.fchk`, `.fch`, and `.fck` extensions with high priority (`priority = 100`).
- Intercepts drag-and-drop actions and `File ▸ Open` events before individual analyzer plugins receive them.
- Quickly parses headers and section identifiers to detect which calculation data blocks are present:
  - **Vibrational Frequencies**: Dispatches to **Gaussian Freq Analyzer**.
  - **Molecular Orbitals / Coefficients**: Dispatches to **Gaussian MO Analyzer**.
  - **Both data blocks present**: Prompts the user with a clean selection modal asking whether to launch frequency analysis or molecular orbital visualization.

-----

## 2. Seamless user experience

By managing file association priorities systematically:
- Users do not need to know in advance whether an `.fchk` file was generated from an optimization + frequency run or a single-point orbital calculation.
- Prevents file opener collisions between competing plugins claiming `.fchk` files.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer) — analyzes vibrational frequencies from `.fchk`
- [Plugin: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer) — visualizes molecular orbitals from `.fchk`
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) — configure Gaussian calculations

-----

## Current behavior and data handling

Opening an analyzer validates that its implementation and molecule data are available. Previous analyzer docks are closed before replacement; if a calculation is still stopping, retry after it finishes. A failed launch is reported rather than leaving a partially initialized dock.

-----

*This page documents **Gaussian FCHK Loader v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
