# Plugin: GAMESS Result Analyzer

> [!WARNING]
> **Upgrade to v2.0.0 if you used v1.x or earlier.** Earlier versions had silent bugs ("Wrong results") that looked plausible on screen and could not be caught by eye — including Cartesian `f`/`g` orbital normalization and ordering errors, silent dropping of small imaginary frequencies, and unconverged optimization / DRC / IRC geometry and orbital mismatches. Please upgrade to **v2.0.0** and regenerate any MO cubes, figures, or exports made with older versions. Full automated regression tests against real GAMESS 2024 R2 outputs (and PySCF cross-checks) are now in place.
>
> **Upgrade to v2.3.0 if you used v2.2.0 or earlier** for any of these, which showed wrong results without an error: orbital cubes after a calculation was rerun under the same file name (the old orbital was shown); enthalpy and Gibbs energy of MP2 hessians, or of optimizations that went on after their last hessian; open-shell NBO charges, and NBO tables of jobs that run NBO more than once; CASSCF orbital energies shown as 0.000 eV; and the charge and multiplicity of FMO jobs. Reopen such files in v2.3.0 and redo the affected pictures and exports.
>
> **Upgrade to v2.4.0 if you used v2.3.0 or earlier** for any of these, which showed wrong results without an error: the saddle point of MP2 IRCs; `RUNTYP=SURFACE` jobs; energies, enthalpies and Gibbs energies of MP2 searches with a numerical hessian, of numerical-gradient optimizations and of coupled-cluster hessians; open-shell NBO tables; charges, bond orders and dipole of CIS jobs (the excited state's were shown); and energies of an SCF that did not converge (shown as 0). Reopen such files in v2.4.0 and redo the affected pictures and exports.
>
> **Upgrade to v2.5.2 if you used v2.5.1 or earlier** for any of these, which showed wrong results without an error: the dipole moment of PCM and SMD jobs (that of the molecule and the cavity charges together was shown); the energy of Morokuma analyses and `RUNTYP=FFIELD` jobs; energy, structure and orbitals of `RUNTYP=GRADIENT` jobs with `NUMGRD=.TRUE.`; and orbital cubes of a `.log` and a `.out` with the same name in one folder. From v2.5.2 orbitals are numbered from 1, as GAMESS prints them: MO 8 of the output was "7" before.
>
> **Upgrade to v2.4.1 if you used v2.4.0 or earlier** for any of these, which showed wrong results without an error: enthalpy and Gibbs energy of excited-state hessians (TD-DFT, MRSF, spin-flip, CIS), which were added to the reference SCF energy; charges, bond orders and dipole of TD-DFT, spin-flip and MRSF jobs (the excited state's were shown unmarked); and the energy, multiplicity and spin of `RUNTYP=MEX` jobs (the second state's were shown). Reopen such files in v2.4.1 and redo the affected exports.

**GAMESS Result Analyzer** reads GAMESS (US) output (`.log`, `.out`) and presents it as analysis windows: orbitals, vibrational modes, spectra, charges and optimisation paths. It works beside the MoleditPy window: pick an orbital, a normal mode or an optimisation step, and MoleditPy's 3D view follows. The parsers and the orbital engine are checked against real output from GAMESS 2024 R2.

This plugin is an independent project, not affiliated with or endorsed by the Gordon Group at Iowa State University; you need your own copy of GAMESS to produce the files it reads.

| | |
| :--- | :--- |
| Repository | [`moleditpy_gamess_result_analyzer`](https://github.com/HiroYokoyama/moleditpy_gamess_result_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.log` / `.out` opener + `Extensions ▸ GAMESS Result Analyzer` |
| Extra dependencies | RDKit, PySide6, matplotlib, Pillow |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![MoleditPy with the GAMESS Result Analyzer open on a benzene optimization and Hessian](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gamess_result_analyzer/main/img/main.png)

-----

## 1. Analyses

The main window has one button per analysis, enabled when the output holds the data.

- **SCF trace**: energy against iteration for every SCF in the job (RHF, UHF, ROHF).
- **Molecular orbitals**: energy levels with HOMO/LUMO marked, and 3D isosurfaces for restricted and unrestricted wavefunctions, Cartesian `s` through `i` shells (`21H`/`28I` including GAMESS's numberless labels, verified against PySCF from 2.0.0). Up to four orbitals side by side in **Compare MOs**. From 2.2.0, multi-orbital cube generation uses shared-basis parallel evaluation and optimized cube writing (~3–3.5× faster with byte-identical output), and MO presets also save and restore Grid Resolution and Calc Boundary Margin.
- **Optimisation**: energy against step, with animation and GIF export. A scan over two coordinates is drawn as a 2D energy map. **Graph Settings...** holds absolute/relative energy, unit, log scale and X axis, together with titles, labels, fonts, colors, contour levels, line labels, swapped axes and an energy limit; these apply at once, and the graph options are remembered. **Unselect** hides the mark of the current step before you save the graph.
- **Forces**: gradients for each geometry.
- **Atomic charges**: Mulliken, Lowdin, and fitted ESP charges from `$ELPOT`/`$PDC`.
- **Dipole moment** as a vector on the structure, pointing the way the program prints it (**Reverse vector** flips it; a reverse saved by an older version is kept). **Anchor** places it at the geometric centroid, center of mass, center of nuclear charge or coordinate origin, and **Position** puts the arrow's middle (default), tail or head there. The shaft **Width** is fixed in Å, so a large dipole does not draw a thick arrow over the structure.
- **Frequencies**: normal modes with IR intensities, and Raman activities from `RUNTYP=RAMAN`, animated. Every vibration is listed, a small imaginary one included (1.5.1; earlier versions hid the first six or five modes whenever all were within 20 cm⁻¹, which could hide real low vibrations of a floppy molecule). The Mode column shows GAMESS's own mode numbers, as printed above each FREQUENCY column, rotations and translations included in the count (so the first vibration is usually 7) (1.5.2; earlier versions counted the vibrations from 0). When a job computes frequencies more than once (a search with `HESS=CALC` or `IHREP`, followed by `HSSEND`), **Frequency Set** (2.3.0) chooses which block the mode list, spectrum and 3D arrows show; the last one opens first.
- **Thermochemistry**: ZPE, enthalpy, Gibbs energy and entropy term. **Imaginary frequencies** (1.5.0): every negative frequency is counted as imaginary, after leaving out by position the modes GAMESS takes as rotations and translations, and the values are listed in the table, the status label and the CLI summary. Those smaller than 10 cm⁻¹ are still counted, only marked as possibly numerical noise, to check against the mode itself. Versions 0.1.1 to 1.4.0 silently dropped them, so a structure with a small imaginary mode was reported as a minimum; recheck minima read with those versions.
- **TD-DFT**: excited states with simulated absorption spectra. From 1.4.0 each state carries its multiplicity: the run's `$TDDFT MULT` (3 with `TRIPLET = T`) for a closed-shell reference, the ground-state multiplicity for UHF/ROHF.
- **NMR**: GIAO shieldings, with a stick spectrum. From 1.4.0 ghost centres (nuclear charge 0, e.g. NICS points) are flagged: the window shows real nuclei only, the formula no longer shows them as X, and the parsed data lists each ghost point with its NICS value (−σ).
- **Bond analysis**: Mayer bond orders.
- **Post-HF energies**: MP2, SCS-MP2, CCSD and CCSD(T); dispersion corrections.
- **Electron Density / ESP** (2.5.0, `Analysis` menu): the electron density, the spin density, or the electrostatic potential mapped on an isosurface of the electron density. Each keeps its own isovalue, colors, opacity and grid. A finished result is saved and reused, for every isovalue of the potential too, until **Regenerate** is pressed (2.5.3); the window shows the grid it was made with. The potential has the color maps of the Mapped Cube Viewer (`jet_r` by default: red where negative), an adjustable range and **Fit to Surface**. They are computed from the occupied orbitals; after MP2, coupled cluster or TD-DFT they are those of the SCF orbitals. The results agree with the grids GAMESS writes itself (`$ELDENS`, `$ELPOT`) at every point (see the [release notes](https://github.com/HiroYokoyama/moleditpy_gamess_result_analyzer/releases/tag/v2.5.0)).
- **Density of States** (2.5.0): total density of states from the orbital energies, alpha and beta mirrored. After a geometry search it ends at the last virtual orbital GAMESS printed.
- **Properties at Nuclei** (2.5.0): spin density, electron density, electrostatic potential, electric field and field gradient.
- **Interaction Energy (EDA)** (2.5.0): LMOEDA, CMOEDA and Kitaura-Morokuma decompositions.
- **Spin-Orbit Coupling** (2.5.0): coupling constants between CI roots, and the spin-mixed states.
- **Solvation** (2.5.0): energy terms and settings of PCM and SMD.
- **Properties** (2.5.0) also lists rotational constants, quadrupole and octupole moments, polarizability and hyperpolarizability.

`.log` and `.out` are shared with other programs, so the header is checked first and another program's output goes on to the plugin that handles it.

-----

## 2. Input keywords

| Analysis | Input |
| :--- | :--- |
| All orbitals in 3D | `$CONTRL NPRINT=7 $END`, and a single-point job |
| Fitted ESP charges | `$ELPOT IEPOT=1 WHERE=PDC OUTPUT=BOTH $END` with `$PDC PTSEL=CHELPG CONSTR=CHARGE $END` |
| Frequencies | `RUNTYP=HESSIAN` |
| Raman | `RUNTYP=RAMAN` with `$HESS` and `$DIPDR` from the Hessian's punch file |
| TD-DFT | `TDDFT=EXCITE` with `DFTTYP` |
| NMR | `RUNTYP=NMR`, on one core; RHF only |
| CCSD and CCSD(T) | `CCTYP=` with `$SYSTEM MEMDDI` above zero |

The MO window has a button that copies the orbital keyword to the clipboard. [GAMESS Input Generator Pro](./Plugin-GAMESS-Input-Generator-Pro) writes these inputs.

-----

## 3. Command line

```bash
moleditpy -r gamess_result_analyzer parse job.log                 # summary
moleditpy -r gamess_result_analyzer parse job.log --json -s thermal -s frequencies
moleditpy -r gamess_result_analyzer xyz job.log -o final.xyz      # final structure
moleditpy -r gamess_result_analyzer xyz job.log --all -o path.xyz # every step
```

No editor and no Qt window is opened (MoleditPy 5.3.0 or later; `python -m gamess_result_analyzer ...` also works from the folder that contains the plugin).

-----

## Usage notes

These follow from what GAMESS prints:

- No J couplings, so NMR shows sticks without multiplets.
- TD-DFT reports length-gauge oscillator strengths only: no velocity gauge and no CD.
- No NBO tables, and no relaxed-scan view (GAMESS has no scan keyword).
- After an optimisation, GAMESS repeats only the occupied and a few virtual orbitals at the final geometry; run a single point with `NPRINT=7` to see all of them.

Every feature is covered by a real GAMESS job in the repository's tests; the orbitals are checked for orthonormality on a real-space grid, and water at RHF/6-31G(d) is compared with Gaussian 16.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [GAMESS Input Generator Pro](./Plugin-GAMESS-Input-Generator-Pro), [Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer), [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer)

-----

*This page documents **GAMESS Result Analyzer v2.5.4**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
