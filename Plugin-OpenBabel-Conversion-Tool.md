# Plugin: OpenBabel Conversion Tool

**OpenBabel Conversion Tool** extends MoleditPy with universal file format support powered by [OpenBabel](http://openbabel.org/) (`pybel`), enabling drag-and-drop loading and exporting across over 100 chemical formats.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/OpenBabel_Conversion_Tool`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `File ▸ Export ▸ Export via OpenBabel...` (also hooks drag-and-drop & file open dialogs) |
| Extra dependencies | `openbabel` (PyPI or Conda `openbabel` package) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Massive chemical format support**: Seamlessly interfaces with OpenBabel's extensive driver list, supporting formats including PDB, CIF, InChI, SMILES, CML, Mol2, CDX, CDXML, GAMESS/Gaussian/ORCA/NWChem logs, and dozens more.
- **Transparent drag-and-drop**: Hooks MoleditPy's drag-and-drop pipeline. Dropping any OpenBabel-recognized format into the window automatically invokes the converter.
- **Multi-molecule selector**: When opening multi-structure files (e.g. trajectory files), an interactive list dialog lets you select which molecule to display. From MoleditPy 4.11.0 on, `.sdf` files are left to the app, which has its own selector; with older MoleditPy versions the plugin still handles them.
- **Format-aware export**: Export the currently open molecule to any chemical format supported by OpenBabel through `File ▸ Export ▸ Export via OpenBabel...`.
- **Cross-platform path handling**: Automatically works around Unicode/non-ASCII filepath limitations on Windows OpenBabel builds using temporary caching.

-----

## 2. Supported Formats Highlights

| Extension | Format Description |
| :--- | :--- |
| `.cml` | Chemical Markup Language |
| `.mol2` | Tripos Mol2 format |
| `.pdb` / `.ent` | Protein Data Bank coordinate files |
| `.sdf` | Structure-Data File (MoleditPy before 4.11.0 only; 4.11.0+ opens SDF with its own picker) |
| `.smi` / `.smiles` | Simplified Molecular Input Line Entry System |
| `.inchi` | IUPAC International Chemical Identifier |
| `.log` / `.out` | Quantum chemistry output logs (GAMESS, Q-Chem, NWChem) |

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: CIF Viewer](./Plugin-CIF-Viewer) — dedicated crystallographic information viewer
- [Plugin: Paste XYZ](./Plugin-Paste-XYZ) — quick coordinate pasting from clipboard
- [Plugin: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw) — direct clipboard paste from ChemDraw

-----

## Current behavior and data handling

Conversions run in an isolated helper process with a progress dialog. Cancel stops the helper, and a conversion times out after 30 seconds. Inputs/outputs are limited to 32 MiB, with at most 500 molecules and 10,000 atoms per molecule; split larger files before converting.

-----

*This page documents **OpenBabel Conversion Tool v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
