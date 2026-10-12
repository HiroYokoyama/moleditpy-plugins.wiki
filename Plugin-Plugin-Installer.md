# Plugin: Plugin Installer

**Plugin Installer** is the built-in package and extension manager for MoleditPy. It checks the online registry for plugin updates, allows one-click installations, provides dependency verification, and monitors host application releases.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Plugin_Installer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugin ▸ Plugin Installer...` (pinned above the first menu divider) |
| Extra dependencies | None (uses PyQt6 and standard Python library) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Online registry synchronization**:
  - Fetches the official `REGISTRY/plugins.json` asynchronously in a background thread without blocking the user interface.
  - Compares currently installed plugin versions against the remote registry to highlight available updates.
- **Dependency verification & one-click commands**:
  - Automatically parses required dependencies and optional dependencies for every plugin.
  - Detects missing packages using Python's `importlib.metadata`.
  - Provides a **Copy install command** button generating safe `pip install ...` commands for missing dependencies.
- **Compatibility protection**:
  - Evaluates application version specifiers (e.g. `>=4.0.0, <5.0.0`) and operating system constraints (Windows, macOS, Linux, WSL).
  - Flags incompatible plugins before installation to prevent broken states.
- **Automatic update checks**:
  - Configurable startup check that alerts the user when new plugin versions or MoleditPy core updates are published on PyPI.
- **Batch updates**:
  - One-click update for all out-of-date plugins with progress indicators.

-----

## 2. Typical Workflow

1. Open `Plugin ▸ Plugin Installer...`.
2. Browse the table of available plugins categorized by status: *Up to date*, *Update available*, or *Not installed*.
3. Click any row to view full metadata: author, description, tags, version, and required dependencies.
4. Click **Install** or **Update** on any plugin.
5. If missing dependencies are detected, click **Copy install command** to install them in your terminal.
6. Newly installed plugins are automatically discovered and loaded when closing the installer dialog.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Python Console](./Plugin-Python-Console) — embedded interactive scripting
- [Plugin: Settings Saver](./Plugin-Settings-Saver) — manage configuration presets

-----

## Current behavior and data handling

Disabled plugins remain visible in the installed-plugin list. A project-page button opens the plugin's HTTP(S) project URL, and ZIP download URLs may include query strings or fragments. Failed folder-plugin updates restore the previous installation and settings; dependency entries cannot inject pip command options. Downloads are limited to 100 MiB, and extracted archives to 256 MiB and 10,000 members, with unsafe paths and symbolic links rejected.

-----

*This page documents **Plugin Installer v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
