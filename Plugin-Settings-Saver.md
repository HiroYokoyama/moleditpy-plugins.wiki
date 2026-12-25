# Plugin: Settings Saver

**Settings Saver** keeps named presets of your MoleditPy settings and can store settings inside a project file.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Settings_Saver`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Settings ▸ Presets...` |
| Extra dependencies | None (standard Python library & PySide6) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Presets

Open `Settings ▸ Presets...`.

- **Save New...**: saves the current settings as a preset.
- **Load Preset** (or double-click): applies the selected preset immediately.
- **Edit...**: renames a preset and edits its keys and values. Unchecked keys are skipped when the preset is loaded.
- **Delete**: removes the selected preset.
- **Export...** / **Import...**: saves the selected preset or all presets as JSON, and reads them back.

Presets are stored in `settings_saver.json` next to the plugin.

-----

## 2. Project settings

- **Save Settings to Project (This Project Only)**: stores the current settings in the `.pmeprj` file when you save it. While this is on, your own settings file is not overwritten.
- **Default: Always enable for new projects**: turns the option above on for every new project.
- **Set as Global Default** (available while project saving is on): overwrites your `settings.json` with the current settings, after a confirmation.

Opening a project with embedded settings applies them. A new document restores your own settings.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Metadata Saver](./Plugin-Metadata-Saver) — track project provenance and notes
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — PBR lighting and shadow presets
- [Plugin: Atom Colorizer](./Plugin-Atom-Colorizer) — custom elemental palette overrides

-----

*This page documents **Settings Saver v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
