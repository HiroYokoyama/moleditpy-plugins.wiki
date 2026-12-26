# Plugin: Multiwfn Console

**Multiwfn Console** drives the [Multiwfn](http://sobereva.com/multiwfn) installed on your computer. It shows the menus of that Multiwfn as a searchable tree, runs it in a console, keeps the steps of a run as a recipe for other files, and opens the output files in MoleditPy. Multiwfn is not included.

| | |
| :--- | :--- |
| Repository | [`moleditpy_multiwfn_console`](https://github.com/HiroYokoyama/moleditpy_multiwfn_console) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Analysis ▸ Multiwfn Console...` |
| Extra dependencies | None beyond MoleditPy; Multiwfn itself is installed separately |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Usage

1. Choose `Analysis ▸ Multiwfn Console...` and set the Multiwfn executable, an input file and, if you like, an output folder. An empty input field takes the file open in MoleditPy when Multiwfn reads that type; the file on disk is used, without unsaved edits. You can also drop an input file anywhere on the window.
2. The main menu and its submenus are read from your Multiwfn and shown as a tree. Type in the search field to filter it. Deeper menus are read, and can then be found, once you open their option.
3. Double-click an option to run Multiwfn up to it, then answer its questions in the console. **Finish** lets Multiwfn end; **Stop** ends it at once.
4. Select an output file and press **Open in MoleditPy**. File types other than XYZ, MOL and SDF need a plugin that opens them, such as [Cube File Viewer](./Plugin-Cube-File-Viewer) for `.cub` files.

The options offered depend on the input file. No menu is built into the plugin or stored on disk, so a new Multiwfn version shows its own menus.

| Text beside an option | Meaning |
| :--- | :--- |
| *runs at once* | Starts without asking anything further |
| *asks for input* | Expects an answer in the console |
| *not available for this file* | The input file lacks the data it needs |
| *may open a window: run it* | Not read ahead, because Multiwfn may show its own window |

-----

## 2. Recipes

**Save Steps...** keeps the steps of a run under a name, and **Run** repeats them on the current input file. A recipe finds each option by its text, not its number. When an option is missing from the menu, or an answer would choose an option by mistake, nothing is sent and you continue by hand.

Recipes and paths are stored in `settings.json`, which the Plugin Installer keeps when it updates the plugin.

-----

## 3. Output and crashes

Each run has its own folder with a copy of the input file, the output files, `CITATIONS.txt` and `multiwfn_console.log`. The log records the versions, the command and everything typed and printed; **Open Log** shows it.

Multiwfn runs as a separate process. If it crashes, MoleditPy keeps running and the log and files written so far stay, though they may be incomplete.

Multiwfn's own windows are shown. **Suppress most Multiwfn windows** holds back most of them, but some functions open one even so. MoleditPy stays usable meanwhile. Leave such a window with its **RETURN** button: closing it with X ends Multiwfn.

-----

## 4. Citation

Cite both Multiwfn and this plugin. Multiwfn asks for its two papers whenever it is used, and for further papers with many of its functions:

- T. Lu, F. Chen, *J. Comput. Chem.* **33**, 580–592 (2012), [doi:10.1002/jcc.22885](https://doi.org/10.1002/jcc.22885)
- T. Lu, *J. Chem. Phys.* **161**, 082503 (2024), [doi:10.1063/5.0216272](https://doi.org/10.1063/5.0216272)
- H. Yokoyama, Multiwfn Console for MoleditPy, Zenodo (2026), [doi:10.5281/zenodo.25656929](https://doi.org/10.5281/zenodo.25656929)

**Please cite** in the window lists the papers Multiwfn showed during the run. The list can be incomplete: check `How to cite Multiwfn.pdf`, which comes with Multiwfn. The plugin is independent of Multiwfn, and its author has not reviewed or endorsed it.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — opens the cube files Multiwfn writes
- [Plugin: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer) — colors one cube file by another, such as ESP on the electron density
- [Plugin: Molden Analyzer](./Plugin-Molden-Analyzer) — orbitals and densities from Molden files without Multiwfn

-----

*This page documents **Multiwfn Console v0.1.3**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
