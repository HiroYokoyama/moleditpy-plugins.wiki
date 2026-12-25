# Plugin: Large System Viewer

**Large System Viewer** handles large systems inside MoleditPy's own 3D view: proteins drawn as ribbons, solvated MD boxes of hundreds of thousands of atoms, and multi-frame PDB / GRO / XYZ / SDF trajectories with playback.

> [!WARNING]
> **Upgrade to v1.2.1 if you used v1.2.0 or earlier.** Earlier versions read some files wrongly without a message: in PDB trajectories with `CRYST1` before `MODEL` (GROMACS `trjconv`) each frame had the box of the next one, every alternate location was loaded as an extra atom, and Si, Fe, Cu, Pt, Al, Au and Ag in GRO files became S, F, C, P or no element. Load such files again. A project saved from a PDB file with alternate locations does not reconnect to its trajectory, because the number of atoms changed.

| | |
| :--- | :--- |
| Repository | [`moleditpy_large_system_viewer`](https://github.com/HiroYokoyama/moleditpy_large_system_viewer) |
| Author | HiroYokoyama, co-authored with 13ray0914 (Rei Hamaguchi) |
| Supported OS | Windows, macOS, Linux, WSL (MoleditPy installed with pip; not the packaged exe/app builds) |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | **Large System (Fast)** 3D style + toolbar + `Settings ▸ Large System Viewer Settings...`; `View ▸ Along Axis ▸ From +X / +Y / +Z`, `View ▸ Toggle Orthographic Projection`; opener for `.pdb`, `.ent`, `.gro`, `.xyz`, `.sdf` |
| Extra dependencies | none |

See [Official Plugins](./Official-Plugins) for the full catalogue. It is required by [MD System Builder](./Plugin-MD-System-Builder), whose solvated boxes are too large for MoleditPy's standard styles.

![A solvated protein trajectory in the Fast style with its periodic box](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_large_system_viewer/main/docs/images/solvated_protein.png)

-----

## 1. Key features

- **Large System (Fast) style**: atoms and bonds are drawn by VTK's impostor mapper on the GPU, so 100,000 atoms open in under a second and rotate smoothly. It can be chosen from the 3D Style menu for any structure.
- **Ask before switching**: when a structure above the threshold (2,000 atoms by default) arrives under another style, the plugin asks whether to switch; "Do not ask again" remembers the answer.
- **Representations**: Ball and Stick, Spacefill, Licorice, Surface, Ribbon, Ribbon + Ligands. Ribbons are coloured by secondary structure, rainbow from N to C terminus, by chain, or one colour, with ribbon and atom opacity. **Surface** (from 1.1.0) is a sampled van der Waals envelope, recomputed for each frame and on a coarser grid for large boxes.
- **Named selections** (from 1.1.0): on the **Selections** tab, type an expression such as `resname POPC`, `water`, `chain A and resid 12-20` or `element N`, optionally followed by `as <name>`. Each group can be shown or hidden and given its own representation, opacity and colour, so the solvent can be made translucent or a Surface, or a ligand drawn as coloured spacefill over a ribbon. When groups overlap, the most recently customised one wins. In Ribbon mode a new group without protein atoms (water, ligands, ions) starts in the ligand style so it is visible at once. Projects remember the groups.
- **Camera views** (from 1.1.0): **View ▸ Along Axis ▸ From +X / +Y / +Z** looks at the current centre from a positive axis, keeping the zoom. **View ▸ Toggle Orthographic Projection** switches MoleditPy's own Projection Mode setting (Settings ▸ 3D), so the choice survives redraws, stays in step with the settings dialog and is saved.
- **Trajectories**: multi-model PDB, GRO, multi-frame XYZ and multi-record SDF play with first / previous / play / next / last, a slider, frame rate, step and loop (with dark-mode-adapted playback icons from 1.0.2–1.0.3). PDB, GRO and XYZ frames are read lazily from a memory-mapped file, so long trajectories are never loaded whole; SDF records are read into memory when the file opens. Of the alternate locations in a PDB file the most occupied one is loaded, formal charges and insertion codes are read, and a blank coordinate field is an error (1.2.1).
- **Frame titles**: each frame's title, the XYZ comment line or the SDF molecule name, is shown beside the frame counter in the toolbar (shortened, with the full text in its tooltip), below the frame number in the Frames group (selectable) and in the status bar.
- **Save GIF**: the toolbar and the Frames group write the frames as an animated GIF, with the frames per second, a frame step, a transparent background and High Quality (an adaptive palette per frame), the same options as ORCA Result Analyzer's GIF export.
- **Linked to MoleditPy**: the paused frame is written into the current molecule, so measurement, 3D image export and other plugins work on it. Files above the view-only limit (50,000 atoms by default) are shown by the plugin alone.
- **Periodic box**: GRO box lines (triclinic included), PDB `CRYST1` and extended-XYZ `Lattice=` cells are drawn and can be switched off. So is the `moleditpy_cell` property other plugins record on a molecule (the MD System Builder, the Cell Editor, the result analyzers), drawn at the record's own origin, so a padded solvation box that does not start at zero sits where it belongs. A record is used only when it is valid: a finite, non-degenerate 3×3 lattice with at least one periodic direction, and `pbc` / `origin`, when given, as three true/false flags / three finite numbers; anything else is ignored.
- **MoleditPy appearance**: radii, bond colour, CPK colours, lighting and background follow MoleditPy's 3D settings, or the plugin's own values.
- **Molecules kept whole**: MD programs write atoms wrapped into the box, which splits molecules. Atoms are shifted by whole box vectors so every bond is drawn inside one molecule, never across the cell (Box tab, on by default).
- **Trajectory API for other plugins**: plugins register readers for more trajectory formats, open a structure with a trajectory, ask what is shown and subscribe to frame changes, without importing this plugin. [MD Trajectory Viewer](./Plugin-MD-Trajectory-Viewer) uses it for XTC, TRR and DCD. The API is stable from v1.0.0: patch releases only fix, minor releases only add, and removing or changing anything needs a new major version. Specification: [`docs/TRAJECTORY_API.md`](https://github.com/HiroYokoyama/moleditpy_large_system_viewer/blob/main/docs/TRAJECTORY_API.md).
- **Works with [CIF Viewer](./Plugin-CIF-Viewer)**: large CIF supercells are offered the Fast style and keep the CIF Viewer's cell overlays.

![Acetate in water (3,302 atoms), 1 ns of the MD System Builder tutorial run, a frame every 50 ps, saved with Save GIF](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_large_system_viewer/main/docs/images/water_trajectory.gif)

![Ribbon + Ligands, rainbow coloured, water hidden](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_large_system_viewer/main/docs/images/protein_ribbon.png)

-----

## 2. Settings

The settings are on tabs, in a separate window or the right-hand panel, saved in `settings.json` beside the plugin; each tab has its own Reset button. A field reacts to the mouse wheel only after you click it.

| Tab | Settings |
| :--- | :--- |
| Structure | representation, frames per second, step, loop, play back and forth, dynamic bonds (1.2.0; off by default): the bonds are found again in every frame, so a reaction shows bonds forming and breaking |
| Selections | named groups: expression, show/hide, representation, opacity, colour |
| Appearance | MoleditPy appearance on/off, atom and bond sizes, bond colours, specular, hydrogens, water, atom opacity, ligand style for Ribbon + Ligands |
| Ribbon | colouring, helix / sheet / coil and single colours, widths, smoothness, opacity |
| Box | show box, colour, line width, keep molecules whole across the box |
| Behaviour | large-structure action (ask / always switch / keep), threshold, restoring the previous style for small structures, view-only limit, where the settings open, toolbar on/off and position |

Projects (`.pmeprj`) remember the trajectory file, frame, representation and named selections, and reattach the trajectory on load. Files no longer at their saved paths are looked for in the project's own folder, so a moved project folder keeps its trajectory; a project saved in view-only mode opens its files again.

-----

## 3. Typical workflow

1. Open a `.pdb`, `.ent`, `.gro`, `.xyz` or `.sdf` file (File ▸ Open, File ▸ Import, the command line or drag and drop). Small single-frame files open as before.
2. For a large structure, answer **Yes** to use the Fast style; the toolbar appears and the settings open beside the 3D view.
3. Choose a representation and play the frames from the toolbar.
4. Optionally add named selections on the **Selections** tab, for example `water as Solvent` with 15% opacity, to see a protein inside its solvent box.
5. To leave the Fast style, choose another style from MoleditPy's **3D Style** menu.

-----

## Usage notes

- STL/OBJ export needs real meshes, which the Fast style does not create for atoms and bonds; switch to a standard style to export. With the Ribbon representation the ribbon exports, together with any Surface groups, unless a named selection is drawn as atoms; hide those groups first. 3D image export works.
- A Surface is recomputed for every frame, so playback with large surfaces is slower.
- Atom labels, aromatic rings and stereo labels are not drawn in the Fast style. Double and triple bonds known from an SDF file or the MoleditPy molecule are drawn as parallel cylinders; aromatic bonds, and all bonds found by distance, are drawn as single bonds.
- Bonds come from the first frame (distance test plus PDB `CONECT`), so the structure file should have whole molecules. Molecules split by the periodic box in later frames are made whole again.
- Secondary structure comes from PDB `HELIX`/`SHEET` records; MD output without them is drawn as coil. Binary trajectories (XTC, TRR, DCD) are read with [MD Trajectory Viewer](./Plugin-MD-Trajectory-Viewer).
- Editing coordinates in 3D detaches the structure from its trajectory, under any 3D style: the edit is kept and playback stops. Reopen the file to play it again.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [MD Trajectory Viewer](./Plugin-MD-Trajectory-Viewer), [MD System Builder](./Plugin-MD-System-Builder), [Trajectory Analysis](./Plugin-Trajectory-Analysis), [CIF Viewer](./Plugin-CIF-Viewer)

-----

*This page documents **Large System Viewer v1.2.2**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
