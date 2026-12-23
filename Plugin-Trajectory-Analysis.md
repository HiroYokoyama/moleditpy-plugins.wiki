# Plugin: Trajectory Analysis

**Trajectory Analysis** analyses molecular dynamics trajectories and conformer ensembles: radial distribution functions, mean square displacement and diffusion, RMSD and RMSF, radius of gyration, density profiles and per-frame energies. Results are plotted with matplotlib when it is installed (otherwise with a built-in plot) and can be exported as CSV and PNG.

> [!WARNING]
> **Upgrade to v0.1.8 if you used v0.1.7 or earlier.** Earlier versions could give wrong RMSD, RMSF and radius of gyration for NPT runs in which a molecule crosses the cell boundary, and wrong RMSD when the stride skipped the reference frame. Mass-weighted values from GRO files with two-letter elements (Cl, Na, ...) used the wrong masses. Redo such analyses.
>
> **Upgrade to v0.1.7 if you used v0.1.6 or earlier.** Diffusion coefficients of earlier versions could be wrong without a warning: 1000 times too small for CP2K files without a typed time per frame (fs read as ps), and too small, down to about zero for a single solute, because the default drift removal subtracted the motion of the selection itself. Analyse such trajectories again.

| | |
| :--- | :--- |
| Repository | [`moleditpy_trajectory_analysis`](https://github.com/HiroYokoyama/moleditpy_trajectory_analysis) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Analysis ▸ Trajectory Analysis...` |
| Extra dependencies | none; optional `matplotlib` |

See [Official Plugins](./Official-Plugins) for the full catalogue, and [MD System Builder](./Plugin-MD-System-Builder) for the whole MD workflow.

![RDF of the water example](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_trajectory_analysis/main/docs/images/rdf.png)

-----

## 1. Analyses

- **Radial distribution function g(r)** between two selections, with the minimum-image convention when a periodic cell is known, and the running coordination number n(r).
- **Mean square displacement** (FFT algorithm, all time origins) and the **diffusion coefficient** from a linear fit over a chosen lag window, in 3D or for chosen axes.
- **RMSD** against any reference frame and **RMSF** per atom, with optional Kabsch alignment on a separate fit selection.
- **Radius of gyration**, mass-weighted or geometric.
- **Density profiles** (mass or number density) along a cell axis.
- **Per-frame energies** found in the file: extended-XYZ `energy=`, ORCA `E -76.3`, xtb/CREST comment lines, PDB REMARKs, SDF energy properties.

![MSD and diffusion coefficient](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_trajectory_analysis/main/docs/images/msd.png)

-----

## 2. Files and selections

| Format | Frames | Cell | Extra |
| :--- | :--- | :--- | :--- |
| PDB / ENT | `MODEL` records (or `END`-separated blocks) | `CRYST1` | residues, REMARK energies |
| GRO | concatenated frames | box line, triclinic included | residues, `t=` times |
| XYZ | concatenated frames | extended-XYZ `Lattice="..."` | comment-line energies |
| SDF | records of the same molecule | none | energy properties |

PDB, GRO and XYZ files are memory-mapped and indexed by frame, so files larger than memory work. *Current molecule* analyses the conformers of the molecule in the editor, one frame each.

Selections: `all`, `none`; elements (`O`, `element O H`); `resname SOL WAT`; `name OW`; `resid 1-10 15`; `index 0-99` (0-based); the groups `water`, `protein`, `heavy`, `hydrogen`; combined with `and`, `or`, `not` and parentheses, for example `resname SOL and not hydrogen`.

-----

## 3. Notes on the methods

- **RDF**: normalised by the pair density of each frame, so g(r) tends to 1 for an uncorrelated system. With a cell, r max must stay below half the smallest cell width. Without a cell the bounding box of each frame is the volume, so g(r) is only qualitative.
- **MSD**: coordinates are unwrapped frame by frame through the cell, so atoms must move less than half a cell width between analysed frames (keep the stride small). D = slope / (2 d), reported in Å²/ps and 10⁻⁵ cm²/s; the centre-of-mass drift of the whole system is removed by default, unless one selected molecule holds more than 10 % of the mass (0.1.7).
- **RMSD / RMSF / Rg**: *Follow atoms through the cell* unwraps the trajectory from the first analysed frame, which assumes the molecules are whole there. RMSF is computed around the mean aligned position. Each of the three pages keeps its own settings (0.1.8).
- **Density**: along the normal of the chosen cell axis, in g/cm³ or atoms/Å³; without a cell, a linear density per Å.
- **Energies** are reported in the units the file uses.

-----

## 4. Typical workflow

1. Open `Analysis ▸ Trajectory Analysis...`.
2. **Trajectory**: choose a file and press *Load*, or pick *Current molecule*.
3. **Frames and time**: first and last frame, stride, and the time between frames in ps (0 uses the times in the file, such as GROMACS `t=` titles). CP2K times are read as fs, and a unit written after a time is used (0.1.7).
4. **Periodic cell**: from the file, from the molecule's `moleditpy_cell`, a custom cell, or none.
5. **Analysis**: choose one, fill in its selections and press *Run* (Ctrl+Enter); long runs show progress and can be cancelled. Export the result as CSV or PNG.

For a GROMACS run, convert the binary trajectory first, for example `gmx trjconv -f md.xtc -s md.tpr -o traj.gro`.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [MD System Builder](./Plugin-MD-System-Builder), [Large System Viewer](./Plugin-Large-System-Viewer)

-----

*This page documents **Trajectory Analysis v0.1.8**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
