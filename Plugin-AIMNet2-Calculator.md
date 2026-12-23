# Plugin: AIMNet2 Calculator

**AIMNet2 Calculator** runs machine-learning potential calculations with [AIMNet2](https://github.com/isayevlab/aimnetcentral) through its ASE calculator: near-DFT (ωB97M-D3 / B97-3c) energies and forces for organic molecules, fast enough to run on a laptop CPU.

> [!WARNING]
> **Upgrade to v0.2.1 if you used v0.2.0 or earlier.** Bond, ionization and attachment energies that combine a closed-shell run of the default model with an open-shell run (switched to AIMNet2-NSE automatically) mix two different models: compute the closed-shell species with AIMNet2-NSE too. AIMNet2-rxn accepted elements it was not trained on; it is limited to H, C, N and O now. Files and projects saved while a vibration was playing could hold displaced coordinates: check them. Repeat frequencies of linear molecules that list 3N-6 modes.

| | |
| :--- | :--- |
| Repository | [`moleditpy_aimnet2_calculator`](https://github.com/HiroYokoyama/moleditpy_aimnet2_calculator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.11, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ AIMNet2 Calculator...` |
| Extra dependencies | `aimnet` with its ASE extra (`pip install "aimnet[ase]"`; pulls in PyTorch). On a machine without an NVIDIA GPU, install the CPU build of PyTorch first (`pip install torch --index-url https://download.pytorch.org/whl/cpu`) to avoid several GB of CUDA libraries. The first calculation with each model downloads its weights (about 9 MB); later runs work offline. |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![AIMNet2 Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_aimnet2_calculator/main/docs/screenshot.png)

-----

## 1. Features

- **Tasks**: single point, geometry optimisation, harmonic frequencies, and optimisation followed by frequencies.
- **Models**: every released AIMNet2 model — AIMNet2 (ωB97M-D3, general organic chemistry, closed shell, the default), AIMNet2-NSE (ωB97M, radicals, triplets and other open-shell species), AIMNet2-2025 (B97-3c, the recommended B97-3c model), AIMNet2-B97-3c (legacy), AIMNet2-rxn (bond breaking and transition-state regions, neutral only) and AIMNet2-Pd (B97-3c, implicit THF, palladium chemistry).
- **Ensemble**: pick one of the four ensemble members of each model, or average all four.
- **Properties**: total energy (eV, Hartree, kcal/mol), forces (max / RMS), and frequencies with imaginary modes marked and the zero-point energy.
- **Atomic charges**: partial charges and the dipole from them.
- **Optimisation**: LBFGS, BFGS or FIRE (ASE), with a live graph of the energy and the largest force per step, a step table and Cancel. The optimised coordinates go back to the editor with an undo checkpoint.
- **Frequencies**: analytic Hessian from AIMNet2, with translations and rotations projected out.
- **Vibrations**: as above; the stick spectrum carries approximate IR intensities from AIMNet2's atomic charges (point-charge dipole derivatives), a qualitative guide rather than a DFT IR spectrum.
- **Charge and spin**: read from the molecule or set by hand. An open-shell molecule run with the default model switches to AIMNet2-NSE automatically; the other closed-shell models refuse it rather than silently computing it as closed shell.
- **Device**: CPU, CUDA or automatic.
- **Summary**: the energy on top and the other results in a labelled grid, with warnings highlighted and a Copy button for plain text. Calculations run on a background thread; the dialog stays responsive.
- **Layout**: settings in a scrolling left column (the mouse wheel scrolls the column instead of changing the field under the pointer), the summary and result tabs on the right, as in the Tblite Calculator.
- **Saving**: Save plot writes the optimisation graph or the IR spectrum as PNG, SVG or CSV; Save GIF writes the selected mode's animation, with FPS, transparent background, high-quality and arrow-scale options. Save results writes a text report (`.txt`) and the run as JSON (`.json`); Load results shows a saved run again, molecule included. Optimisation records the largest force per step.

## 2. Supported elements

H, B, C, N, O, F, Si, P, S, Cl, As, Se, Br, I. AIMNet2-Pd swaps As for Pd; AIMNet2-rxn supports H, C, N and O only. There are no other metals: for metal complexes use the [OrbMol Calculator](./Plugin-OrbMol-Calculator).

## 3. Notes

- Energies from different models (ωB97M-D3, NSE, B97-3c, B97-3c 2025, rxn, Pd) must not be combined: compare energies only within one model.
- Frequencies are meaningful only at a stationary point. The summary warns when the largest force is above 0.05 eV/Å; use Optimization + frequencies in that case.
- The ensemble average combines energies and forces; it reports no partial charges and uses a numerical Hessian, so it is about four times slower (frequencies more than that).
- `aimnet` and orb-models 0.7.0 require different versions of `nvalchemi-toolkit-ops`, so the AIMNet2 and OrbMol Calculators cannot share one Python environment with these releases.

## 4. Citation

If you use AIMNet2 results, please cite the AIMNet2 paper (Anstine, Zubatyuk and Isayev, *Chem. Sci.* 2025, doi:10.1039/D4SC08572H) along with this plugin: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25275658.svg)](https://doi.org/10.5281/zenodo.25275658). AIMNet2 and its weights are MIT licensed by their authors.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [OrbMol Calculator](./Plugin-OrbMol-Calculator) — the same layout with the other backend
- [Tblite Calculator](./Plugin-Tblite-Calculator) — GFN-xTB calculations

-----

*This page documents **AIMNet2 Calculator v0.2.1**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
