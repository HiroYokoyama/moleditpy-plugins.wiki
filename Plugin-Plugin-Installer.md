# Plugin: Plugin Installer

**Plugin Installer** manages plugins for MoleditPy. It installs, updates and deletes plugins from the online registry, shows missing dependencies and tells you about new MoleditPy releases.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Plugin_Installer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Plugin Installer...` (pinned above the first menu divider) |
| Extra dependencies | None (uses PySide6 and standard Python library) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## Install from the command line

Run this in a terminal where `moleditpy` is available. The command downloads Plugin Installer from GitHub Pages, then asks for confirmation before installing it. Review the displayed metadata and type `y` to proceed. After the install command completes successfully, the downloaded `plugin_installer.py` is deleted. Start or restart MoleditPy afterward.

**Windows — PowerShell:**

```powershell
curl.exe -fL "https://hiroyokoyama.github.io/moleditpy-plugins/plugins/Plugin_Installer/plugin_installer.py" -o plugin_installer.py; if ($LASTEXITCODE -eq 0) { moleditpy --install-plugin .\plugin_installer.py; if ($LASTEXITCODE -eq 0) { Remove-Item -LiteralPath .\plugin_installer.py } }
```

**Linux / macOS / WSL — Bash or Zsh:**

```sh
curl -fL "https://hiroyokoyama.github.io/moleditpy-plugins/plugins/Plugin_Installer/plugin_installer.py" -o plugin_installer.py && moleditpy --install-plugin ./plugin_installer.py && rm -- ./plugin_installer.py
```

### Using `python -m`

If you launch MoleditPy as a Python module, replace `moleditpy --install-plugin` in these commands with `python -m moleditpy --install-plugin` (or `python3 -m moleditpy --install-plugin` on Linux/macOS). Use the Python environment where MoleditPy is installed. The confirmation and downloaded-file cleanup work the same way, including in the automatic-confirmation commands below.

### Automatically answer `y`

These commands answer `y` automatically. We recommend reviewing the displayed metadata and confirming manually with the commands above; use automatic confirmation after checking the download source and plugin contents.

**Windows — PowerShell:**

```powershell
curl.exe -fL "https://hiroyokoyama.github.io/moleditpy-plugins/plugins/Plugin_Installer/plugin_installer.py" -o plugin_installer.py; if ($LASTEXITCODE -eq 0) { 'y' | moleditpy --install-plugin .\plugin_installer.py; if ($LASTEXITCODE -eq 0) { Remove-Item -LiteralPath .\plugin_installer.py } }
```

**Linux / macOS / WSL — Bash or Zsh:**

```sh
curl -fL "https://hiroyokoyama.github.io/moleditpy-plugins/plugins/Plugin_Installer/plugin_installer.py" -o plugin_installer.py && printf 'y\n' | moleditpy --install-plugin ./plugin_installer.py && rm -- ./plugin_installer.py
```

-----

## 1. Using the installer

1. Open `Plugin ▸ Plugin Installer...`.
2. The table lists plugins in alphabetical order with their installed and latest versions and a status. Use **Search** to filter by name or author.
3. Click **Install**, **Update** or **Reinstall** in the row. Double-click a row for details: author, description, version, license, supported MoleditPy, Python and OS, and dependencies.
4. Close the installer. New and updated plugins are then loaded.

The statuses are *Not Installed*, *Up to date*, *Update Available*, *Newer* (your copy is newer than the registry), *Incompatible*, *Disabled*, *Stale* and *Not in Registry*. Disabled plugins are listed too.

**Update All** updates every out-of-date plugin, and **Refresh** reads the registry again. The top of the window shows your MoleditPy version and the latest one on PyPI. When a newer one exists, **Copy upgrade command** appears.

**Check for updates at startup** turns the startup check on or off. The installer asks once whether to enable it, and tells you only when something can be updated.

### Dependencies

The details window shows which required and optional packages are installed. **Copy install command** and **Copy optional install command** copy a `pip install` command for the missing ones. Installing a new plugin with missing required packages asks for confirmation. Optional packages never block an install. Dependencies can have license terms different from the plugin's.

### Compatibility and safety

- If a plugin does not support your MoleditPy, Python or OS, the installer warns you and asks before continuing.
- Downloads are checked against the registry's SHA256 checksum. A mismatch stops the install. If the registry has no checksum, you are asked first.
- Updating a folder plugin keeps its `settings.json`. A failed update restores the previous installation and settings.
- Downloads are limited to 100 MiB, and extracted archives to 256 MiB and 10,000 entries.

### Retired plugins

An installed plugin that has been retired from the registry is shown as **Stale**, or **Stale (Disabled)**. Its tooltip and details name the replacement if the registry records one. Stale plugins are left out of **Update All**. You can still reinstall or delete them yourself (**Delete Plugin** in the details window). Nothing is migrated automatically.

-----

## Command line (MoleditPy 5.3.2+)

From MoleditPy 5.3.2, the installer also runs without opening the editor. It uses the same registry, compatibility rules, SHA256 check and install steps as the dialog.

```sh
moleditpy -r plugin_installer list              # installed plugins and their status
moleditpy -r plugin_installer list --all        # also plugins that are not installed
moleditpy -r plugin_installer check             # MoleditPy and plugin updates
moleditpy -r plugin_installer update --all      # update every out-of-date plugin
moleditpy -r plugin_installer update xyz_editor # update named plugins
moleditpy -r plugin_installer install pyscf_calculator
```

| Command | What it does |
| :--- | :--- |
| `list [--all] [--json]` | Name, registry id, installed and latest version, and status — the same statuses as the dialog (*Update Available*, *Up to date*, *Stale*, *Disabled*, …). |
| `check [--json] [--exit-code]` | Reports a newer MoleditPy on PyPI, plugins with updates, and stale plugins with their replacement. `--exit-code` exits with `1` when anything can be updated. |
| `update PLUGIN... \| --all` | Updates installed plugins. `--all` takes every plugin marked *Update Available*, disabled ones included and stale ones left out. A named plugin that is up to date is skipped unless `--reinstall` is given. |
| `install PLUGIN...` | Installs plugins that are not installed yet, and lists missing dependencies with a `pip install` command. |

- A plugin is named by its registry id (the `Id` column of `list --all`) or by its name, in any case; quote names with spaces.
- `update` and `install` list what they will do and ask `Proceed? [y/N]`. `-y` / `--yes` answers yes; without a terminal they refuse to run unless `--yes` is given. `--dry-run` only lists.
- A plugin that requires another MoleditPy, Python or OS is skipped with the reason; `--force` installs it anyway. A registry entry without a SHA256 checksum is refused unless `--allow-unverified` is given. A checksum mismatch always stops that plugin.
- Exit status: `0` success or nothing to do, `1` a plugin failed, was skipped or the confirmation was declined, `2` a usage error, `3` the registry could not be fetched or MoleditPy is older than 5.3.2.
- An editor that is already running keeps the plugin code it loaded; restart MoleditPy after updating.
- If you launch MoleditPy as a Python module, use `python -m moleditpy -r plugin_installer ...`.

-----

## 2. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Python Console](./Plugin-Python-Console) — embedded interactive scripting
- [Plugin: Settings Saver](./Plugin-Settings-Saver) — manage configuration presets

-----

*This page documents **Plugin Installer v2026.12.16**, and was last updated on 2026-12-16. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
