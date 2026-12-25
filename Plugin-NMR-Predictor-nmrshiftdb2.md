# Plugin: NMR Predictor (nmrshiftdb2)

**NMR Predictor (nmrshiftdb2)** estimates 1H and 13C chemical shifts from 2D or 3D structures using bundled nmrshiftdb2 experimental data and an original Python + RDKit reference search. It offers solvent selection, reference ranges and counts, estimated couplings, an interactive spectrum and synchronized 3D atom highlighting. Everything runs locally; no Java runtime or first-run data generation is required.

> [!WARNING]
> **Upgrade to v4.1.0 if you used v4.0.5 or earlier.** The two equal groups on the nitrogen of a tertiary amide, and on the carbon of a C=N, got one averaged 13C shift (the methyls of DMF are now 31.0 and 36.1 ppm instead of 33.6 for both). Predict such compounds again.
>
> **Upgrade to v4.0.5 if you used v4.0.4 or earlier.** The two methyls of (CH3)2C=CHR and other pairs of equal groups on a double bond got one averaged 13C shift, although they differ by about 8 ppm (2-methyl-2-butene is now 17.9 and 25.7 ppm). Predict terpenes, prenyl and isopropylidene compounds again. Multiplets of aromatic rings with ortho and meta couplings were averaged too.

| | |
| :--- | :--- |
| Repository | [`moleditpy_nmr_predicator_nmrshiftdb2`](https://github.com/HiroYokoyama/moleditpy_nmr_predicator_nmrshiftdb2) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | GPL-3.0-only |
| Menu location | `Analysis ▸ NMR Prediction (nmrshiftdb2)` |
| Extra dependencies | Uses RDKit, PyVista, NumPy, Matplotlib and PySide6 from the MoleditPy environment; reference data is included in the ZIP |

See [Official Plugins](./Official-Plugins) for the full catalogue.

Plugin code is GPL-3.0-only. The bundled reference data is under the nmrshiftdb2 Database License. Keep the license and attribution notices with the code and data.

-----

## 1. Installation and solvent selection

Install the complete release ZIP through Plugin Manager. Keep `data/` and the notices with the code. The compressed reference index is loaded into memory on first use and reused within the session.

Choose a nucleus and reference solvent under `Analysis ▸ NMR Prediction (nmrshiftdb2)`. The choices are CDCl3, DMSO-d6, CD3OD, D2O, Acetone-d6, C6D6, Pyridine-d5, THF-d8, CD3CN and CCl4. References in the selected solvent always come first. Reference availability varies by solvent. Reported temperatures are restricted to 273–323 K; unreported temperatures are included. There is no temperature or concentration correction.

**Fill missing shifts from all solvents** (on by default, since 4.2.0) gives a value to carbon-bound sites that the selected solvent does not cover. These values come from all solvents together, including spectra that name none, and still need three independent molecules. They ignore the solvent effect, so treat them as a rough guide, above all in C6D6 and D2O. Clear the option to use the selected solvent alone.

On held-out molecules, CDCl3 alone gives a value for 49.6 % of 1H and 45.5 % of 13C targets (mean errors 0.130 and 1.68 ppm). The all-solvent data alone reaches 72.4 % and 68.7 % (0.163 and 1.81 ppm). The two tests use different sets of molecules, and the error of the filled sites alone was not measured.

-----

## 2. Search and interpretation

A known stereostructure can use its experimental reference-group median. Other structures search rooted neighborhoods at bond radii 4, 3 and 2, requiring at least three independent molecular connectivities. Duplicate spectra and symmetric sites do not inflate that count. Local environments can support an estimate without an identical molecule in the database; insufficient references leave the site unsupported.

Search keys include E/Z and tetrahedral configurations. Specified configurations are retained and unspecified configurations stay separate. A 3D conformer can supply missing stereo tags. Enantiomers share references in the supported achiral solvents; diastereomers remain distinct. Local matches consider only stereochemistry within the matched neighborhood.

All carbon-bound protons on one carbon receive the same group estimate. Individual diastereotopic H shifts, OH/NH/SH, enhanced stereo and non-tetrahedral stereo are unsupported. Charged molecules, radicals, disconnected structures, unsupported elements and isotope substitutions other than 1H/13C are rejected. The heavy-atom limit is 256.

**Reference min/max are the contributing experimental values, not a confidence interval.** `Ref. molecules` counts independent molecular connectivities. A single reference with a zero range does not establish high accuracy. `Exact` identifies the same stereostructure; `Local (n)` gives the neighborhood radius in bonds. `All solvents (n)` marks a shift filled from all solvents; "no stereo" means that the configuration was ignored. Partial coverage leaves missing sites unsupported, and no coverage produces an explicit reference-unavailable message.

-----

## 3. Interactive spectrum and 3D atom synchronization

- **Interactive spectrum**: Visualized using Matplotlib with zoom, pan, and peak-picking tools. **Auto Fit** frames all peaks (±1 ppm for $^{1}\mathrm{H}$, ±10 ppm for $^{13}\mathrm{C}$).
- **Line broadening** (on by default, since 2.5.0): Lorentzian lines, 1 Hz wide for $^{1}\mathrm{H}$ and 2 Hz for $^{13}\mathrm{C}$; adjustable, or switch it off for plain sticks.
- **Multiplets** (since 2.5.0): **Show multiplets** splits each signal by its estimated couplings at the chosen spectrometer frequency (on by default for $^{1}\mathrm{H}$).
- **Orange triangles** (since 4.2.0): Mark the shifts filled from all solvents, along the top edge of the spectrum.
- **Hover cross-highlighting**: Hovering the cursor over any peak in the spectrum or over a row in the numerical results table dynamically highlights the corresponding atom in MoleditPy's 3D PyVista viewport.
- **Table view**: Detailed list showing assigned atom index, chemical element, predicted chemical shift ($\delta$ in ppm), reference min/max, independent reference counts, match types, and estimated multiplicity and J. Exports to CSV.

-----

## 4. Coupling estimates

nmrshiftdb2 predicts shifts only. The multiplicities and J values come from `coupling.py`, a small rule-based module shared with [NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE) (its version is shown in the About box): geminal 12 Hz (=CH2 2 Hz), vicinal 7 Hz across a freely rotating bond, a Karplus curve on the 3D dihedral across ring bonds, alkene cis 10 / trans 17 Hz, aromatic ortho 7.5 / meta 1.5 Hz, aldehyde 2.5 Hz, and for $^{13}\mathrm{C}$ the $^{1}\mathrm{H}$-coupled multiplicity with $^{1}J_{\mathrm{CH}}$ (125 / 157 / 159 / 249 Hz by hybridisation, plus heteroatom increments). OH/NH/SH protons are treated as exchanging. These are typical values for orientation, drawn first-order — not a fit to a measured spectrum. See the [CASCADE page](./Plugin-NMR-Predictor-CASCADE#3-coupling-estimates) for the full table. The groups on an amide nitrogen or a C=N are told apart by their position in the 3D structure; the reference data for them are few, and almost none exist for 1H (4.1.0).

-----

Spectra use a first-order model. Isotopically labelled hydrogen is not counted as ordinary 1H, and changing spectrometer frequency preserves J in Hz.

See [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) for the numerical checks and remaining limits.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NMR 2D Predictor (nmrshiftdb2)](./Plugin-NMR-2D-Predictor-nmrshiftdb2) — HSQC, HMBC, COSY and NOESY correlation peaks from the 3D structure
- [Plugin: NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE) — $^{1}\mathrm{H}$/$^{13}\mathrm{C}$ prediction with a graph neural network on a web server (sends the SMILES externally)
- [Plugin: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo) — mass spectrometry molecular ion isotopic pattern simulation
- [Plugin: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer) — quantum-chemical NMR shielding tensor analysis

-----

*This page documents **NMR Predictor (nmrshiftdb2) v4.2.0**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
