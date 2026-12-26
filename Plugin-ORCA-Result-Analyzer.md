# Plugin: ORCA Result Analyzer

> [!WARNING]
> **Upgrade if you used v5.5.2 or earlier.** The isosurfaces and cube files of MOs with `f` or `g` functions were wrong: the functions had the wrong shape up to v3.11.1, and `f(±3)`, `g(±3)` and `g(±4)` had the wrong sign up to v5.5.2 (fixed in v5.6.0). `s`, `p` and `d` functions were correct. Regenerate MO cubes and figures made from basis sets with `f` or `g` functions.

**ORCA Result Analyzer** opens ORCA output files (`.out`) and shows their results as plots, tables and 3D views: convergence, orbitals, vibrations, spectra, charges and more.

| | |
| :--- | :--- |
| Repository | [`moleditpy_orca_result_analyzer_plugin`](https://github.com/HiroYokoyama/moleditpy_orca_result_analyzer_plugin) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.out` file opener (drag-and-drop or `File ▸ Import`) + `Extensions ▸ ORCA Result Analyzer` |
| Extra dependencies | RDKit, PySide6, matplotlib, Pillow, scipy |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening a file

Drop an ORCA `.out` file, or a folder of them, onto MoleditPy, or choose `Extensions ▸ ORCA Result Analyzer` and press **Select File**. A window opens with a button for each common kind of result; the `Analysis` menu has them all. Each opens its own window, and several can stay open side by side.

- **Shift+click**: Some buttons open a second window with Shift+click, and show its name while Shift is held: **MO Analysis** the density / ESP, **Forces** the convergence graph, **Atomic Charges** the bond analysis, **Dipole Moment** the properties, **Thermochemistry** the energy components, **NMR** the EPR parameters, and **Select File** a folder.
- **Shortcuts**: Ctrl+O opens a file, Ctrl+D a folder, Ctrl+R reloads, Ctrl+Shift+O opens the output as text, Ctrl+W closes the window. Ctrl+C copies from tables.
- **Several jobs in one file** (`$new_job`, compound jobs): a drop-down list appears under the ORCA version, with entries such as `Job 1: B3LYP def2-SVP`. The last job is shown first. Choosing another closes the open result windows and shows that job's structure and results.
- Display presets, NMR references and saved peak merges are remembered between sessions.

-----

## 2. Convergence and structure

**SCF Trace** plots the SCF energy of every cycle in the file. The plot can be zoomed, panned and saved.

**Optimization / Scan** plots the energy of each step.

- Click a point to load its structure, or play the steps as an animation and save it as a GIF.
- Energies can be absolute or relative, in kJ/mol, kcal/mol, eV or Eh.
- A scan over two coordinates is drawn as a 2D energy map. With three or more, choose the two to map and the values at which the others are held.
- **Graph Settings...** holds the titles, fonts, colors, contour levels and energy limit. **Unselect** hides the mark of the current step before you save the graph.

**Forces** draws the force on each atom, step by step, with ORCA's convergence criteria in green (met) or red (not met). `Analysis ▸ Convergence Thresholds` draws the criteria over all steps.

-----

## 3. Orbitals and electron density

These windows compute orbitals from the output, so it must contain the basis set and the MO coefficients (for example `Print[P_Basis] 2`). A warning appears when they are missing.

**MO Analysis** lists the orbital energies and occupations with HOMO and LUMO marked, and draws the selected orbital as an isosurface. It handles `s` to `i` functions. Colors, isovalue, style and grid can be saved as presets.

**Compare MOs**, in the right-click menu of the table, shows up to four orbitals at once. **Sync Iso** gives them all the same isovalue.

**Electron Density / ESP** (`Analysis` menu) draws the electron density, the spin density, or the electrostatic potential colored on a density isosurface.

- The potential is red where negative by default. **Fit to Surface** sets the color range from the values on the surface, and the lowest and highest values are given in a.u. and kcal/mol.
- Finished results are reused until you press **Regenerate**.
- After MP2 or coupled cluster, the density is that of the reference orbitals.

**Density of States** (`Analysis` menu) is built from the orbital energies, with alpha and beta mirrored.

-----

## 4. Vibrations and thermochemistry

**Frequencies** lists the vibrations, animates them, and draws them as arrows on the structure.

- The spectrum window shows IR, Raman and VCD spectra, as sticks and with Gaussian broadening.
- The **Dipole Change** tab draws the direction in which the dipole moves along an IR-active mode.
- When a job computes frequencies more than once, **Frequency Set** chooses the set. The last one is shown first.

**Thermochemistry** lists the electronic energy, ZPE, enthalpy and Gibbs energy, with the separate corrections if wanted. **Energy unit** converts the whole table, and copying and CSV export use the unit shown.

Every negative frequency is counted as imaginary, as in ORCA. Those smaller than 10 cm⁻¹ are marked as possibly numerical noise: check the mode itself.

-----

## 5. Spectra

**TDDFT** draws absorption and CD spectra with adjustable broadening. All states are read with their multiplicity, but only those with the multiplicity of the ground state are drawn. **States** switches to the spin-orbit corrected spectrum.

**NMR** draws a stick spectrum for each nucleus against a reference standard, one of the built-in ones or your own.

- Selecting a peak highlights its atoms in 3D, and the reverse.
- **Auto Merge** merges and saves all atoms that are equivalent by symmetry or fast rotation; diastereotopic hydrogens and the two methyl groups of an amide stay apart. Peaks can also be merged by hand; **Save Merges** keeps those. One merged peak has one set of couplings: unmerge the hydrogens of a substituted benzene ring to see their own splitting.
- **Simulate Coupling** draws the J-coupling multiplets in first order. It is off by default.
- **Second Order** calculates them from the spin Hamiltonian, with the roof effect and the extra lines of peaks that are close to each other. Merge equivalent atoms first. Above 100 coupled pairs of peaks it waits for **Calculate**, and it can be cancelled. The latest spectrum is kept as `<name>-nmr_second_order.npz` beside the output and comes back when the window is opened again.
- Ghost atoms (NICS probes) are not counted as hydrogens. `Analysis ▸ NICS Analysis...` passes the open file to the [ORCA NICS Analyzer](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) when that plugin is installed.

**Vibronic Spectrum (ESD)** (`Analysis` menu) shows absorption, fluorescence and phosphorescence with their Franck-Condon and Herzberg-Teller parts, and the rate constant. The curve is read from ORCA's `.spectrum` file, which must be beside the output.

**EPR / Mössbauer** (`Analysis` menu) lists the g-matrix, zero-field splitting, hyperfine couplings, electric field gradient, quadrupole splitting, density at the nucleus and exchange coupling J.

**Spin-Orbit Coupling / NTO** (`Analysis` menu) lists the singlet-triplet matrix elements and the natural transition orbitals.

-----

## 6. Charges, bonding and energies

**Atomic Charges** lists the charges in the file (Mulliken, Löwdin, Hirshfeld, Mayer, CHELPG, MBIS, RESP, NBO) and colors the atoms by them.

**Dipole Moment** draws the dipole as an arrow in the direction ORCA prints. **Reverse vector** flips it, **Anchor** chooses the reference point, and **Position** puts the middle, tail or head of the arrow there. With an excited-state density in the output, **Density** switches between the ground state and that state.

**Bond Analysis** (`Analysis` menu) shows the Mayer bond orders and the NBO results: orbitals with their hybridization, E(2) donor-acceptor energies, populations, electron configurations, NAOs and bond bending. Tabs appear only for the parts the file contains. Selecting a row highlights the atoms in 3D.

**Energy Components** (`Analysis` menu) shows the reference, correlation and triples energies of MP2 and coupled cluster.

**Properties** (`Analysis` menu) shows the spin contamination ⟨S²⟩, dispersion correction, rotational constants, quadrupole moment, polarizabilities and timings.

The `Analysis` menu also has:

- **Solvation**: energy terms and settings of CPCM, SMD and MOIST, and the GSOLV summary of ORCA 7.
- **Interaction Energy (EDA / LED)**: EDA-NOCV terms and channels, and the local energy decomposition.
- **Conformers (GOAT)**: energies and Boltzmann populations. Selecting a conformer draws it when the `.finalensemble.xyz` file is beside the output.

-----

## 7. Command line

With MoleditPy 5.3.0 or later, an output can be read without opening a window, also on a server without a display:

```
moleditpy -r orca_result_analyzer parse job.out                 # summary
moleditpy -r orca_result_analyzer parse job.out --job 1         # an earlier job of the file
moleditpy -r orca_result_analyzer parse job.out --json          # all data as JSON
moleditpy -r orca_result_analyzer parse job.out --json -s scf_energy -s thermal -o job.json
moleditpy -r orca_result_analyzer xyz job.out                   # final structure
moleditpy -r orca_result_analyzer xyz job.out --all -o traj.xyz # every step
```

- `-s` keeps only the named sections, and `-o` writes to a file. The summary ends with the names of the sections present.
- `xyz --all` writes every scan or IRC point, or every optimization cycle when there are none.
- The exit status is 1 when the file cannot be read or nothing in it is recognised.
- `python -m orca_result_analyzer parse job.out` also works, from the folder that contains the `orca_result_analyzer` folder.

-----

## 8. See also

- [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) — the numerical checks and the remaining limits
- [Changelog](https://github.com/HiroYokoyama/moleditpy_orca_result_analyzer_plugin/blob/main/CHANGELOG.md) — what changed in each version
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — writes the `.inp` files
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export)
- [Official Plugins](./Official-Plugins) — the full plugin catalogue

-----

*This page documents **ORCA Result Analyzer v6.8.1**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
