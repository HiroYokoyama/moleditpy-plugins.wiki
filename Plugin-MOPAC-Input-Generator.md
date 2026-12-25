# Plugin: MOPAC Input Generator

**MOPAC Input Generator** prepares input files (`.mop` / `.dat`) for [MOPAC](http://openmopac.net/) semi-empirical calculations from the molecule in MoleditPy, with task templates, a keyword line, presets and an editable preview.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Mopac_Input_Generator`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ MOPAC Input Generator...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Settings

- **Template**: fills the keyword line with a starting point. Choose Optimization (PM7, PM6 or AM1), Single Point (PM7, `1SCF`), Thermodynamics (PM7) or Transition State (PM7 `TS`).
- **Keywords**: the first line, `PM7 PRECISE` by default. Type any other method or MOPAC keyword here, for example `PM6-D3H4`, `EPS=78.4` (COSMO solvent) or `GEO-OK`.
- **Disable Symmetry (NOSYM)**, plus the **Title** and **Comment** lines.
- **Charge and multiplicity** are taken from the molecule. Set them with their own controls: they replace any `CHARGE`, `MS` or spin-state words in the keyword line. An open shell gets `UHF` unless you give `UHF`, `RHF` or `C.I.` yourself. High-spin `RHF` needs `C.I.`, and `UHF` cannot be combined with `RHF` or `C.I.`.

The thermochemistry template writes two jobs: a `PM7 PRECISE` optimization, then `PM7 PRECISE OLDGEO FORCE THERMO` on its result.

-----

## 2. Preview, presets and saving

- The preview is editable. Changing a setting or pressing **Reset/Refresh Preview** rebuilds it, so edit by hand last.
- **Save New...** stores the keywords, title, comment and NOSYM choice under a name; **Delete** removes a preset. No preset is applied when the dialog opens.
- **Save Input File...** suggests the open file's name with `.mop`, or `mopac_job.mop`.
- With [Job Manager](./Plugin-Job-Manager) installed, **Submit to Cluster...** saves the file if needed, hands it to Job Manager and closes the dialog.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) — GAMESS input generation
- [Plugin: PySCF Input Generator](./Plugin-PySCF-Input-Generator) — PySCF script generator
- [Plugin: Job Manager](./Plugin-Job-Manager) — submit MOPAC calculations to local queues or HPC clusters

-----

*This page documents **MOPAC Input Generator v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
