# Plugin: MS Spectrum Simulation Neo

**MS Spectrum Simulation Neo** simulates electron ionization mass spectrometry (EI-MS) fragmentation and isotopic patterns for molecular structures in MoleditPy, rendering interactive mass spectra with Gaussian peak broadening and formula assignments.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/MS_Spectrum_Simulation_Neo`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Analysis ▸ MS Spectrum Neo` |
| Extra dependencies | None (uses RDKit, NumPy, PyQt6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Mass spectrometry simulation features

- **Molecular ion & isotope distribution**: Calculates exact monoisotopic mass and simulates isotopic cluster abundances ($M, M+1, M+2$) based on IUPAC natural isotopic abundances ($^{13}\mathrm{C}, ^{2}\mathrm{H}, ^{15}\mathrm{N}, ^{18}\mathrm{O}, ^{34}\mathrm{S}, ^{37}\mathrm{Cl}, ^{81}\mathrm{Br}$).
- **Fragmentation rules**: Evaluates common mass-spectral cleavage pathways (alpha-cleavage, inductive cleavage, McLafferty-like rearrangements, neutral losses such as $-\mathrm{H_2O}, -\mathrm{CO}, -\mathrm{CH_3}$).
- **Gaussian peak broadening**: Applies realistic instrumental peak-broadening convolutions across discrete $m/z$ stick peaks.

-----

## 2. Interactive spectrum viewer

- **Navigation**: Pan, zoom, and cursor tracking across the full mass-to-charge ($m/z$) domain.
- **Fragment inspection**: Hovering or clicking on prominent peaks reveals the probable fragment composition, molecular formula, neutral loss identity, and relative abundance.
- **Peak labeling**: Automatically annotates the base peak ($100\%$ intensity) and molecular ion cluster.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2) — NMR chemical shift prediction
- [Plugin: Compound Info Report](./Plugin-Compound-Info-Report) — comprehensive molecular property reporting

-----

*This page documents **MS Spectrum Simulation Neo v2026.09.21**, and was last updated on 2026-09-21. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
