# Plugin: Gaussian MO Analyzer

> **Retired.** This plugin is no longer listed in the Plugin Installer. Use [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) instead; for an existing installation, the Plugin Installer shows it as the migration target. The page below is kept for reference.

**Gaussian MO Analyzer** visualizes molecular orbitals (HOMO, LUMO, and arbitrary MO levels) from Gaussian Formatted Checkpoint (`.fchk`, `.fch`, `.fck`) files by generating 3D volumetric isosurfaces directly on the fly in MoleditPy's 3D viewer.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Gaussian_MO_Analyzer/gaussian_fchk_mo_analyzer/`; install the ZIP from [Releases](https://github.com/HiroYokoyama/moleditpy-plugins/releases/latest)) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | Associated with `.fchk` files (via Gaussian FCHK Loader) and `Plugins ▸ Gaussian MO Analyzer...` |
| Extra dependencies | None (uses RDKit, NumPy, PyVista, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. On-the-fly orbital isosurface generation

- **Direct volumetric calculation**: Unlike tools requiring external `cubegen` utilities, the plugin evaluates Gaussian contracted basis functions directly across a 3D Cartesian grid in Python, producing 3D isosurfaces on the fly.
- **Strict mathematical fidelity**: Accurately evaluates spherical harmonic and Cartesian S, P, D, F, and spherical G shells. Importantly, the plugin **explicitly rejects** files with unsupported exotic basis sets rather than risk rendering an incorrect orbital shape.

-----

## 2. Orbital list and inspection

- **HOMO and LUMO identification**: Labels the occupied/virtual boundary and nearby orbitals in the MO list using the alpha-electron count when available.
- **Orbital energies**: Lists the alpha orbital energies from the FCHK file when present.
- **Open-shell files**: Displays the alpha orbitals of unrestricted (UHF / UDFT) calculations. Alpha labels identify the channel; beta-orbital selection is not supported by this viewer. HOMO/LUMO labels refer to the alpha channel.

-----

## 3. 3D visualization and isosurface styling

- **Dual-lobe color rendering**: Positive amplitudes are red and negative amplitudes are blue by default.
- **Isovalue control**: Set the wavefunction-amplitude threshold ($\mathrm{bohr^{-3/2}}$) with the isovalue spin box.
- **Surface transparency**: Adjust surface opacity to see the underlying atomic skeleton inside the orbital lobes.

-----

## Usage notes

Cube loading supports up to 256 MiB and 2,000,000 grid points. Set at most 125 points per axis when generating a grid. Cached cubes are associated with the input contents and grid settings.

-----

See [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) for the numerical checks and remaining limits.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer) — vibrational analysis from `.fchk` files
- [Plugin: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader) — smart dispatcher for `.fchk` files
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — load precomputed Gaussian `.cube` files

-----

*This page documents **Gaussian MO Analyzer v2026.10.31**, and was last updated on 2026-11-03. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
