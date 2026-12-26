# Plugin: ORCA Freq Analyzer

> **Retired.** This plugin is no longer listed in the Plugin Installer. Use [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) instead; for an existing installation, the Plugin Installer shows it as the migration target. The page below is kept for reference.

**ORCA Freq Analyzer** is the ORCA counterpart to Gaussian Freq Analyzer, reading vibrational frequency calculations from ORCA output (`.out`, `.log`) files to draw IR spectra, animate normal modes in 3D, and export GIFs.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/_old/ORCA_Freq_Analyzer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | Associated with `.out` and `.log` files, and `Plugin ▸ ORCA Freq Analyzer` |
| Extra dependencies | None (uses RDKit, PySide6, NumPy, Pillow from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening ORCA output files

The plugin opens ORCA `.out` and `.log` files from a frequency calculation (`! NumFreq` or `! AnFreq`). You can also drop a file onto the window or use **Open ORCA Output**.

It reads the structure, the frequencies (cm⁻¹), the IR intensities (km/mol) and the normal modes. When a file holds several frequency calculations, the last one is used.

-----

## 2. IR spectrum

The mode table lists the number, frequency and intensity of each mode. **Scaling Factor** scales the frequencies.

**Show Spectrum** draws the IR spectrum with Gaussian broadening. You can set the width (FWHM) and the wavenumber range, and save the data as CSV or the plot as PNG.

-----

## 3. 3D animation and GIF export

- Select a mode in the table and press **Play** to animate it. **Amplitude** and **FPS** change the motion.
- **Show Vectors** draws displacement arrows on the atoms, with their own **Scale**.
- **Export GIF** saves the animation as a looping GIF. You can set the frame rate, a transparent background and high quality.
- The animation stops when another molecule replaces the current one.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer) — analyze Gaussian frequency calculations
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — comprehensive ORCA geometry, energy, and orbital analysis
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — configure ORCA frequency calculations

-----

*This page documents **ORCA Freq Analyzer v2026.11.05**, and was last updated on 2026-11-05. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
