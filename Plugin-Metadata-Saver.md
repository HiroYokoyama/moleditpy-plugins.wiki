# Plugin: Metadata Saver

**Metadata Saver** captures debug, environment, and provenance metadata (timestamp, file paths, username, hostname, OS, installed plugins, and custom notes) and embeds it inside `.pmeprj` project files.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Metadata_Saver`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Settings ▸ Metadata Saver...` (hooks project save/load) |
| Extra dependencies | None (standard Python library & PySide6) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

> [!WARNING]
> Captured metadata includes personal and environment information (such as your OS username, machine hostname, and local absolute file paths). **Do not share project files containing this metadata with anonymous or untrusted parties.**

-----

## 1. Supported Metadata Fields

The settings dialog allows you to select which fields are collected upon saving:

| Field Key | Label | Description |
| :--- | :--- | :--- |
| `saved_at` | Save Timestamp | ISO 8601 UTC datetime of when the project was saved |
| `saved_path` | Save File Path | Full absolute filepath on the host filesystem |
| `username` | Username | Operating system login name |
| `hostname` | Hostname | Machine network hostname |
| `os_name` | OS Name | OS kernel name (Windows, Linux, Darwin) |
| `os_version` | OS Version | OS kernel build and version string |
| `os_release` | OS Release | Release identifier (e.g. 10, 11, Ubuntu 22.04) |
| `machine` | Machine Architecture | CPU architecture (AMD64, x86_64, arm64) |
| `platform_full` | Full Platform String | Comprehensive OS platform identification |
| `python_version` | Python Version | Running Python interpreter version |
| `app_version` | App Version | Version of MoleditPy |
| `installed_plugins`| Installed Plugins | Comma-separated list of installed plugins & versions |
| `note` | Custom Note | User-defined freeform text note attached to the save |

-----

## 2. Typical Workflow

**Enable Metadata Saver** is on by default, so metadata is added to every project you save once the plugin is installed. All fields are on except **Installed Plugins** and **Custom Note**.

1. Open `Settings ▸ Metadata Saver...`.
2. Tick the fields to record, or turn off **Enable Metadata Saver (capture metadata on every Save)** to record nothing.
3. Optionally tick **Custom Note** and enter a note.
4. Press **Preview current capture** to check what would be embedded.
5. Press **Save Settings**. The settings are stored in `metadata_saver.json` next to the plugin.
6. Save the project (`Ctrl+S` or `File ▸ Save`). The selected metadata is written into the `.pmeprj` file.

When you open a project, the **Metadata in current project** box in the dialog shows what it contains. **Silence privacy notice in console on save** hides the console message.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Settings Saver](./Plugin-Settings-Saver) — manage preset visual and operational configurations
- [Plugin: Encrypted Project](./Plugin-Encrypted-Project) — password-protected encrypted storage

-----

*This page documents **Metadata Saver v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
