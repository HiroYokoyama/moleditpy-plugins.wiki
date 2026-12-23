# Plugin: MD System Builder

**MD System Builder** builds periodic systems for molecular dynamics: prepare a protein from a PDB file, set the cell, pack molecules into it, solvate with water and ions, and edit the cell. It is the first of the plugins that take a drawn molecule or a PDB file to ready-to-run GROMACS, LAMMPS or OpenMM input inside MoleditPy, and it needs nothing beyond MoleditPy itself.

> [!WARNING]
> **Upgrade to v0.3.8 if you used v0.3.7 or earlier.** Earlier versions could build wrong systems without a message: Supercell, Set cell, Solvate and Pack tore molecules that **Wrap atoms** had cut at the cell boundary, Prepare Protein put charged chain ends next to a modified residue such as MSE, ions from a PDB file counted as neutral when counter-ions were added, and a solute larger than its box was accepted. Build such systems again.
>
> **Upgrade to v0.3.7 if you used v0.3.6 or earlier.** **Solvate** with a molecule other than water gave clearly less than the requested density in earlier versions, without a warning (58 % for methanol in a 30 Å box). Rebuild such boxes, unless they went through NPT until the density was steady.

| | |
| :--- | :--- |
| Repository | [`moleditpy_md_system_builder`](https://github.com/HiroYokoyama/moleditpy_md_system_builder) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `MD ▸ MD System Builder...` (dock panel with five tabs) |
| Extra dependencies | none |

See [Official Plugins](./Official-Plugins) for the full catalogue.

**Tutorial with screenshots**: acetate in water, from drawing to a GROMACS run and the analysis of its trajectory — on the [web page](https://hiroyokoyama.github.io/moleditpy_md_system_builder/docs/tutorial_acetate_in_water.html) or [on GitHub](https://github.com/HiroYokoyama/moleditpy_md_system_builder/blob/main/docs/tutorial_acetate_in_water.md).

![The tutorial's GROMACS run: acetate in water, 1 ns with a frame every 50 ps, played in the Large System Viewer](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_system_builder/main/docs/images/water_trajectory.gif)

![Solvated acetate with counter-ions](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_system_builder/main/docs/images/solvate.png)

-----

## 1. MD calculation prep in MoleditPy

```
  draw or open the solute (or a PDB file)
           |
  1  MD System Builder           protein prep, cell, packing, water and ions
           |
  2  Force Field Builder         parameters and charges  ->  system.mdff.json
           |
  3  GROMACS Input Generator     conf.gro, topol.top, .itp, .mdp, run.sh
     LAMMPS Input Generator      data file, in script
     OpenMM Script Generator     run_<name>.py, PDB, ForceField XML

  Large System Viewer            draws every step of it (required)
  Trajectory Analysis            RDF, MSD, RMSD, Rg ... after the run
```

| Plugin | Role |
| :--- | :--- |
| **MD System Builder** | protein preparation, periodic cell, packing, solvation with ions |
| [Large System Viewer](./Plugin-Large-System-Viewer) | displays the built system (required: a solvated box reaches tens of thousands of atoms) |
| [Force Field Builder](./Plugin-Force-Field-Builder) | parameters and charges, `*.mdff.json` |
| [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator), [LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator), [OpenMM Script Generator](./Plugin-OpenMM-Script-Generator) | one per MD engine |
| [Trajectory Analysis](./Plugin-Trajectory-Analysis) | analysis after the run |

The cell travels between the plugins as the `moleditpy_cell` molecule property and the force field as the `moleditpy-mdff` JSON, so each step also works on its own.

-----

## 2. Protein tab

Prepares a protein opened from a PDB file for MD with Amber ff14SB, which Force Field Builder then applies (0.2.0):

- **Hydrogens for pH 7**: every hydrogen is rebuilt from the residue templates, so a file with all, some or no hydrogens gives the same result. Lys, Arg, Asp, Glu and the chain ends are charged. Histidines take the state chosen under **Histidine** (HIE, HID or HIP) unless the file names them HID / HIE / HIP or has their ring hydrogens; residues named ASH, GLH, LYN or CYM keep that state.
- **Chain ends and breaks**: residues closer than 2.0 Å (C to N) form one chain; a gap starts a new chain with charged ends. A missing terminal OXT is added. A modified residue in a chain stops the preparation with its name; MSE can be converted to MET (0.3.8).
- **Disulfides**: cysteines whose sulfurs are closer than 2.5 Å are joined (CYX).
- **Missing heavy atoms** are added from the template, fitted on the atoms that are there.
- **Alternate locations**: only the first copy of a duplicated atom is kept.
- **Water and other groups**: crystal waters are removed by default; ions, ligands and additives are kept unless **Remove other groups** is checked.

A report lists residues, chains, added hydrogens and atoms, histidine states, disulfides, breaks, removed groups and the net charge. Checked on crambin and protein G with their hydrogens removed: the rebuilt hydrogens lie within 0.03 Å (median) of the deposited ones, tleap reads the result without warnings, and a solvated lysozyme (27,936 atoms) prepared this way ran through minimisation, NVT, NPT and MD in GROMACS.

-----

## 3. Box, Pack, Solvate and Cell tools

- **Box**: set the cell from lengths and angles, three vectors, the atoms' bounding box plus padding (optionally cubic), or the [CIF Viewer](./Plugin-CIF-Viewer) structure; or clear it. Atoms can be moved to the centre.
- **Pack**: Packmol-like random packing in numpy. Components from the current molecule, SMILES (3D-embedded with RDKit) or MOL/SDF/XYZ/PDB files; counts, or counts from a target density with mole ratios; a minimum distance checked across periodic boundaries; random orientations with a reproducible seed; an optional fixed solute; per-component regions (inside or outside a sphere or slab); a retry limit that reports what was placed.
- **Solvate**: a box around the solute, explicit lengths or the existing cell. Water from a pre-equilibrated TIP3P box tiled into the cell (triclinic included; 0.97-1.00 g/cm³), or any SMILES molecule at a given density. Solvent within 2.4 Å of the solute is removed. Na⁺/Cl⁻ or K⁺/Cl⁻ neutralise the solute and reach a salt concentration, placed at least 5 Å from the solute and from each other. The status line gives the count and density requested and reached, and a warning appears below 95 % (0.3.7); bulky molecules may need NPT to reach their density. Solvent atoms can be 1.6 Å apart, so minimise before MD. Ions read without a charge count with their usual one, and a solute that does not fit into the box is refused (0.3.8).
- **Cell tools**: centre, wrap (by atom or molecule), unwrap broken molecules, supercells, scaling the cell (cell only, every atom, or rigid molecules), and conversion to an equivalent orthorhombic cell. The cell is drawn as a box in the 3D view.

![Packing methanol and water](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_system_builder/main/docs/images/pack.png)

-----

## 4. Output

The result replaces the current molecule as **one undo step**, with PDB residue information so identical molecules can be counted downstream. With **Write a file and open it**, or always above a size limit (default 50,000 atoms), the system is written as PDB (with `CRYST1`), GRO or extended XYZ and opened through File ▸ Open, where Large System Viewer takes it. Long jobs run in the background with a progress bar and **Cancel**.

The cell is kept in the `moleditpy_cell` property (`{"lattice": [[...],[...],[...]], "origin": [...], "pbc": [...]}`, Å). MoleditPy drops molecule properties on undo and project save, so the plugin tags each undo state with its cell and saves the cell in the project. A `moleditpy_cell` record is used only when it is valid: a finite, non-degenerate 3×3 lattice, `pbc` (if given) as exactly three true/false flags, a missing one meaning fully periodic, and `origin` (if given) as three finite numbers. A malformed record is ignored rather than guessed at (a bad `pbc` used to be read as fully periodic).

-----

## 5. Typical workflow

1. Draw or open the solute and convert it to 3D with explicit hydrogens; for a protein, open the PDB file and press **Prepare Protein**.
2. **Solvate** (or **Pack** a mixture); check the box in Large System Viewer.
3. Assign the force field in [Force Field Builder](./Plugin-Force-Field-Builder) and save `system.mdff.json`.
4. Write the input with the GROMACS, LAMMPS or OpenMM generator, run it, and analyse the trajectory with [Trajectory Analysis](./Plugin-Trajectory-Analysis).

-----

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Force Field Builder](./Plugin-Force-Field-Builder), [Large System Viewer](./Plugin-Large-System-Viewer), [Trajectory Analysis](./Plugin-Trajectory-Analysis)
- [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator), [LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator), [OpenMM Script Generator](./Plugin-OpenMM-Script-Generator)

-----

*This page documents **MD System Builder v0.3.8**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
