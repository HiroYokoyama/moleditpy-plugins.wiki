# Plugin: Open Babel Optimizer

Optimize an existing 3D structure with MMFF94s, MMFF94, UFF, GAFF or Ghemical. The plugin preserves the atom list and connectivity; it does not perform the editor's ordinary conversion or Direct mode. GAFF and Ghemical refuse molecules with bonds or atoms they have no parameters for.

| | |
| :--- | :--- |
| Repository | [moleditpy_openbabel_optimizer](https://github.com/HiroYokoyama/moleditpy_openbabel_optimizer) |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| Plugin license | GPL-2.0-or-later |
| Engine dependency | `openbabel>=3.2.1,<3.3` |
| Menu | **Optimize 3D**; configuration under **Settings → Open Babel Optimizer...** |

Install the release ZIP through **Plugin Manager**. Install Open Babel in the Python interpreter used by the engine:

```sh
python -m pip install "openbabel>=3.2.1,<3.3"
```

For a pip-installed editor, the engine uses the current interpreter by default. For a portable Windows executable or macOS app bundle, select a separate Python installation in the plugin settings. `MOLEDITPY_OPENBABEL_PYTHON` can also specify its absolute path.

The force fields are listed with the other methods of **Optimize 3D** (right-click the button to choose one). In **Settings → Open Babel Optimizer...**, set the **Python** executable and **Maximum iterations** (default 1000).

Open Babel runs in a separate process. Cancel terminates that process; failed calculations or invalid optimization results leave the molecule unchanged. A force field must have suitable parameters for the selected molecule. GAFF and Ghemical have no parameters for free ions or lone atoms, so their positions are only rough; use MMFF94 or UFF if they matter.

When replacing an old installation, uninstall `openbabel-wheel` before installing `openbabel`, because they share an import namespace.

[Official Plugins](./Official-Plugins) · [日本語](./Plugin-Open-Babel-Optimizer-JP)

*This page documents **Open Babel Optimizer v1.0.2**, and was last updated on 2026-12-23.*
