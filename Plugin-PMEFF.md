# Plugin: PMEFF

**PMEFF** ("Python Molecular Editor Force Field") is a self-contained, dependency-light universal force field covering the entire periodic table (Z=1–118). Use it as a **pre-DFT geometry-cleanup tool**. Its parameters are based on Pyykkö covalent radii and other element properties.

| | |
| :--- | :--- |
| Repository | [`moleditpy_pmeff-plugin`](https://github.com/HiroYokoyama/moleditpy_pmeff-plugin) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | selectable optimization method **PMEFF** + `Analysis ▸ Optimize with PMEFF` + `Analysis ▸ PMEFF Single-Point Energy` + `Analysis ▸ PMEFF Minimum Check (Vibrational)` + `Settings ▸ PMEFF Settings...` + `3D Edit ▸ PMEFF Metal Geometry Override...` |
| Extra dependencies | NumPy, RDKit |

See [Official Plugins](./Official-Plugins) for the full catalogue, and [Tips for force-field selection in 3D optimization](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Tips-for-force-field-selection-in-3D-optimization) for how MoleditPy's built-in optimization methods compare.

-----

## 1. Overview

PMEFF is one of the methods of the main application's **Optimize 3D** action. When you choose "PMEFF", it works on a copy of the molecule in the background, showing **Calculating…** and **Cancel**. Cancelling keeps the original geometry. Optimization applies the computed coordinates, including unconverged ones reported as `stopped (max iterations)`. Optimization and single-point results appear in the status bar; only the minimum check opens a result dialog, with **Details…** for the complete data and copying.

PMEFF gives approximate starting structures for DFT preparation. Use DFT for quantitative geometries, energies and spectra.

A standalone **`pmeff`** package without a GUI requires NumPy and optionally RDKit (`pip install "pmeff[rdkit]"`). Its optimization functions accept progress and cancellation callbacks.

-----

## 2. Force field terms

- **Bonds** — Morse (optional) or harmonic, with polar-bond-length contraction.
- **Angles** — harmonic, with hybridization-derived equilibrium angles, lone-pair compression for sp³ N/O/S/P centers, law-of-cosines targets inside 3-membered rings, and a `k(1+cosθ)` term for linear sp centers.
- **Torsions** — cosine dihedral with 2-, 3-, or 6-fold periodicity depending on hybridization, and a π-character-scaled 2-fold barrier.
- **Out-of-plane** — a pyramidalization penalty on sp² 3-coordinate centers.
- **Van der Waals** — 12-6 Lennard-Jones, per-atom radius = covalent radius + 0.90&nbsp;Å, Lorentz–Berthelot combining rules, 1-2/1-3 pairs excluded and 1-4 pairs at half depth.
- **Electrostatics** — dynamic QEq (charge equilibration) with shielded Coulomb, re-solved during optimization.
- **Hydrogen bonds** (optional) — geometry-dependent D–H···A term for N/O/F/S donors/acceptors: a 12-6 radial term times `min(cos(∠DHA), 0)²`, favoring 180° and tapering to zero at 90°.
- **Dispersion** (optional) — Becke-Johnson-damped C₆/r⁶, layered on top of the LJ term.

Electronic effects (QEq + shielded Coulomb) also assign square-planar targets to 4-coordinate d⁸ metals (Ni, Pd, Pt, Rh, Ir, Au) and octahedral targets to 6-coordinate d-block metals — this is what the **Metal Geometry Override** table (§4) lets you correct when the automatic guess is wrong. Hypervalent main-group atoms get their VSEPR shape, also with electronic effects off.

-----

## 3. PMEFF Settings dialog

`Settings ▸ PMEFF Settings...` provides a maximum-step control plus a checkbox and explanatory label per optional term:

| Term | Default |
| :--- | :--- |
| Maximum optimization steps | 1,000 (range 1–100,000) |
| Electronic effects (QEq dynamic charges + square-planar/octahedral metal targets) | On |
| Morse bond stretching | On |
| Hydrogen bond correction | On |
| Dispersion correction | Off |
| Polar bond contraction (shortens polar bond rest lengths, e.g. Si-O, P=O, B-O, C-F) | On |

A **Metal Geometry Override…** button at the bottom opens the same table described below.

-----

## 4. PMEFF Metal Geometry Override window

A modeless window (also reachable directly from `3D Edit ▸ PMEFF Metal Geometry Override...`) with:

- A **"Show metals only"** checkbox (checked by default).
- A table: **Atom ID / Element / Neighbors / Geometry**, where Geometry is a per-row dropdown restricted to the options that fit the atom's neighbor count — Auto, Linear, Trigonal Planar, Square Planar, Tetrahedral, Trigonal Bipyramidal, Square Pyramidal, Octahedral.
- Rows are color-coded: blue (unsaved change), green (applied), white (no override). Clicking an atom in the 3D view jumps to and highlights its row.
- Buttons: **Apply** (stores the override without moving atoms), **Apply and Optimize** (stores it and immediately relaxes the structure), **Clear All**, **Close**.

-----

## 5. Optimizer and diagnostics

The optimizer runs a FIRE 2.0 minimizer and finishes with L-BFGS near convergence, using analytical gradients.

- **Optimize with PMEFF** (`Analysis` menu) runs the PMEFF optimization on the loaded 3D structure. It works even when the host's Optimize 3D button is disabled, such as for a structure that failed RDKit sanitization. The result is redrawn and can be undone.
- **PMEFF Single-Point Energy** (`Analysis` menu) reports a 9-term energy decomposition (bond/angle/torsion/out-of-plane/vdW/electrostatic/H-bond/dispersion/total) without moving any atoms.
- **PMEFF Minimum Check (Vibrational)** (`Analysis` menu) computes a finite-difference Hessian over the analytical gradient and runs a unit-mass normal-mode analysis, reporting the number of imaginary and zero modes and whether the PMEFF curvature is consistent with a minimum; residual force must also be checked for stationarity. The reported modes are unit-mass curvature modes within PMEFF. Physical wavenumbers and accurate IR/Raman spectra need a quantum-chemical calculation (ORCA, Gaussian, PySCF).

-----

## 6. Typical workflow

1. Draw or load a rough 3D structure, especially one with unusual metal coordination.
2. If needed, open **PMEFF Metal Geometry Override...** to set the correct coordination geometry for ambiguous metal centers before optimizing.
3. Select "PMEFF" as the Optimize 3D method and run it.
4. Run **PMEFF Minimum Check (Vibrational)** and judge stationarity from both the imaginary modes and the residual force.
5. Optionally run **PMEFF Single-Point Energy** for a term-by-term energy breakdown.
6. Hand the cleaned-up geometry to the ORCA, PySCF, or Gaussian plugins for a real DFT calculation.

-----

## 7. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Tips for force-field selection in 3D optimization](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Tips-for-force-field-selection-in-3D-optimization)

-----

*This page documents **PMEFF v2.1.0**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
