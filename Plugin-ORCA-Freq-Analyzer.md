# Plugin: ORCA Freq Analyzer

> **Retired.** This plugin is no longer listed in the Plugin Installer. Use [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) instead; for an existing installation, the Plugin Installer shows it as the migration target. The page below is kept for reference.

**ORCA Freq Analyzer** is the ORCA counterpart to Gaussian Freq Analyzer, parsing vibrational frequency calculations from ORCA output (`.out`, `.log`) files to display interactive IR spectra, animate 3D vibrational normal modes, and export animated GIFs.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/ORCA_Freq_Analyzer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | Associated with `.out` and `.log` files, and `Plugins ▸ ORCA Freq Analyzer...` |
| Extra dependencies | None (uses RDKit, PySide6, NumPy, Pillow from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening ORCA output files

- **File associations**: Automatically associates with `.out` and `.log` files produced by ORCA runs (`! NumFreq` or `! AnFreq`).
- **Data extracted**: Wavenumbers ($\mathrm{cm^{-1}}$), IR dipole derivative intensities ($\mathrm{km/mol}$), Raman scattering activities (if calculated), reduced masses, and Cartesian normal mode displacement coordinates.
- **Imaginary frequency alert**: Flags negative/imaginary frequencies ($\nu < 0\ \mathrm{cm^{-1}}$) in orange/red, identifying transition states (one imaginary frequency) or higher-order saddle points.

-----

## 2. Interactive IR spectrum

- **Broadened spectral curves**: Generates simulated continuous IR spectra using Lorentzian peak broadening functions.
- **Spectrum interaction**: Zoom in on fingerprint or functional group regions, pan across frequencies, and hover over peaks to read exact wavenumbers.
- **Vibrational mode table**: Browse all calculated modes with corresponding frequencies, intensities, and symmetry labels.

-----

## 3. 3D mode animation and GIF export

- **Dynamic normal mode animation**: Click any mode in the table to immediately start smooth, periodic atomic oscillations along the mode vector in the 3D PyVista viewer.
- **Amplitude scaling**: Dynamically adjust displacement vector scale.
- **Displacement vectors**: Toggle 3D vector arrows on vibrating atoms.
- **Animated GIF export**: Render and save seamless looping animated GIFs of any vibrational mode for slides, websites, or reports.

-----

## Usage notes

Frequency and normal-mode tables use the corresponding calculation in the output. Each mode requires a unique ID and a complete finite vector. Animation stops when its molecule is replaced.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer) — analyze Gaussian frequency calculations
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — comprehensive ORCA geometry, energy, and orbital analysis
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — configure ORCA frequency calculations

-----

*This page documents **ORCA Freq Analyzer v2026.11.05**, and was last updated on 2026-11-05. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
