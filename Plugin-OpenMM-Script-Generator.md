# Plugin: OpenMM Script Generator

**OpenMM Script Generator** writes a self-contained OpenMM run script, a PDB with the periodic box, and an OpenMM ForceField XML for your own molecules, with a live preview of every file before you save. OpenMM is never a dependency of the plugin; it is needed only to run the script.

> [!WARNING]
> **Upgrade to v0.2.5 if you used v0.2.4 or earlier.** Earlier versions could write wrong systems without a message: molecules cut at the box faces were written cut, although OpenMM does not join them again, and a moleditpy-mdff file made for an isomer was accepted, so bonds and charges came from the wrong molecule. Write such files again and repeat the runs.
>
> **Upgrade to v0.2.3 if you used v0.2.2 or earlier.** Atoms moved in the 3D view while the dialog was open could be saved with the coordinates of the last preview. Write such files again. A crystal of which only the asymmetric unit could be read, vacancies, partial occupancies and deuterium are now reported too.

| | |
| :--- | :--- |
| Repository | [`moleditpy_openmm_script_generator`](https://github.com/HiroYokoyama/moleditpy_openmm_script_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ OpenMM Script...` |
| Extra dependencies | none; optional `openmm` and `openmmforcefields` for the check and for OpenFF/GAFF small molecules |

See [Official Plugins](./Official-Plugins) for the full catalogue, and [MD System Builder](./Plugin-MD-System-Builder) for the whole MD workflow.

![Dialog with the summary preview](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_openmm_script_generator/main/docs/images/dialog_summary.png)

-----

## 1. Files written

- `run_<name>.py`: one Python script with every setting in a `CONFIG` block at the top. It needs only OpenMM (plus openmmforcefields when you ask for it).
- `<name>.pdb`: the system with residue and atom names, a `CRYST1` record for periodic boxes, `TER` records and `CONECT` for non-standard residues. Each part of a protein with a missing loop ends with its own `TER` (0.2.4), so OpenMM no longer bonds across the gap; earlier versions refused such proteins.
- `<name>_mdff.xml`: an OpenMM ForceField XML converted from a moleditpy-mdff file, when one is given.
- `<name>_<RES>.sdf`: one SDF per small-molecule residue when openmmforcefields parameterises them.

```bash
python run_system.py                  # minimise and run
python run_system.py --check          # only build the system and report
python run_system.py --platform CPU --steps 1000 --no-minimize
```

Before it creates the system, the script names any residue no force field covers and says what to add.

-----

## 2. Force fields

- Built-in **Amber14** (ff14SB, nucleic acids, lipids, GLYCAM) or **CHARMM36** for proteins, with the matching water and ion files (TIP3P, TIP3P-FB, SPC/E, TIP4P-Ew, TIP4P-FB, OPC, OPC3, TIP4P/2005, TIP5P).
- Small molecules from a **moleditpy-mdff** file ([Force Field Builder](./Plugin-Force-Field-Builder)), converted to ForceField XML.
- Or from **openmmforcefields** (OpenFF/SMIRNOFF or GAFF).

**mdff conversion.** Every molecule type becomes one residue template, pinned by name in `createSystem(residueTemplates=...)`, and every atom gets its own atom type, so charges and Lennard-Jones parameters are the mdff values exactly. OpenMM matches templates on the bond graph alone, so symmetry-equivalent atoms can be matched in any order: terms that are the same under every symmetry go into the XML, and the others (asymmetric charges, angles, torsions, several impropers on one centre, duplicate bonds, constraints) are added by the script after `createSystem`, by atom name. The 1-4 scaling of the file must agree with the built-in force field (Amber 0.8333/0.5, CHARMM 1.0/1.0); the dialog refuses combinations OpenMM would reject. When the script also adds hydrogens or extra particles, it needs OpenMM 8.1 or newer (0.2.5).

**Proteins from Force Field Builder** (0.1.3) are not converted. Their molecule type is marked `Amber ff14SB (proteins)`, which is the force field in `amber14-all.xml`, so the protein atoms are written as ordinary PDB residues and OpenMM assigns them from its own residue templates. The other molecule types of the file are converted as above. With CHARMM36 selected, such a file is an error.

-----

## 3. Box and simulation settings

- **Box**: the molecule's `moleditpy_cell` or the CIF Viewer cell, rotated into OpenMM's reduced orientation (triclinic included); a padded box; explicit lengths; or no box. A `moleditpy_cell` record is used only when it is valid: a finite, non-degenerate 3×3 lattice, `pbc` (if given) as exactly three true/false flags, a missing one meaning fully periodic, and `origin` (if given) as three finite numbers. A malformed record is ignored rather than guessed at (a bad `pbc` used to be read as fully periodic).
- **Simulation**: PME, LJ-PME, Ewald or cut-off electrostatics, dispersion correction, constraints, rigid water, hydrogen mass repartitioning, Langevin middle or Verlet integrator, temperature, friction, time step, Monte Carlo barostat, minimisation and number of steps.
- **Output**: DCD, extended XYZ (with `Lattice=`), PDB trajectory, state-data CSV, checkpoints, and the platform (CUDA, OpenCL, CPU, Reference) with its precision.
- **Presets**: vacuum quick test, solvated NVT, solvated NPT, and NPT with HMR at 4 fs; your own presets can be saved.
- **Checks** before saving: cut-off against the box, missing water model, a force field that disagrees with the mdff 1-4 scaling, an mdff file that does not match the molecule, and residues with no parameters. CHARMM36 with LJ-PME or with a moleditpy-mdff file is refused (0.2.5).
- **Check with OpenMM**: with an interpreter that has OpenMM, the dialog runs `run_<name>.py --check` in a separate process, which builds the system and prints its forces and initial energy.

The settings and the cell are stored with the project.

![OpenMM check](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_openmm_script_generator/main/docs/images/dialog_openmm_check.png)

-----

## 4. Typical workflow

1. Build the system with [MD System Builder](./Plugin-MD-System-Builder); assign parameters with [Force Field Builder](./Plugin-Force-Field-Builder) if it has non-standard molecules.
2. Open `File ▸ Export ▸ OpenMM Script...`, choose a preset or set the *System*, *Simulation* and *Output* tabs, and load the `.mdff.json`.
3. Check the previews and, optionally, press **Check with OpenMM**.
4. **Save files...**, then run `python run_<name>.py` where OpenMM is installed (`conda install -c conda-forge openmm` or `pip install openmm`).

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [MD System Builder](./Plugin-MD-System-Builder), [Force Field Builder](./Plugin-Force-Field-Builder)
- [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator), [LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator)

-----

*This page documents **OpenMM Script Generator v0.2.5**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
