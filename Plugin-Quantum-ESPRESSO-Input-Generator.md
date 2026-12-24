# Plugin: Quantum ESPRESSO Input Generator

**Quantum ESPRESSO Input Generator** generates input files for the **pw.x** program of the [Quantum ESPRESSO](https://www.quantum-espresso.org/) suite from molecules or crystal structures, featuring live input file preview, automatic pseudopotential filename resolution, and comprehensive calculation controls.

> [!WARNING]
> **Upgrade to v0.17.7 if you used v0.17.6 or earlier.** Redo `vc-relax` and `vc-md` of slabs and 2D materials made without a typed `cell_dofree` (the vacuum could shrink), and noncollinear band workflows with 18 or more electrons and no typed `nbnd` (too few bands). Check inputs of ions and radicals written without **Read the charge from the molecule**, UPF names chosen from a folder with several files per element, and thresholds that were not plain numbers (the default was used silently).
>
> **Upgrade to v0.17.6 if you ran a phonon workflow of an insulator or a molecule with smearing.** ph.x then treats the system as a metal: Born charges, IR intensities (written as 0) and the LO-TO splitting are missing, and earlier versions did not say so. Repeat such runs with `occupations = fixed`.
>
> **Upgrade to v0.17.5 if you used v0.17.4 or earlier.** Earlier versions could write wrong inputs without an error:
> - **A molecule changed while the dialog was open** (atoms moved in the 3D view) was written with its old geometry.
> - **Automatic charge**: a supercell got the charge of one copy, or none once it was shown in 3D.
> - **CIF files**: magnetic ones were read as the asymmetric unit only, labels such as `HO1` or `CD1` without a type symbol were read as holmium or cadmium, and rows that could not be read were skipped.
> - **A crystal shown in the 3D view** became a cluster in a vacuum box when the generator was opened again.
> - **Reduce to the primitive cell** removed real distortions of up to 0.1 Å.
> - **`assume_isolated = 'esm'`** had no effect, because pw.x runs without ESM unless `esm_bc` is set. `esm_bc = 'bc1'` is written now.
> 
> Generate such inputs again.
>
> Versions before 0.17.4 read ICSD CIF files wrongly without any error. ICSD writes 0 as `.`, and those sites were dropped, so every atom at the origin or on a coordinate plane disappeared (KMnF3 came out as a lone K). A site labelled `Wat` was read as tungsten instead of oxygen. If you built an input from an ICSD CIF with an older version, load the CIF again in 0.17.4 or later and regenerate the input. Also before 0.17.4, `md` and `vc-md` inputs for a symmetric crystal stopped at the second step in pw.x (`checkallsym`); they now write `nosym = .true.`.

| | |
| :--- | :--- |
| Repository | [`moleditpy_quantum_espresso_input_generator`](https://github.com/HiroYokoyama/moleditpy_quantum_espresso_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Quantum ESPRESSO Input (pw.x)...` |
| Extra dependencies | None (uses NumPy, PyVista, RDKit from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Structure sources

The plugin supports four structural inputs:

1. **Current Molecule**: The molecule currently drawn in MoleditPy, wrapped in an orthorhombic cell with customizable vacuum padding. Ghost and dummy atoms (`Bq`, `H:` NICS probes, `*`) are left out and counted in a warning: the plane-wave codes have no ghost atoms, and writing them would add real atoms. Reading the charge from the molecule applies only to this source; a crystal from a CIF is written neutral. When the molecule carries a recorded cell (`moleditpy_cell`, written by the Cell Editor, the MD System Builder or a result analyzer) that is periodic in all three directions, that cell is used as it stands instead of a vacuum box; the molecule is never stretched, and the summary says the cell came from the molecule. A slab record is not used, as the cell is written fully periodic. New inputs take `tot_charge` and, for unpaired electrons, `nspin = 2` from the molecule; a value set by hand turns this off (0.18.0).
2. **CIF File**: Load crystal structures directly from `.cif` files with full space-group symmetry expansion.
3. **CIF Viewer Panel**: Seamlessly import crystal geometry from the active **CIF Viewer** panel without reopening files.
4. **Manual cell (typed in)**: Place the open molecule in a lattice whose lengths and angles you type in. Cartesian positions are kept and folded into the cell, so only the periodic images move.

A supercell is limited to 100,000 atoms.

Surface slabs created with the **Slab Builder** plugin can be imported directly for heterogeneous catalysis and surface science calculations.

-----

## 2. Calculation types

Supports all primary `pw.x` run types (`calculation` parameter in `&CONTROL`):

- `scf`: Self-consistent field single-point energy calculation.
- `nscf`: Non-self-consistent calculation with fixed potential (for DOS calculations).
- `bands`: Band structure calculation along specified k-paths.
- `relax`: Ionic position optimization (`&IONS` namelist included).
- `vc-relax`: Variable-cell relaxation optimizing both cell parameters and atomic coordinates (`&IONS` and `&CELL` namelists included).
- `md`: Born-Oppenheimer molecular dynamics.
- `vc-md`: Variable-cell molecular dynamics. It is written with `ion_dynamics = 'beeman'`, the only choice pw.x accepts for it.

Namelists `&IONS` and `&CELL` are dynamically included only when required by the chosen calculation type.

From 0.17.0, a **Workflow** tab chains multi-step runs into one job and writes every input together with a `run_<prefix>.sh` script that stops at the first step without `JOB DONE`: optional initial `relax`/`vc-relax` (copying the final cell and atomic positions into subsequent inputs), Gamma-point or dispersion phonons (`ph.x`, `q2r.x`, `matdyn.x`, `dynmat.x`), band structure along Setyawan–Curtarolo high-symmetry k-paths (`pw.x` bands + `bands.x`), and denser-mesh DOS / projected DOS (`pw.x` nscf + `dos.x` + `projwfc.x`). **Submit to Cluster...** submits the script, inputs, and optionally scanned UPF files together to Job Manager. With `vdw_corr = 'grimme-d3'`, a phonon workflow runs `d3hess.x` before `ph.x` and writes `dftd3_threebody = .false.` into every pw.x input (0.19.0). This needs Quantum ESPRESSO 7.2 or later. The **Dielectric function** step (0.20.0) runs `epsilon.x` after an nscf run on every k point of the mesh (`nosym`, `noinv`), with a chosen energy range and broadening. Use `occupations = fixed` for an insulator or a molecule, and norm-conserving pseudopotentials with Quantum ESPRESSO 7.5 or earlier.

From 1.1.0:

- **Charge density**, **Electrostatic potential** and **HOMO and LUMO at Γ** steps write cube files with `pp.x`. A spin-polarised run also gives the spin density and one set of orbitals per spin.
- **Reaction path (neb.x)** writes a nudged elastic band run from the current structure to a second one with the same atoms in the same order (CIF, POSCAR, or XYZ for a molecule). From 1.1.1 the start can also be a file, so nothing has to be open in MoleditPy. With **Optimise first: relax**, both ends are relaxed first.
- The **Extra steps** tab runs any other Quantum ESPRESSO program after the Workflow steps. A line `@ program.x name` starts a step and the lines below it are its input. **Insert** adds a template: ELF, planar average, STM, Raman, Hubbard U, TDDFT, EELS, ballistic conductance and others.

-----

## 3. Physical settings and namelists

### &SYSTEM settings

- **Plane-wave cutoffs**: Set kinetic energy cutoff for wavefunctions (`ecutwfc`) with an automatic recommendation for charge density cutoff (`ecutrho = 8 × ecutwfc` for ultrasoft/PAW or `4 × ecutwfc` for norm-conserving).
- **Occupations and smearing**: Fixed occupations for insulators/molecules, or smearing (`smearing = 'gaussian'`, `'marzari-vanderbilt'`, `'methfessel-paxton'`, `'fermi-dirac'`) with user-specified `degauss`. A phonon workflow of an insulator or a molecule needs fixed occupations for Born charges, IR intensities and the LO-TO splitting; the Workflow tab warns otherwise (0.17.6). `assume_isolated = 'makov-payne'` is written with `ibrav = 1` and needs a cubic cell (0.17.6).
- **Spin and magnetization**: Support for spin-polarized calculations (`nspin = 2`) with per-species `starting_magnetization`.
- **DFT functional override**: Specify `input_dft` to override functional definitions in pseudopotentials.
- **Dispersion correction (`vdw_corr`)**: Grimme-D2 (`'grimme-d2'`), Grimme-D3 zero damping (`'dft-d3'`), Grimme-D3(BJ) (`'dft-d3bj'`), XDM (`'xdm'`), or Tkatchenko-Scheffler (`'ts'`).

### &ELECTRONS settings

- **Convergence criteria**: Self-consistency threshold `conv_thr`.
- **Mixing**: Charge density mixing factor `mixing_beta` and mixing mode (`mixing_mode = 'plain'`, `'TF'`, `'local-TF'`).
- **Iteration limit**: `electron_maxstep`.
- **Diagonalization method**: Davidson or conjugate gradient.

### Any other keyword or card (Advanced tab)

- **Free keywords per namelist**: one editor each for `&CONTROL`, `&SYSTEM`, `&ELECTRONS`, `&IONS` and `&CELL` takes `keyword = value` lines (commas also separate pairs, `!` starts a comment). Values are written exactly as typed, so quote strings: `mixing_mode = 'local-TF'`, `Hubbard_U(1) = 4.0`.
- **No duplicates**: a keyword the other tabs already write (for example `conv_thr`) is replaced in place, since pw.x stops when a keyword appears twice. Case and spaces in indices do not matter.
- **Extra cards**: `HUBBARD`, `CONSTRAINTS`, `OCCUPATIONS`, `ADDITIONAL_K_POINTS`, `SOLVENTS` and the rest are appended after the generated cards. A card the plugin writes itself is replaced: a `K_POINTS crystal_b` path typed here takes the place of the mesh, which is what a `bands` run needs.
- **Checks**: unreadable lines, `&IONS` or `&CELL` keywords for a run type that has no such namelist, text outside any card, and a replaced structure card are all flagged in the warning strip.

-----

## 4. Pseudopotentials and ATOMIC_SPECIES

The plugin provides smart pseudopotential handling:
- **Local directory scanning**: Point the plugin to your local UPF pseudopotential repository (e.g. SSSP or PseudoDojo); it automatically scans the directory and matches filenames to each element present. A file named by the pattern comes first, then one made for the chosen functional; when an element has several files, choose one from its list (0.17.7).
- **Pattern fallback**: If a matching file is not found locally, uses an editable template pattern (e.g. `{El}.pbe-n-kjpaw_psl.1.0.0.UPF`).
- **Atomic masses**: Automatically populated with standard IUPAC atomic weights.

-----

## 5. K_POINTS grid options

- **Automatic grid**: Calculates a uniform Monkhorst-Pack grid with user-defined coordinate shifts (`0` or `1`).
- **Reciprocal spacing target**: Automatically computes grid divisions based on a desired spacing (in $\mathrm{\AA}^{-1}$). The spacing is given **without** the $2\pi$ factor, $n_i = \lceil |\mathbf{b}_i| / \Delta k \rceil$; VASP's `KSPACING` and pymatgen include $2\pi$, so their 0.2 corresponds to about 0.032 here.
- **Gamma-point**: Generates `K_POINTS gamma` for isolated molecular calculations or large supercells.
- **Slab adaptation**: Automatically constrains k-points along the vacuum dimension to 1.

-----

## Usage notes

Additional namelist/card text is validated before export. Tetrahedron occupations require an automatic uniform k-point mesh. Diagonalization choices are `david`, `cg`, `paro`, `rmm-davidson` and `rmm-paro`.

With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** appears beside Save. It saves the input file (asking for a name only when it has not been saved yet or the settings have changed since), hands it to Job Manager under the file's name, then closes the dialog. Without Job Manager the button is not shown.

-----

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Quantum ESPRESSO Result Analyzer](./Plugin-Quantum-ESPRESSO-Result-Analyzer) — analyze `pw.x` and post-processing outputs
- [Plugin: VASP Input Generator](./Plugin-VASP-Input-Generator) — VASP input generator
- [Plugin: CP2K Input Generator](./Plugin-CP2K-Input-Generator) — Quickstep CP2K input generator
- [Plugin: Slab Builder](./Plugin-Slab-Builder) — construct surface slabs from bulk crystals
- [Plugin: CIF Viewer](./Plugin-CIF-Viewer) — crystallographic structure viewer

-----

*This page documents **Quantum ESPRESSO Input Generator v1.1.1**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
