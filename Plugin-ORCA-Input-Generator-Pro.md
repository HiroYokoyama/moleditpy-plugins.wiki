# Plugin: ORCA Input Generator Pro

**ORCA Input Generator Pro** is the full-featured successor to the bundled "ORCA Input Generator" plugins — a single dialog that builds a complete ORCA `.inp` file (route line, resources, coordinates, blocks, constraints/scans, and even a second `$new_job`) with a live preview, and can round-trip an existing `.inp` back into the dialog for editing.

> [!WARNING]
> **Upgrade to v4.4.4 if you used v4.4.3 or earlier.** Check these inputs and rerun the affected jobs: relativistic (ZORA, DKH, X2C) jobs with RIJCOSX had the fitting basis `Def2/J`, which is not made for them; FOD analyses with another functional than TPSS ran at the temperature for TPSS; choosing UKS in the Search tab wrote `BrokenSym 1,1`; and typing a method name could switch off TD-DFT or ALPB. A hand-written `%tddft` or constraints block could be read back differently.
>
> **Upgrade to v4.4.3 if you used v4.4.2 or earlier.** Earlier versions could write an input that differs from what was set, without a message: a setting on the first line of a block was deleted (`%cpcm smd true` with more lines below was no longer an SMD job), a molecule changed while the dialog was open was saved with its old atoms and charge, a negative ONIOM total charge came back as 0 after reopening, and a solvent missing from the Keyword Builder's list got `CPCM(Water)` beside it. Check such inputs.

| | |
| :--- | :--- |
| Repository | [`moleditpy_orca_input_generator_pro`](https://github.com/HiroYokoyama/moleditpy_orca_input_generator_pro) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Export ▸ ORCA Input...` (registered with `add_export_action`) |
| Extra dependencies | PySide6, RDKit, NumPy |

See [Official Plugins](./Official-Plugins) for the full catalogue and [Using Plugins](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins) for how to install it.

-----

## 1. Overview

ORCA's input format packs a route line, resource declarations, molecule spec, coordinate block, and any number of `%block ... end` sections into one file — plus, for multi-step jobs, one or more `$new_job` separated sub-jobs. ORCA Input Generator Pro exposes all of that as one scrollable dialog, with the generated text always visible in a live **Input Preview** pane at the bottom, so what you're about to save is never a guess.

-----

## 2. The main dialog

Opening `Export ▸ ORCA Input...` shows a single window with these sections, top to bottom:

| Section | What it controls |
| :--- | :--- |
| **Preset Management** | `Save New...` / `Delete` buttons plus a dropdown of saved presets — stores and restores the *entire* dialog state (route line, resources, blocks, everything). |
| **Comment (#)** | A free-text comment line written above everything else in the `.inp`. |
| **Resources (`%pal`, `%maxcore`)** | Number-of-processes and per-core memory (MB) fields, each with an **Auto** button that fills in a suggested value. |
| **Simple Input Line (`!`)** | The ORCA route line — directly editable, or built interactively via the **Builder...** button (see [§3](#3-the-keyword-builder)). |
| **Molecular Specification** | Charge and multiplicity fields. |
| **Coordinate Format** | Selects how the geometry block is written (e.g. plain xyz). Choosing "XYZ File (xyzfile)" reveals a **Use Job Manager relay tag** checkbox that fills the filename with an editable tag (`[prevfile:.xyz]` by default) instead of a literal name — the [Job Manager](https://github.com/HiroYokoyama/moleditpy_job_manager) plugin resolves it to the real geometry from whichever job you pick when the input is submitted, and **Save as Default** remembers the tag text for new documents. |
| **Advanced Blocks** | Raw block editor split into **Pre-Coord** and **Post-Coord** tabs (since some blocks must appear before the coordinate block and others after). From v4.4.0, the block template library lives in the Keyword Builder's **Blocks** tab and syncs back on Apply. |
| **ONIOM (QM/QM2)** | Two-layer subtractive ONIOM, at the bottom of the settings just above Second Job. **Assign QM Region...** opens a dialog for picking the QM region (the high level). You pick the QM side, not the MM/QM2 side: every atom you do not pick is computed at QM2. Picking and the "QM" labels in the 3D view are active only while that dialog is open. In *Molecule* mode a click adds or removes the clicked atom's whole connected molecule (as in Move Group); in *Atom* mode it adds or removes one atom (as in Move Selected Atoms). Selections accumulate, and **Clear** empties them. **Box Selection: ON** lets you drag a rectangle to add every atom inside it (in *Molecule* mode, their whole molecules), as in Move Selected Atoms. The 0-based indices can also be typed. **Color by Layer** colors the 3D view (QM red, QM2 blue) and follows later picks; **Reset Colors** removes the colors. Choose the QM2 method: `QM/XTB`, `QM/HF-3C`, `QM/PM3`, ..., or `QM/QM2` with `QM2CUSTOMMETHOD` and `QM2CUSTOMBASIS`. The generator writes the `QM/...` keyword and a `%qmmm` block with `QMAtoms {0:1 3:8} end`, `Charge_Total` and `Mult_Total`, as in the ORCA 6.1 manual. With ONIOM on, the Charge/Mult above are the QM region's; the whole-system values are taken from them when ONIOM is first enabled. Use `NumFreq`. |
| **Second Job (`$new_job`)** | A full parallel mini-form — its own resources/`%maxcore`, its own Simple Input Line, its own Coordinates group, and its own optional `%` blocks — for ORCA's compound multi-job syntax. When Job 2 reads Job 1's geometry through `* xyzfile` and no filename is given, it uses the name ORCA writes that geometry to: the saved `.inp` name with `.xyz`. |
| **Input Preview** | Editable view of the complete `.inp` text. Loaded or directly edited text takes priority; **Reset/Refresh Preview** explicitly rebuilds it from controls and the displayed structure. |

**Load Input File...** sits at the top right of the dialog. The bottom bar includes **Close**, **Save ORCA Input File...**, and **Submit to Cluster...** when Job Manager is installed. Loading recovers supported Job 1 settings and displays supported coordinates; the complete input remains editable and authoritative, including commands that the form cannot represent.

-----

## 3. The Keyword Builder

Clicking **Builder...** on the Simple Input Line opens a tabbed sub-dialog that assembles the `!` route line and `%` blocks piece by piece, with an **ORCA version selector** (`ORCA 7` / `6` / `5` / `4`, default `7`) at the top and a **Keyword Preview** strip at the bottom. Version-gated keywords and block templates outside the selected version are greyed and labelled with their valid range, while existing route keywords are always preserved on version switches. From v4.4.2, global preferences (ORCA version, Auto Suffix) are saved to `settings.json` once when the main dialog closes rather than on every toggle. Closing the builder with Apply writes the route and Blocks tab texts back into the main dialog; Cancel leaves both unchanged. Anything in the existing route that the builder has no control for — a keyword such as `D3`, `UKS` or `DefGrid3`, or a `%`-block line such as `MaxIter 500` — is carried through unchanged rather than dropped.

### 3.1 Job Type

A **Job Task** dropdown, with `Single Point Energy (SP)` as the default:

| Job task | ORCA keyword |
| :--- | :--- |
| Optimization + Freq | `Opt Freq` |
| Optimization Only | `Opt` |
| Optimize H Only | `OptH` (`L-OptH` for the L-BFGS optimizer, from the search tab) |
| Frequency Only | `Freq` |
| Single Point Energy | `SP` |
| NMR | `NMR` |
| Scan (Relaxed Surface) | `Scan` |
| Transition State Opt | `OptTS` |
| Gradient | `Gradient` |
| GOAT (Global Search) | `GOAT` |
| NEB | `NEB` (Nudged Elastic Band) |
| MD | `MD` (Molecular Dynamics) |
| IRC | `IRC` (Intrinsic Reaction Coordinate) |
| EnGrad | `EnGrad` (single point + gradient) |
| NumGrad | `NumGrad` (numerical gradient) |
| ESD(ABS) | vibronic absorption |
| ESD(FLUOR) | vibronic fluorescence |

Depending on the choice, extra group boxes appear: **Optimization Options** (for the Opt family), **Freq Options** (for the Freq family), and an **NEB Variant** selector (`NEB`, `NEB-CI`, `NEB-TS`, `FAST-NEB-TS`, `LOOSE-NEB-TS`, `TIGHT-NEB-TS`, `ZOOM-NEB`, `ZOOM-NEB-CI`, `ZOOM-NEB-TS`, `NEB-IDPP`) for nudged-elastic-band jobs.

### 3.2 Method/Basis

- **Method** dropdown spanning GGA, hybrid, meta-GGA, meta-hybrid, and double-hybrid functionals; the `3c` composite methods; HF; MP2/RI-MP2; CCSD and CCSD(T) (including DLPNO variants); and multireference methods (CASSCF, NEVPT2, MRCI, MR-MP2).
- **Basis set** dropdown (default `def2-SVP`, editable with autocomplete), grouped as: Karlsruhe (`def2-SV(P)` through `def2-QZVPP`, plus the diffuse `def2-*PD` and minimally-augmented `ma-def2-*` variants), Dunning (`cc-pVDZ`–`cc-pV5Z` and `aug-cc-pVDZ`–`aug-cc-pV5Z`), Pople (`6-31G` through `6-311++G**`), Jensen (`pc-0`–`pc-3`, `aug-pc-1`, `aug-pc-2`), and NMR-specific `EPR-II`, `EPR-III`, `IGLO-II`, `IGLO-III`. Explicitly-correlated F12 methods get a separate CABS auxiliary-basis dropdown (e.g. `cc-pVDZ-F12-CABS`).
- **Auxiliary basis** selector (Def2/J, Def2/JK, F12-CABS), a **relativistic method** selector (ZORA, IORA, DKH2, X2C, via `%rel`), and a **PNO-control** dropdown (LoosePNO / NormalPNO / TightPNO) for DLPNO methods. RI-MP2, DLPNO, HFLD and double-hybrid methods get the `/C` fitting basis of the orbital basis, or `AutoAux`, when none is given (4.4.3). With a relativistic Hamiltonian, `Def2/J` becomes `SARC/J` (ZORA, DKH) or `X2C/J` (4.4.4).
- **SCF Convergence** group: SCF threshold (SloppySCF → ExtremeSCF), damping (SlowConv / VerySlowConv), initial-guess selector (Default / PModel / Hueckel / HCore / PAtom / MOREAD), RI/RIJCOSX/COSX toggles, and broken-symmetry UKS `%scf BrokenSym n,m` fields.

### 3.3 Solvation/Dispersion

An implicit-solvent model selector (CPCM or SMD) with a solvent-name dropdown, and a dispersion-correction dropdown (D2, D3BJ, D3Zero, D4, NL).

### 3.4 TD-DFT

Number of excited-state roots, target root (`IRoot`), a triplet-states toggle, a TDA toggle, and VCD/ROA toggles (written into `%freq`).

### 3.5 Constraints/Scan

A table (columns: Type, Indices, Value, Scan?, Start, End, Steps) built by **clicking atoms directly in the MoleditPy 3D viewer** — 1 atom for a position constraint, 2 for a distance, 3 for an angle, 4 for a dihedral, with the picked atoms highlighted and labeled live in the scene. Click **Add Constraint** to insert the current selection as a row. Checking a row's **Scan?** box and filling in Start/End/Steps turns that constraint into a relaxed-surface scan coordinate — doing so also generates the `%geom Scan ... end` block and automatically switches Job Type to "Scan (Relaxed Surface)".

### 3.6 Advanced

Property and print toggles: NBO, NPA, ChElPG, Hirshfeld/CM5, UCO, UNO, FOD, Polarizability and Hyperpolarizability (written as `%elprop`), EPR g-tensor and ZFS (written as `%eprnmr`), RI-SOMF(1X) spin–orbit coupling, NoRI, FrozenCore/NoFrozenCore, LargePrint/MiniPrint/PrintBasis, and KeepDens/KeepInts. FOD is written as `! FOD` for TPSS/def2-TZVP and as `%scf SmearTemp` for other functionals, with an editable temperature (4.4.4).

### 3.7 Blocks & Search

- **Blocks** tab (v4.4.0–4.4.1): houses the full ORCA block template library — including ORCA 7 templates (`%method (GPU)`, `%moist`, `%dhs`, updated `%frag` with `GhostFrags`), ORCA 6 templates (`%goat`, `%docker`, `%solvator`, `%compound`), and `%irc`, `%nbo`, `%symmetry`, `%xtb`, `%vpt2`, `%mecp`, `%conical`, `%eda` — inserting into editable Pre-Coord / Post-Coord boxes without overwriting manual edits. Choosing NEB, MD, or IRC in Job Type appends its corresponding template once.
- **Search** tab: searches the full ORCA 4–7 simple-keyword and block-template catalog with version compatibility labels.

-----

## 4. Typical workflow

1. Build or load a 3D geometry in MoleditPy.
2. `Export ▸ ORCA Input...` to open the main dialog.
3. Set charge/multiplicity, `%pal`/`%maxcore` resources, and the coordinate format.
4. Click **Builder...**: pick a Job Type, a Method/Basis, and — if needed — a Solvation/Dispersion model, TD-DFT settings, or Advanced property toggles.
5. Optionally switch to the **Constraints/Scan** tab, click atoms in the 3D viewer, **Add Constraint**, then check **Scan?** and fill in Start/End/Steps for a relaxed scan.
6. Close the builder and check the resulting route line in the **Input Preview**.
7. Insert any extra `%blocks` needed via the Advanced Blocks dropdown, splitting Pre-Coord vs. Post-Coord as required.
8. `Save ORCA Input File...` and hand the `.inp` to ORCA — or **Submit to Cluster...** to send it to a remote queue through Job Manager.

To revisit a previous job, use **Load Input File...** to load an existing `.inp` — including one built entirely outside MoleditPy — back into the dialog for editing.

-----

## 5. Input preservation and calculation conditions

Existing inputs appear verbatim in Preview. Direct edits take priority. **Recover Conditions from Text** recovers supported controls without regenerating the source. Only **Reset/Refresh Preview** regenerates from controls and the displayed structure; unsupported commands can be discarded by that explicit operation. Projects store optional `input_text` only when the source needs preserving. It asks first when something would be lost, and a note says when the text has other atoms or coordinates than the main window (4.4.4).

Regeneration honors Bohr units and ghost-atom identity. Undefined linear Z-matrix reference planes fall back to Cartesian rather than exporting NaN values.

ORCA initial Hessians use `%geom Calc_Hess true`. MD templates use `Initvel`, `Thermostat` and `Run`. Adapt example atom indices, filenames and run lengths to the actual calculation.

Generated charge/spin, CPU and memory settings, and automatic references chosen by Save As survive project reopening. Restoring saved text does not replace the project molecule. Extreme integers remain in source text without overflowing Qt widgets. Failed input exports preserve the previous file. Unsaved editors that remain open after document reset are detached from the next project, preserving their text without mixing project state. External XYZ filenames are preserved as well.

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — for analyzing the `.out` file this input produces
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export)

-----

*This page documents **ORCA Input Generator Pro v4.4.4**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
