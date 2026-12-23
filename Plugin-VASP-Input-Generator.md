# Plugin: VASP Input Generator

**VASP Input Generator** writes `POSCAR`, `INCAR`, and `KPOINTS` files for Vienna Ab initio Simulation Package (VASP) calculations directly from a molecular structure or crystal geometry, complete with live previews and sanity checks.

> [!WARNING]
> **Upgrade to v0.14.2 if you used v0.14.1 or earlier.** Earlier versions could write wrong inputs without an error:
> - **A molecule changed while the dialog was open** (atoms moved in the 3D view) was written with its old geometry.
> - **Automatic charge**: a supercell got the charge of one copy, or none once it was shown in 3D.
> - **CIF files**: magnetic ones were read as the asymmetric unit only, labels such as `HO1` or `CD1` without a type symbol were read as holmium or cadmium, and rows that could not be read were skipped.
> - **A crystal shown in the 3D view** became a cluster in a vacuum box when the generator was opened again.
> - **Reduce to the primitive cell** removed real distortions of up to 0.1 Å.
> - **Workflows**: a step that did not converge fed the next one, and a workflow that was run again used the previous structure.
> - **HSE06 with D3** had no damping parameters (VASP 5.4.4 then silently takes those of PBE), and the starting direction of dimer runs was not divided by the mass.
> 
> Generate such inputs again.
>
> Versions before 0.14.1 read ICSD CIF files wrongly without any error. ICSD writes 0 as `.`, and those sites were dropped, so every atom at the origin or on a coordinate plane disappeared (KMnF3 came out as a lone K). A site labelled `Wat` was read as tungsten instead of oxygen. If you built an input from an ICSD CIF with an older version, load the CIF again in 0.14.1 or later and regenerate the input.

| | |
| :--- | :--- |
| Repository | [`moleditpy_vasp_input_generator`](https://github.com/HiroYokoyama/moleditpy_vasp_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ VASP Input (POSCAR/INCAR)...` |
| Extra dependencies | None (uses NumPy, PyVista, RDKit from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Structure sources

The plugin supports four geometry inputs:

1. **Current Molecule**: The molecule currently open in MoleditPy's editor, placed into an orthorhombic vacuum box with user-configurable dimensions or automatic margins. Ghost and dummy atoms (`Bq`, `H:` NICS probes, `*`) are left out and counted in a warning: the plane-wave codes have no ghost atoms, and writing them would add real atoms. When the molecule carries a recorded cell (`moleditpy_cell`, written by the Cell Editor, the MD System Builder or a result analyzer) that is periodic in all three directions, that cell is used as it stands instead of a vacuum box; the molecule is never stretched, and the summary says the cell came from the molecule. A slab record is not used, as the cell is written fully periodic.
2. **CIF File**: Load a `.cif` file directly from disk. Asymmetric units are expanded into the full unit cell using the space-group symmetry operations defined in the CIF.
3. **CIF Viewer Panel**: Directly copies the structure currently active in MoleditPy's CIF Viewer plugin panel without needing to re-open or reload the file.
4. **Manual cell (typed in)**: Place the open molecule in a lattice whose lengths and angles you type in. Cartesian positions are kept and folded into the cell, so only the periodic images move.

A supercell is limited to 100,000 atoms.

Surfaces and slabs can be prepared using the companion **Slab Builder** plugin, which outputs a CIF that loads seamlessly here.

-----

## 2. Supercells and vacuum control

- **Supercell repeats**: Apply independent integer multipliers along the lattice vectors ($a \times b \times c$) to expand the unit cell.
- **Directional vacuum padding**: Instead of a uniform bounding box, apply vacuum padding along specific axes (e.g., adding vacuum along $c$ only for surface slab calculations while maintaining periodic $a$ and $b$ boundaries).
- **Fractional / Cartesian coordinates**: Switch between fractional (Direct) and Cartesian coordinates in POSCAR generation.

-----

## 3. Calculation presets and INCAR control

Pre-configured task presets configure standard INCAR parameters for common calculation types. The tags were compared with inputs that ran with VASP 6.5.1.

- **Single point energy** (`NSW = 0`, `IBRION = -1`)
- **Ionic relaxation** (`IBRION = 2`, `ISIF = 2`)
- **Ionic + Cell relaxation** (`IBRION = 2`, `ISIF = 3`)
- **Density of States (DOS)** (`LORBIT = 11`, `NEDOS = 3001`; self-consistent on its own; the workflow's DOS step reads the SCF's CHGCAR with `ICHARG = 11`)
- **Band Structure** (`ICHARG = 11` with the line-mode path; for a hybrid functional a self-consistent run with zero-weight path points, since a hybrid density cannot be held fixed)
- **Molecular Dynamics (NVT)** (`IBRION = 0`, `MDALGO = 2`, Nosé-Hoover thermostat, `ISYM = 0`)
- **Molecular Dynamics (NVE)** (`MDALGO = 1`, `ANDERSEN_PROB = 0`)
- **Molecular Dynamics (NPT)** (Langevin on atoms and lattice: `MDALGO = 3`, `ISIF = 3`, `LANGEVIN_GAMMA` per species, `LANGEVIN_GAMMA_L`, `PMASS`, `PSTRESS`)
- **Phonons (finite differences)** (`IBRION = 5`, `POTIM = 0.015`, `NFREE = 2`, `EDIFF` 1E-8) and **Phonons + dielectric (DFPT)** (`IBRION = 8`, `LEPSILON`, `LREAL = .FALSE.`): Γ-point modes of the cell
- **Optical properties** (`LOPTICS`, `CSHIFT = 0.1`, `NEDOS = 2000`; raise `NBANDS` in the additional tags)
- **Transition state (improved dimer)** (`IBRION = 44`) and **Reaction path (IRC)** (`IBRION = 40`), both `ISYM = 0`. The starting direction is written as POSCAR's velocity block, taken from a **mode source**: an end structure (POSCAR, CONTCAR or CIF; end minus start through the nearest image) or the largest imaginary mode in the OUTCAR of a frequency run, matched to the atoms by position.
- **Nudged elastic band (NEB)** (`IMAGES`, `SPRING = -5`, `IBRION = 1`; no VTST tags): images interpolated between the cell and the end structure (see section 7).

### Key INCAR settings

- **XC Functional**: PBE, PBEsol, RPBE, LDA (`GGA = PE / PS / RP / CA`; for LDA the POTCAR command points at `potpaw_LDA`), the hybrids HSE06 (`LHFCALC`, `HFSCREEN = 0.2`) and PBE0, both with `ALGO = Damped`, `TIME = 0.4`, and the meta-GGAs SCAN and r2SCAN (`METAGGA`, `LASPH`).
- **Plane-wave cutoff (`ENCUT`)**: user-defined; with a POTCAR library it is checked against the largest ENMAX (and 1.3 × ENMAX for variable-cell runs).
- **Convergence criteria**: Electronic convergence (`EDIFF`) and ionic force convergence (`EDIFFG`).
- **Smearing**: Gaussian (`ISMEAR = 0`), Fermi-Dirac (`ISMEAR = -1`), Methfessel-Paxton (`ISMEAR = 1`), or Tetrahedron method (`ISMEAR = -5`), with configurable `SIGMA`.
- **Spin**: none, collinear (`ISPIN = 2`), noncollinear (`LNONCOLLINEAR`) or spin-orbit coupling (`LSORBIT`); the two noncollinear modes write `GGA_COMPAT = .FALSE.` and a MAGMOM with three components per atom, and need `vasp_ncl`. Initial moments can be typed per species (`Fe=3 O=0`); species left out take a guess (5 µB for d metals, 0.6 otherwise) or zero.
- **Van der Waals dispersion**: DFT-D2 (`IVDW = 1`), DFT-D3 zero damping (`IVDW = 11`), DFT-D3(BJ) (`IVDW = 12`), or Tkatchenko-Scheffler (`IVDW = 2`).
- **Performance parameters**: `PREC`, `ALGO`, `LREAL`, `NELM`, `NCORE`.
- **Custom INCAR tags**: Free-form text area to supply site-specific or advanced tags appended directly to the INCAR file.

### Corrections tab

- **DFT+U** (Dudarev, `LDAUTYPE = 2`): an effective U per species (`Fe=4.0`). The shell follows the element (f for lanthanides and actinides, d for transition metals, p otherwise); species without a U get `LDAUL = -1`. `LMAXMIX` is raised to 4 (d) or 6 (f), as it is for band runs that read CHGCAR and for noncollinear runs.
- **Dipole correction**: slab along c (`IDIPOL = 3`) or a molecule in a box (`IDIPOL = 4`), with `LDIPOL` and `DIPOL` at the atoms' centre (averaged around each periodic axis, so a slab across c = 0 is found).
- **Charge**: the molecule's formal charge, or a typed value. `NELECT` (valence electrons minus the charge) is written when a POTCAR library is set.

-----

## 4. K-Points configuration

Generates a standard `KPOINTS` file using one of several schemes:

- **Automatic reciprocal spacing**: Calculates an appropriate $k_a \times k_b \times k_c$ grid given a target resolution in reciprocal space ($\mathrm{\AA}^{-1}$). The spacing is given **without** the $2\pi$ factor, $n_i = \lceil |\mathbf{b}_i| / \Delta k \rceil$; VASP's `KSPACING` and pymatgen include $2\pi$, so their 0.2 corresponds to about 0.032 here.
- **Monkhorst-Pack / Gamma-centered mesh**: Explicit grid subdivisions with optional coordinate shifts.
- **Gamma-only**: Single $\Gamma$-point calculation ($1 \times 1 \times 1$) for large supercells or isolated molecules.
- **Line-mode band path**: the Setyawan-Curtarolo high-symmetry path chosen from the cell (cubic, fcc, bcc, hexagonal, tetragonal, orthorhombic, and a 2D path for slabs; a generic path, marked as such, otherwise), with labelled corners. It is picked automatically for the band task.
- **Mesh + zero-weight path**: for a hybrid band structure, the SCF mesh as an explicit list (k and −k paired) followed by the path at weight 0.
- **Slab-aware mesh**: Automatically sets $k_z = 1$ when an isolated slab with vacuum padding along $c$ is detected.

-----

## 5. Selective dynamics

Freeze specific atomic coordinates during geometric relaxation:
- Select atoms in the 3D or 2D editor.
- Check **Selective Dynamics** to mark the selected atoms with `F F F` (fixed in $x, y, z$) in the `POSCAR` header and coordinate block, allowing surface relaxation above a frozen substrate.

-----

## 6. POTCAR

Because VASP pseudopotentials (`POTCAR` files) are proprietary licensed data, the plugin does not ship any.

**With your own library**: choose the folder that holds your potentials (`<name>/POTCAR`, or `potpaw_PBE.64` / `potpaw_LDA.64` sets inside it, matched to the functional). POTCAR is assembled in POSCAR order and copied byte for byte, `POTCAR.readme` lists each TITEL with its ENMAX and ZVAL, ENCUT is checked against ENMAX, and NELECT is written for a charged cell. A missing potential writes no partial POTCAR and is named in the warnings.

**Without a library**, the plugin writes a **copyable `cat` command** using the VASP-recommended PAW datasets in the element order of the generated `POSCAR`:

```bash
cat "$VASP_PP_PATH/potpaw_PBE/C/POTCAR" \
    "$VASP_PP_PATH/potpaw_PBE/H/POTCAR" \
    "$VASP_PP_PATH/potpaw_PBE/O/POTCAR" > POTCAR
```

**Changed in 0.14.2**: the dataset names follow VASP's current recommendation (`Fe_pv`, `Co_pv`, `Ni_pv`, `Cu_pv`, `Mg_pv`, `Be_sv`, `Re_pv`, `Os_pv`, and `Pr_3` to `Lu_3`), and `LASPH = .TRUE.` is written for DFT+U, hybrid and noncollinear runs. Total energies do not compare with runs made by earlier versions: keep one version, or one set of names, within a study.

-----

## 7. Workflows and NEB

The **Workflow** tab chains an optional relaxation, the SCF, a band structure and a DOS. Save then writes `run_vasp.sh` with one INCAR and KPOINTS per step (`INCAR.scf`, `KPOINTS.bands`, ...), flat beside POSCAR and POTCAR. The script runs each step in its own directory (`01_relax`, `02_scf`, `03_bands`, `04_dos`):

- the relaxed CONTCAR becomes every later step's POSCAR, and the script stops if the relaxation did not converge;
- bands and DOS read the SCF's CHGCAR (`ICHARG = 11`); the DOS uses a denser mesh with the tetrahedron method, and the SCF writes CHGCAR with the `LMAXMIX` its readers need;
- with a hybrid functional, bands and DOS are self-consistent, and the band run's KPOINTS is rebuilt from the SCF's IBZKPT plus the zero-weight path;
- `vasp_gam`, `vasp_std` or `vasp_ncl` is chosen per step (override with `VASP_STD`, `VASP_GAM`, `VASP_NCL`), and the MPI count comes from `NP`, the scheduler, or the default on the tab.

The **NEB** task interpolates the images between the cell and the end structure, writes `POSCAR.00` ... and a script that makes the `00` … `N+1` folders, checks that the MPI count is a multiple of `IMAGES`, and runs VASP once from the parent directory.

Each step keeps VASP's own output names in its folder, which is what the [VASP Result Analyzer](./Plugin-VASP-Result-Analyzer) reads.

-----

## 8. Input validation and warnings

The plugin includes an active warning banner that alerts you to common pitfalls:
- Too little vacuum in an isolated molecule or slab (risking artificial dipole interactions).
- Dense k-point sampling along a non-periodic vacuum axis.
- High k-point density for an isolated molecule in a large supercell (wasting compute).
- Incompatible smearing choices for semiconductor or insulating systems.
- ENCUT below the POTCAR's ENMAX, a charged cell without NELECT, a hybrid band run without zero-weight points, NPT on a molecule or slab, LOPTICS without extra bands, and a dimer or IRC run without a starting direction.

-----

## Usage notes

DOS tasks use the selected smearing. Valid additional INCAR tags override generated values, and validation uses the effective `ISMEAR`. Tetrahedron settings require a suitable k-point mesh. Additional tags must have unique, valid top-level definitions.

With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** appears beside Save. It writes the files to a directory you choose (skipping the write when they are already current) and hands them to Job Manager as one job named after the directory, then closes the dialog. A single run goes INCAR first; a workflow or NEB run goes `run_vasp.sh` first, so Job Manager runs it as a Bash script. Without Job Manager the button is not shown.

-----

## 9. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator) — plane-wave DFT alternative
- [Plugin: CP2K Input Generator](./Plugin-CP2K-Input-Generator) — mixed Gaussian and plane-wave DFT
- [Plugin: Slab Builder](./Plugin-Slab-Builder) — construct surface slabs from bulk crystals
- [Plugin: CIF Viewer](./Plugin-CIF-Viewer) — visual inspection of crystallographic structures
- [Plugin: VASP Result Analyzer](./Plugin-VASP-Result-Analyzer) — reads the outputs back

-----

*This page documents **VASP Input Generator v0.14.2**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
