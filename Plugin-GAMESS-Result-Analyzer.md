# Plugin: GAMESS Result Analyzer

**GAMESS Result Analyzer** reads GAMESS (US) output (`.log`, `.out`) and presents it as analysis windows: orbitals, vibrational modes, spectra, charges and optimisation paths. It works beside the MoleditPy window: pick an orbital, a normal mode or an optimisation step, and MoleditPy's 3D view follows. It is tested against real output from GAMESS 2024 R2, and densities against the grids GAMESS writes itself. `.log` and `.out` are shared with other programs, so the header is checked first and another program's output goes to the plugin that handles it.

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

The main window has a button for each common analysis, enabled when the output holds the data. The `Analysis` menu has them all.

Some buttons open a second window with Shift+click, and show its name while Shift is held: **MO Analysis** the density / ESP, **Forces** the convergence graph, **Atomic Charges** the bond analysis, **Dipole Moment** the properties, **Thermochemistry** the energy components, and **Select File** a folder.

### Convergence and structure

**SCF Trace** plots the energy of every SCF in the job against the iteration.

**Optimization** plots the energy of each step, with animation and GIF export. **Graph Settings...** holds the titles, fonts, colors, contour levels and energy limit. **Unselect** hides the mark of the current step before you save the graph. There is no relaxed-scan view, because GAMESS has no scan keyword.

**Forces** draws the gradient of each geometry. `Analysis ▸ Convergence Thresholds` draws the convergence criteria over all steps of an optimization.

### Orbitals and electron density

**MO Analysis** lists the energy levels with HOMO and LUMO marked and draws the orbitals as isosurfaces. Cartesian `s` to `i` shells are supported, for restricted and unrestricted wavefunctions. **Compare MOs** shows up to four orbitals at once. Colors, isovalue, style and grid can be saved as presets. After an optimization, GAMESS repeats only the occupied and a few virtual orbitals at the final geometry. Run a single point with `NPRINT=7` to see all of them.

**Electron Density / ESP** draws the electron density, the spin density, or the electrostatic potential colored on a density isosurface.

- The potential is red where negative by default. **Fit to Surface** sets the color range from the values on the surface.
- Finished results are reused until you press **Regenerate**.
- After MP2, coupled cluster or TD-DFT, the density is that of the SCF orbitals.

**Density of States** is built from the orbital energies, with alpha and beta mirrored. After an optimization it ends at the last virtual orbital GAMESS printed.

### Vibrations and thermochemistry

**Frequencies** lists every vibration under GAMESS's own mode number and animates it. IR intensities are shown, and Raman activities from `RUNTYP=RAMAN`. Rotations and translations are included in GAMESS's count, so the first vibration is usually number 7. When a job computes frequencies more than once, **Frequency Set** chooses the set; the last one is shown first.

**Thermochemistry** lists the ZPE, enthalpy, Gibbs energy and entropy term. Every negative frequency is counted as imaginary. Those smaller than 10 cm⁻¹ are marked as possibly numerical noise: check the mode itself.

### Spectra and magnetic properties

**TD-DFT** lists the excited states with their multiplicity and draws the absorption spectrum. GAMESS reports length-gauge oscillator strengths only, so there is no velocity gauge and no CD.

**NMR** draws a stick spectrum from the GIAO shieldings. Ghost centers (for example NICS points) are left out of the spectrum and the formula. **Auto Merge** merges and saves all atoms that are equivalent by symmetry or fast rotation; diastereotopic hydrogens and the two methyl groups of an amide stay apart. GAMESS prints no J couplings, so the peaks have no multiplets.

**Spin-Orbit Coupling** lists the coupling constants between CI roots and the spin-mixed states.

**Properties at Nuclei** lists the spin density, electron density, electrostatic potential, electric field and field gradient.

### Charges, bonding and energies

**Atomic Charges** reads Mulliken and Lowdin charges, and fitted ESP charges from `$ELPOT`/`$PDC`.

**Dipole Moment** draws the dipole as an arrow in the direction the program prints. **Reverse vector** flips it, **Anchor** chooses the reference point, and **Position** puts the middle, tail or head of the arrow there. The window names the density when it is that of MP2, CCSD or an excited state.

**Bond Analysis** shows the Mayer bond orders. There are no NBO tables.

**Energy Components** shows the MP2, SCS-MP2, CCSD and CCSD(T) energies.

**Interaction Energy (EDA)** shows LMOEDA, CMOEDA and Kitaura-Morokuma decompositions.

**Solvation** shows the energy terms and settings of PCM and SMD.

**Properties** lists the rotational constants, quadrupole and octupole moments, polarizability and hyperpolarizability.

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

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) and [Changelog](https://github.com/HiroYokoyama/moleditpy_gamess_result_analyzer/blob/main/CHANGELOG.md)
- [GAMESS Input Generator Pro](./Plugin-GAMESS-Input-Generator-Pro), [Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer), [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer)

-----

*This page documents **GAMESS Result Analyzer v2.7.1**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
