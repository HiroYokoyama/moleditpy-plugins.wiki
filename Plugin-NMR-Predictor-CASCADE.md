# Plugin: NMR Predictor (CASCADE)

**NMR Predictor (CASCADE)** predicts $^{1}\mathrm{H}$ and $^{13}\mathrm{C}$ NMR chemical shifts with [CASCADE](https://nova.chem.colostate.edu/v2/cascade/), a 3D graph neural network from the Paton group (Colorado State University), and estimates the **coupling pattern** of every signal — s, d, t, q, dd, dq, … with J in Hz. Results appear as an interactive spectrum with synchronized 3D atom highlighting.

> **This plugin sends the structure to an external server.** The molecule is sent as a SMILES string to the CASCADE web server (`nova.chem.colostate.edu`). Every prediction shows the exact SMILES and the server, and nothing is sent until you press **Send & Predict**. Do not use it for structures that must stay confidential. An internet connection is required.

> [!WARNING]
> **Upgrade to v2.0.6 if you used v2.0.5 or earlier.** In molecules whose two halves differ only in E/Z or R/S, such as (2E,5Z)-2,5-heptadiene, the shifts of the two halves could change places. Ring protons with ortho and meta partners (o-xylene, phthalates, naphthalene, furan) were shown as one averaged triplet instead of a dd, and the =CH2 of symmetric alkenes such as isobutene as a doublet instead of a singlet. Predict such compounds again.
>
> **Upgrade to v2.0.5 if you used v2.0.4 or earlier.** With averaging on (the default), earlier versions gave the two methyls of (CH3)2C=CHR one common shift, although they are not equivalent (17.3 and 25.7 ppm in 2-methyl-2-butene became about 21.5 ppm). Dimethylamides were affected too. Repeat such predictions.

| | |
| :--- | :--- |
| Repository | [`moleditpy_nmr_predictor_cascade`](https://github.com/HiroYokoyama/moleditpy_nmr_predictor_cascade) (screenshots in its README) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Analysis ▸ NMR Prediction (CASCADE)...` |
| Extra dependencies | `matplotlib` (RDKit, PyVista, NumPy, PySide6 come with MoleditPy) — **plus internet access to `nova.chem.colostate.edu`** |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. How a prediction runs

1. Draw or load a molecule. A 3D structure is recommended: E/Z and R/S are read from the 3D geometry and written into the SMILES.
2. `Analysis ▸ NMR Prediction (CASCADE)...` opens a dialog with the nucleus ($^{1}\mathrm{H}$ or $^{13}\mathrm{C}$), the spectrometer frequency, the averaging option, and **the SMILES that will be sent**.
3. **Send & Predict** submits the job. The server embeds the molecule, runs an MMFF conformer search, and predicts the shifts on the Boltzmann-weighted ensemble. Completion time depends on the server. The job runs on a background thread, so MoleditPy stays usable, and **Cancel** stops waiting.
4. The result is mapped onto your atoms by substructure matching.

Before anything is sent, the plugin refuses structures with more than one fragment (salts, solvent), structures that cannot be sanitized, and requests for a nucleus the molecule does not contain.

-----

## 2. Result window

- **Spectrum** (matplotlib) with zoom and pan. **Auto Fit** frames all peaks (±1 ppm for $^{1}\mathrm{H}$, ±10 ppm for $^{13}\mathrm{C}$).
- **Line broadening** is on by default: Lorentzian lines, 1 Hz wide for $^{1}\mathrm{H}$ and 2 Hz for $^{13}\mathrm{C}$. The width is adjustable, or the option can be switched off to show plain sticks.
- **Show multiplets** splits each signal by its estimated couplings at the chosen spectrometer frequency (on by default for $^{1}\mathrm{H}$).
- **Table**: atom index, type, shift, multiplicity, J, and CASCADE's **confidence** (High / Moderate / Low). For $^{13}\mathrm{C}$ the type is C / CH / CH2 / CH3, and the coupling columns show the $^{1}\mathrm{H}$-coupled multiplicity and $^{1}J_{\mathrm{CH}}$.
- **3D synchronization**: hovering or clicking a peak or a row highlights the atoms in MoleditPy's 3D view (without moving the camera). Picking an atom in 3D selects its row.
- Symmetry-equivalent atoms are averaged into one signal (optional), and the table exports to **CSV**. Two equal groups on one end of a double bond keep separate shifts unless they are really equivalent (2.0.5).

Settings (nucleus, frequency, display options) are remembered in `settings.json` next to the plugin.

-----

## 3. Coupling estimates

CASCADE predicts shifts only. The multiplets come from `coupling.py`, a small rule-based module shared with [NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2). Its version is shown in the About box of both plugins.

| Coupling | J (Hz) |
| :--- | :--- |
| $^{2}J$ geminal, sp3 / =CH2 | 12 / 2 |
| $^{3}J$ across a freely rotating single bond | 7 |
| $^{3}J$ across a ring bond | Karplus curve on the 3D dihedral |
| $^{3}J$ alkene cis / trans | 10 / 17 |
| $^{3}J$ aromatic ortho, $^{4}J$ meta | 7.5 / 1.5 |
| $^{3}J$ aldehyde H–C(=O)–C–H | 2.5 |
| $^{1}J_{\mathrm{CH}}$ sp3 / sp2 / aromatic / sp / formyl | 125 / 157 / 159 / 249 / 172, plus heteroatom increments |

OH, NH and SH protons are treated as exchanging (uncoupled). Equivalent protons do not split each other, and couplings are averaged over each equivalence class, as fast rotation and ring flipping do. Spectra are drawn first-order. The values are typical, for orientation, not a fit to a measured spectrum.

-----

## 4. Citation

If you use CASCADE's predictions, please cite: Y. Guan, S. V. Shree Sowndarya, L. C. Gallegos, P. C. St. John, R. S. Paton, *Chem. Sci.* **2021**, 12, 12012–12026. The web service is provided by its authors free of charge; the plugin is not affiliated with them.

-----

Spectra use a first-order model. Isotopically labelled hydrogen is not counted as ordinary 1H, and changing spectrometer frequency preserves J in Hz.

See [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) for the numerical checks and remaining limits.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2) — offline $^{1}\mathrm{H}$/$^{13}\mathrm{C}$ prediction with the same coupling estimates (needs Java, sends nothing)
- [Plugin: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer) — quantum-chemical NMR shielding tensor analysis

-----

*This page documents **NMR Predictor (CASCADE) v2.0.6**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
