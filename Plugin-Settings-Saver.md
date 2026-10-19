# Plugin: Settings Saver

**Settings Saver** manages, saves, loads, and exports multiple configuration presets for MoleditPy (such as rendering styles, color maps, bond parameters, and calculation defaults) and supports embedding settings directly into project files.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Settings_Saver`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Settings ▸ Presets...` |
| Extra dependencies | None (standard Python library & PySide6) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Named Preset Library**:
  - Save current viewport and application settings under custom preset names (e.g., "Publication High-Contrast", "Presentation Dark", "Compact Ball-and-Stick").
  - Switch between presets with one click, applying all changes live without restarting the application.
- **Embedded Project Mode**:
  - Embed custom visual presets directly into individual `.pmeprj` files so that anyone opening the project sees the exact styling intended by the author.
  - Optional "Always save settings to project" mode prevents overwriting global user preferences when opening project-specific files.
- **Import & Export**:
  - Export presets as standalone JSON files to share with colleagues or synchronize across computers.
- **Fine-grained settings inspector**:
  - Inspect individual keys, values, and types in a detailed settings table.

-----

## 2. Typical Workflow

1. Adjust your desired visual settings in MoleditPy (e.g. background color, atom radii, bond thickness).
2. Open `Settings ▸ Presets...`.
3. Click **Save Current as Preset...** and give it a memorable name.
4. To apply a saved preset later, select it from the list and click **Load Preset**.
5. (Optional) Check **Embed in Project** before saving the project file.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Metadata Saver](./Plugin-Metadata-Saver) — track project provenance and notes
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — PBR lighting and shadow presets
- [Plugin: Atom Colorizer](./Plugin-Atom-Colorizer) — custom elemental palette overrides

-----

*This page documents **Settings Saver v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
