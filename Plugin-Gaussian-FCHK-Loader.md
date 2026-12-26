# Plugin: Gaussian FCHK Loader

> **Retired.** This plugin is no longer listed in the Plugin Installer. Use [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) instead; for an existing installation, the Plugin Installer shows it as the migration target. The page below is kept for reference.

**Gaussian FCHK Loader** opens Gaussian Formatted Checkpoint files (`.fchk`, `.fch`, `.fck`) and passes them to the Gaussian Freq Analyzer or the Gaussian MO Analyzer.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/_old/Gaussian_FCHK_Loader`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Gaussian FCHK Loader`, and opening `.fchk`, `.fch`, `.fck` files |
| Extra dependencies | None (uses PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening a checkpoint file

Open or drop a `.fchk`, `.fch` or `.fck` file. The loader takes these extensions before the two analyzers do, and chooses by which of them is installed:

- If both are installed, a dialog asks for **Frequency Analysis (IR/Vib)** or **MO Analysis (Orbitals)**.
- If only one is installed, it opens directly.
- If neither is installed, a warning appears.

Opening an analyzer replaces the analyzer panel that is already open. If a calculation is still stopping, wait for it to finish and try again. Errors on start are shown in a message.

-----

## 2. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer) — analyzes vibrational frequencies from `.fchk`
- [Plugin: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer) — visualizes molecular orbitals from `.fchk`
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) — configure Gaussian calculations

-----

*This page documents **Gaussian FCHK Loader v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
