# Plugin: NMR Predictor (nmrshiftdb2)

**NMR Predictor (nmrshiftdb2)** predicts $^{1}\mathrm{H}$ and $^{13}\mathrm{C}$ NMR chemical shifts directly from 2D or 3D molecular structures using the [nmrshiftdb2](https://nmrshiftdb.nmr.uni-koeln.de/) statistical models, estimates the **coupling pattern** of every signal (s, d, t, q, dd, dq, … with J in Hz), and pairs an interactive spectrum with synchronized 3D atom highlighting. Everything runs locally; nothing is sent over the network.

| | |
| :--- | :--- |
| Repository | [`moleditpy_nmr_predicator_nmrshiftdb2`](https://github.com/HiroYokoyama/moleditpy_nmr_predicator_nmrshiftdb2) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | GPLv3 (retained) |
| Menu location | `Analysis ▸ NMR Prediction (nmrshiftdb2)` |
| Extra dependencies | None (uses RDKit, PyVista, NumPy, Matplotlib, PySide6) — **plus a Java Runtime Environment (JRE 8+) on PATH** |

See [Official Plugins](./Official-Plugins) for the full catalogue.

GPLv3 is retained. The bundled predictor JARs match upstream r2333 byte for byte; complete source/build correspondence for the stripped-down Predictor remains unverified. See [provenance and terms](https://github.com/HiroYokoyama/moleditpy_nmr_predicator_nmrshiftdb2/blob/main/nmr_predicator_nmrshiftdb2/THIRD_PARTY_SOURCES.md).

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

- **Interactive spectrum**: Visualized using Matplotlib with zoom, pan, and peak-picking tools. **Auto Fit** frames all peaks (±1 ppm for $^{1}\mathrm{H}$, ±10 ppm for $^{13}\mathrm{C}$).
- **Line broadening** (on by default, since 2.5.0): Lorentzian lines, 1 Hz wide for $^{1}\mathrm{H}$ and 2 Hz for $^{13}\mathrm{C}$; adjustable, or switch it off for plain sticks.
- **Multiplets** (since 2.5.0): **Show multiplets** splits each signal by its estimated couplings at the chosen spectrometer frequency (on by default for $^{1}\mathrm{H}$).
- **Hover cross-highlighting**: Hovering the cursor over any peak in the spectrum or over a row in the numerical results table dynamically highlights the corresponding atom in MoleditPy's 3D PyVista viewport.
- **Table view**: Detailed list showing assigned atom index, chemical element, predicted chemical shift ($\delta$ in ppm), its min/max range, and the estimated multiplicity and J. Exports to CSV.

-----

## 4. Coupling estimates

nmrshiftdb2 predicts shifts only. The multiplicities and J values come from `coupling.py`, a small rule-based module shared with [NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE) (its version is shown in the About box): geminal 12 Hz (=CH2 2 Hz), vicinal 7 Hz across a freely rotating bond, a Karplus curve on the 3D dihedral across ring bonds, alkene cis 10 / trans 17 Hz, aromatic ortho 7.5 / meta 1.5 Hz, aldehyde 2.5 Hz, and for $^{13}\mathrm{C}$ the $^{1}\mathrm{H}$-coupled multiplicity with $^{1}J_{\mathrm{CH}}$ (125 / 157 / 159 / 249 Hz by hybridisation, plus heteroatom increments). OH/NH/SH protons are treated as exchanging. These are typical values for orientation, drawn first-order — not a fit to a measured spectrum. See the [CASCADE page](./Plugin-NMR-Predictor-CASCADE#3-coupling-estimates) for the full table.

-----

Spectra use a first-order model. Isotopically labelled hydrogen is not counted as ordinary 1H, and changing spectrometer frequency preserves J in Hz.

See [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) for the numerical checks and remaining limits.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE) — $^{1}\mathrm{H}$/$^{13}\mathrm{C}$ prediction with a graph neural network on a web server (no Java; sends the SMILES externally)
- [Plugin: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo) — mass spectrometry molecular ion isotopic pattern simulation
- [Plugin: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer) — quantum-chemical NMR shielding tensor analysis

-----

*This page documents **NMR Predictor (nmrshiftdb2) v3.0.2**, and was last updated on 2026-10-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
