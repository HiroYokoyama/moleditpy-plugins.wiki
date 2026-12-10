# Plugin: Gaussian Input Generator Pro

**Gaussian Input Generator Pro** builds Gaussian 16 `.gjf`/`.com` input files in a single dialog — Link 0 commands, route section, coordinates, tail input, and an optional chained `--Link1--` job — with a live, directly-editable preview and recovery of supported conditions and geometry from existing input. The complete source text is preserved for commands outside the form's supported controls.

| | |
| :--- | :--- |
| Repository | [`moleditpy_gaussian_input_generator_pro`](https://github.com/HiroYokoyama/moleditpy_gaussian_input_generator_pro) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Export ▸ Gaussian Input...` |
| Extra dependencies | PySide6, RDKit (both already provided by the host app) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview

The main dialog is titled "Gaussian Input Generator Pro" followed by its version, and is organized top-to-bottom as one continuous form, with the actual `#` route line assembled interactively through a separate **Route Builder** sub-dialog.

-----

## 2. The main dialog

| Section | What it controls |
| :--- | :--- |
| **Preset Management** | Preset dropdown, `Save New...`, `Delete` — stores the full dialog state. |
| **Title** | Free-text title/comment line. |
| **Link 0 Commands** | `%nprocshared` (with an **Auto** button), `%mem` value+unit (with **Auto**), `%chk` (auto-named from the save filename), and an optional `%oldchk`. A **Use Job Manager relay tag** checkbox fills `%oldchk` with an editable tag (`[prevfile:.chk]` by default) instead of a literal filename — the [Job Manager](https://github.com/HiroYokoyama/moleditpy_job_manager) plugin resolves it to the real checkpoint from whichever job you pick when the input is submitted, and **Save as Default** remembers the tag text for new documents. |
| **Route Section (#)** | Directly editable route text, or built via the **Builder...** button (§3). |
| **Molecular Specification** | Charge and Multiplicity. |
| **ONIOM** | Two-layer ONIOM for the main job. Pick the High layer in the 3D view with **Pick High-Layer Atoms**: in *Molecule* mode a click adds or removes the clicked atom's whole connected molecule (as in Move Group), in *Atom* mode one atom (as in Move Selected Atoms); selections accumulate, and **Clear** empties them. The route's method/basis becomes the High layer of `ONIOM(High:Low)`; the Low layer defaults to `UFF`, whose atom types Gaussian assigns itself (Amber types are not written). The generator writes the three charge/multiplicity pairs, an `H`/`L` suffix on every coordinate line and an H link atom on each Low atom bonded to the High layer. The model-system charge/mult are taken from the main values when ONIOM is first enabled, and the panel shows the High atoms' formal charge. Needs Cartesian coordinates; not combined with PBC or checkpoint geometries. |
| **Coordinate Format** | Cartesian (XYZ), Gaussian Z-matrix, or Z-matrix with a `Variables:` section. |
| **Tail / Additional Input** | Free-text area for anything after the coordinate block, plus an **Insert** template picker: ModRedundant Freeze/Scan, Basis Set (`Gen`), ECP (`GenECP`), NBO Analysis (`$NBO`), a Link1 stub, or Connectivity. |
| **Additional Job (`--Link1--`)** | "Enable additional Link1 job" checkbox. When checked, a second Route Section and a second Tail group appear, with a choice of geometry source for the second job — read from the checkpoint (`Geom=Check Guess=Read`) or copy the current geometry — and `%chk`/`%oldchk` wiring handled automatically. Copied coordinates after an `Opt` in job 1 trigger a warning because job 2 would use the starting geometry. Checkpoint selection adds `Geom=Check` when no checkpoint geometry option is present; explicit `Geom=Check` or `Geom=AllCheck` takes precedence over the geometry-source selector. |
| **Periodic Boundary Conditions** | "Periodic job (PBC keyword + translation vectors)" checkbox. When on, the periodic structure panel appears and builds the cell from the current molecule (its recorded `moleditpy_cell` when it carries a fully periodic one, otherwise a vacuum box), a CIF file, the CIF Viewer panel, or a manual cell typed in by hand, optionally expanded to a supercell. The input gets `PBC` in the route and `TV` translation-vector lines after the atoms. A cell over 10,000 atoms is refused with a message instead of writing a runaway input. |
| **Input Preview** | Live, directly-editable preview of the full `.gjf`; a **Reset/Refresh Preview** button and a global **Auto Suffix** checkbox. |

**Load Input File...** sits at the top right of the dialog. Bottom bar: **Close** and **Save Gaussian Input File...** (which names an automatic checkpoint after the chosen filename; explicit or imported checkpoint names are preserved). An additional button, **Submit to Cluster...**, appears only when the [Job Manager](https://github.com/HiroYokoyama/moleditpy_job_manager) plugin is installed; it saves the input if needed and hands the file to Job Manager's submit wizard.

-----

## 3. The Route Builder

Clicking **Builder...** opens "Gaussian Route Builder", a tabbed dialog with a live **Route Preview** strip at the bottom. Reopening the builder recovers the options represented by its controls. Keywords and options it has no control for (`Temperature=`, `Counterpoise=`, `Pseudo=Read`, `Opt=(QST2)`, `SCF=(MaxCycle=...)`, ...) are carried through unchanged, and a route with no job keyword stays a single point.

### 3.1 Job Type

SP, Opt, Freq, Opt+Freq, TS, Scan, IRC, Stability — each with its own option group when selected (**Optimization Options**, **Freq Options**, **IRC Options** including CalcFC and MaxPoints).

### 3.2 Method/Basis

- **DFT:** B3LYP, B3PW91, PBE1PBE (PBE0), PBEPBE, BLYP, BP86, CAM-B3LYP, ωB97XD, ωB97X, ωB97, M062X, M06, M06L, M06HF, APFD, B97D3, TPSSTPSS, MN15, MN15L, BHandHLYP, HSEH1PBE, LC-ωPBE, O3LYP, X3LYP
- **Double Hybrid:** B2PLYP, mPW2PLYP, B2PLYPD3
- **Wavefunction:** MP2, MP3, MP4, MP4(SDQ), MP4(SDTQ), CCSD, CCSD(T), QCISD, QCISD(T), CISD, CID
- **HF:** HF, ROHF, UHF
- **Semi-empirical:** AM1, PM3, PM6, PM7, ZINDO
- **Basis sets:** Pople 6-31G(d) family, Dunning cc-pVxZ/aug-cc-pVxZ, Karlsruhe def2 family, and ECP/Gen options (LanL2DZ, LanL2MB, SDD, SDDAll, Gen, GenECP)

### 3.3 Solvation/Dispersion

SCRF models (PCM, CPCM, SMD, IEFPCM, Dipole) with the full Gaussian solvent-name list, plus dispersion corrections (GD2, GD3, GD3BJ, PFD).

### 3.4 TD-DFT

Its own tab (split out from Properties in a past release): number of states, Singlets/Triplets/50-50, and Root.

### 3.5 Properties

Population analysis (`Pop=NBO`/NBORead/NBO6/NBO6Read/NBO7/NBO7Read/Hirshfeld/MK/CHelpG/Reg/Full), `Density=Current`, Symmetry (Loose/NoSymm), integral grid (FineGrid/UltraFine/SuperFine), `NMR=GIAO`, Polar, `Output=WFN/WFX`, `SCF=(XQC,Tight)`, `Guess=Mix/Read`.

### 3.6 Constraints/Scan

A table of ModRedundant freeze/scan rows built by clicking 2, 3, or 4 atoms in the MoleditPy 3D viewer (distance/angle/dihedral respectively). Each row has a Scan checkbox with steps/step-size fields. Editing or removing rows keeps the Tail's ModRedundant lines in sync automatically, and `Opt=ModRedundant` is added to the route whenever a constraint or scan row exists.

-----

## 4. Typical workflow

1. Load a molecule, then `Export ▸ Gaussian Input...`.
2. Set Link 0 resources (or **Auto**), then **Builder...** to configure Job Type, Method/Basis, Solvation/Dispersion, TD-DFT, Properties, and any Constraints/Scan.
3. Optionally enable **Additional Job (Link1)** for a chained calculation (e.g. Opt on job 1, then Freq reading the checkpoint on job 2).
4. Review the Input Preview (it's directly editable if you need a last-minute tweak).
5. **Save Gaussian Input File...** — automatic `%chk` names follow the save filename, or **Submit to Cluster...** to save and hand it straight to Job Manager.

-----

## 5. Input preservation and calculation conditions

Existing inputs appear verbatim in Preview. Direct edits take priority. **Recover Conditions from Text** recovers supported controls without regenerating the source. Only **Reset/Refresh Preview** regenerates from controls and the displayed structure; unsupported commands can be discarded by that explicit operation. Projects store optional `input_text` only when the source needs preserving.

Regeneration honors Bohr units and ghost-atom identity. Undefined linear Z-matrix reference planes fall back to Cartesian rather than exporting NaN values.

`Geom=Check` omits coordinates; `Geom=AllCheck` also omits title and charge/multiplicity. Link1 continues Job 1's checkpoint without reapplying `%oldchk`. Selecting TS does not automatically add `NoEigenTest`.

Generated charge/spin, CPU and memory settings, and automatic references chosen by Save As survive project reopening. Restoring saved text does not replace the project molecule. Extreme integers remain in source text without overflowing Qt widgets. Failed input exports preserve the previous file. Unsaved editors that remain open after document reset are detached from the next project, preserving their text without mixing project state.

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — the equivalent generator for ORCA
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export)

-----

*This page documents **Gaussian Input Generator Pro v2.5.0**, and was last updated on 2026-12-10. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
