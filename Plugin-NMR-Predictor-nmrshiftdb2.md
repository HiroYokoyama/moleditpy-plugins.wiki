# Plugin: NMR Predictor (nmrshiftdb2)

**NMR Predictor (nmrshiftdb2)** predicts $^{1}\mathrm{H}$ and $^{13}\mathrm{C}$ NMR chemical shifts directly from 2D or 3D molecular structures using the [nmrshiftdb2](https://nmrshiftdb.nmr.uni-koeln.de/) statistical models, pairing an interactive stick spectrum with synchronized 3D atom highlighting.

| | |
| :--- | :--- |
| Repository | [`moleditpy_nmr_predicator_nmrshiftdb2`](https://github.com/HiroYokoyama/moleditpy_nmr_predicator_nmrshiftdb2) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Analysis ▸ NMR Prediction (nmrshiftdb2)` |
| Extra dependencies | None (uses RDKit, PyVista, NumPy, Matplotlib, PyQt6) — **plus a Java Runtime Environment (JRE 8+) on PATH** |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Java Runtime Environment (JRE) requirement

The prediction engine is based on the nmrshiftdb2 Java library (`predictorh.jar`, CDK libraries).
- A Java Runtime Environment (JRE 8 or newer) must be installed on your system and accessible via the system `PATH` (`java -version`).
- The necessary `.jar` archive files ship bundled inside the plugin package (`lib/` folder), so no external compilation or Maven installation is required.

-----

## 2. Nuclei and prediction models

- **$^{1}\mathrm{H}$ NMR**: Predicts proton chemical shifts with stereochemical sensitivity where 3D coordinates or defined stereo-bonds are available.
- **$^{13}\mathrm{C}$ NMR**: Predicts carbon-13 shifts based on atom hybridization, connectivity environments, and substituent inductive/mesomeric effects.
- **Fast execution**: Employs pre-trained HOSE (Hierarchically Ordered Spherical description of Environment) code databases and neural network models for near-instantaneous calculations.

-----

## 3. Interactive spectrum and 3D atom synchronization

- **Interactive stick spectrum**: Visualized using Matplotlib with zoom, pan, and peak-picking tools.
- **Hover cross-highlighting**: Hovering the cursor over any peak in the spectrum or over a row in the numerical results table dynamically highlights the corresponding atom in MoleditPy's 3D PyVista viewport.
- **Table view**: Detailed list showing assigned atom index, chemical element, predicted chemical shift ($\delta$ in ppm), and confidence intervals.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo) — mass spectrometry molecular ion isotopic pattern simulation
- [Plugin: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer) — quantum-chemical NMR shielding tensor analysis

-----

*This page documents **NMR Predictor (nmrshiftdb2) v2.4.1**, and was last updated on 2026-09-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
