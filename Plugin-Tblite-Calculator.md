# Plugin: Tblite Calculator

**Tblite Calculator** runs GFN-xTB calculations through the [tblite](https://github.com/tblite/tblite) library: single points, geometry optimisation, vibrational frequencies and molecular orbital plots. Single points are the default and never move the atoms; the optimisation and frequency modes (from v0.2.0) need ASE. A dedicated optimiser with the same engine is also available as the [xTB Optimizer](./Plugin-xTB-Optimizer).

> [!WARNING]
> **Upgrade to v0.5.3 if you used v0.5.2 or earlier.** Files and projects saved while a vibration was playing, or right after loading another run, could hold displaced or mixed structures: check them and save again. Repeat frequencies of linear molecules that list 3N-6 modes. IP/EA reports named the method of the dialog instead of IPEA1-xTB, which was the one used.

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

![Tblite Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_tblite_calculator/main/docs/screenshot.png)

-----

## 1. Features

- **Methods**: GFN2-xTB, GFN1-xTB, IPEA1-xTB.
- **Properties**: total energy, forces (max / RMS), Mulliken charges, per-atom energies, dipole and quadrupole moments, orbital energies with HOMO/LUMO and gap, Wiberg bond orders.
- **Vertical IP / EA**: IPEA1-xTB following the xtb program's `--vipea` protocol (ΔSCC energy differences minus the empirical IPEA shift of 4.8455 eV).
- **Solvation**: ALPB and GBSA, with an editable solvent list (any solvent name tblite knows can be typed in). CPCM/COSMO/PCM need a ddX-enabled tblite build that the standard packages do not ship, so they are not offered.
- **Geometry optimisation** (from v0.2.0, needs ASE): LBFGS, BFGS or FIRE, with a live step table and convergence graph and a Cancel button. The optimised coordinates go back to the editor as one undo step.
- **Frequencies** (from v0.2.0, needs ASE): harmonic frequencies from a numerical Hessian, with ZPE and IR intensities. The **Vibrations** tab lists the modes, draws the spectrum and plays the selected mode in the 3D view. Optimisation and frequencies can run back to back.
- **Molecular orbitals** (from v0.3.0): in the **Orbitals** tab, select an orbital and press **Show orbital** (or double-click it) to draw its +/− isosurfaces in the 3D view; **Save cube…** writes it as a Gaussian cube file. Isovalue, opacity, colours, grid points and margin are adjustable, and spin-polarized runs list and plot alpha and beta orbitals separately. The orbitals are evaluated with the same engine as the ORCA / Gaussian / GAMESS / Molden Result Analyzers.
- **Save results** (from v0.4.0): tblite runs inside MoleditPy and writes no files of its own, so **Save results…** writes the run under a name you choose: `<name>.txt`, a text report (settings, summary, per-atom charges/energies/forces, orbitals, bond orders, optimisation steps, frequencies with IR intensities, final geometry); `<name>_orbitals.csv`, orbital energies and occupations; and `<name>.molden`, the basis and MO coefficients, which open in [Molden Analyzer](./Plugin-Molden-Analyzer), Jmol, Avogadro, Multiwfn or PySCF. The Molden file is written only after the basis passes the same check as the orbital plots.
- **Save results menu** (from v0.5.1): **Results file (.pmetbl)…** saves the run to reopen; **Logs (report, orbital CSV, Molden)…** saves the report, CSV and Molden files.
- **Load results** (from v0.5.0): Save results also writes `<name>.pmetbl`, the whole run (molecule, settings, every result including MO coefficients and normal modes). Open it with **Load results…**, **File > Open**, or by dragging it onto the window: the molecule returns to the editor and every tab is filled again, with orbital plots and mode animation working. Nothing is recalculated. The run opens as a new document, after asking about unsaved changes (0.5.3).
- **Save plot / Save GIF** (from v0.5.0): the optimisation graph or IR spectrum as PNG, SVG or CSV; the selected vibration as an animated GIF (FPS, transparent background, high quality options). An **Arrow scale** setting sizes the displacement arrows.
- **Orbital order** (from v0.5.0): the Orbitals tab lists the highest orbital at the top, like an energy-level diagram.
- **Layout** (v0.4.1): settings in a scrolling left column, results on the right; the mouse wheel scrolls the settings without changing values.
- **Summary panel**: the energy stands out on top and the other values sit in a labelled grid, with warnings for an unconverged optimisation or imaginary frequencies and a Copy button that copies the summary as plain text. The panel is shared with the AIMNet2 and OrbMol Calculators, so all three read the same way.
- **Charge and spin**: read from the molecule (RDKit formal charge and radical electrons) or set by hand; a uniform electric field and spin polarisation are under Advanced.
- Calculations run on a background thread; the dialog stays responsive.

**Frequencies**: they come from finite differences of tblite forces (0.005 Å steps, 6N single points), so run them at an optimised geometry; the summary warns when the structure is not a stationary point. IR intensities use the double-harmonic approximation with tblite's dipole, taken about the centre of mass for ions.

**Orbitals**: tblite does not report its basis set, so the plugin rebuilds the GFN2 / GFN1 / IPEA1 basis from tblite 0.8.0's parameter tables and checks it against tblite's own overlap matrix before drawing. If a tblite release changes the basis or its conventions, plotting is refused with a message instead of showing a wrong orbital. IPEA1 adds diffuse s functions, so its virtual orbitals can reach beyond the default 4 Å margin; increase the margin if a lobe looks cut off. From 0.5.2, `.cube` file writing uses the shared canonical MO engine's optimized bulk formatting (~3–3.5× faster with byte-identical output).

-----

## 2. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [xTB Optimizer](./Plugin-xTB-Optimizer) — geometry optimization with the same engine

-----

*This page documents **Tblite Calculator v0.5.3**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
