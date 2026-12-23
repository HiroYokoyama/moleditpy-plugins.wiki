# Plugin: PMEFF

**PMEFF** ("Python Molecular Editor Force Field") is a self-contained, dependency-light universal force field covering the entire periodic table (Z=1–118). Use it as a **pre-DFT geometry-cleanup tool**. Its parameters are based on Pyykkö covalent radii and other element properties.

> [!WARNING]
> **Upgrade to v2.1.0 if you used v2.0.3 or earlier.** Hydrogen had a too high electronegativity (4.25 instead of 2.20), so C-H and N-H hydrogens were negative, N-H...O hydrogen bonds repelled, and bonds between metals and hydrogen were up to 0.20 Å too short. Optimize hydrogen-bonded structures and metal hydrides again; do not compare energies of the two versions.
>
> **Upgrade to v2.0.3 if you used v2.0.2 or earlier.** Earlier versions bent two-coordinate d-block metals such as Au(I), Ag(I), Cu(I) and Hg(II) to 90–111° instead of 180°. A geometry override could move to another atom when atoms were added or removed, and hydrogen bonds that formed during an optimization were not included. Optimize such structures again.
>
> **Upgrade to v2.0.2 if you used v2.0.1 or earlier.** Earlier versions gave hypervalent main-group atoms wrong shapes and reported "converged": I3⁻ and XeF2 were bent to 90°, and SF4, XeF4, ClF3, PF5, SF6 and the common counter-ion PF6⁻ lost their shape. Optimize such structures again.

| | |
| :--- | :--- |
| Repository | [`moleditpy_pmeff-plugin`](https://github.com/HiroYokoyama/moleditpy_pmeff-plugin) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | selectable optimization method **PMEFF (v1.5.2)** + `Analysis ▸ Optimize with PMEFF` + `Analysis ▸ PMEFF Single-Point Energy` + `Analysis ▸ PMEFF Minimum Check (Vibrational)` + `Settings ▸ PMEFF Settings...` + `3D Edit ▸ PMEFF Metal Geometry Override...` |
| Extra dependencies | NumPy, RDKit |

See [Official Plugins](./Official-Plugins) for the full catalogue, and [Tips for force-field selection in 3D optimization](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Tips-for-force-field-selection-in-3D-optimization) for how MoleditPy's built-in optimization methods compare.

-----

## 1. Overview

PMEFF is selected through the main application’s **Optimize 3D** action. Choose "PMEFF (v1.5.2)" to calculate on a molecule copy in a background worker with a progress/cancel dialog. Optimization and single-point results use the status bar; only the minimum check opens a compact result dialog with **Details…** for the complete data. Settings and metal-coordination overrides are also available.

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

Electronic effects (QEq + shielded Coulomb) also assign square-planar targets to 4-coordinate d⁸ metals (Ni, Pd, Pt, Rh, Ir, Au) and octahedral targets to 6-coordinate d-block metals — this is what the **Metal Geometry Override** table (§4) lets you correct when the automatic guess is wrong. Hypervalent main-group atoms get their VSEPR shape, also with electronic effects off (2.0.2).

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

The optimizer runs a FIRE 2.0 minimizer far from the minimum, handing off to an L-BFGS finisher near convergence, with analytical gradients throughout (including the dihedral and Coulomb terms). It uses an O(N) cell-list pair search with a Verlet list (rebuilt when any atom drifts past half the list skin), a 12&nbsp;Å van der Waals cutoff with a CHARMM-style switching function over the last 2&nbsp;Å, and a per-atom displacement clamp (default 0.20&nbsp;Å per step) to keep FIRE stable on badly strained starting geometries.

- **Optimize with PMEFF** (`Analysis` menu) runs the PMEFF optimization on the loaded 3D structure. It works even when the host's Optimize 3D button is disabled, such as for a structure that failed RDKit sanitization. The result is redrawn and can be undone.
- **PMEFF Single-Point Energy** (`Analysis` menu) reports a 9-term energy decomposition (bond/angle/torsion/out-of-plane/vdW/electrostatic/H-bond/dispersion/total) without moving any atoms.
- **PMEFF Minimum Check (Vibrational)** (`Analysis` menu) computes a finite-difference Hessian over the analytical gradient and runs a unit-mass normal-mode analysis, reporting the number of imaginary and zero modes and whether the PMEFF curvature is consistent with a minimum; residual force must also be checked for stationarity. The reported modes classify curvature within PMEFF. Use ORCA/Gaussian/PySCF for physical vibrational frequencies.

-----

## 6. Typical workflow

1. Draw or load a rough 3D structure, especially one with unusual metal coordination.
2. If needed, open **PMEFF Metal Geometry Override...** to set the correct coordination geometry for ambiguous metal centers before optimizing.
3. Select "PMEFF (v1.5.2)" as the Optimize 3D method and run it.
4. Run **PMEFF Minimum Check (Vibrational)** to inspect imaginary modes and residual force. Assess stationarity using both modes and residual force.
5. Optionally run **PMEFF Single-Point Energy** for a term-by-term energy breakdown.
6. Hand the cleaned-up geometry to the ORCA, PySCF, or Gaussian plugins for a real DFT calculation.

-----

## Usage notes

Optimization, single-point energy and minimum checks run in the background with **Calculating…** and **Cancel**. Cancellation preserves the original geometry. Optimization and single-point results appear in the status bar; the minimum check opens a result dialog with **Details…** for full data and copying. Optimization applies completed coordinates, including unconverged results marked `stopped (max iterations)`. Set the maximum steps in Settings (default 1,000).

**Accuracy:** PMEFF provides approximate initial structures for DFT preparation. Use DFT for quantitative geometries, energies and spectra. The checker reports unit-mass curvature modes; assess imaginary modes together with residual force. Physical wavenumbers and accurate IR/Raman spectra require a quantum-chemical vibrational calculation.

The GUI-free standalone **`pmeff`** package requires NumPy and offers optional RDKit support (`pip install "pmeff[rdkit]"`). Its optimization APIs provide progress and cancellation callbacks.

-----

## 7. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Tips for force-field selection in 3D optimization](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Tips-for-force-field-selection-in-3D-optimization)

-----

*This page documents **PMEFF v2.1.0**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
