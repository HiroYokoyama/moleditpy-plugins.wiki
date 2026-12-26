# Plugin: Gaussian MO Analyzer

> **Retired.** This plugin is no longer listed in the Plugin Installer. Use [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) instead; for an existing installation, the Plugin Installer shows it as the migration target. The page below is kept for reference.

**Gaussian MO Analyzer** visualizes molecular orbitals (HOMO, LUMO, and arbitrary MO levels) from Gaussian Formatted Checkpoint (`.fchk`, `.fch`, `.fck`) files by computing 3D isosurfaces and drawing them in MoleditPy's 3D viewer.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/_old/Gaussian_MO_Analyzer/gaussian_fchk_mo_analyzer/`; install the ZIP from [release v2026.11.05](https://github.com/HiroYokoyama/moleditpy-plugins/releases/download/v2026.11.05/gaussian_fchk_mo_analyzer.zip)) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | Associated with `.fchk` files (via Gaussian FCHK Loader) and `Plugin ▸ Gaussian MO Analyzer` |
| Extra dependencies | None (uses RDKit, NumPy, PyVista, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Orbital isosurfaces

The plugin computes orbitals from the basis set and MO coefficients in the FCHK file, so `cubegen` is not needed. Choose orbitals in the list and press **Generate & Visualize**. You can set at most 125 grid points per axis (default 40).

Spherical and Cartesian S, P, D and F shells and spherical G shells are supported. A file with other basis functions is refused rather than drawn wrongly.

-----

## 2. Orbital list

- The list labels HOMO, LUMO and nearby orbitals from the number of alpha electrons, and shows the orbital energies when the file has them.
- For unrestricted (UHF / UDFT) files, only the alpha orbitals are shown, and HOMO and LUMO refer to the alpha channel.

-----

## 3. Appearance

- Positive lobes are red and negative lobes are blue by default.
- **Isovalue** sets the threshold of the wavefunction amplitude (bohr^-3/2).
- **Opacity** lets you see the atoms inside the lobes.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) — numerical checks and remaining limits
- [Plugin: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer) — vibrational analysis from `.fchk` files
- [Plugin: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader) — smart dispatcher for `.fchk` files
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — load precomputed Gaussian `.cube` files

-----

*This page documents **Gaussian MO Analyzer v2026.10.31**, and was last updated on 2026-11-03. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
