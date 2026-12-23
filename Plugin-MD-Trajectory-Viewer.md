# Plugin: MD Trajectory Viewer

**MD Trajectory Viewer** plays molecular dynamics trajectories in MoleditPy: GROMACS **XTC** and **TRR**, and CHARMM / NAMD / OpenMM **DCD**, shown with their **GRO** or **PDB** structure file in the [Large System Viewer](./Plugin-Large-System-Viewer). The readers are pure Python and numpy; neither GROMACS nor MDAnalysis is needed.

> [!WARNING]
> **Upgrade to v0.1.6 if you used v0.1.5 or earlier.** A trajectory could be shown with the elements and bonds of another system: the open structure was used whenever its number of atoms matched, even from another folder. Open such trajectories again.

| | |
| :--- | :--- |
| Repository | [`moleditpy_md_trajectory_viewer`](https://github.com/HiroYokoyama/moleditpy_md_trajectory_viewer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL (MoleditPy installed with pip, as the Large System Viewer requires) |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `MD ▸ Open Trajectory...`; opener for `.xtc`, `.trr`, `.dcd` (`File ▸ Import`, drag and drop, command line) |
| Extra dependencies | none; needs [Large System Viewer](./Plugin-Large-System-Viewer) **0.6.0 or later** |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![The 1 ns acetate-in-water run of the MD System Builder tutorial (3,302 atoms, md.gro + md.xtc) at 500 ps](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_trajectory_viewer/main/docs/images/tutorial_xtc.png)

-----

## 1. Key features

- **Open a trajectory directly**: `File ▸ Import ▸ Import .dcd/.trr/.xtc (MD Trajectory Viewer)...`, drag and drop, or `moleditpy md.xtc`. The structure file with the same atom count is found beside it automatically.
- **`MD ▸ Open Trajectory...`**: choose the structure and the trajectory yourself; the dialog shows both atom counts and enables **Open** only when they agree.
- **Everything the Large System Viewer offers**: the Fast style for hundreds of thousands of atoms, playback, Save GIF, ribbons, the periodic box with molecules kept whole across it, and each frame's time and step in the toolbar (`t= 500.000 ps step 250000`).
- **Linked to MoleditPy**: the paused frame is the current molecule (up to the Large System Viewer's view-only limit), so measurement, export and other plugins work on it.
- **Projects remember the trajectory**: a saved `.pmeprj` reopens the structure, the trajectory and the frame.
- **Runs still being written**: an incomplete last frame is left out, so a trajectory can be opened while the simulation runs.
- **Large files**: files are memory-mapped and indexed by their frame headers; each frame is decoded only when shown.

![The Open Trajectory dialog](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_trajectory_viewer/main/docs/images/open_dialog.png)

-----

## 2. Supported files

| Format | Written by | Coordinates | Box | Time and step |
| :--- | :--- | :--- | :--- | :--- |
| `.xtc` | GROMACS, MDAnalysis, mdtraj | compressed, any precision | per frame, triclinic | per frame |
| `.trr` | GROMACS | single or double precision; frames with only velocities or forces are skipped | per frame, triclinic | per frame |
| `.dcd` | CHARMM, NAMD, OpenMM, X-PLOR, MDAnalysis | single precision; either byte order, fixed atoms, 4D files | per frame when written | from the header (ISTART, NSAVC, DELTA) |

The structure file (`.gro`, or the first model of a `.pdb` / `.ent`) supplies elements, names, residues and bonds; only the coordinates come from the trajectory. It is chosen in this order, taking the first with the right atom count: the structure already open in the Large System Viewer, a file with the trajectory's name (`run.xtc` → `run.gro`), the usual GROMACS names (`md`, `confout`, `prod`, `npt`, `nvt`, `em`, `conf`, ...), then any other structure file in the folder. When the open structure is from another folder and the trajectory has a structure file of its own name, that file is used (0.1.6).

-----

## 3. Typical workflow

1. Run GROMACS and keep `md.gro` and `md.xtc` together (the [MD System Builder](./Plugin-MD-System-Builder) and [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator) produce such runs).
2. Drag `md.xtc` onto MoleditPy. For a large system, answer **Yes** to use the Fast style.
3. Play the frames from the Large System Viewer toolbar, or pause on a frame to measure or export it.
4. Save the project; reopening it restores the trajectory and the frame.

-----

## 4. For plugin developers

The readers are registered in the Large System Viewer's Trajectory API, which needs no imports:

- `mw.moleditpy_trajectory_readers[".xtc"](path, n_atoms)` returns a frame source: `n_frames`, `read_frame(i)` (positions in Å and the box), `time(i)`, `close()`.
- `mw.moleditpy_trajectory` is the viewer's hub: `open(structure, trajectory, frame)`, `current()` for the files and frame shown, and `subscribe(callback)` for changes. The shown frame is also stamped on the molecule as the `moleditpy_trajectory` property.
- Another plugin can add a format (AMBER NetCDF, LAMMPS dump, ...) by putting its own reader into the same table.

The full specification is [`docs/TRAJECTORY_API.md`](https://github.com/HiroYokoyama/moleditpy_large_system_viewer/blob/main/docs/TRAJECTORY_API.md); the plugin's README has worked examples.

-----

## Usage notes

- The Large System Viewer 0.6.0 or later must be installed; without it the plugin says so instead of opening the file.
- The structure must have exactly the trajectory's atoms. For a trajectory of a subset (`compressed-x-grps`), write a structure of that subset with `gmx trjconv -n index.ndx`.
- XTC files in the large-system layout of GROMACS 2023 and later (magic number 2023) are reported as unsupported.
- Velocities and forces in TRR files are not shown. AMBER NetCDF, LAMMPS dump and TNG files are not read.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Large System Viewer](./Plugin-Large-System-Viewer), [Trajectory Analysis](./Plugin-Trajectory-Analysis), [MD System Builder](./Plugin-MD-System-Builder)

-----

*This page documents **MD Trajectory Viewer v0.1.6**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
