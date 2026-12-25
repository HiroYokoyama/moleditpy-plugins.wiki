# Plugin: Cube File Viewer Advanced

**Cube File Viewer Advanced** enhances volumetric Gaussian Cube file visualization with advanced post-processing effects, including physically based rendering (PBR), screen space ambient occlusion (SSAO) and depth peeling for transparent isosurfaces.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Cube_File_Viewer_Advanced`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.cube` / `.cub` files (drag-and-drop or `File ▸ Import`) + `Plugin ▸ Cube File Viewer Advanced` |
| Extra dependencies | None (uses RDKit, PyVista, NumPy, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening a cube file

The viewer opens `.cube` and `.cub` files and draws the isosurfaces with the same controls as the [Cube File Viewer](./Plugin-Cube-File-Viewer): isovalue, colors, opacity, style and **Data set**. Files can be up to 256 MiB and 10,000,000 grid points, and need complete atom and field data, finite coordinates and independent grid axes. Opening a cube asks before it replaces an unsaved structure. It also closes the viewer that is already open, also when another plugin or a script (for example through the MCP Server) opens it.

-----

## 2. Rendering options

**Advanced Rendering** has two tabs.

- **Scene**: **Env Texture** (a `.png` or `.jpg` image; the path must not contain spaces), **Shadows**, **Light Int**, **SSAO**, **Anti-Aliasing** and **EDL (Depth)**.
- **Orbital**: **Enable PBR** with **Metallic** and **Roughness**, **Silhouette**, and **Depth Peeling**, which draws overlapping transparent surfaces in the right order.

Depth peeling cannot be combined with shadows, SSAO or EDL: turning one on turns the other off.

**Preset** applies a set of settings. **Save** stores your own, and **Reset All Settings** returns to the defaults.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — standard fast Cube file viewer
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — PBR and SSAO for molecular structures
- [Plugin: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer) — scalar mapping across cube isosurfaces

-----

*This page documents **Cube File Viewer Advanced v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
