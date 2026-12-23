# Plugin: GROMACS Input Generator

**GROMACS Input Generator** writes a ready-to-run GROMACS input set from the molecule or MD system open in MoleditPy: coordinates with the periodic box, the topology from a `moleditpy-mdff` force-field file, `.mdp` files for minimisation, equilibration and production, an index file and run scripts. Every file is previewed live while you change the options.

> [!WARNING]
> **Upgrade to v0.2.4 if you used v0.2.3 or earlier.** In earlier versions a force-field file that could not be read or did not fit the molecule was only mentioned, and the input was written with the built-in water or with parameters on the wrong atoms. "Restrain solute heavy atoms" also held organic solvent molecules, and isotopes such as deuterium got the natural mass. Write such inputs again and repeat the runs.
>
> **Upgrade to v0.2.3 if you used v0.2.2 or earlier.** Atoms moved in the 3D view while the dialog was open could be saved with the coordinates of the last preview. Write such files again. A crystal of which only the asymmetric unit could be read, vacancies, partial occupancies and deuterium are now reported too.

| | |
| :--- | :--- |
| Repository | [`moleditpy_gromacs_input_generator`](https://github.com/HiroYokoyama/moleditpy_gromacs_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ GROMACS Input (.gro/.top/.mdp)...` |
| Extra dependencies | none (GROMACS is needed only to run the files) |

See [Official Plugins](./Official-Plugins) for the full catalogue, and [MD System Builder](./Plugin-MD-System-Builder) for the whole MD workflow.

![Topology preview](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gromacs_input_generator/main/docs/images/dialog_system_topology.png)

-----

## 1. Files written

- `conf.gro` with the box: the molecule's `moleditpy_cell` (triclinic cells included), the CIF Viewer cell, a padded bounding box, or explicit lengths and angles. The default padding is 1.2 nm on each side (0.2.5; 1.0 nm before).
- `topol.top` and one `.itp` per molecule type.
- `em.mdp`, `nvt.mdp`, `npt.mdp`, `md.mdp`.
- `index.ndx` with System, Protein, Water, Ion, Water_and_ions, non-Water_and_ions, Other and non-Water groups.
- `run.sh` and `run.bat`, which chain `gmx grompp` and `gmx mdrun` through the stages.

**Save files...** writes them to a folder.

-----

## 2. Topology

Molecules are found from the bonds (or from distances when there are none). Identical molecules share one `[ moleculetype ]`, and consecutive copies are counted on one `[ molecules ]` line. GROMACS needs the atoms of each molecule to be contiguous, so scattered atoms are reordered; the dialog says so, and `conf.gro` and `index.ndx` follow the new order.

Parameters come from, in this order:

1. **A `moleditpy-mdff` file** (`*.mdff.json`) written by [Force Field Builder](./Plugin-Force-Field-Builder). The elements are checked against the molecule. Harmonic bonds and angles, periodic proper (funct 9) and improper (funct 4) torsions, 1-4 pairs with the file's fudge factors, constraints and SETTLE water are written. Combination rules 1, 2 and 3 are supported. Atom names come from the file, so a protein keeps its PDB names. A file that cannot be read or does not fit the molecule stops **Save files...** (0.2.4).
2. **Built-in tables** for what the file does not cover: TIP3P or SPC/E water (rigid, SETTLE; `-DFLEXIBLE` switches to harmonic bonds) and monatomic ions (Joung-Cheatham Li, Na, K, Rb, Cs, F, Cl, Br, I; Li-Merz 12-6 Mg, Ca, Sr, Ba, Zn), matched to the chosen water model.
3. **A skeleton** for anything else: an `.itp` with the atoms and connectivity and `TODO` markers. `grompp` stops on it on purpose until the molecule is parameterised.

With position restraints on, a restraint file is written for each restrained molecule type and switched on with `-DPOSRES` in the equilibration stages. Molecule types with more than 10 copies count as solvent and are not restrained; "Restrained types" names others (0.2.4).

-----

## 3. Box

Any right-handed cell is rotated into the GROMACS setting (a along x, b in the xy plane) together with the coordinates and reduced to the GROMACS limits. A cut-off longer than half the smallest box width is reported before `grompp` sees it.

MoleditPy drops the `moleditpy_cell` property on undo and on project save. The plugin keeps the last cell it saw, stores it in the project and puts it back after loading when the atom count matches. A `moleditpy_cell` record is used only when it is valid: a finite, non-degenerate 3×3 lattice, `pbc` (if given) as exactly three true/false flags, a missing one meaning fully periodic, and `origin` (if given) as three finite numbers. A malformed record is ignored rather than guessed at (a bad `pbc` used to be read as fully periodic).

![Box and coordinates](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gromacs_input_generator/main/docs/images/dialog_box_gro.png)

-----

## 4. MD stages

Energy minimisation (steep, cg or l-bfgs), NVT (velocities generated), NPT and production (continuing from the previous checkpoint). Editable: temperature, pressure, time step, constraints, thermostat (V-rescale, Nose-Hoover, Berendsen or the sd integrator), barostat (C-rescale, Parrinello-Rahman, Berendsen; NPT equilibration always uses C-rescale), coupling type, PME or reaction field, cut-offs, output frequencies, separate thermostat groups and position restraints. Extra `.mdp` lines can be appended per stage. Presets are kept in `settings.json` beside the plugin.

If `gmx` (or `gmx_mpi`) is on `PATH`, **Check with gmx grompp** runs `grompp` on the first stage in a temporary folder and shows its output.

-----

## 5. Typical workflow

1. Build the system with [MD System Builder](./Plugin-MD-System-Builder) (solvate, ions).
2. Assign parameters with [Force Field Builder](./Plugin-Force-Field-Builder) and save `system.mdff.json`.
3. Open `File ▸ Export ▸ GROMACS Input...`, load the `.mdff.json`, set the stages and check the previews.
4. **Save files...**, then run `run.sh` (or `run.bat`) where GROMACS is installed, for example through [Job Manager](./Plugin-Job-Manager).
5. Convert the trajectory (`gmx trjconv -o traj.gro`) and open it in [Large System Viewer](./Plugin-Large-System-Viewer) and [Trajectory Analysis](./Plugin-Trajectory-Analysis).

-----

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [MD System Builder](./Plugin-MD-System-Builder), [Force Field Builder](./Plugin-Force-Field-Builder)
- [LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator), [OpenMM Script Generator](./Plugin-OpenMM-Script-Generator)

-----

*This page documents **GROMACS Input Generator v0.2.5**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
