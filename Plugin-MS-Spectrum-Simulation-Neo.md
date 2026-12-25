# Plugin: MS Spectrum Simulation Neo

**MS Spectrum Simulation Neo** calculates and visualizes the molecular ion peak and isotopic distribution patterns for molecular structures in MoleditPy, rendering interactive mass spectra with optional Gaussian peak broadening.

> [!NOTE]
> This plugin predicts the intact **molecular ion peak** ($[M]^{+\bullet}$) and adduct isotopic clusters only ($[M+\mathrm{H}]^+$, $[M+\mathrm{Na}]^+$, etc.). It does **not** simulate mass spectrometry fragmentation, cleavage pathways, or neutral losses.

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

## 1. Ions and isotope patterns

The plugin takes the formula of the current molecule. **Sync with Main Window** follows your edits, and **Use 2D molecule** reads the drawing; without a drawing (XYZ import) the 3D structure is used. You can also type a formula, with isotope labels such as `[13C]` or `D`. Typing turns synchronization off.

- **Charge (z)** runs from -10 to 10. It starts from the formal charge of the molecule, or +1.
- **Adduct** lists the choices for that sign. Positive: M, H, Na, K, NH4 and CH3CN+H. Negative: M, deprotonation, Cl, formate and acetate.
- **Mass Information** shows the neutral average and exact masses and the monoisotopic m/z of the ion.
- Isotope patterns use natural abundances. Labeled isotopes keep their stated composition. A formula or ion can have up to 10,000 atoms.

-----

## 2. Spectrum and export

- **Gaussian Broadening** (on by default) draws a smooth curve. **Width** is the sigma in Da (default 0.04).
- Scroll to zoom, drag to pan and double-click to reset the view. Peaks are labeled with their m/z.
- **Export to Image**, **Export CSV** and **PDF Report** save the result.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2) — NMR chemical shift prediction
- [Plugin: Compound Info Report](./Plugin-Compound-Info-Report) — comprehensive molecular property reporting

-----

*This page documents **MS Spectrum Simulation Neo v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
