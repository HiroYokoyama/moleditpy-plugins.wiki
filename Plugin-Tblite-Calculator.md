# Plugin: Tblite Calculator

**Tblite Calculator** runs GFN-xTB calculations through the [tblite](https://github.com/tblite/tblite) library: single points, geometry optimisation, vibrational frequencies and molecular orbital plots. Single points are the default and never move the atoms; the optimisation and frequency modes need ASE. A dedicated optimiser with the same engine is also available as the [xTB Optimizer](./Plugin-xTB-Optimizer).

| | |
| :--- | :--- |
| Repository | [`moleditpy_tblite_calculator`](https://github.com/HiroYokoyama/moleditpy_tblite_calculator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ Tblite Calculator...` |
| Extra dependencies | `tblite` — on Windows install it from conda-forge (`mamba install -c conda-forge tblite-python`); PyPI ships no Windows wheels. `ase` (`pip install ase`) is needed only for geometry optimisation and frequencies |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![Tblite Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_tblite_calculator/main/docs/images/orbitals.png)

-----

## 1. Calculations

The **Mode** list offers **Single point** (default), **Vertical IP / EA (IPEA1-xTB)**, **Geometry optimization**, **Frequencies (at current geometry)** and **Optimization + frequencies**.

- **Methods**: GFN2-xTB, GFN1-xTB, IPEA1-xTB.
- **Properties**: total energy, forces (max / RMS), Mulliken charges, per-atom energies, dipole and quadrupole moments, orbital energies with HOMO/LUMO and gap, Wiberg bond orders.
- **Vertical IP / EA**: IPEA1-xTB following the xtb program's `--vipea` protocol (ΔSCC energy differences minus the empirical IPEA shift of 4.8455 eV).
- **Charge and spin**: read from the molecule (RDKit formal charge and radical electrons) or set by hand; a uniform electric field, spin polarisation and the electronic temperature (default 300 K) are under Advanced.
- **Solvation**: ALPB and GBSA, with an editable solvent list (any solvent name tblite knows can be typed in). CPCM/COSMO/PCM need a ddX-enabled tblite build that the standard packages do not ship, so they are not offered.
- **Geometry optimisation** (needs ASE): LBFGS, BFGS or FIRE (force threshold 0.01 eV/Å and 500 steps by default), with a live step table and convergence graph. The optimised coordinates go back to the editor as one undo step.

-----

## 2. Frequencies

Frequencies need ASE. The plugin computes harmonic frequencies from a numerical Hessian, with ZPE and IR intensities. The **Vibrations** tab lists the modes, draws the spectrum and plays the selected mode in the 3D view. Optimisation and frequencies can run back to back.

The frequencies come from finite differences of tblite forces (0.005 Å steps, 6N single points), so run them at an optimised geometry; the summary warns when the structure is not a stationary point. IR intensities use the double-harmonic approximation with tblite's dipole, taken about the centre of mass for ions.

-----

## 3. Molecular orbitals

In the **Orbitals** tab, select an orbital and press **Show orbital** (or double-click it) to draw its +/− isosurfaces in the 3D view; **Save cube…** writes it as a Gaussian cube file. Isovalue, opacity, colours, grid points and margin are adjustable, and spin-polarized runs list and plot alpha and beta orbitals separately. The orbitals are evaluated with the same engine as the ORCA / Gaussian / GAMESS / Molden Result Analyzers. The tab lists the highest orbital at the top, like an energy-level diagram.

tblite does not report its basis set, so the plugin rebuilds the GFN2 / GFN1 / IPEA1 basis from tblite 0.8.0's parameter tables and checks it against tblite's own overlap matrix before drawing. If a tblite release changes the basis or its conventions, plotting is refused with a message instead of showing a wrong orbital. IPEA1 adds diffuse s functions, so its virtual orbitals can reach beyond the default 4 Å margin; increase the margin if a lobe looks cut off.

-----

## 4. Saving and loading results

tblite runs inside MoleditPy and writes no files of its own. The **Save results…** menu saves the run:

- **Results file (.pmetbl)…** keeps the whole run in one file: molecule, settings, and every result including MO coefficients and normal modes. Open it with **Load results…**, **File > Open**, or by dragging it onto the window: every tab is filled again, with orbital plots and mode animation working, and nothing is recalculated. **File > Open** and drag and drop open the saved molecule as a new document, after asking about unsaved changes. **Load results…** asks first if the editor holds a different molecule.
- **Logs (report, orbital CSV, Molden)…** writes files for other programs:
  - `<name>.txt`: a text report with settings, summary, per-atom charges/energies/forces, orbitals, bond orders, optimisation steps, frequencies with IR intensities, and the final geometry.
  - `<name>_orbitals.csv`: orbital energies and occupations.
  - `<name>.molden`: the basis and MO coefficients, which open in [Molden Analyzer](./Plugin-Molden-Analyzer), Jmol, Avogadro, Multiwfn or PySCF. It is written only after the basis passes the same check as the orbital plots.

-----

## 5. The window

- **Layout**: settings in a scrolling left column, results on the right; the mouse wheel scrolls the settings without changing values.
- **Summary panel**: the energy stands out on top and the other values sit in a labelled grid, with warnings for an unconverged optimisation or imaginary frequencies and a Copy button that copies the summary as plain text. The panel is shared with the AIMNet2 and OrbMol Calculators, so all three read the same way.
- **Save plot / Save GIF**: the optimisation graph or IR spectrum as PNG, SVG or CSV; the selected vibration as an animated GIF (FPS, transparent background, high quality options). An **Arrow scale** setting sizes the displacement arrows.
- Calculations run in the background. **Cancel** stops an optimisation or frequency run at its next step; a single point cannot be interrupted, and the dialog stays open until it finishes.

-----

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [xTB Optimizer](./Plugin-xTB-Optimizer) — geometry optimization with the same engine

-----

*This page documents **Tblite Calculator v0.5.5**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
