# Plugin: OrbMol Calculator

**OrbMol Calculator** runs machine-learning potential calculations with [OrbMol](https://github.com/orbital-materials/orb-models) through its ASE calculator: near-DFT (ωB97M-V/def2-TZVPD) energies and forces for molecules of almost any element, including metal complexes, ions and open-shell species.

> [!WARNING]
> **Upgrade to v0.2.2 if you used v0.2.1 or earlier.** After switching back to a precision used earlier in the same session, a run used the precision of the model loaded last. Files and projects saved while a vibration was playing could hold displaced coordinates: check them. Repeat frequencies of linear molecules that list 3N-6 modes.

| | |
| :--- | :--- |
| Repository | [`moleditpy_orbmol_calculator`](https://github.com/HiroYokoyama/moleditpy_orbmol_calculator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.12, <3.13` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ OrbMol Calculator...` |
| Extra dependencies | `orb-models` (`pip install orb-models`; pulls in PyTorch). **Python 3.12 only**: orb-models 0.7.0 pins `dm-tree==0.1.8`, which has no wheels for Python 3.13 or later and does not build from source there. PyTorch must be older than 2.16, because orb-models 0.7.0 calls `torch.jit.script`, which PyTorch 2.16 removed (`pip install "torch<2.16" orb-models`). On a machine without an NVIDIA GPU, install the CPU build of PyTorch first (`pip install "torch<2.16" --index-url https://download.pytorch.org/whl/cpu`). The first calculation with each model downloads its weights (about 100 MB); later runs work offline. |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![OrbMol Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_orbmol_calculator/main/docs/screenshot.png)

-----

## 1. Features

- **Tasks**: single point, geometry optimisation, harmonic frequencies, and optimisation followed by frequencies.
- **Models**: every released OrbMol model — OrbMol-v2 (adds a learned long-range Coulomb term, the default), OrbMol-v1 conservative (forces are exact energy gradients) and OrbMol-v1 direct (fastest; forces are predicted directly).
- **Precision**: Automatic (default from 0.2.3: float32-highest for the tasks with frequencies, float32-high for the others), float32-high, float32-highest or float64.
- **Properties**: total energy (eV, Hartree, kcal/mol), forces (max / RMS), and frequencies with imaginary modes marked and the zero-point energy. orb-models releases after 0.7.0 also report OrbMol-v2's experimental atomic charges and the dipole from them.
- **Optimisation**: LBFGS, BFGS or FIRE (ASE), with a live graph of the energy and the largest force per step, a step table and Cancel. The optimised coordinates go back to the editor with an undo checkpoint.
- **Frequencies**: numerical Hessian from the forces, with translations and rotations projected out.
- **Vibrations**: as above; the stick spectrum shows band positions only, because orb-models 0.7.0 gives no atomic charges (later releases that report charges add approximate IR intensities).
- **Charge and spin**: read from the molecule or set by hand; every model takes any charge and multiplicity. XYZ files with d- or f-block metals, or loaded without chemistry checks, carry no charge or spin: Run shows the values it would use and asks first (0.2.1; earlier versions stopped with an error).
- **Device**: CPU, CUDA or automatic.
- **Summary**: the energy on top and the other results in a labelled grid, with warnings highlighted and a Copy button for plain text. Calculations run on a background thread; the dialog stays responsive.
- **Layout**: settings in a scrolling left column (the mouse wheel scrolls the column instead of changing the field under the pointer), the summary and result tabs on the right, as in the Tblite Calculator.
- **Saving**: Save plot writes the optimisation graph or the IR spectrum as PNG, SVG or CSV; Save GIF writes the selected mode's animation, with FPS, transparent background, high-quality and arrow-scale options. Save results writes a text report (`.txt`) and the run as JSON (`.json`); Load results shows a saved run again, molecule included. Optimisation records the largest force per step.

## 2. Supported elements

H to Bi (atomic numbers 1–83), the range of the OMol25 training data.

## 3. Notes

- All three models share the ωB97M-V reference, so their energies are on the same scale.
- Frequencies are meaningful only at a stationary point. The summary warns when the largest force is above 0.05 eV/Å; use Optimization + frequencies in that case.
- The direct model's forces are not exact energy gradients, so its frequencies are less reliable than those of the conservative models.
- OrbMol was trained on molecules; periodic systems are not supported here.
- orb-models 0.7.0 and `aimnet` require different versions of `nvalchemi-toolkit-ops`, so the OrbMol and AIMNet2 Calculators cannot share one Python environment with these releases.

## 4. Citation

If you use OrbMol results, please cite the Orb-v3 paper (Rhodes et al., 2025, arXiv:2504.06231) and the OMol25 dataset (Levine et al., 2025, arXiv:2505.08762) along with this plugin: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25275686.svg)](https://doi.org/10.5281/zenodo.25275686). orb-models and the OrbMol weights are Apache-2.0 licensed by Orbital Materials.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [AIMNet2 Calculator](./Plugin-AIMNet2-Calculator) — the same layout with the other backend
- [Tblite Calculator](./Plugin-Tblite-Calculator) — GFN-xTB calculations

-----

*This page documents **OrbMol Calculator v0.2.3**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
