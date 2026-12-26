# Plugin: Gaussian Freq Analyzer

> **Retired.** This plugin is no longer listed in the Plugin Installer. Use [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) instead; for an existing installation, the Plugin Installer shows it as the migration target. The page below is kept for reference.

**Gaussian Freq Analyzer** reads vibrational frequency calculations from Gaussian Formatted Checkpoint (`.fchk`, `.fch`, `.fck`) files, draws IR spectra, animates normal modes in 3D, and exports GIFs.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/_old/Gaussian_Freq_Analyzer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | Associated with `.fchk` files (via Gaussian FCHK Loader) and `Plugin ▸ Gaussian Freq Analyzer` |
| Extra dependencies | None (uses RDKit, PySide6, NumPy, Pillow from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening frequency data

Open or drop a `.fchk`, `.fch` or `.fck` file, use `Plugin ▸ Gaussian Freq Analyzer`, or press **Open FCHK File**. When [Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader) is installed, it receives the file first and passes it on.

The plugin reads the structure, the frequencies (cm⁻¹), the IR intensities (km/mol) and the normal modes.

-----

## 2. IR spectrum

The mode table lists the number, frequency and intensity of each mode. **Scaling Factor** scales the frequencies.

**Show Spectrum** draws the IR spectrum with Gaussian broadening. You can set the width (FWHM) and the wavenumber range, and save the data as CSV or the plot as PNG.

-----

## 3. 3D animation and GIF export

- Select a mode in the table and press **Play** to animate it. **Amplitude** and **FPS** change the motion.
- **Show Vectors** draws displacement arrows on the atoms, with their own **Scale**.
- **Export GIF** saves the animation as a looping GIF. You can set the frame rate, a transparent background and high quality.
- The animation stops when the structure is replaced or the analyzer is closed.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Freq Analyzer](./Plugin-ORCA-Freq-Analyzer) — analyze vibrations from ORCA `.out` files
- [Plugin: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer) — visualize molecular orbitals from `.fchk` files
- [Plugin: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader) — automatic `.fchk` content dispatcher

-----

*This page documents **Gaussian Freq Analyzer v2026.11.05**, and was last updated on 2026-11-05. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
