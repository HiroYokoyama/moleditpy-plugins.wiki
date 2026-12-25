# Plugin: ORCA Result Analyzer

> [!WARNING]
> **Upgrade to v6.0.0+ if you used v5.x or earlier.** Earlier versions had silent bugs ("Wrong results") that looked plausible on screen and could not be caught by eye — most notably wrong `f(±3)` / `g(±3, ±4)` spherical harmonic signs in MO cube generation (shifting MO values by ~2–3% even on ordinary organic molecules with polarized basis sets and severely distorting virtual orbitals), plus silent dropping of small imaginary frequencies and mixed multi-job values. Please upgrade to **v6.0.1** and regenerate any MO cubes, figures, or exports made with older versions. Full automated regression tests against real ORCA 5, 6, and 7 outputs are now in place.
>
> **Upgrade to v6.2.1 if you used v6.2.0 or earlier** for any of these, which showed wrong values without an error: (1) UV-Vis spectra of jobs that print ORCA's "COMBINED ELECTRIC DIPOLE + MAGNETIC DIPOLE + ELECTRIC QUADRUPOLE" tables (weak oscillator strengths rounded to 0.00000, or velocity-gauge values shown as length); (2) "Converged: Yes" for optimizations that ran out of cycles or were unfinished, or whose last SCF failed; (3) MO energies and occupations shown as 0 for core orbitals at or below -1000 Eh in heavy atoms; (4) NBO population, Lewis, configuration and NAO tables taken from the first NBO run when a job runs NBO more than once. Reopen such outputs in v6.2.1 and redo the affected exports.
>
> **Upgrade to v6.3.0 if you used v6.2.1 or earlier** for any of these, which showed wrong results without an error: orbital cubes in outputs with several jobs, or after a calculation was rerun under the same file name (the other job's or the old orbital was shown); `NEB-TS` jobs (the product structure was shown with the transition state's energy, frequencies and orbitals, and the path summary had its columns shifted); energies followed by a note such as "(SCF not fully converged!)"; and TD-DFT with `DoNTO true` or a broken-symmetry reference. Reopen such files in v6.3.0 and redo the affected pictures and exports.
>
> **Upgrade to v6.4.0 if you used v6.3.0 or earlier** for any of these, which showed wrong results without an error: open-shell NBO tables (one spin set was shown as the whole molecule, and the singly occupied orbital of a radical was missing); spin-flip TD-DFT (multiplicity, energies and intensities of the states); the multiplicity and convergence of CASSCF jobs; and relaxed scans over two coordinates (points of different geometry lay on top of each other). Reopen such files in v6.4.0 and redo the affected pictures and exports.
>
> **Upgrade to v6.4.1 if you used v6.4.0 or earlier** for either of these, which showed wrong results without an error: strengths that the output has no table for, such as the velocity gauge and CD spectrum of EOM-CCSD in ORCA 6 (shown as 0, now "N/A"); and relaxed scans over three or more coordinates (points of different geometry lay on top of each other).
>
> **Upgrade to v6.5.1 if you used v6.5.0** for the EDA-NOCV of open-shell fragments: the alpha and beta channels were listed as one set, with the sum of the beta channels only.
>
> **Upgrade to v6.5.3 if you used v6.5.2 or earlier**: orbitals of an unfinished optimization were drawn at the last geometry, the density of states was zero above the last printed virtual orbital, and spin-orbit spectra were wrong for jobs that also print the multipole tables.

**ORCA Result Analyzer** is a comprehensive analyzer for ORCA output files (`.out`): a single hub window with one button per analysis category — SCF convergence, molecular orbitals, geometry optimization/scan trajectories, forces, atomic charges, dipole moment, vibrational frequencies, thermochemistry, TD-DFT, NMR, bond analysis, and post-HF energies — each opening its own modeless window so you can compare several at once.

| | |
| :--- | :--- |
| Repository | [`moleditpy_orca_result_analyzer_plugin`](https://github.com/HiroYokoyama/moleditpy_orca_result_analyzer_plugin) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.out` file opener (drag-and-drop or `File ▸ Import`) + `Extensions ▸ ORCA Result Analyzer` |
| Extra dependencies | RDKit, PySide6, matplotlib, Pillow, scipy; `nmrsim` optional (J-coupling multiplet simulation in the NMR tool) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview

Drop an ORCA `.out` file onto MoleditPy (or open it through the Extensions menu entry and use **Select File**) and the hub window shows a row of category buttons: **SCF Trace**, **MO Analysis**, **Optimization / Scan**, **Forces**, **Atomic Charges**, **Dipole Moment**, **Frequencies**, **Thermochemistry**, **TDDFT**, **NMR**, plus **Bond Analysis** and Post-HF energy/property panels reachable from their respective sections. Every window is modeless, so you can have the IR spectrum and the optimization trajectory open side by side.

Global conveniences: drag-and-drop a `.out` file or a whole folder (a folder prompts a "Select from Directory" picker); keyboard shortcuts Ctrl+O (Open File), Shift+Ctrl+O (Select Directory), Ctrl+R (Reload), Ctrl+W (Close Window); tables support Ctrl+C to copy; presets, NMR reference standards, and saved peak merges all persist across sessions. A progress dialog (with a Cancel button) tracks parsing while a large `.out` loads, and the main window's title updates to name the file that is actually open.

-----

## 2. Analysis windows

### SCF Trace

A single concatenated plot of SCF-cycle energy across the entire output file, with full Matplotlib zoom/pan/save.

### MO Analysis

An orbital-energy/occupancy table with HOMO/LUMO tagging. Generates 3D cube isosurfaces (smooth shading, adjustable opacity) and lets you save/manage visualization presets (colors, isovalue, style; from 6.2.0 also Grid Resolution and Calc Boundary Margin). Warns if the `.out` is missing the keywords needed for cube generation (e.g. `Print[P_Basis] 2`). Supports spherical `s`, `p`, `d`, `f`, `g`, `h`, and `i` (`L=0..6`) shells (6.0.0), with exact ORCA `m=±3, ±4, ±5, ±6` sign conventions verified against `orca_plot` cube outputs. From 6.2.0, multi-orbital cube generation uses shared-basis parallel evaluation and optimized cube writing (~3–3.5× faster with byte-identical output).

**Compare MOs** (reachable from the MO table's right-click menu, or by selecting a row) shows up to 4 orbitals at once, each with its own lobe colors, isovalue, opacity, and style; defaults to HOMO/LUMO/LUMO+1/HOMO-1; generates missing cubes on demand; a **Sync Iso** button matches all slots to the first slot's contour level.

### Electron Density / ESP

`Analysis ▸ Electron Density / ESP` (6.5.0) draws the electron density, the spin density, or the electrostatic potential mapped on an isosurface of the electron density. Each keeps its own isovalue, colors, opacity and grid. A finished result is saved and reused, for every isovalue of the potential too, until **Regenerate** is pressed (6.5.4); the window shows the grid it was made with. The potential uses the color maps of the Mapped Cube Viewer (`jet_r` by default: red where negative), with an adjustable range and **Fit to Surface**, and its lowest and highest values on the surface are given in a.u. and kcal/mol. All three are computed from the printed orbitals, so they need the same keywords as MO cubes; after MP2 or coupled cluster they are those of the reference orbitals. Finished cubes and potentials are reused. The results agree with ORCA's own cube files and with `orca_vpot` (see the [6.5.0 release notes](https://github.com/HiroYokoyama/moleditpy_orca_result_analyzer_plugin/releases/tag/v6.5.0)).

### More in the Analysis menu (6.5.0)

- **Density of States**: total density of states from the orbital energies, alpha and beta mirrored.
- **EPR / Mössbauer**: g-matrix, zero-field splitting, hyperfine couplings, electric field gradient, quadrupole splitting, density at the nucleus and exchange coupling J.
- **Spin-Orbit Coupling / NTO**: singlet-triplet matrix elements and natural transition orbitals. The spin-orbit corrected spectrum is under `States` in the TDDFT window.
- **Vibronic Spectrum (ESD)**: absorption, fluorescence and phosphorescence with their Franck-Condon and Herzberg-Teller parts, and the rate constant. The curve is read from ORCA's `.spectrum` file beside the output.
- **Solvation**: energy terms and settings of CPCM, SMD and MOIST, and the GSOLV summary of ORCA 7.
- **Interaction Energy (EDA / LED)**: EDA-NOCV terms and channels, and the local energy decomposition.
- **Conformers (GOAT)**: energies and Boltzmann populations; selecting a conformer draws it when the `.finalensemble.xyz` file lies beside the output.

A VCD spectrum is in the spectrum window of **Frequencies**, and **Properties** has the rotational constants, quadrupole moment, polarizabilities and timings.

### Optimization / Scan

An interactive energy-vs-step plot — click a point to load that step's 3D structure. Absolute/Relative energy toggle (kJ/mol, kcal/mol, eV, Eh), a log-scale option, and Play/Pause trajectory animation with adjustable FPS. Export the plot as an image, or the whole trajectory animation as a GIF. A scan over two coordinates is drawn as a 2D energy map. With three or more coordinates (6.4.1), the map shows two chosen ones and the others are held at selectable values. **Graph Settings...** holds absolute/relative energy, unit, log scale and X axis, together with titles, labels, fonts, colors, contour levels, line labels, swapped axes and an energy limit; these apply at once, and the graph options are remembered. **Unselect** hides the mark of the current step before you save the graph.

### Forces

Force vectors per optimization/scan step, with Auto Scale for vector length, step navigation (prev/next plus a slider), and a convergence readout (RMS/MAX Gradient, RMS/MAX Step) color-coded green (converged) / red (not converged). Shift+Click the Forces button for a modeless **Threshold Graph** with color-matched per-metric Y-axes and a metric dropdown. A full data table shows every gradient/force component and magnitude.

### Atomic Charges

Mulliken, Löwdin, Hirshfeld, Mayer, CHELPG, MBIS, RESP and NBO population tables, whichever the file contains; colors the 3D atoms by the selected charge/population type.

### Dipole Moment

3D vector visualization of the total dipole's magnitude and direction. The arrow points the way ORCA prints the vector; **Reverse vector** flips it (a reverse saved by an older version is kept). **Anchor** places it at the geometric centroid, center of mass, center of nuclear charge or coordinate origin, and **Position** puts the arrow's middle (default), tail or head there. The shaft **Width** is fixed in Å, so a large dipole does not draw a thick arrow over the structure.

### Frequencies

IR/Raman stick and Gaussian-broadened spectra with interactive peak labels, plus animated normal-mode vibration shown as vector arrows on the 3D structure. The 3D Vector Appearance box has two tabs: **Mode Vectors** for the displacement arrows, and **Dipole Change** for each IR-active mode's transition dipole derivative — the direction the dipole moves as that mode is walked, drawn once from the molecule's centroid (its length going as the square root of the magnitude so weak modes stay visible), with its own show/scale/resolution/colour/alpha controls independent of the mode vectors.

The mode list hides only the leading modes ORCA prints as exactly 0.00 (its projected translations and rotations) and lists every vibration, a small imaginary one included (5.5.1; earlier versions hid the first six or five modes whenever all were within 20 cm⁻¹, which could hide the lowest vibration of a linear molecule). When a job computes frequencies more than once (`OptTS` with `Calc_Hess` / `Recalc_Hess`, or an optimization followed by `Freq`), **Frequency Set** (6.3.0) chooses which block the mode list, spectrum and 3D arrows show; the last one opens first.

### Thermochemistry

Electronic Energy / ZPE / Enthalpy / Gibbs summary, with an optional breakdown of vibrational/rotational/translational contributions.

**Imaginary frequencies** (5.5.0): every negative frequency is counted as imaginary, matching ORCA's own `***imaginary mode***` flag (its projected translations and rotations are printed as 0.00), and the values are listed in the table, the status label and the CLI summary. Those smaller than 10 cm⁻¹ are still counted, only marked as possibly numerical noise, to check against the mode itself. Versions 3.11.0 to 5.4.1 silently dropped them, so a structure with a small imaginary mode was reported as a minimum; recheck minima read with those versions.

From 5.3.0 the table has separate **Property**, **Value** and **Unit** columns, so values paste into a spreadsheet as numbers. **Ctrl+C** or right-click **Copy Selection** copies exactly the selected cells as tab-separated text; **Copy All**, or **Copy to Clipboard** with at most one cell selected, copies the whole table with its header. An **Energy unit** selector (Eh, kcal/mol, kJ/mol, eV; CODATA 2018 factors) converts every energy row, including the detailed corrections and entropy terms; temperature stays in K. Copying and CSV export follow the unit shown, and the choice is saved with the other thermochemistry settings.

### TDDFT

Absorption and CD spectra with Gaussian broadening (adjustable sigma) and a peak-stick overlay toggle.

From 5.4.0 a TD-DFT/TDA run with triplets returns every state, each labelled with its multiplicity; versions 4.0.2 to 5.3.3 dropped the triplets. Triplets of a closed-shell run carry no oscillator strength, so the spectrum window still plots the ground-state multiplicity only, and the command-line summary counts states per multiplicity.

### NMR

A nucleus-specific (1H/13C/...) stick spectrum plotted against experimental reference standards (TMS, CDCl₃, DMSO-d6, etc.), with multiplet simulation using J-coupling/first-order multiplicity and an adjustable Lorentzian linewidth. The **Custom References** dialog lets you add and manage your own δ_ref/σ_ref standards. Equivalent atoms can be merged manually, with an explicit **Save Merges** button (a close-without-saving prompt appears if merges are unsaved). Spectrum peaks and 3D atoms stay in sync bidirectionally — select one, and the other highlights — and an optional "Show shift values" 3D label mode shows `δ original → merged` for merged atoms.

From 5.4.0 ghost atoms (`H:`, typically NICS probe points) are recognised instead of being counted as hydrogens: the formula and atom count leave them out (earlier versions reported, for example, C22H30O4 for C22H12O4 with 18 ghosts), the NMR window lists real nuclei only, and the parsed data lists each ghost point with its NICS value (−σ).

### NICS (optional)

`Analysis ▸ NICS Analysis...` hands the output file already open in the analyzer straight to the separate [ORCA NICS Analyzer](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) plugin, so no second file dialog is needed. The entry only appears while that plugin is installed and loaded — it is re-checked every time the Analysis menu opens, so installing the NICS analyzer mid-session makes it show up — and stays hidden otherwise.

### Bond Analysis

A Mayer bond-order matrix table and an NBO orbital list with %s/%p/%d/%f hybridization breakdown (double-click a row for the raw NBO detail), plus an E(2) second-order perturbation donor–acceptor table. Selecting a row highlights the involved atoms in 3D.

From 5.1.0 the window also shows a Lewis / non-Lewis occupancy summary, and four more tabs read the rest of the NBO output: **NBO Population** (Core / Valence / Rydberg per atom), **NBO Configurations** (natural electron configurations, shells in 1s/2s/2p order), **NAO** (natural atomic orbital occupancies and energies) and **Bond Bending** (hybrid directionality and bond-bending deviations). Each tab appears only when the output contains that section, and the NBO data set now matches the Gaussian Result Analyzer's.

From 5.1.1 every NBO table is read to its last row for molecules past 100 atoms, where NBO prints the atom number fused to the element (`H100`, `Cl101`). Earlier versions dropped those atoms from the NBO charges and tables and cut the extended tables off at 54 or 78 atoms.

### Post-HF Energies & Properties

A separate panel for reference/correlation (MP2, CCSD) / triples (CCSD(T)) energy component breakdown, spin contamination ⟨S²⟩, and dispersion-correction properties.

-----

## 3. Typical workflow

1. Run an ORCA calculation and get the `.out` file.
2. Drag it onto MoleditPy (or `Extensions ▸ ORCA Result Analyzer`, then **Select File**).
3. Open **SCF Trace** first to confirm the calculation actually converged.
4. For an Opt or Scan job, open **Optimization / Scan** to inspect the energy profile and step through the trajectory.
5. Open **MO Analysis** to visualize HOMO/LUMO cubes, or **Compare MOs** to view several orbitals side by side.
6. Open **Frequencies** for the IR spectrum and normal-mode animation, and **Thermochemistry** for ΔH/ΔG.
7. For an excited-state job, open **TDDFT**; for an NMR job, open **NMR** and merge equivalent atoms, then **Save Merges**.
8. Use **Atomic Charges**, **Dipole Moment**, **Bond Analysis**, or the **Post-HF** panels as needed for whatever property the calculation reports.

-----

## Command line

From 5.2.0, with MoleditPy 5.3.0 or later, an output can be read without opening a window:

```
moleditpy -r orca_result_analyzer parse job.out                 # summary
moleditpy -r orca_result_analyzer parse job.out --json          # all parsed data as JSON
moleditpy -r orca_result_analyzer parse job.out --json -s scf_energy -s thermal -o job.json
moleditpy -r orca_result_analyzer xyz job.out                   # final structure (5.2.1)
moleditpy -r orca_result_analyzer xyz job.out --all -o traj.xyz # every step (5.2.1)
moleditpy -r orca_result_analyzer parse job.out --job 1         # an earlier job of a multi-job file (5.4.0)
```

The summary lists the ORCA version, termination, formula, SCF energy, <S²>, HOMO/LUMO gap, dipole, optimisation steps and whether the optimisation converged, frequencies (with every imaginary value), Gibbs energy, excited states, NMR, charges and NBO, and ends with the data sections present. `--json` prints the same data the analysis windows use; `--section` (`-s`, repeatable) keeps only the named sections and `-o` writes to a file. A file that cannot be read, or in which nothing is recognised, exits with status 1. `xyz` (5.2.1) writes the final structure as XYZ in Ångström with the energy in the comment line; with `--all` it writes a multi-frame XYZ of every scan or IRC point, or of every optimisation cycle when there are no points. No window is created, so it also runs on a server without a display.

`-r` is short for `--run-plugin`, and `moleditpy --list-plugins` shows the installed plugins that can be run this way. `python -m orca_result_analyzer parse job.out` works as well, run with the Python MoleditPy is installed in from the folder that contains the `orca_result_analyzer` folder (your plugins folder, or a checkout of the repository); it needs no MoleditPy launcher.

-----

## Usage notes

Properties, orbital bases, trajectories and cube lookup use the corresponding calculation in the output.

**Multi-job outputs** (`$new_job`, compound jobs): from 5.4.0 each job is read on its own, and the window shows a **job selector** to switch between them; the analysis windows and the top-level data hold the last job. ORCA 6 marks jobs with a `$$$ JOB NUMBER n $$$` banner that versions 4.1.3 to 5.3.3 did not recognise, so they could mix values from different jobs (one job's SCF energy beside another's Gibbs energy). The command-line summary tags values with `[job N]` and lists every job; `--job N` reports an earlier one. Missing cycle energies appear as unavailable. Spectrum CSV exports contain the displayed stick values and units. NMR coupling simulation is off by default and supports cancellation. Changing custom references recalculates shifts.

-----

See [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) for the numerical checks and remaining limits.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — for generating the `.inp` this `.out` file came from
- [ORCA NICS Analyzer](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) — the optional plugin behind `Analysis ▸ NICS Analysis...`
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export)

-----

*This page documents **ORCA Result Analyzer v6.5.5**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
