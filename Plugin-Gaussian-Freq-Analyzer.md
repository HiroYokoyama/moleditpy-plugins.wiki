# Plugin: Gaussian Freq Analyzer

**Gaussian Freq Analyzer** parses vibrational frequency calculations from Gaussian Formatted Checkpoint (`.fchk`, `.fch`, `.fck`) files, rendering interactive IR spectra, animating vibrational normal modes in 3D, and exporting mode animations as animated GIFs.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Gaussian_Freq_Analyzer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | Associated with `.fchk` files (via Gaussian FCHK Loader) and `Plugins ▸ Gaussian Freq Analyzer...` |
| Extra dependencies | None (uses RDKit, PyQt6, NumPy, Pillow from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening Gaussian frequency data

The analyzer loads Gaussian frequency calculations:
- **Automatic dispatch**: Opening a `.fchk` file via `File ▸ Open` or drag-and-drop automatically hands off to this analyzer if frequency data is detected (coordinated by **Gaussian FCHK Loader**).
- **Direct launch**: Available from the `Plugins ▸ Gaussian Freq Analyzer...` menu.
- **Data extracted**: Harmonic vibrational frequencies ($\mathrm{cm^{-1}}$), infrared (IR) intensities ($\mathrm{km/mol}$), Raman activities (where calculated), reduced masses, force constants, and Cartesian normal mode displacement vectors.

-----

## 2. Interactive IR spectrum

- **Simulated IR spectrum**: Calculates continuous spectral curves by applying Lorentzian or Gaussian peak broadening to discrete calculated stick intensities.
- **Spectrum navigation**: Pan, zoom, and cursor tracking across the full infrared range ($0 - 4000\ \mathrm{cm^{-1}}$).
- **Frequency table**: Detailed table listing mode index, wavenumber ($\mathrm{cm^{-1}}$), symmetry species, IR intensity, and imaginary frequencies (flagged for transition states).

-----

## 3. 3D normal mode animation and GIF export

- **Real-time 3D animation**: Selecting any vibration animates atomic displacements periodically along the normal mode vector in MoleditPy's 3D viewport.
- **Displacement scaling**: Adjust vector amplitude scaling to emphasize subtle ring breathing, bending, or stretching modes.
- **Vector overlay**: Toggle directional arrows showing atomic displacement trajectories.
- **Animated GIF export**: Export looping animated GIFs of any chosen vibrational mode, complete with antialiasing for presentations and publications.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Freq Analyzer](./Plugin-ORCA-Freq-Analyzer) — analyze vibrations from ORCA `.out` files
- [Plugin: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer) — visualize molecular orbitals from `.fchk` files
- [Plugin: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader) — automatic `.fchk` content dispatcher

-----

## Current behavior and data handling

FCHK record types and declared counts are checked against the coordinates, masses, frequency properties and normal-mode vectors. Incomplete or nonfinite records are rejected. Animation is bound to the loaded structure and stops when that structure is replaced or the analyzer is closed.

-----

*This page documents **Gaussian Freq Analyzer v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
