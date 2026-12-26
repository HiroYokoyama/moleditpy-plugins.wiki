# Plugin: Gaussian Result Analyzer

**Gaussian Result Analyzer** reads Gaussian output (`.log`, `.out`) and formatted checkpoints (`.fchk`, `.fch`) and presents them as analysis windows: orbitals, vibrational modes, spectra, charges and optimisation paths. It works beside the MoleditPy window: pick an orbital, a normal mode or a scan point, and MoleditPy's 3D view follows. It is tested against real Gaussian 16 output, and orbitals and densities against `cubegen`. `.log` and `.out` are shared with other programs, so the header is checked first and another program's output goes to the plugin that handles it.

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
| Extra dependencies | RDKit, PySide6, matplotlib, Pillow |

See [Official Plugins](./Official-Plugins) for the full catalogue. It replaces the retired Gaussian FCHK Loader, Gaussian Freq Analyzer and Gaussian MO Analyzer.

![Formaldehyde HOMO](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/main/img/mo.png)

-----

## 1. Analyses

The main window has a button for each common analysis, enabled when the output holds the data. The `Analysis` menu has them all. For a file with several jobs, a drop-down list at the top of the window chooses between the whole file and one job alone.

Some buttons open a second window with Shift+click, and show its name while Shift is held: **MO Analysis** the density / ESP, **Forces** the convergence graph, **Atomic Charges** the bond analysis, **Dipole Moment** the properties, **Thermochemistry** the energy components, **NMR** the EPR parameters, and **Select File** a folder.

### Convergence and structure

**SCF Trace** plots the energy of every SCF in the job against the iteration.

**Optimization / Scan** plots the energy of each step, or against the scanned coordinate, with animation and GIF export. A scan over two coordinates is drawn as a 2D energy map; with three or more, choose the two to map and the values at which the others are held. **Graph Settings...** holds the titles, fonts, colors, contour levels and energy limit. **Unselect** hides the mark of the current step before you save the graph.

**Forces** draws the gradient of each geometry. `Analysis ▸ Convergence Thresholds` draws the convergence criteria over all steps of an optimization.

### Orbitals and electron density

**MO Analysis** lists the energy levels with HOMO and LUMO marked, numbered as in Gaussian, and draws the orbitals as isosurfaces. Spherical and Cartesian `s` to `i` shells are supported, for restricted and unrestricted wavefunctions. **Compare MOs** shows up to four orbitals at once. Colors, isovalue, style and grid can be saved as presets.

**Electron Density / ESP** draws the electron density, the spin density, or the electrostatic potential colored on a density isosurface.

- The potential is red where negative by default. **Fit to Surface** sets the color range from the values on the surface.
- Finished results are reused until you press **Regenerate**.
- After MP2, coupled cluster or TD-DFT, the density is that of the SCF orbitals.

**Density of States** is built from the orbital energies, with alpha and beta mirrored.

### Vibrations and thermochemistry

**Frequencies** lists every vibration under Gaussian's own mode number and animates it. The spectrum window shows IR, Raman and VCD spectra. When a job computes frequencies more than once, **Frequency Set** chooses the set; the last one is shown first.

**Thermochemistry** lists the ZPE, enthalpy, Gibbs energy and entropy term. Every negative frequency is counted as imaginary. Those smaller than 10 cm⁻¹ are marked as possibly numerical noise: check the mode itself.

### Spectra and magnetic properties

**TDDFT** lists the excited states with their multiplicity and draws the spectrum. For a closed-shell run with triplets, only the singlets are drawn.

**Vibronic Spectrum (FC / HT)** draws the spectrum of `Freq=FC`, `HT` or `FCHT`, with its parts by number of excited modes and the assigned bands.

**NMR** draws simulated spectra from the shieldings and J couplings. **Simulate Coupling** draws the multiplets in first order; **Second Order** calculates them from the spin Hamiltonian, with the roof effect. **Auto Merge** merges and saves all atoms that are equivalent by symmetry or fast rotation; diastereotopic hydrogens and the two methyl groups of an amide stay apart. One merged peak has one set of couplings: unmerge the hydrogens of a substituted benzene ring to see their own splitting. Above 100 coupled pairs of peaks the second order waits for **Calculate**. Its latest spectrum is kept as `<name>-nmr_second_order.npz` beside the output and comes back when the window is opened again. Ghost centers (Bq, for example NICS points) are left out of the spectrum and the formula.

**EPR** lists the g tensor and the isotropic and anisotropic hyperfine couplings.

### Charges, bonding and energies

**Atomic Charges** reads Mulliken, APT, CHELPG, Merz-Kollman, Hirshfeld, CM5 and NPA charges.

**Dipole Moment** draws the dipole as an arrow in the direction the program prints. **Reverse vector** flips it, **Anchor** chooses the reference point, and **Position** puts the middle, tail or head of the arrow there. For the optimization of an excited state, **Density** switches between the ground state and that state.

**Bond Analysis** shows the NBO results: natural orbitals and second-order E(2) interactions.

**Energy Components** shows the MP2, CCSD and CCSD(T) energies.

**Counterpoise Correction** shows the corrected energies and the BSSE.

**Solvation** shows the settings and non-electrostatic energies of PCM and SMD.

**Properties** lists the rotational constants, multipole moments up to hexadecapole, polarizabilities, hyperpolarizabilities and optical rotation.

### Periodic jobs

The translation vectors of a periodic (PBC) job are read as the unit cell. **File ▸ Attach Unit Cell (PBC)** stores the cell on the loaded molecule, so the Large System Viewer can draw it and the MD input generators can use it. A job periodic in fewer than three dimensions gets no cell.

![Benzene IR-active mode with displacement vectors](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/main/img/frequencies.png)

-----

## 2. Output files and formatted checkpoints

The `.log`/`.out` and the `.fchk`/`.fch` open with the same **Select File** button, `File ▸ Select File` or a drop. Opening either one also uses the other when it sits beside it with the same name and comes from the same job, so a job without `Pop=Full` still shows 3D orbitals from `formchk job.chk job.fchk`. A checkpoint alone gives structure, orbitals, charges, dipole, forces, modes, excited states and optimisation steps.

When the checkpoint holds natural transition orbitals or natural orbitals and the output its own molecular orbitals, a button in the MO window switches between them. The title says which excited state the transition orbitals belong to. A checkpoint holds those of one state (`Density=Transition=N`), so run one NTO job per state. A checkpoint does not say that it holds natural transition orbitals, so keep the `.log`/`.out` beside it.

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
moleditpy -r gaussian_result_analyzer parse job.log --job 2         # one Link1 step
```

`parse` prints a summary (version, termination, formula, charge and multiplicity, SCF energy, <S²>, HOMO/LUMO gap, dipole, optimisation, frequencies, Gibbs energy, excited states, NMR, charges, NBO) or, with `--json`, the data the windows read. `xyz` writes the final structure, or with `--all` every scan/IRC point or optimisation cycle, with the energy in each comment line. `python -m gaussian_result_analyzer ...` works the same from the folder that contains the plugin.

For a file with several Link1 steps, the values are read across the whole file. When the steps end on different energies, the summary marks each value with `[job N]`; `--job N` reports one step on its own.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) and [Changelog](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/blob/main/CHANGELOG.md)
- [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro), [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer), [GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer)

-----

*This page documents **Gaussian Result Analyzer v2.8.0**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
