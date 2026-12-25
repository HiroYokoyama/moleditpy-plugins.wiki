# Plugin: NMR 2D Predictor (nmrshiftdb2)

**NMR 2D Predictor (nmrshiftdb2)** predicts the correlation peaks of HSQC, HMBC, COSY and NOESY spectra from the 3D structure and places them at chemical shifts from bundled nmrshiftdb2 experimental data. Everything runs locally.

| | |
| :--- | :--- |
| Repository | [`moleditpy_nmr_2d_predictor_nmrshiftdb2`](https://github.com/HiroYokoyama/moleditpy_nmr_2d_predictor_nmrshiftdb2) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | GPL-3.0-only |
| Menu location | `Analysis ▸ 2D NMR Prediction (nmrshiftdb2)...` |
| Extra dependencies | None beyond the MoleditPy environment; reference data is included in the ZIP |

See [Official Plugins](./Official-Plugins) for the full catalogue.

Plugin code is GPL-3.0-only. The bundled reference data is under the nmrshiftdb2 Database License. Keep the license and attribution notices with the code and data.

-----

## 1. Use

1. Install the complete release ZIP through the Plugin Installer.
2. Draw or load a molecule and choose `Analysis ▸ 2D NMR Prediction (nmrshiftdb2)...`.
3. Choose a reference solvent (CDCl3, DMSO-d6, CD3OD, D2O, Acetone-d6, C6D6, Pyridine-d5, THF-d8, CD3CN or CCl4) and a geometry, then press **Predict**.

| Geometry | Use it for |
| :--- | :--- |
| **Current 3D structure** | A rigid molecule, or one conformation you want to test |
| **Conformer ensemble** | A flexible molecule: conformers are generated and weighted by gas-phase force-field energy |

-----

## 2. Experiments

| Experiment | A peak means | Taken from |
| :--- | :--- | :--- |
| HSQC | H bound to C; CH2 is negative (red) | bonds |
| HMBC | H and C two or three bonds apart | bonds, and the H–C–X–C dihedral for 3J |
| COSY | H and H with a resolved J, allylic 4J included | bonds, and the Karplus curve in rings |
| NOESY | H and H within 5 Å | distance, averaged as r⁻⁶ |

-----

## 3. Result window

- One experiment is shown at a time, as a spectrum with stick projections along both axes and as a table.
- **Show weak** hides or shows weak peaks. **NOE up to** sets the distance limit of the NOESY peaks.
- Selecting a peak marks both nuclei in the 3D view, joined by a line and labelled with atom number and shift.
- A dashed peak has at least one shift that the chosen solvent could not supply and that was taken from all solvents. Correlations without any reference shift stay in the table with an empty position.
- **Export CSV** writes all four experiments.

-----

## 4. Stereochemistry

- E/Z and tetrahedral configurations decide the dihedral angles and distances, so isomers give different J values and NOEs.
- Diastereotopic protons (CH2 beside a stereocentre, axial/equatorial, =CH2) are separate rows. The database has one shift per carbon, so the two protons of a CH2 share a position although their couplings and NOEs differ.
- Undefined stereocentres get one arbitrary configuration in the ensemble, and the result says so.

-----

## 5. Accuracy and limits

> [!IMPORTANT]
> The predicted correlations have **not** been compared with measured 2D spectra. Use them to plan or check an assignment, not as proof of a structure.

- Shift errors on held-out molecules: in CDCl3, 0.130 ppm for 1H and 1.68 ppm for 13C, with a value for about half of the atoms. The all-solvent data alone gives 0.163 and 1.81 ppm, for about 70 % of the atoms.
- J values come from typical values and Karplus curves, not from calculations. Strong, medium and weak follow J or the distance, not a simulated intensity.
- The sign of the NOE is not modelled. It is near zero for some medium-sized molecules (roughly 1000 g/mol), where ROESY is needed.
- Four-bond HMBC peaks, one-bond HMBC artefacts and exchangeable protons (OH, NH, SH) are left out.
- Charged molecules, radicals and elements other than H, C, N, O, F, Si, P, S, Cl, Br and I are rejected.

See [Validation](https://github.com/HiroYokoyama/moleditpy_nmr_2d_predictor_nmrshiftdb2/blob/v0.1.1/docs/VALIDATION.md) for details.

-----

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2) — 1D 1H and 13C spectra from the same data
- [Plugin: NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE) — 1D prediction with a graph neural network on a web server (sends the SMILES externally)

-----

*This page documents **NMR 2D Predictor (nmrshiftdb2) v0.1.1**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
