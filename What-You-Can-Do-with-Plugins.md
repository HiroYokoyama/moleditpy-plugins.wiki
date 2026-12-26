> **Navigation**: [Home](./Home) | [Official Plugins](./Official-Plugins) | [日本語 (Japanese)](./What-You-Can-Do-with-Plugins-JP) | [Main App: Using Plugins](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins)

[Compatibility, licensing and security](./Compatibility-and-Security)

# What You Can Do with Plugins: Typical Use Cases & Solutions

MoleditPy features an official registry of **plugins** spanning quantum chemistry input creation, post-SCF analysis, AI molecular assistants, periodic surface modeling, and publication-grade rendering.

This guide is organized into two parts:
- **Part I: Typical Use Cases & Recommended Workflows** — End-to-end combinations of plugins for common computational and synthetic chemistry tasks.
- **Part II: Problem & Solution Matrix** — Common goals and the plugin for each.

For every plugin, see [Official Plugins](./Official-Plugins).

---

## Part I: Typical Use Cases & Recommended Workflows

### Use Case 1: Preparing and Running DFT Calculations (ORCA / Gaussian / PySCF)
**Scenario**: You sketched a target complex or organic molecule in 2D/3D and need to optimize the geometry, set electronic spin/charge parameters, generate input decks, execute calculations, and analyze the resulting electronic and vibrational properties.

* **Recommended Toolchain**:
  1. **Structure Optimization (Pre-DFT)**:
     - **Default Method (Preferred & Cross-Platform)**: Use MoleditPy's built-in **3D Optimization** (`Ctrl+L`, MMFF94s / MMFF94 / UFF). It runs natively out-of-the-box across all platforms (Windows, macOS, Linux) without requiring any additional packages.
     - **Universal Force Field Plugin**: Alternatively, use [**`pmeff_plugin`**](./Plugin-PMEFF) (universal force field covering all elements $Z=1..118$ with per-term energy decomposition and vibrational minimum verification) when dealing with metal complexes or elements beyond standard force fields, with no external binaries needed. PMEFF is approximate and meant for preparing initial structures before DFT; use quantum chemistry for physical wavenumbers and accurate IR/Raman spectra.
     - **Semiempirical xTB**: If running on Linux or macOS (or Windows via conda-forge), [**`xtb_optimizer`**](./Plugin-xTB-Optimizer) (GFN2-xTB / GFN1-xTB via `tblite`/`ase`) provides semiempirical quantum-level pre-relaxation. Note that on Windows, `tblite` lacks official PyPI binary wheels and must be installed from conda-forge (`tblite-python`).
  2. **Set Formal Charge & Spin Multiplicity**:
     - **Main App 2D Editor (Default)**: You can set or change formal charges (`+` / `-`) and radical states (`.`) directly on atoms in the main application's 2D canvas using keyboard shortcuts or click operations without needing any plugin.
     - **Optional Table Tool**: If you are working directly in 3D and prefer a spreadsheet view with 3D click picking, [**`charge_editor`**](./Plugin-Charge-Editor) can optionally be used to inspect and adjust atom charges/radicals and read off the summed total charge and spin multiplicity ($2S+1$).
  3. **Aromaticity Probes (Optional)**:
     - If planning NICS aromaticity calculations, open [**`nics_placer`**](./Plugin-NICS-Placer) to automatically detect aromatic rings and place Bq or H: ghost atoms at NICS(0) ring centroids and NICS(1) probe points (1.0 A above and below ring planes).
  4. **DFT Input Generation**:
     - **ORCA**: Use [**`orca_input_generator_pro`**](./Plugin-ORCA-Input-Generator-Pro) (validates keywords, builds method blocks, configures CPCM/SMD solvents, and handles custom ghost atom symbols).
     - **Gaussian**: Use [**`gaussian_input_generator_pro`**](./Plugin-Gaussian-Input-Generator-Pro) (supports multi-job route sections, link0 commands, basis set customization, and solvent models).
     - **PySCF**: Use [**`pyscf_input_generator`**](./Plugin-PySCF-Input-Generator) for Python runscripts, or run calculations directly inside MoleditPy using [**`pyscf_calculator`**](./Plugin-PySCF-Calculator) (single-point energy, GeomeTRIC geometry optimization, and frequency analysis).
     - **Other QM engines**: Use [**`mopac_input_generator`**](./Plugin-MOPAC-Input-Generator), [**`gamess_input_generator_pro`**](./Plugin-GAMESS-Input-Generator-Pro), [**`psi4_input_generator`**](./Plugin-Psi4-Input-Generator), or [**`nwchem_input_generator`**](./Plugin-NWChem-Input-Generator).
  5. **HPC Job Dispatch & Queue Tracking**:
     - Use [**`job_manager`**](./Plugin-Job-Manager) to submit calculations to remote clusters via SSH (SLURM, PBS/Torque, SGE, LSF) or locally, chain dependent jobs, and pull output files back into MoleditPy.
  6. **Post-SCF & Output Analysis**:
     - **Comprehensive ORCA Output Analysis (Recommended)**: Load `.out` files into [**`orca_result_analyzer`**](./Plugin-ORCA-Result-Analyzer) for an all-in-one post-processing dashboard covering SCF convergence, orbital energy diagrams (HOMO/LUMO), vibrational IR spectra, TD-DFT UV-Vis absorption, and NMR chemical shielding.
     - **Comprehensive Gaussian Output Analysis**: Load `.log`/`.out` or `.fchk`/`.fch` files into [**`gaussian_result_analyzer`**](./Plugin-Gaussian-Result-Analyzer) for SCF traces, molecular orbitals in 3D, vibrational IR spectra with normal-mode animation and GIF export, thermochemistry, TD-DFT and NMR. ORCA normal modes and IR spectra are covered by `orca_result_analyzer` above.
     - **Aromaticity Maps**: Load ORCA outputs into [**`orca_nics_analyzer`**](./Plugin-ORCA-NICS-Analyzer) for 2D NICS contour maps and 3D ICSS isosurfaces.
     - **Other outputs**: [**`gamess_result_analyzer`**](./Plugin-GAMESS-Result-Analyzer), [**`vasp_result_analyzer`**](./Plugin-VASP-Result-Analyzer), [**`quantum_espresso_result_analyzer`**](./Plugin-Quantum-ESPRESSO-Result-Analyzer) and [**`molden_analyzer`**](./Plugin-Molden-Analyzer).

---

### Use Case 2: Surface Chemistry, Slabs & Periodic DFT (VASP / Quantum ESPRESSO / CP2K)
**Scenario**: You have a crystallographic CIF file of a bulk catalyst or material and want to inspect the crystal structure, cleave a surface slab along specific Miller indices, add vacuum, and generate periodic plane-wave DFT inputs.

* **Recommended Toolchain**:
  1. **Crystal & Unit Cell Inspection**: Open the CIF file using [**`cif_viewer`**](./Plugin-CIF-Viewer) to render unit cells, supercells ($2\times2\times2$, etc.), and fractional coordinate tables.
  2. **Surface Slab Cleaving**: Open [**`slab_builder`**](./Plugin-Slab-Builder) to cut a slab along Miller indices $(hkl)$, specify layer count, vacuum thickness (in $\text{\AA}$), and atomic termination, then export the slab model as a CIF or load it into 3D.
  3. **Periodic Input Preparation**:
     - **VASP**: Open [**`vasp_input_generator`**](./Plugin-VASP-Input-Generator) to generate `POSCAR`, `INCAR`, and `KPOINTS` with recommended PAW POTCAR hints.
     - **Quantum ESPRESSO**: Open [**`qe_input_generator`**](./Plugin-Quantum-ESPRESSO-Input-Generator) to build `pw.x` input files with automatic vacuum box padding, k-point sampling, and pseudopotential definitions.
     - **CP2K**: Open [**`cp2k_input_generator`**](./Plugin-CP2K-Input-Generator) to build Quickstep inputs with cell parameters, GTH/MOLOPT pseudopotentials, and OT or diagonalization SCF settings.
  4. **Cluster Execution**: Dispatch the periodic job to your cluster queue using [**`job_manager`**](./Plugin-Job-Manager).

---

### Use Case 3: Conformational Sampling & Resolving Tangled Chains
**Scenario**: You drew a flexible molecule or long polymer chain that suffers from severe steric overlap, knotted ring junctions, or unnatural folded aliphatic backbones.

* **Recommended Toolchain**:
  1. **Steric Clash Resolution**: Run [**`complex_molecule_untangler`**](./Plugin-Complex-Molecule-Untangler) (uses a Monte Carlo clash-resolution algorithm) to push apart overlapping branches and unknot crowded rings.
  2. **Alkyl Chain Straightening**: Apply [**`all-trans_optimizer`**](./Plugin-All-Trans-Optimizer) to instantly convert aliphatic carbon and heteroatom chains (C, N, O, P, S, Si) into ideal anti-periplanar ($180^\circ$) all-trans zig-zag conformations.
  3. **Conformer Exploration**: Run [**`conformational_search`**](./Plugin-Conformational-Search) to sample multiple low-energy rotamers using RDKit and rank them by energy.

---

### Use Case 4: Creating Publication Figures, Cover Art & 3D Animations
**Scenario**: You need to produce publication-ready high-resolution ray-traced renderings, stylized artistic figures, or trajectory animations for journal covers, papers, or presentations.

* **Recommended Toolchain**:
  1. **In-App High-DPI Capture**: Enable [**`advanced_rendering`**](./Plugin-Advanced-Rendering) (PBR materials, Screen Space Ambient Occlusion / SSAO, depth peeling for translucent surfaces, eye-dome lighting) and capture up to 8K screenshots with transparent backgrounds using [**`high_res_imager`**](./Plugin-High-Resolution-Imager).
  2. **Camera Bookmarking**: Use [**`camera_position_setter`**](./Plugin-Camera-Position-Setter) to align exactly to Cartesian axes ($+X, -X, +Y, -Y, +Z, -Z$) or bookmark camera positions for consistent figures across different molecules.
  3. **Ray-Tracing via Blender**:
     - Standard rendering: Use [**`blender_export`**](./Plugin-Blender-Export) to generate procedural Blender Python scripts (`bpy`).
     - Artistic / Cover Art: Use [**`blender_export_pro`**](./Plugin-Blender-Export-Pro) to export stylized models (cartoon, glass, clay, low-poly) with an interactive 3D style preview.
     - POV-Ray: Use [**`povray_export`**](./Plugin-POV-Ray-Export) to generate `.pov` scene files.
  4. **Animations & GIFs**:
     - Orbit turntable: Use [**`rotation_giffer`**](./Plugin-Rotation-Giffer) to render smooth $360^\circ$ looping GIF animations, or [**`auto_rotator`**](./Plugin-Auto-Rotator) for continuous live turntable spinning in the 3D viewport.
     - Molecular Dynamics trajectories: Use [**`animated_xyz_giffer`**](./Plugin-Animated-XYZ-Giffer) to step through multi-frame XYZ trajectories and export animated GIFs.

---

### Use Case 5: AI-Assisted Chemistry Research & Workflow Automation
**Scenario**: You want to query reaction mechanisms, brainstorm synthesis routes, or control MoleditPy using LLMs and desktop AI assistants.

* **Recommended Toolchain**:
  1. **Interactive AI Chat**:
     - Google Gemini: [**`chat_with_molecule_neo`**](./Plugin-Chat-with-Molecule-Neo-Gemini) (automatically injects current SMILES and molecular descriptors into Google Gemini).
     - OpenAI ChatGPT: [**`chat_with_molecule_neo_chatgpt`**](./Plugin-Chat-with-Molecule-Neo-ChatGPT).
     - Offline / Private Local LLM (Ollama, LM Studio): [**`chat_with_molecule_neo_local`**](./Plugin-Chat-with-Molecule-Neo-Local).
  2. **Desktop Agent Integration**: Activate [**`mcp_server`**](./Plugin-MCP-Server) to expose MoleditPy directly to Claude Desktop and AI coding assistants via the Model Context Protocol. MCP clients use the Bearer token configuration from **Status & Settings**.

---

### Use Case 6: Organic Synthesis Planning, Protecting Groups & Reactions
**Scenario**: You are planning a multi-step synthesis and want to quickly import starting materials by name or paper screenshot, add protecting groups, draw reaction schemes, and predict characterization data.

* **Recommended Toolchain**:
  1. **Structure Ingestion**:
     - From name / CAS: Use [**`pubchem_name_ressolver`**](./Plugin-PubChem-Name-Resolver) (online) or [**`opsin_name_to_structure`**](./Plugin-OPSIN-Name-to-Structure) (offline systematic IUPAC names using OPSIN).
     - From paper screenshot: Use [**`decimer_plugin`**](./Plugin-DECIMER-Image-Importer) (deep learning Optical Chemical Structure Recognition).
     - From ChemDraw: Use [**`paste_from_chemdraw`**](./Plugin-Paste-from-ChemDraw) to paste clipboard data directly into MoleditPy.
  2. **Substituents & Functional Groups**:
     - In 2D: Open [**`group_template`**](./Plugin-Group-Template) to click-place common protecting groups (Boc, Ts, TBS, Fmoc, etc.) from a palette of 310+ abbreviations.
     - In 3D: Use [**`functional_group_replacer_3d`**](./Plugin-3D-Functional-Group-Replacer) to select an atom in the 3D viewport and substitute it with an alkyl, aryl, carbonyl, or heterocyclic group while preserving neighboring coordinates.
  3. **Reaction Schemes**: Open [**`reaction_sketcher`**](./Plugin-Reaction-Sketcher) to layout 2D reaction steps with reaction arrows, plus signs, conditions, and annotations.
  4. **Strain & Homodesmotic Reactions**: Use [**`strain_homodesmotic_reaction_generator`**](./Plugin-Strain-Homodesmotic-Reaction-Generator) to classify atom bonding environments and construct a balanced homodesmotic equation for ring strain quantification.
  5. **Spectra & Adduct Prediction**:
     - NMR chemical shifts: [**`nmr_predictor_nmrshiftdb2`**](./Plugin-NMR-Predictor-nmrshiftdb2) ($^1\text{H}$ and $^{13}\text{C}$).
     - 2D NMR correlation peaks: [**`nmr_2d_predictor_nmrshiftdb2`**](./Plugin-NMR-2D-Predictor-nmrshiftdb2) (HSQC, HMBC, COSY and NOESY).
      - Mass spectrometry & adducts: [**`ms_spectrum_simulation_neo`**](./Plugin-MS-Spectrum-Simulation-Neo) (molecular ion isotopic pattern simulator) and [**`compound_info_report`**](./Plugin-Compound-Info-Report) (printable synthesis sheet with $[M+H]^+$, $[M+Na]^+$, $[M-H]^-$ adducts).

---

### Use Case 7: Molecular Dynamics Setup and Analysis (GROMACS / LAMMPS / OpenMM)
**Scenario**: You want to simulate a small molecule in solution, a liquid mixture, or a protein in a water box: build the periodic system, assign a force field, write ready-to-run inputs for your MD engine, and look at the trajectory afterwards, without leaving MoleditPy.

* **Recommended Toolchain**:
  1. **System Building**: Open [**`md_system_builder`**](./Plugin-MD-System-Builder) (`MD ▸ MD System Builder...`). For a protein, open the PDB file and press **Prepare Protein** (hydrogens, histidine states, disulfides, termini); otherwise set the cell, pack copies of your molecules, and solvate with water and ions.
  2. **Force Field Assignment**: Open [**`force_field_builder`**](./Plugin-Force-Field-Builder) to parameterise the system. Small molecules get the bundled OpenFF Sage 2.3.0 and proteins the bundled Amber ff14SB, with no extra installs; GAFF/GAFF2 and GFN2-xTB charges are available when their tools are installed. Save the result as a `moleditpy-mdff` file.
  3. **Engine Input**: Write the files for your engine from the same `moleditpy-mdff` file:
     - **GROMACS**: [**`gromacs_input_generator`**](./Plugin-GROMACS-Input-Generator) writes `.gro`, `.top`, `.mdp` files for minimisation, equilibration and production, an index file and run scripts.
     - **LAMMPS**: [**`lammps_input_generator`**](./Plugin-LAMMPS-Input-Generator) writes a data file and a matching `in.*` script.
     - **OpenMM**: [**`openmm_script_generator`**](./Plugin-OpenMM-Script-Generator) writes a self-contained Python run script, a PDB and a ForceField XML.
  4. **Cluster Execution**: Submit the run to a remote host with [**`job_manager`**](./Plugin-Job-Manager).
  5. **Viewing and Analysis**: Open the trajectory with [**`large_system_viewer`**](./Plugin-Large-System-Viewer) (ribbons, hundreds of thousands of atoms, playback; XTC, TRR and DCD through [**`md_trajectory_viewer`**](./Plugin-MD-Trajectory-Viewer)), and compute RDF, MSD and diffusion, RMSD/RMSF, radius of gyration and density profiles with [**`trajectory_analysis`**](./Plugin-Trajectory-Analysis).

---

## Part II: Problem & Solution Matrix

### 1. Import & Format Conversion
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Import varied chemistry formats (PDB, InChI, CML, Mol2, etc.) | [**OpenBabel Conversion Tool**](./Plugin-OpenBabel-Conversion-Tool) | `openbabel_conversion_tool` | Multi-molecule file reader and converter powered by OpenBabel. | `openbabel>=3.2.1,<3.3` |
| Paste raw XYZ coordinates directly from clipboard | [**Paste XYZ**](./Plugin-Paste-XYZ) | `paste_xyz` | Clipboard XYZ parser dialog with automatic element and coordinate assignment. | Built-in |
| Paste structures directly from ChemDraw clipboard | [**Paste from ChemDraw**](./Plugin-Paste-from-ChemDraw) | `paste_from_chemdraw` | Decodes ChemDraw binary clipboard data directly into editable MoleditPy molecules. | Tested on ChemDraw 25.5 |
| Convert image/screenshot of a structure to editable molecule | [**DECIMER Image Importer**](./Plugin-DECIMER-Image-Importer) | `decimer_plugin` | Deep learning Optical Chemical Structure Recognition (OCSR) predicting SMILES from images. | `DECIMER`, `Pillow` |
| View crystal structures and unit cells from CIF files | [**CIF Viewer**](./Plugin-CIF-Viewer) | `cif_viewer` | Crystallographic unit cell, supercell expansion, fractional coordinates, and powder pattern preview. | `pymatgen` |
| Search and import from intranet chemical structure database | [**Molibrary Browser**](./Official-Plugins#molibrary-browser) | `molibrary` | Connects MoleditPy to a local Molibrary server for structure searching and protocol storage. | Local Molibrary server |
| Encrypt and password-protect proprietary project files | [**Encrypted Project**](./Plugin-Encrypted-Project) | `encrypted_project` | AES-128 password encryption for saving and opening protected `.pmeenc` project files. | `cryptography` |
| Open and visualize volumetric Gaussian `.cube` files | [**Cube File Viewer**](./Plugin-Cube-File-Viewer) | `cube_file_viewer` | 3D isosurface rendering with positive/negative color mapping, custom isovalues, and wireframes. | `pyvista`, `numpy` |
| Visualize Cube files with PBR materials and ambient occlusion | [**Cube File Viewer Advanced**](./Plugin-Cube-File-Viewer-Advanced) | `cube_file_viewer_advanced` | Advanced volumetric rendering with PBR surface materials, SSAO, lighting, and textures. | `pyvista`, `numpy` |

---

### 2. Chemical Names, Identifiers & Databases
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Convert common/trade names or CAS numbers to structures | [**PubChem Name Resolver**](./Plugin-PubChem-Name-Resolver) | `pubchem_name_ressolver` | Online query to PubChem PUG REST API; loads 2D/3D structure directly into editor. | Internet connection |
| Look up formula, molecular weight and IUPAC name from PubChem | [**PubChem Structure Identifier**](./Plugin-PubChem-Structure-Identifier) | `pubchem_structure_identifier` | Fetches the formula, molecular weight and IUPAC name of a compound. | Internet connection |
| Convert IUPAC names to structures completely offline | [**OPSIN Name to Structure**](./Plugin-OPSIN-Name-to-Structure) | `opsin_name_to_structure` | Offline systematic IUPAC name-to-structure parser using OPSIN. | Java JRE, `py2opsin` |
| Generate printable synthesis data sheet with mass adducts | [**Compound Info Report**](./Plugin-Compound-Info-Report) | `compound_info_report` | Generates summary report with exact mass, formula, and adducts ($[M+H]^+$, $[M+Na]^+$, etc.). | Built-in |

---

### 3. 2D Drawing & Substituents
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Place common functional and protecting groups from a palette | [**Group Template**](./Plugin-Group-Template) | `group_template` | Searchable palette of 310+ standard substituent group abbreviations (Boc, Ts, TBS, etc.). | Built-in |
| Draw complete 2D reaction schemes with arrows and reagents | [**Reaction Sketcher**](./Plugin-Reaction-Sketcher) | `reaction_sketcher` | Dedicated toolbar adding reaction arrows, plus signs, text annotations, and PNG/SVG export. | Built-in |
| Place dummy atoms (`*`) for R-groups or coordination points | [**Dummy Atom Mode**](./Plugin-Dummy-Atom-Mode) | `dummy_atom_mode` | Adds a dummy atom tool (`*`) as a toolbar toggle for generic connection points. | Built-in |
| Propagate 2D modifications without losing existing 3D shape | [**Structural Updater**](./Plugin-Structural-Updater) | `structural_updater` | Applies 2D structural edits to 3D conformation without full stochastic re-embedding. | Built-in |
| Render 3D stereochemical depth cues on the 2D sketcher | [**3D Molecule on 2D**](./Plugin-3D-Molecule-on-2D) | `3d_molecule_on_2d` | Depth-fade coloring, rotation by dragging on the 2D canvas, and 3D-preserving `.mol` export. | Built-in |

---

### 4. 3D Conformation & Geometry Optimization
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Semiempirical quantum geometry optimization (GFN2-xTB) | [**xTB Optimizer**](./Plugin-xTB-Optimizer) | `xtb_optimizer` | GFN2-xTB / GFN1-xTB optimization via tblite/ASE on a background thread with live energy table. | `tblite`, `ase` |
| Universal force-field optimization for entire periodic table ($Z=1..118$) | [**PMEFF Plugin**](./Plugin-PMEFF) | `pmeff_plugin` | Self-contained universal force field with per-term energy decomposition and vibrational minimum check. | Built-in |
| GFN-xTB single points, optimization, frequencies and orbital plots inside MoleditPy | [**Tblite Calculator**](./Plugin-Tblite-Calculator) | `tblite_calculator` | GFN2/GFN1/IPEA1-xTB energies, charges, bond orders, vertical IP/EA, ALPB/GBSA solvation, optimization and IR frequencies, and molecular orbitals as 3D isosurfaces or cube files. | `tblite` (`ase` for optimization and frequencies) |
| Run ab initio HF or DFT optimization inside MoleditPy | [**PySCF Calculator**](./Plugin-PySCF-Calculator) | `pyscf_calculator` | Full in-app QM calculation suite: energy, GeomeTRIC geometry optimization, frequencies, and MOs. | `pyscf`, `geometric` |
| Resolve severe steric clashes and knotted ring systems | [**Complex Molecule Untangler**](./Plugin-Complex-Molecule-Untangler) | `complex_molecule_untangler` | Monte Carlo-based steric clash resolution algorithm that untangles crowded 3D structures. | Built-in |
| Search low-energy conformers of flexible molecules | [**Conformational Search**](./Plugin-Conformational-Search) | `conformational_search` | Generates multiple conformers using RDKit, minimizes them, and ranks them by energy. | Built-in |
| Snap alkyl/aliphatic chains to straight all-trans zig-zags | [**All-Trans Optimizer**](./Plugin-All-Trans-Optimizer) | `all-trans_optimizer` | Geometric tool setting non-cyclic chain dihedrals (C, N, O, P, S, Si) to anti-periplanar ($180^\circ$). | Built-in |
| Watch force-field relaxation interactively step-by-step | [**Step Optimizer**](./Plugin-Step-Optimizer) | `step_optimizer` | Interactive force-field relaxation showing coordinate evolution step-by-step with 3D animation. | Built-in |

---

### 5. 3D Coordinates & Editing
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Edit Cartesian coordinates $(x, y, z)$ in a spreadsheet table | [**XYZ Editor**](./Plugin-XYZ-Editor) | `xyz_editor` | Table-based editor for atom coordinates, symbols, ghost atoms, with 3D click picking and H-adjust. | Built-in |
| Modify bond lengths, orders, or create bonds by clicking in 3D | [**Bond Editor**](./Plugin-Bond-Editor) | `bond_editor` | Table-based bond editor: adjust bond lengths, change orders, kekulize; in 3D, click a bond to cycle its order and drag between atoms to bond them. | Built-in |
| Set per-atom formal charges and radical electrons | [**Charge Editor**](./Plugin-Charge-Editor) | `charge_editor` | Table editor with 3D click picking: set formal charge ($-4..+4$) and radical $e^-$ ($0..4$), tallies net charge & multiplicity ($2S+1$). | Built-in |
| Replace a selected atom with a functional group in 3D | [**3D Functional Group Replacer**](./Plugin-3D-Functional-Group-Replacer) | `functional_group_replacer_3d` | Click an atom in the 3D viewport to substitute it with a functional group while preserving neighbor positions. | Built-in |
| Detect rings and position NICS(0)/NICS(1) ghost probes | [**NICS Placer**](./Plugin-NICS-Placer) | `nics_placer` | Automatically finds aromatic ring centers and inserts Bq ghost atoms at $0\,\text{\AA}$ and $\pm 1.0\,\text{\AA}$ probe positions. | Built-in |
| Compute the HOMA aromaticity index of each ring from its bond lengths | [**HOMA Analyzer**](./Plugin-HOMA-Analyzer) | `homa_analyzer` | HOMA with EN/GEO per ring, labeled at the ring centers in 3D with optional gradient spheres and legend; ring list and bond lengths to CSV; warns on force-field geometries. | `pyvista` |
| Cleave crystal surface slabs with custom Miller indices $(hkl)$ | [**Slab Builder**](./Plugin-Slab-Builder) | `slab_builder` | Cuts surface slabs from CIFs along Miller indices $(hkl)$ with user-defined thickness, vacuum, and termination. | `numpy`, `rdkit` |

---

### 6. DFT & Quantum Chemistry Input Preparation
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Create advanced ORCA inputs with keywords and block editor | [**ORCA Input Generator Pro**](./Plugin-ORCA-Input-Generator-Pro) | `orca_input_generator_pro` | Validated ORCA keyword builder, method/basis presets, CPCM/SMD solvation, and coordinate block editor. | Built-in |
| Generate Gaussian input decks (`.gjf` / `.com`) with presets | [**Gaussian Input Generator Pro**](./Plugin-Gaussian-Input-Generator-Pro) | `gaussian_input_generator_pro` | Route section builder, memory/processor controls, solvent models, and multi-job step support. | Built-in |
| Generate clean PySCF Python execution scripts | [**PySCF Input Generator**](./Plugin-PySCF-Input-Generator) | `pyscf_input_generator` | Generates runnable PySCF scripts configured with methods, basis sets, and spin parameters. | Built-in |
| Prepare input files for GAMESS (US) | [**GAMESS Input Generator Pro**](./Plugin-GAMESS-Input-Generator-Pro) | `gamess_input_generator_pro` | Group builder for method, basis, job and properties, with live preview, presets and input loading. | Built-in |
| Prepare input files for MOPAC semi-empirical methods | [**MOPAC Input Generator**](./Plugin-MOPAC-Input-Generator) | `mopac_input_generator` | Generates MOPAC keyword headers (PM7, PM6, AM1) with coordinates and charge/mult flags. | Built-in |
| Prepare input files for Psi4 | [**Psi4 Input Generator**](./Plugin-Psi4-Input-Generator) | `psi4_input_generator` | Generates Psi4 input files with memory, threads, molecule, basis set and task. | Built-in |
| Prepare input files for NWChem | [**NWChem Input Generator**](./Plugin-NWChem-Input-Generator) | `nwchem_input_generator` | Generates structured NWChem input files with theory and basis set settings. | Built-in |
| Generate VASP inputs (POSCAR, INCAR, KPOINTS) | [**VASP Input Generator**](./Plugin-VASP-Input-Generator) | `vasp_input_generator` | Generates periodic VASP input sets from molecules in vacuum boxes or CIF crystal structures. | `numpy`, `rdkit` |
| Generate Quantum ESPRESSO pw.x input files | [**Quantum ESPRESSO Input Generator**](./Plugin-Quantum-ESPRESSO-Input-Generator) | `qe_input_generator` | Generates `pw.x` input files with vacuum padding, k-point sampling, and pseudopotential templates. | `numpy`, `rdkit` |
| Generate CP2K Quickstep input files | [**CP2K Input Generator**](./Plugin-CP2K-Input-Generator) | `cp2k_input_generator` | Prepares CP2K Quickstep inputs with cell parameters, GTH/MOLOPT pseudopotentials, and OT solver. | `numpy`, `rdkit` |
| Calculate ring strain energy via homodesmotic reactions | [**Strain Homodesmotic Reaction Generator**](./Plugin-Strain-Homodesmotic-Reaction-Generator) | `strain_homodesmotic_reaction_generator` | Classifies atom bonding environments and builds balanced homodesmotic reaction equations. | `scipy`, `numpy` |

---

### 7. Calculation Analysis & Output Visualization
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Analyze Gaussian output and FCHK files (frequencies, MOs, TD-DFT, NMR) | [**Gaussian Result Analyzer**](./Plugin-Gaussian-Result-Analyzer) | `gaussian_result_analyzer` | Reads `.log`/`.out`/`.fchk`/`.fch`: SCF trace, 3D molecular orbitals, IR spectra with normal-mode animation and GIF export, thermochemistry, TD-DFT, NMR. | `matplotlib`, `Pillow` |
| Parse ORCA outputs (SCF, orbital levels, TD-DFT UV-Vis) | [**ORCA Result Analyzer**](./Plugin-ORCA-Result-Analyzer) | `orca_result_analyzer` | Comprehensive ORCA post-processor: SCF energy trace, orbital diagrams, TD-DFT UV-Vis, and NMR shielding. | `matplotlib` |
| Plot 2D NICS shielding contours & 3D ICSS isosurfaces | [**ORCA NICS Analyzer**](./Plugin-ORCA-NICS-Analyzer) | `orca_nics_analyzer` | Analyzes NICS shielding tensors from ORCA outputs: 1D scan profiles, 2D contour maps, and 3D ICSS cubes. | `pyvista`, `matplotlib` |
| Map ESP onto electron density isosurface from two Cube files | [**Mapped Cube Viewer**](./Plugin-Mapped-Cube-Viewer) | `mapped_cube_viewer` | Maps property values (e.g. ESP) onto geometric isosurfaces (e.g. electron density) using two `.cube` files. | `pyvista`, `numpy` |
| Find bond critical points, bond paths and QTAIM charges | [**QTAIM Analyzer**](./Plugin-QTAIM-Analyzer) | `qtaim_analyzer` | Reads `.wfn`/`.wfx` of ORCA or Gaussian: bond, ring and cage critical points in 3D, 2D maps of ρ and ∇²ρ, atomic charges and delocalization indices. | `matplotlib` |
| Run Multiwfn analyses (ELF, bond orders, charges, ...) from MoleditPy | [**Multiwfn Console**](./Plugin-Multiwfn-Console) | `multiwfn_console` | Shows the menus of your installed Multiwfn as a searchable tree, runs them in a console, saves steps as recipes and opens the output files. | Multiwfn (installed separately) |
| Compare up to 4 Cube files simultaneously in 3D | [**Orbital Comparator**](./Plugin-Orbital-Comparator) | `orbital_comparator` | Loads up to 4 Cube files side-by-side or overlaid with independent color maps, isovalues, and opacities. | `pyvista`, `numpy` |
| Predict $^1\text{H}$ and $^{13}\text{C}$ NMR chemical shifts | [**NMR Predictor (nmrshiftdb2)**](./Plugin-NMR-Predictor-nmrshiftdb2) | `nmr_predictor_nmrshiftdb2` | Estimates $^1\text{H}$ and $^{13}\text{C}$ chemical shifts from bundled nmrshiftdb2 data and displays spectra. | Built-in |
| Predict HSQC, HMBC, COSY and NOESY correlation peaks | [**NMR 2D Predictor (nmrshiftdb2)**](./Plugin-NMR-2D-Predictor-nmrshiftdb2) | `nmr_2d_predictor_nmrshiftdb2` | Derives correlations from the 3D structure or a conformer ensemble and marks both nuclei of a peak in 3D. | Built-in |
| Simulate mass spectrometry molecular ion isotopic pattern | [**MS Spectrum Simulation Neo**](./Plugin-MS-Spectrum-Simulation-Neo) | `ms_spectrum_simulation_neo` | Simulates molecular ion peak isotopic distribution with Gaussian peak broadening. | Built-in |
| Detect Schoenflies point group symmetry and symmetrize 3D | [**Symmetry Analyzer**](./Plugin-Symmetry-Analyzer) | `symmetry_analyzer` | Detects point group symmetry ($C_{2v}$, $D_{3h}$, $O_h$, etc.) and refines/symmetrizes coordinates. | `pymatgen` |
| Align multiple conformations and calculate RMSD | [**Molecule Comparator**](./Plugin-Molecule-Comparator) | `molecule_comparator` | Aligns multiple structures in 3D space, calculates RMSD, and renders visual overlay with custom colors. | Built-in |

---

### 8. HPC & Cluster Job Management
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Submit jobs to remote clusters via SSH and monitor queues | [**Job Manager**](./Plugin-Job-Manager) | `job_manager` | Remote SSH client supporting SLURM, PBS, SGE, LSF, and local execution. Preconfigured command lines for ORCA, Gaussian, CP2K, GAMESS, MOPAC, NWChem, Psi4, PySCF, QE, VASP, and xTB. Supports job dependency chaining and timed hold. | Built-in |

---

### 9. Rendering, Styling & Ray-Tracing (Blender / POV-Ray)
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Configure PBR lighting, depth peeling, SSAO, and outlines | [**Advanced Rendering**](./Plugin-Advanced-Rendering) | `advanced_rendering` | Fine-grained rendering controls: PBR materials, depth peeling for translucent surfaces, eye-dome lighting, and outlines. | `pyvista` |
| Color specific atoms with custom RGB colors | [**Atom Colorizer**](./Plugin-Atom-Colorizer) | `atom_colorizer` | Select individual atoms in the 3D viewport and assign custom colors for presentations and figures. | Built-in |
| Color and style specific bonds | [**Bond Colorizer**](./Plugin-Bond-Colorizer) | `bond_colorizer` | Select bonds by index or atom pair and style their color. | Built-in |
| Overlay Van der Waals contact surface on 3D molecule | [**VDW Radii Overlay**](./Plugin-VDW-Radii-Overlay) | `vdw_radii_overlay` | Computes and displays merged Van der Waals atomic spheres as an interactive translucent overlay. | `pyvista` |
| Draw 3D dipole or property vector arrows | [**Vector Viewer**](./Plugin-Vector-Viewer) | `vector_viewer` | Renders 3D directional vector arrows with customizable magnitude, origin, and color. | `pyvista` |
| Align camera to exact axis views or bookmark viewpoints | [**Camera Position Setter**](./Plugin-Camera-Position-Setter) | `camera_position_setter` | Snaps camera to standard axes ($+X, -X, +Y, -Y, +Z, -Z$), sets exact azimuth/elevation, and saves viewpoints. | `pyvista` |
| Continuous turntable rotation of 3D molecule | [**Auto Rotator**](./Plugin-Auto-Rotator) | `auto_rotator` | Continuously orbits the camera around a selected Cartesian axis for exhibition and demonstration displays. | `pyvista` |
| Capture ultra-high-resolution (4K/8K) transparent PNGs | [**High Resolution Imager**](./Plugin-High-Resolution-Imager) | `high_res_imager` | Offscreen rendering capture supporting 2K, 4K, 8K resolutions and transparent background exports. | `pyvista` |
| Create animated GIFs from multi-frame MD trajectory XYZs | [**Animated XYZ Giffer**](./Plugin-Animated-XYZ-Giffer) | `animated_xyz_giffer` | Trajectory player with scrubbing slider, play/pause controls, and GIF recorder. | `Pillow` |
| Put a rotatable 3D model of the structure on a PowerPoint slide | [**Paste 3D to PowerPoint**](./Plugin-Paste-3D-to-PowerPoint) | `paste_3d_to_powerpoint` | Copies the 3D view (molecules, crystals, orbitals) as a native PowerPoint 3D model; add Turntable to spin it. Clipboard copy is Windows-only; `.glb` export elsewhere. | `pyvista` |
| Save the 3D view as a glTF model for Blender, web viewers or other 3D software | [**glTF Exporter**](./Plugin-glTF-Exporter) | `gltf_exporter` | Writes the 3D view (molecules, crystals, orbitals) as `.glb` or `.gltf` with its colors, transparency and camera. | `pyvista` |
| Render smooth $360^\circ$ rotating GIF animations | [**Rotation Giffer**](./Plugin-Rotation-Giffer) | `rotation_giffer` | Automatically orbits the camera $360^\circ$ around global/view axes to export seamless looping GIFs. | `Pillow` |
| Export Python script to build molecular mesh in Blender | [**Blender Export**](./Plugin-Blender-Export) | `blender_export` | Generates a clean Python script (`bpy`) that reconstructs atoms, bonds, and materials in Blender. | Built-in |
| Export stylized 3D models (cartoon, glass, low-poly) | [**Blender Export Pro**](./Plugin-Blender-Export-Pro) | `blender_export_pro` | Advanced stylized Blender export with real-time 3D style preview (cartoon, glass, clay, low-poly). | Built-in |
| Export scene for POV-Ray photorealistic ray-tracing | [**POV-Ray Export**](./Plugin-POV-Ray-Export) | `povray_export` | Generates `.pov` scene files with realistic lighting, shadows, and camera parameters for POV-Ray. | Built-in |

---

### 10. AI Assistants & Model Context Protocol (MCP)
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Chat about the molecule with Google Gemini (auto-context) | [**Chat with Molecule Neo (Gemini)**](./Plugin-Chat-with-Molecule-Neo-Gemini) | `chat_with_molecule_neo` | Interactive chat assistant automatically injecting SMILES and molecular descriptors into Google Gemini. | `google-genai` |
| Chat about the molecule with OpenAI ChatGPT | [**Chat with Molecule Neo (ChatGPT)**](./Plugin-Chat-with-Molecule-Neo-ChatGPT) | `chat_with_molecule_neo_chatgpt` | Interactive chat assistant powered by OpenAI API with molecular context injection. | `openai` |
| Chat with an offline, private local LLM (Ollama, LM Studio) | [**Chat with Molecule Neo (Local)**](./Plugin-Chat-with-Molecule-Neo-Local) | `chat_with_molecule_neo_local` | Connects to local OpenAI-compatible API servers for completely private, offline chemistry queries. | `openai` |
| Connect MoleditPy to Claude Desktop or AI coding agents | [**MCP Server**](./Plugin-MCP-Server) | `mcp_server` | Runs an embedded Model Context Protocol (MCP) server enabling AI assistants to inspect and edit structures. | Built-in |

---

### 11. Application Utilities, Scripting & Presets
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Install, update, and search plugins from official repository | [**Plugin Installer**](./Plugin-Plugin-Installer) | `plugin_installer` | Graphical plugin store connected to the official online registry for single-click installation and updates. | Built-in |
| Save and load customized settings presets | [**Settings Saver**](./Plugin-Settings-Saver) | `settings_saver` | Export, import, and manage setting presets (atom colors, rendering styles, layout) across sessions. | Built-in |
| Save timestamps, user name and file path in the project file | [**Metadata Saver**](./Plugin-Metadata-Saver) | `metadata_saver` | Hooks into project saves to store timestamp, username, OS, and file path for debugging and record-keeping. | Built-in |
| Open interactive Python REPL to inspect and script MoleditPy | [**Python Console**](./Plugin-Python-Console) | `console` | In-app Python interpreter with live runtime access to `mw` (MainWindow) and `mol` (current molecule). | Built-in |

---

### 12. Molecular Dynamics (GROMACS / LAMMPS / OpenMM)
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Build a periodic box: pack molecules, solvate with water and ions | [**MD System Builder**](./Plugin-MD-System-Builder) | `md_system_builder` | Cell, packing, solvation with ions and cell editing in one dock panel. | Built-in |
| Prepare a protein from a PDB file for MD | [**MD System Builder**](./Plugin-MD-System-Builder) | `md_system_builder` | **Prepare Protein**: hydrogens, histidine states, disulfides, termini and a report of the net charge, for Amber ff14SB. | Built-in |
| Assign force-field parameters to small molecules and proteins | [**Force Field Builder**](./Plugin-Force-Field-Builder) | `force_field_builder` | Bundled OpenFF Sage 2.3.0 (built-in SMIRNOFF engine) and Amber ff14SB; writes GROMACS, OpenMM, LAMMPS and `moleditpy-mdff`. | Built-in; optional `openff-toolkit`, `openmmforcefields`, `acpype`, AmberTools, `xtb` |
| Write a GROMACS input set (`.gro`/`.top`/`.mdp`) | [**GROMACS Input Generator**](./Plugin-GROMACS-Input-Generator) | `gromacs_input_generator` | Minimisation, equilibration and production `.mdp` files, index file and run scripts, with a live preview. | Built-in |
| Write a LAMMPS data file and `in.*` script | [**LAMMPS Input Generator**](./Plugin-LAMMPS-Input-Generator) | `lammps_input_generator` | Data file and matching run script, with a live preview and checks before saving. | Built-in |
| Write an OpenMM run script | [**OpenMM Script Generator**](./Plugin-OpenMM-Script-Generator) | `openmm_script_generator` | Self-contained Python script, PDB with the box and ForceField XML; proteins use OpenMM's `amber14-all.xml`. | Built-in; OpenMM needed only to run it |
| View a protein or a large solvated box and play back a trajectory | [**Large System Viewer**](./Plugin-Large-System-Viewer) | `large_system_viewer` | **Large System (Fast)** 3D style, ribbons, multi-frame PDB / GRO / XYZ / SDF playback. | MoleditPy installed with pip |
| Play a GROMACS XTC / TRR or a DCD trajectory | [**MD Trajectory Viewer**](./Plugin-MD-Trajectory-Viewer) | `md_trajectory_viewer` | Opens the trajectory with its GRO or PDB structure in the Large System Viewer; no GROMACS or MDAnalysis needed. | Large System Viewer 0.6.0+ |
| Analyse an MD trajectory (RDF, MSD, RMSD, density) | [**Trajectory Analysis**](./Plugin-Trajectory-Analysis) | `trajectory_analysis` | RDF, MSD and diffusion, RMSD/RMSF, radius of gyration, density profiles, per-frame energies; CSV and PNG export. | Built-in; optional `matplotlib` |

---

## Installing and Managing Plugins

- **Using Plugin Manager**: Go to **Plugin** $\rightarrow$ **Plugin Manager...** in MoleditPy to enable/disable plugins, view details, or search installed plugins with the search bar.
- **Using Plugin Installer**: Use [**Plugin Installer**](./Plugin-Plugin-Installer) (`plugin_installer`) to browse the official repository and install any missing plugin with a single click.
- For complete details, see [Using Plugins](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins) in the main application wiki.
