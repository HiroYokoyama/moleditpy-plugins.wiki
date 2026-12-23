# Plugin: Gaussian Input Generator Pro

**Gaussian Input Generator Pro** builds Gaussian 16 `.gjf`/`.com` input files in a single dialog — Link 0 commands, route section, coordinates, tail input, and an optional chained `--Link1--` job — with a live, directly-editable preview and recovery of supported conditions and geometry from existing input. The complete source text is preserved for commands outside the form's supported controls.

> [!WARNING]
> **Upgrade to v2.5.6 if you used v2.5.5 or earlier.** Earlier versions could write another calculation than the one shown or loaded, without a message: **Builder ▸ Apply** put constraint lines behind the basis set without a blank line, turned a single point into a scan after a scan job, and dropped the geometry method of `method/basis//method/basis` routes; unreadable scan steps became 10 x 0.10; charges and multiplicities above 10 were cut off; ONIOM layers stayed on the old atom numbers after an edit; and **Reset/Refresh** lost freeze codes, atom properties and `%cpu` of a loaded file. Check inputs made this way.
>
> **Upgrade to v2.5.5 if you used v2.5.4 or earlier.** Earlier versions could write wrong inputs without an error:
> - **A molecule changed while the dialog was open** (atoms moved in the 3D view) was written with its old geometry.
> - **Automatic charge**: a supercell got the charge of one copy, or none once it was shown in 3D.
> - **CIF files**: magnetic ones were read as the asymmetric unit only, labels such as `HO1` or `CD1` without a type symbol were read as holmium or cadmium, and rows that could not be read were skipped.
> - **A crystal shown in the 3D view** became a cluster in a vacuum box when the generator was opened again.
> - **Reduce to the primitive cell** removed real distortions of up to 0.1 Å.
> 
> Generate such inputs again.
>
> Versions before 2.5.4 read ICSD CIF files wrongly without any error. ICSD writes 0 as `.`, and those sites were dropped, so every atom at the origin or on a coordinate plane disappeared (KMnF3 came out as a lone K). A site labelled `Wat` was read as tungsten instead of oxygen. If you built an input from an ICSD CIF with an older version, load the CIF again in 2.5.4 or later and regenerate the input.

| | |
| :--- | :--- |
| Repository | [`moleditpy_gaussian_input_generator_pro`](https://github.com/HiroYokoyama/moleditpy_gaussian_input_generator_pro) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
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
| **Coordinate Format** | Cartesian (XYZ), Gaussian Z-matrix, or Z-matrix with a `Variables:` section. |
| **Tail / Additional Input** | Free-text area for anything after the coordinate block, plus an **Insert** template picker: ModRedundant Freeze/Scan, Basis Set (`Gen`), ECP (`GenECP`), NBO Analysis (`$NBO`), a Link1 stub, or Connectivity. |
| **ONIOM** | Two- or three-layer ONIOM for the main job, at the bottom of the settings just above the Link1 job. **Assign Layers...** opens a dialog for picking the High layer: the model system, computed at the route's method/basis (usually the QM region). It does not pick the MM side: every atom you do not pick stays Low (`UFF` by default; Gaussian assigns UFF atom types itself, but Amber types are required and not written). Filling in the Medium layer model chemistry makes the job three-layer, and the dialog's **Assign to** then offers Medium. Picking and the High/Med labels are active only while the dialog is open. Clicks add or remove a whole connected molecule (Move Group) or one atom (Move Selected Atoms). **Box Selection: ON** lets you drag a rectangle to add every atom inside it to the chosen layer (in Molecule mode, their whole molecules), as in Move Selected Atoms. **Color by Layer** colors the 3D view (High red, Medium orange, Low blue); **Reset Colors** removes the colors. The generator writes `ONIOM(High[:Medium]:Low)[=options]`, the 3 or 6 charge/multiplicity pairs in the manual's order, an `H`/`M`/`L` suffix on every coordinate line, and an H link atom on the lower-layer atom of every boundary bond. Needs Cartesian coordinates; it cannot be combined with PBC or a checkpoint geometry. Loading an ONIOM input restores all of this. |
| **Additional Job (`--Link1--`)** | "Enable additional Link1 job" checkbox. When checked, a second Route Section and a second Tail group appear, with a choice of geometry source for the second job — read from the checkpoint (`Geom=Check Guess=Read`) or copy the current geometry — and `%chk`/`%oldchk` wiring handled automatically. Copied coordinates after an `Opt` in job 1 trigger a warning because job 2 would use the starting geometry. Checkpoint selection adds `Geom=Check` when no checkpoint geometry option is present; explicit `Geom=Check` or `Geom=AllCheck` takes precedence over the geometry-source selector. |
| **Periodic Boundary Conditions** | "Periodic job (PBC keyword + translation vectors)" checkbox. When on, the periodic structure panel appears and builds the cell from the current molecule (its recorded `moleditpy_cell` when it carries a fully periodic one, otherwise a vacuum box), a CIF file, the CIF Viewer panel, or a manual cell typed in by hand, optionally expanded to a supercell. The input gets `PBC` in the route and `TV` translation-vector lines after the atoms. A cell over 10,000 atoms is refused with a message instead of writing a runaway input. |
| **Input Preview** | Live, directly-editable preview of the full `.gjf`; a **Reset/Refresh Preview** button and a global **Auto Suffix** checkbox. |

**Load Input File...** sits at the top right of the dialog. Bottom bar: **Close** and **Save Gaussian Input File...** (which names an automatic checkpoint after the chosen filename; explicit or imported checkpoint names are preserved). An additional button, **Submit to Cluster...**, appears only when the [Job Manager](https://github.com/HiroYokoyama/moleditpy_job_manager) plugin is installed; it saves the input if needed and hands the file to Job Manager's submit wizard.

-----

## 3. The Route Builder

Clicking **Builder...** opens "Gaussian Route Builder", a tabbed dialog with a live **Route Preview** strip at the bottom. Reopening the builder recovers the options represented by its controls. Keywords and options it has no control for (`Temperature=`, `Counterpoise=`, `Pseudo=Read`, `Opt=(QST2)`, `SCF=(MaxCycle=...)`, ...) are carried through unchanged, and a route with no job keyword stays a single point.

### 3.1 Job Type

SP, Opt, Freq, Opt+Freq, TS, Scan, IRC, Stability — each with its own option group when selected (**Optimization Options**, **Freq Options**, **IRC Options** including CalcFC and MaxPoints). IRC jobs are written with `CalcFC` unless the route names another source of force constants (2.5.6).

### 3.2 Method/Basis

- **DFT:** B3LYP, B3PW91, PBE1PBE (PBE0), PBEPBE, BLYP, BP86, CAM-B3LYP, ωB97XD, ωB97X, ωB97, M062X, M06, M06L, M06HF, APFD, B97D3, TPSSTPSS, MN15, MN15L, BHandHLYP, HSEH1PBE, LC-ωPBE, O3LYP, X3LYP
- **Double Hybrid:** B2PLYP, mPW2PLYP, B2PLYPD3
- **Wavefunction:** MP2, MP3, MP4, MP4(SDQ), MP4(SDTQ), CCSD, CCSD(T), QCISD, QCISD(T), CISD, CID
- **HF:** HF, ROHF, UHF
- **Semi-empirical:** AM1, PM3, PM6, PM7, ZINDO
- **Basis sets:** Pople 6-31G(d) family, Dunning cc-pVxZ/aug-cc-pVxZ, Karlsruhe def2 family, and ECP/Gen options (LanL2DZ, LanL2MB, SDD, SDDAll, Gen, GenECP)

### 3.3 Solvation/Dispersion

SCRF models (PCM, CPCM, SMD, IEFPCM, Dipole) with the full Gaussian solvent-name list, plus dispersion corrections (GD2, GD3, GD3BJ, PFD). Dipole has a field for the cavity radius (2.5.6).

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

Existing inputs appear verbatim in Preview. Direct edits take priority. **Recover Conditions from Text** recovers supported controls without regenerating the source. Only **Reset/Refresh Preview** regenerates from controls and the displayed structure; unsupported commands can be discarded by that explicit operation. Projects store optional `input_text` only when the source needs preserving. **Reset/Refresh** lists what the settings cannot write again and asks first (2.5.6).

Regeneration honors Bohr units and ghost-atom identity. Undefined linear Z-matrix reference planes fall back to Cartesian rather than exporting NaN values.

`Geom=Check` omits coordinates; `Geom=AllCheck` also omits title and charge/multiplicity. Link1 continues Job 1's checkpoint without reapplying `%oldchk`. Selecting TS does not automatically add `NoEigenTest`.

Generated charge/spin, CPU and memory settings, and automatic references chosen by Save As survive project reopening. Restoring saved text does not replace the project molecule. Extreme integers remain in source text without overflowing Qt widgets. Failed input exports preserve the previous file. Unsaved editors that remain open after document reset are detached from the next project, preserving their text without mixing project state.

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — the equivalent generator for ORCA
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export)

-----

*This page documents **Gaussian Input Generator Pro v2.5.6**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
