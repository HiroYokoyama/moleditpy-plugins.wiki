# Plugin: MS Spectrum Simulation Neo

**MS Spectrum Simulation Neo** calculates and visualizes the molecular ion peak and isotopic distribution patterns for molecular structures in MoleditPy, rendering interactive mass spectra with optional Gaussian peak broadening.

> [!NOTE]
> This plugin predicts the intact **molecular ion peak** ($[M]^{+\bullet}$) and adduct isotopic clusters only ($[M+\mathrm{H}]^+$, $[M+\mathrm{Na}]^+$, etc.). It does **not** simulate mass spectrometry fragmentation, cleavage pathways, or neutral losses.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.12.13 or earlier.** For a molecule drawn with a charge, the number of added ions was wrong: benzoate at z = +1 is now $[M+2\mathrm{H}]^+$ at m/z 123.04. Calculate adducts of charged drawings again.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/MS_Spectrum_Simulation_Neo`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Analysis ▸ MS Spectrum Neo` |
| Extra dependencies | None (uses RDKit, NumPy, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Mass spectrometry simulation features

- **Molecular ion & isotope distribution**: Calculates exact monoisotopic mass and simulates isotopic cluster abundances ($M, M+1, M+2, \dots$) based on IUPAC natural isotopic abundances ($^{13}\mathrm{C}, ^{2}\mathrm{H}, ^{15}\mathrm{N}, ^{18}\mathrm{O}, ^{34}\mathrm{S}, ^{37}\mathrm{Cl}, ^{81}\mathrm{Br}$, etc.). Faithfully reproduces isotope distributions for halogenated and heteroatomic compounds.
- **Charge & adduct selection**: Supports customizable ionization charges ($z = \pm 1, \pm 2, \dots$) and common adduct species ($[M]^{+\bullet}, [M+\mathrm{H}]^+, [M+\mathrm{Na}]^+, [M+\mathrm{K}]^+, [M-\mathrm{H}]^-$, etc.).
- **No fragmentation**: Simulates only the molecular ion / adduct isotopic envelope; fragmentation pathways (e.g. $\alpha$-cleavage, McLafferty rearrangements, radical fragmentations, or neutral losses) are not simulated.
- **Gaussian peak broadening**: Applies realistic instrumental peak-broadening convolutions (with adjustable width $\sigma$ in Da) across discrete $m/z$ stick peaks to generate continuous profile curves.

-----

## 2. Interactive spectrum viewer & export

- **Navigation**: Pan, zoom, and cursor tracking across the mass-to-charge ($m/z$) domain.
- **Peak labeling**: Automatically annotates isotopic peak $m/z$ values and relative abundances within the molecular ion cluster.
- **Export & reporting**: Export simulated spectra as high-resolution images, CSV peak tables, or PDF summary reports.
- **Live synchronization**: Real-time synchronization with edits from the MoleditPy main window (supports both 2D and 3D molecular structures). Without a drawing (XYZ import) the 3D structure is used (2026.12.24).

-----

## Usage notes

Ion masses and isotope patterns use explicit isotope composition. The m/z calculation includes ion charge and uses the molecule’s formal charge when available. Limits are 10,000 atoms per formula or ion and 500,000 profile grid points.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2) — NMR chemical shift prediction
- [Plugin: Compound Info Report](./Plugin-Compound-Info-Report) — comprehensive molecular property reporting

-----

*This page documents **MS Spectrum Simulation Neo v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
