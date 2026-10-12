# Plugin: ORCA Freq Analyzer

**ORCA Freq Analyzer** is the ORCA counterpart to Gaussian Freq Analyzer, parsing vibrational frequency calculations from ORCA output (`.out`, `.log`) files to display interactive IR spectra, animate 3D vibrational normal modes, and export animated GIFs.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/ORCA_Freq_Analyzer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | Associated with `.out` and `.log` files, and `Plugins ▸ ORCA Freq Analyzer...` |
| Extra dependencies | None (uses RDKit, PyQt6, NumPy, Pillow from the MoleditPy environment) |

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

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer) — analyze Gaussian frequency calculations
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — comprehensive ORCA geometry, energy, and orbital analysis
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — configure ORCA frequency calculations

-----

## Current behavior and data handling

Frequency and normal-mode tables are scoped to matching calculation data rather than combined across unrelated output sections. Duplicate mode IDs, incomplete vectors and nonfinite values are rejected. Animation cannot continue writing coordinates into a replacement molecule.

-----

*This page documents **ORCA Freq Analyzer v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
