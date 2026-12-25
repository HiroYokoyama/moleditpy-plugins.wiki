# Plugin: Gaussian Result Analyzer

> [!WARNING]
> **Upgrade to v2.0.0 if you used v1.x or earlier.** Earlier versions had silent bugs ("Wrong results") that looked plausible on screen and could not be caught by eye — including wrong `f`/`g` MO cube signs and Cartesian normalization/ordering errors, silent dropping of small imaginary frequencies, and misparsed open-shell NBO / multi-step frequency geometries. Please upgrade to **v2.0.0** and regenerate any MO cubes, figures, or exports made with older versions. Full automated regression tests against real Gaussian 16 outputs are now in place.
>
> **Upgrade to v2.3.0 if you used v2.2.0 or earlier** for any of these, which showed wrong results without an error: orbital cubes after a calculation was rerun under the same file name (the old orbital was shown); energies of MP2, CCSD, double-hybrid and TD-DFT optimizations, scans and IRCs (the SCF energy was shown); gradient arrows for more than 50 atoms with `Geom=AllCheck` or in a running optimization; semiempirical energies printed with an exponent; scans followed by another job in the same file; and "Optimization converged: Yes" for an unfinished last optimization. Reopen such files in v2.3.0 and redo the affected pictures and exports.
>
> **Upgrade to v2.4.0 if you used v2.3.0 or earlier** for any of these, which showed wrong results without an error: ONIOM jobs (energies, dipole, orbitals and charges of a single layer were shown); vibrations of jobs with frozen atoms (displacements drawn on the wrong atoms); step energies of MP3, MP4, QCISD(T) and BD(T) jobs; checkpoint files of optimizations, scans and EOM-CCSD jobs; open-shell NBO 7 tables; and scans over two coordinates. Reopen such files in v2.4.0 and redo the affected pictures and exports.
>
> **Upgrade to v2.5.2 if you used v2.5.1 or earlier** for any of these, which showed wrong results without an error: step energies of excited-state optimizations with `TDA` or `CIS` (the ground state's were shown); a forward and a reverse IRC in one file; natural orbitals saved in a checkpoint (occupations were shown as energies); orbital energies printed as asterisks; density and potential of CASSCF jobs that follow a Hartree-Fock job; rigid scans with `SCF=XQC`; running optimizations; and orbital cubes of a `.log` and a `.out` with the same name in one folder.
>
> **Upgrade to v2.5.3 if you used v2.5.2 or earlier** with a checkpoint that holds natural transition orbitals (`Pop=(NTO,SaveNTO)`): their weights were shown as orbital energies, and they replaced the molecular orbitals of the output beside it, so numbers such as `8 -> 9` in the TD-DFT window pointed to other orbitals.
>
> **Upgrade to v2.4.1 if you used v2.4.0 or earlier** for any of these, which showed wrong results without an error: files with several jobs (values of one job could stand beside those of another, such as a neutral molecule's orbitals with its cation's charge); scans over three or more coordinates (points of different geometry lay on top of each other); and running MP2, coupled-cluster, double-hybrid or TD-DFT optimizations and rigid scans (the last point could have the SCF energy). Reopen such files in v2.4.1 and redo the affected pictures and exports.

**Gaussian Result Analyzer** reads Gaussian output (`.log`, `.out`) and formatted checkpoints (`.fchk`, `.fch`) and presents them as analysis windows: orbitals, vibrational modes, spectra, charges and optimisation paths. It works beside the MoleditPy window: pick an orbital, a normal mode or a scan point, and MoleditPy's 3D view follows. The parsers and the orbital engine are checked against real Gaussian 16 output.

Gaussian is a registered trademark of Gaussian, Inc. This plugin is an independent project, not affiliated with or endorsed by Gaussian, Inc.; you need your own licensed copy of Gaussian to produce the files it reads.

| | |
| :--- | :--- |
| Repository | [`moleditpy_gaussian_result_analyzer`](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.log` / `.out` / `.fchk` / `.fch` opener + `Extensions ▸ Gaussian Result Analyzer` |
| Extra dependencies | RDKit, PySide6, matplotlib, Pillow; optional `nmrsim` |

See [Official Plugins](./Official-Plugins) for the full catalogue. It replaces the retired Gaussian FCHK Loader, Gaussian Freq Analyzer and Gaussian MO Analyzer.

![Formaldehyde HOMO](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/main/img/mo.png)

-----

## 1. Analyses

The main window has one button per analysis, enabled when the output holds the data. A file with several jobs has a **job selector** (2.4.1): the whole file, or one job alone.

- **SCF trace**: energy against iteration for every SCF in the job.
- **Molecular orbitals**: energy levels with HOMO/LUMO marked (1-based numbering matching Gaussian from 2.0.0), and 3D isosurfaces for restricted and unrestricted wavefunctions; pure (spherical) and Cartesian `s` through `i` shells (`5D`/`6D`, `7F`/`10F`, `9G`/`15G`, `11H`/`21H`, `13I`/`28I`, from both `.fchk` and `.log`). Up to four orbitals side by side in **Compare MOs**. From 2.2.0, multi-orbital cube generation uses shared-basis parallel evaluation and optimized cube writing (~3–3.5× faster with byte-identical output), and MO presets also save and restore Grid Resolution and Calc Boundary Margin.
- **Optimisation and scan**: energy against step, or against the scanned coordinate for relaxed scans, with animation and GIF export. A scan over two coordinates is drawn as a 2D energy map. With three or more coordinates (2.4.1), the map shows two chosen ones and the others are held at selectable values. **Graph Settings...** holds absolute/relative energy, unit, log scale and X axis, together with titles, labels, fonts, colors, contour levels, line labels, swapped axes and an energy limit; these apply at once, and the graph options are remembered. **Unselect** hides the mark of the current step before you save the graph.
- **Forces**: gradients for each geometry, rotated into the orientation shown.
- **Atomic charges**: Mulliken, APT, CHELPG, Merz-Kollman, Hirshfeld, CM5, NPA.
- **Dipole moment** as a vector on the structure, pointing the way the program prints it (**Reverse vector** flips it; a reverse saved by an older version is kept). **Anchor** places it at the geometric centroid, center of mass, center of nuclear charge or coordinate origin, and **Position** puts the arrow's middle (default), tail or head there. The shaft **Width** is fixed in Å, so a large dipole does not draw a thick arrow over the structure.
- **Frequencies**: normal modes with IR and Raman intensities, animated. Every vibration is listed, a small imaginary one included (1.7.1; earlier versions hid the first six or five modes whenever all were within 20 cm⁻¹, which could hide real low vibrations of a floppy molecule). The Mode column shows Gaussian's own mode numbers, counted from 1 as in the log (1.7.2; earlier versions counted from 0). When a job computes frequencies more than once (`Opt=CalcFC`, `CalcAll` or `RecalcFC=N` followed by `Freq`), **Frequency Set** (2.3.0) chooses which block the mode list, spectrum and 3D arrows show; the last one opens first.
- **Thermochemistry**: ZPE, enthalpy, Gibbs energy and entropy term. **Imaginary frequencies** (1.7.0): every negative frequency is counted as imaginary, as Gaussian prints only the vibrations, and the values are listed in the table, the status label and the CLI summary. Those smaller than 10 cm⁻¹ are still counted, only marked as possibly numerical noise, to check against the mode itself. Versions 0.1.1 to 1.6.1 silently dropped them, so a structure with a small imaginary mode was reported as a minimum; recheck minima read with those versions.
- **TD-DFT**: excited states with simulated spectra. From 1.6.0 each state carries its multiplicity from its label (`Singlet-A`, `Triplet-B2`); a closed-shell run with triplets shows only its singlets in the spectrum window.
- **NMR**: shieldings and J couplings, with simulated spectra. From 1.6.0 ghost centres (Bq, e.g. NICS points) are flagged: the window shows real nuclei only, the formula leaves them out, and the parsed data lists each ghost point with its NICS value (−σ).
- **NBO**: natural orbitals and second-order E(2) interactions.
- **Post-HF energies**: MP2, CCSD and CCSD(T) corrections; D3 dispersion.
- **Electron Density / ESP** (2.5.0, `Analysis` menu): the electron density, the spin density, or the electrostatic potential mapped on an isosurface of the electron density. Each keeps its own isovalue, colors, opacity and grid. A finished result is saved and reused, for every isovalue of the potential too, until **Regenerate** is pressed (2.5.5); the window shows the grid it was made with. The potential has the color maps of the Mapped Cube Viewer (`jet_r` by default: red where negative), an adjustable range and **Fit to Surface**. They are computed from the occupied orbitals of the log (same keywords as for 3D orbitals) or the checkpoint; after MP2, coupled cluster or TD-DFT they are those of the SCF orbitals. The results agree with `cubegen` at every grid point (see the [release notes](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/releases/tag/v2.5.0)).
- **Density of States** (2.5.0): total density of states from the orbital energies, alpha and beta mirrored.
- **Vibronic Spectrum (FC / HT)** (2.5.0): the spectrum of `Freq=FC`, `HT` or `FCHT` in nm, eV or cm⁻¹, with its parts by number of excited modes and the assigned bands. A **VCD** spectrum (`Freq=VCD`) is in the spectrum window of Frequencies.
- **EPR** (2.5.0): g tensor, isotropic Fermi contact and anisotropic spin-dipole couplings.
- **Solvation** and **Counterpoise Correction** (2.5.0): settings and non-electrostatic energies of PCM and SMD; corrected energies and BSSE.
- **Properties** (2.5.0) also lists rotational constants, quadrupole to hexadecapole moments, static and dynamic polarizability and hyperpolarizability, and optical rotation.

**Periodic (PBC) jobs**: the translation vectors in the orientation tables, and a formatted checkpoint's "Translation vectors", are read as the unit cell rather than as three dummy atoms. **File ▸ Attach Unit Cell (PBC)** stores the cell on the loaded molecule (`moleditpy_cell`), so the Large System Viewer draws it and the MD input generators can use it. A job periodic in fewer than three dimensions keeps its atoms but carries no cell.

`.log` and `.out` are shared with other programs, so the header is checked first and another program's output goes on to the plugin that handles it.

![Benzene IR-active mode with displacement vectors](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/main/img/frequencies.png)

-----

## 2. Output files and formatted checkpoints

The `.log`/`.out` and the `.fchk`/`.fch` open through the same **Open** button, File ▸ Open or a drop. Opening either one also uses the other when it sits beside it with the same name and comes from the same job, so a job without `Pop=Full` still shows 3D orbitals from `formchk job.chk job.fchk`. A checkpoint alone gives structure, orbitals, charges, dipole, forces, modes, excited states and optimisation steps.

When the checkpoint holds natural transition orbitals or natural orbitals and the output its own molecular orbitals, a button in the MO window switches between them (2.5.3). The title says which excited state the transition orbitals belong to (2.5.4); a checkpoint holds those of one state (`Density=Transition=N`), so run one NTO job per state. A checkpoint does not say that it holds natural transition orbitals, so keep the `.log`/`.out` beside it.

Keywords some analyses need in the route section:

| Analysis | Route keywords |
| :--- | :--- |
| Orbitals in 3D | `Pop=Full GFInput IOp(6/7=3)` |
| CHELPG or Merz-Kollman charges | `Pop=CHELPG` or `Pop=MK` |
| Hirshfeld and CM5 charges | `Pop=Hirshfeld` |
| NBO | `Pop=NBO` |
| Raman | `Freq=Raman` |
| Forces | `Force` or `Opt` with `#P` |
| J couplings | `NMR=(GIAO,SpinSpin)` |
| SCF trace | `#P` |

The MO window has a button that copies the orbital keywords to the clipboard.

-----

## 3. Command line

The analyzer also runs without a window, for scripts, batch jobs and remote shells (MoleditPy 5.3.0 or later):

```bash
moleditpy -r gaussian_result_analyzer parse job.log                 # summary
moleditpy -r gaussian_result_analyzer parse job.log --json -s thermal -s frequencies
moleditpy -r gaussian_result_analyzer xyz job.log -o final.xyz      # final structure
moleditpy -r gaussian_result_analyzer xyz job.log --all -o path.xyz # every step
moleditpy -r gaussian_result_analyzer parse job.log --job 2         # one Link1 step (1.6.0)
```

`parse` prints a summary (version, termination, formula, charge and multiplicity, SCF energy, <S²>, HOMO/LUMO gap, dipole, optimisation, frequencies, Gibbs energy, excited states, NMR, charges, NBO) or, with `--json`, the data the windows read. `xyz` writes the final structure, or with `--all` every scan/IRC point or optimisation cycle, with the energy in each comment line. `python -m gaussian_result_analyzer ...` works the same from the folder that contains the plugin.

**Link1 job steps** (1.6.0): the parsed data lists every step (route, SCF energy, <S²>, optimisation, thermochemistry, counts). Top-level values are read across the whole file as before. When the steps end on different energies, the summary marks each value with `[job N]` and lists the steps; `--job N` reports one step on its own.

-----

## Usage notes

Every feature — including spherical and Cartesian `s`–`i` orbitals (checked against Gaussian `cubegen` outputs) — is covered by real Gaussian 16 jobs in the repository's automated tests.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro), [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer), [GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer)

-----

*This page documents **Gaussian Result Analyzer v2.5.5**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
