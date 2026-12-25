# Plugin: VASP Result Analyzer

> [!WARNING]
> **Upgrade to v0.4.2 if you used v0.4.1 or earlier.** Version 0.4.1 and earlier had silent bugs ("Wrong results"):
> - **Runs with a machine-learned force field (ML_LMLFF):** the steps made by the force field were left out, so training runs lost most of their steps and had a wrong time axis.
> - **MD with the Langevin thermostat or a moving cell:** the temperature was too high (325 instead of 283 K in an 8-atom cell).
> - **Fixed moment (NUPDOWN):** the Fermi energy of one spin was used for both, in the gap, bands and DOS.
> - **Projected DOS with KPOINTS_OPT:** the DOS of the band path was shown instead of the SCF mesh's.
> - **Energy (σ→0):** the dispersion energy (IVDW) was missing, and PV was added under a target pressure (PSTRESS), where the enthalpy was labelled free energy.
> - **Fat bands of a non-SCF band run** were zeroed at that run's own E-fermi.
> - **Band gap with degenerate spin channels** could be called "spin-flip".
> - **Volumetric data:** after a file that could not be read, the previous grid was drawn and exported under its name.
>
> **Upgrade to v0.2.2 or later if you used v0.2.1 or earlier.** Earlier versions had silent bugs ("Wrong results"):
> - **Finite-difference phonon runs (IBRION 5/6):** the energy, structure, bands and DOS came from the last displaced copy. Up to 0.2.0.
> - **Non-self-consistent band runs:** bands were zeroed at that run's own E-fermi.
> - **DFPT runs:** the ionic ε(ω) was shown as the electronic dielectric function against eV.
> - **ALGO=CHI blocks:** the screened Coulomb potential, which is ε⁻¹ − 1, was drawn as ε.
> - **Cell relaxations:** read as converged on the forces alone.
> - **Force convergence:** tested on the largest Cartesian component, not the norm of each atom's force. Up to 0.2.0.
> - **Selective dynamics on non-orthogonal cells:** partly fixed atoms counted as free.
> - **MD:** temperatures with fixed atoms, and a time axis one POTIM late.
> - **SCF traces:** missed the last electronic steps.
> - **ISPIN = 2 band gaps between spin channels:** called "direct".
>
> Recheck results from those runs.

**VASP Result Analyzer** reads VASP's `vasprun.xml` and presents it in modeless analysis windows beside MoleditPy's 3D view. It covers:
- structure and unit cell, and a supercell display;
- the SCF trace;
- optimization and MD trajectories, with forces, stress and cell changes;
- band structure and band gap, and DOS;
- run settings and energy terms;
- post-processing results that VASP writes into the same file: projected DOS, fat bands, Γ-point phonon modes with IR intensities, and the dielectric function.

The `OUTCAR` and `OSZICAR` beside the file are read when they belong to the same run, for the error message, the convergence verdict and the exact magnetization. The parser and windows are checked against 60 real VASP 6.5.1 runs.

| | |
| :--- | :--- |
| Repository | [`moleditpy_vasp_result_analyzer`](https://github.com/HiroYokoyama/moleditpy_vasp_result_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `vasprun.xml` opener (also by dropping `OUTCAR`, `OSZICAR`, ... beside it) + `Extensions ▸ VASP Result Analyzer` |
| Extra dependencies | RDKit, PySide6-Essentials, matplotlib, Pillow |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![MoleditPy with the analyzer open on a silicon vc-relax run, shown as a 3 x 3 x 3 supercell](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_vasp_result_analyzer/main/img/main.png)

-----

## 1. Analyses

- **Opening files**: **File ▸ Open** on a `vasprun.xml`, dropping it (or the `OUTCAR`, `OSZICAR`, `CONTCAR`, ... beside it) on MoleditPy or on the analyzer window, or `Extensions ▸ VASP Result Analyzer`.
  - Other `.xml` files go on to the plugin that handles them.
  - Large files load on a background thread behind a progress dialog that can be cancelled.
- **Structure, unit cell and supercell**: loads the final structure and its cell box into MoleditPy's 3D view and stores `moleditpy_cell` on the molecule for the other periodic plugins. A supercell control repeats it a × b × c times.
- **Status**: one of these:
  - finished;
  - SCF not converged (NELM reached);
  - geometry not converged;
  - stopped by STOPCAR;
  - the error VASP stopped with;
  - still running: a file VASP is still writing keeps every complete ionic step.

  Improved dimer runs (IBRION 44) are a saddle-point search, converged only when OUTCAR says so. IRC runs (IBRION 40) are shown as a path.
- **Properties**: run settings, energies, energy terms, k points and their weights, the per-site charge and magnetic moment from OUTCAR, and the space group (with the optional spglib).
- **SCF trace**: the energy of each electronic step, per ionic step. It matches OSZICAR step for step.
- **Optimization / MD**:
  - energy, largest force (as VASP tests EDIFFG, including selective dynamics on non-orthogonal cells) and the cell per ionic step;
  - temperature and conserved energy for MD, also for runs with an ML force field (their positions are read from the `XDATCAR` beside the file);
  - 3D playback and GIF export;
  - eV, kJ/mol, kcal/mol or Hartree;
  - for MD, an **RDF / MSD** tab: g(r) of any pair of species with the coordination number, and the mean squared displacement per species with a diffusion coefficient from its slope.
- **Forces**: per atom in eV/Å, with the components fixed by selective dynamics.
- **Bands, band gap and DOS**:
  - Bands come from the eigenvalues and k-point weights. Path labels (L, Γ, X, ...) come from a line-mode `KPOINTS` beside the file.
  - Hybrid (HSE) runs draw their zero-weight path points, and VASP 6's `KPOINTS_OPT` path is drawn too.
  - The direct/indirect gap is shown with VBM/CBM markers; ISPIN = 2 runs also get the spin-flip gap, and GW runs the quasiparticle gap.
  - Effective masses at the VBM and CBM, from the band curvature on each side of the edge along the path; values the path is too coarse for are shown in brackets.
  - The DOS is spin-resolved.
- **Post-processing** (enabled when the file holds the data):
  - **Projected DOS** (LORBIT): by atom, element or orbital, per spin.
  - **Fat bands** (LORBIT): the weight of each orbital as the marker size, plus OUTCAR's orbital charges.
  - **Γ-point modes** (IBRION 5–8):
    - frequencies in cm⁻¹, THz and meV;
    - IR intensities from the Born charges, plus ε∞ and the ionic part of ε;
    - displacement arrows, animation and GIF.
  - **Dielectric function** (LOPTICS, LEPSILON, ALGO=CHI):
    - ε1, ε2 and the loss function per direction;
    - the ionic ε(ω) of IBRION 7/8 against cm⁻¹;
    - the screened Coulomb block of ALGO=CHI as ε⁻¹ − 1.
  - **Volumetric data** (CHGCAR, AECCAR0/2, PARCHG, LOCPOT, ELFCAR beside the `vasprun.xml`):
    - the planar average along any cell vector, and the integral in electrons;
    - for LOCPOT, the vacuum levels of a slab and the work function, with a warning when the vacuum has no plateau or the SCF did not converge;
    - charge differences (the whole system minus its parts) and AECCAR0 + AECCAR2 for Bader analysis;
    - export as Gaussian cube or VASP format.
  - **Elastic constants** (IBRION 6, ISIF 3): the total, clamped-ion and ionic tensors from OUTCAR in GPa (Voigt order), the Voigt / Reuss / Hill bulk and shear moduli, Young's modulus, Poisson's ratio, the anisotropy index and Born stability.
  - **NEB**: opening the run's folder (with the image folders 00, 01, ...) shows the energy of each image along the reaction coordinate, the tangent forces, the forward and reverse barriers from the highest image, and each image in the 3D view.
- **Export**: CSV from tables and plots, PNG graphs, GIF animations, and the structure via **File ▸ Export Structure**.
- **Command line (headless)**: `moleditpy -r vasp_result_analyzer parse vasprun.xml [--json]` prints a summary or the parsed data. `xyz vasprun.xml` writes the structure.

-----

## 2. Usage notes

- `vasprun.xml` is the file to open. OUTCAR, OSZICAR and the other output files are read only to complete it, and dropping one of them opens the `vasprun.xml` beside it.
- There is no molecular orbital window: VASP uses a plane-wave basis. The Volumetric data window exports CHGCAR, PARCHG and the others as `.cube` for Cube File Viewer.
- The volumetric files are read as VASP writes them; uncompress gzipped copies first.
- POTCAR files are licensed VASP data. The plugin never needs or reads them.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [VASP Input Generator](./Plugin-VASP-Input-Generator), [Quantum ESPRESSO Result Analyzer](./Plugin-Quantum-ESPRESSO-Result-Analyzer), [Cell Editor](./Plugin-Cell-Editor), [Large System Viewer](./Plugin-Large-System-Viewer)

-----

*This page documents **VASP Result Analyzer v0.4.4**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
