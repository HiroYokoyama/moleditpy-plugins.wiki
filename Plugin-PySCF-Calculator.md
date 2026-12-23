# Plugin: PySCF Calculator

> [!WARNING]
> **Upgrade to v5.1.5 if you used v5.1.4 or earlier.** Save your project before you update. Version 5.1.4 and earlier had silent bugs ("Wrong results"):
> - **Free energy of symmetric molecules**: the rotational symmetry number was too low for rounded or slightly imperfect geometries (3 instead of 12 for CH₄), and G was off by 0.7 to 1.9 kcal/mol in the cases tested. The log and the thermochemistry table show the number used.
> - **Enable Symmetry**: a geometry that was not stationary could be called "consistent with a minimum".
> - **Relaxed scans**: the final energy of a point could belong to another SCF solution than its geometry.
> - **Frequency and scan viewers**: Run could use the geometry from before an edit, saving a project during an animation stored the displaced structure, and the scan viewer could replace a molecule opened since.
> - **A convergence tolerance that is not a number** (`10^-10`) was replaced by the default without a message.
> - **Reloading plugins** emptied the project's PySCF settings and result history.
>
> **Upgrade to v5.1.4 if you used v5.1.3 or earlier.** Version 5.1.3 and earlier had silent calculation bugs ("Wrong results"):
> - **Linear molecules that were not exactly straight** were analysed as non-linear: one bending vibration was missing, and ZPE, entropy, H and G were wrong (N₂O: G by 1.6 kcal/mol). Redo frequency results of linear molecules that list 3N−6 modes instead of 3N−5.
> - **Linear molecules with Enable Symmetry and the numerical Hessian** got bending vibrations near zero or imaginary. Solvated frequencies need the numerical Hessian, so they are affected too.
> - **Solvated TDDFT** used water's optical dielectric constant for every solvent; excitation energies were off by up to about 40 meV in toluene.
> - **After an optimization, the final SCF** could end on another electronic state than the one optimized (seen for singlet O₂ with UHF, not for closed-shell molecules).
>
> **Upgrade to v5.1.0 if you used v5.0.3 or earlier.** Earlier versions had silent calculation bugs ("Wrong results"): `def2`, `ma-def2`, and `LANL2` basis sets ran without their effective core potentials (giving meaningless energies and geometries on heavy atoms from Rb onward), and unconverged geometry optimizations were reported as converged. Versions up to 5.0.4 also had several display issues in the results window (fixed in 5.1.0). Jobs with heavy atoms using those basis sets, or optimizations that hit the step limit, should be recomputed with **v5.1.0**.
>
> **Upgrade to v5.1.2 if you used v5.1.1 or earlier** and either of the following applies. With an isotope label (D, ¹³C, ...) and an ECP basis (`def2-*` from Rb, `ma-def2-*`, `lanl2dz`), every unlabeled atom that carries an ECP got the mass of another element in frequencies and thermochemistry (lanl2dz Cl got nitrogen's mass, def2 I manganese's); frequency jobs that combined both should be redone. And running a job while the frequency viewer showed a mode, or played its animation, submitted the displaced geometry; **Run** now closes the viewer first and puts the editor's structure back.

**PySCF Calculator** runs real quantum-chemistry calculations directly inside MoleditPy, using [PySCF](https://pyscf.org/) as the backend: single-point energies, geometry optimization, transition-state search, frequency analysis, TD-DFT, and rigid/relaxed potential-energy surface scans — plus an interactive 3D viewer for the resulting molecular orbitals, density, and electrostatic potential.

| | |
| :--- | :--- |
| Repository | [`moleditpy_pyscf-calculator`](https://github.com/HiroYokoyama/moleditpy_pyscf-calculator) |
| Author | HiroYokoyama |
| Supported OS | macOS, Linux, WSL only (PySCF has no native Windows build) |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | GPLv3 (retained) |
| Menu location | `Extensions ▸ PySCF Calculator...` |
| Extra dependencies | PySCF, GeomeTRIC, NumPy, Matplotlib, PySide6; optional: pyberny (fallback optimizer), pyscf-dispersion (D3/D4 — not on Apple Silicon Macs, where the only available wheel breaks `import pyscf`) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

Video: [PySCF Calculator for MoleditPy – DFT, Orbitals & Scans in One Editor](https://www.youtube.com/watch?v=Iwm9JFXpXE4)

The plugin retains GPLv3 with an additional geomeTRIC combination permission covering only its author's first-party code. geomeTRIC 1.1.1 retains its BSD 3-clause Non-AI terms; no third-party code is relicensed. Read the [permission](https://github.com/HiroYokoyama/moleditpy_pyscf-calculator/blob/main/GEOMETRIC_EXCEPTION) and [scope](https://github.com/HiroYokoyama/moleditpy_pyscf-calculator/blob/main/LICENSING.md).

-----

## 1. Overview

The dialog has two tabs — **Calculation**, where you configure and run a job on a background thread, and **Visualization**, where you load the job's output folder and inspect orbitals, density/ESP surfaces, an orbital-energy diagram, and (for frequency jobs) thermodynamic properties. Every run writes into its own `output/job_N` folder, so results and checkpoints from different jobs never collide.

-----

## 2. Calculation tab

**Calculation Settings:**

| Field | Options |
| :--- | :--- |
| Job Type | Energy, Geometry Optimization, Frequency, Optimization + Frequency, Transition State Optimization, TS Optimization + Frequency, TDDFT, Rigid Surface Scan, Relaxed Surface Scan |
| Configure Scan | Button shown only for the two scan job types — opens the Scan Configuration dialog (§2.1) |
| N States | Spinbox (1–100, default 10), shown only for TDDFT |
| Hessian | Analytic or Numerical (finite difference), shown only for frequency jobs. Numerical = central differences of analytic gradients (6 × N atoms gradient runs); use it for solvated frequencies (PySCF's analytic ddCOSMO Hessian does not run) or methods without an analytic Hessian |
| Temperature / Pressure | Thermochemistry conditions (K, atm; default 298.15 K, 1 atm), shown only for frequency jobs |
| Method | RKS, RHF, UKS, UHF, ROKS, ROHF |
| Functional | Enabled only for the K-methods. GGA (B3LYP, PBE, BP86, BLYP, PW91); Hybrid GGA (PBE0, B3PW91, HSE06); Meta-GGA (TPSS, SCAN, r²SCAN, M06-L); Hybrid Meta-GGA (M06, M06-2X, TPSSh, M11); Range-Separated (ωB97X-V, ωB97M-V, CAM-B3LYP, LRC-ωPBE, LRC-ωPBEh); LDA (LDA, SVWN) |
| Basis Set | Pople (STO-3G through 6-311++G(3df,3pd)), Dunning cc-pVDZ/TZ/QZ/5Z and aug- variants, Karlsruhe def2-SVP/TZVP/QZVP/TZVPP/QZVPP, minimally-augmented "ma-" def2 variants, LANL2DZ |
| Solvent | None (Vacuum), Water, Ethanol, Methanol, Acetone, THF, Chloroform, Dichloromethane, Toluene, Benzene — ddCOSMO, applied to every job type |
| Dispersion | None, D3(BJ), D3(zero), D4 (needs `pyscf-dispersion`; not combined with ωB97X-V/ωB97M-V, which include VV10) |
| Charge / Spin Multiplicity | Charge -5..5, Multiplicity Singlet..Sextet; **Auto Detect** button fills both from the loaded molecule (and runs automatically ~100&nbsp;ms after the dialog opens if a molecule is already loaded; this automatic run keeps a UKS/UHF you chose) |
| Max Threads / Max Memory | 0 (auto) up to 64 threads; 500–256000&nbsp;MB |
| Enable Symmetry / Break Initial Guess Symmetry | Checkboxes — the first uses the point group (input orientation is kept); the second starts a closed-shell UHF/UKS from a spin-broken guess (singlet diradicals, antiferromagnetic coupling) |
| Max SCF Cycles | 1–2000, default 100 |
| Conv. Tolerance | Text field, default `1e-9` |
| DFT Grid Level | 0–9, default 3 |
| Output Dir | Defaults to `~/PySCF_Results`, with a Browse button |

Open-shell RHF/RKS jobs switch to UHF/UKS automatically. **Save as Default** persists the current settings as the starting point for future sessions (every option is also saved with the project). **Run Calculation** / **Stop** control a background worker thread; an indeterminate progress bar and a log pane update live. Everything a job reports — PySCF's output, its C libraries' output and the plugin's summaries — is also written to the job's `pyscf.out`.

Each job also writes `pyscf_input.py` (a standalone script reproducing its SCF) and logs the dipole moment and Mulliken charges. Frequency jobs check the number of imaginary modes against the job — none for a minimum, exactly one for a transition state — and warn otherwise; an SCF that does not converge is reported for every job type.

### 2.1 Scan Configuration dialog

For the two scan job types, **Configure Scan** opens a dialog that asks you to click 2, 3, or 4 atoms in the 3D viewer — the count determines whether the scan coordinate is a bond, angle, or dihedral (detected automatically). It shows the current selection, coordinate type, and current value, plus Start/End/Steps fields (default 10 steps). It temporarily switches the main window into measurement-selection mode and polls the 3D selection every 200&nbsp;ms so the preview stays live, restoring the previous mode when closed.

-----

## 3. Visualization tab

- **Result Folder** — read-only path plus **Load Result Folder...**, which auto-detects either a checkpoint-based result (`pyscf.chk` / `checkpoint.chk`) or a scan result folder (`scan_results.csv` + `scan_trajectory.xyz`).
- **Load Optimized Structure** — pulls the optimized geometry back into the main 2D/3D editor (shown only for optimizations from 5.1.0; single-point, frequency, and TD-DFT jobs no longer overwrite edits in the editor).
- **Post-Calculation Analysis** group: an auto-populated list of orbitals/properties (occupied/virtual MOs, HOMO/LUMO, density options), a manual MO-index entry for custom orbitals, **Generate & Visualize Selected** (builds cube files on demand), **Show Orbital Energy Diagram**, and **Show Thermodynamic Properties** (enabled only after a Frequency job).
- **Visualization Controls** (for MO/density cubes): isovalue (0.0001–10.0, default 0.04), separate positive/negative color pickers, and an opacity slider (default 40%).
- **ESP Mapping Controls** (shown only for mapped/ESP surfaces): surface isovalue (default 0.004), min/max color-range with a **Fit** button (auto-fits to the surface's value distribution), a colormap dropdown (jet, jet_r, bwr, bwr_r, seismic, seismic_r, coolwarm, coolwarm_r, viridis, viridis_r — default jet_r), and opacity.

### 3.1 Orbital Energy Diagram

An interactive HOMO/LUMO energy-level plot: click a level to generate (if needed) and visualize its cube in 3D, drag to zoom, scroll to pan, double-click to reset the view to the HOMO–LUMO gap, toggle eV/Hartree units, and **Save to PNG** (auto-hides the UI chrome for a clean figure).

### 3.2 Thermodynamic Properties dialog

A separate window (enabled after Frequency-type jobs) showing a table of thermochemical quantities, with **Export CSV**.

-----

## 4. Typical workflow

1. Build or load a molecule in MoleditPy, then `Extensions ▸ PySCF Calculator...`.
2. On the Calculation tab, pick Job Type, Method/Functional, Basis, Solvent, and charge/spin (or Auto Detect); set resource limits; for a scan job, click Configure Scan and pick atoms in the 3D viewer.
3. Run Calculation — watch the log and progress bar, or Stop if needed.
4. The dialog switches to the Visualization tab automatically on completion (or Load Result Folder to reopen a past job).
5. Select orbitals/properties and Generate & Visualize; tune isovalue/colors/opacity or ESP colormap/range; open the Orbital Energy Diagram or Thermodynamic Properties as needed.

-----

## Usage notes

Calculation and scan cancellation may wait for native routines to finish. Geometry imports use the selected import policy. Broken-symmetry initialization and TDDFT state counts are saved with the settings; each calculation has its own output folder.

With an open-shell reference (UHF/UKS, ROHF/ROKS) the TDDFT table says that the spin of the states is not determined: triplets appear among the singlets. A surface drawn over a molecule that was moved or replaced since the calculation is reported in the log and the status bar. A stopped, failed or unconverged optimization is loaded without replacing the structure in the editor; **Load Optimized Structure** still does.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — a similar analysis workflow for ORCA output
- [Tips for force-field selection in 3D optimization](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Tips-for-force-field-selection-in-3D-optimization) — for cleaning up a geometry before running an expensive PySCF job

-----

*This page documents **PySCF Calculator v5.1.5**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
