# Plugin: Advanced Rendering

**Advanced Rendering** adds PBR atoms, lighting control and post-processing effects such as ambient occlusion and shadows to MoleditPy's 3D view.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Advanced_Rendering`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Settings ▸ Advanced Graphics Settings` (and selectable 3D rendering styles) |
| Extra dependencies | None (uses PyVista, PySide6, NumPy from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Styles and settings window

The plugin adds four 3D styles to the 3D style selector: **Ball & Stick**, **CPK**, **Wireframe** and **Stick**, each with **(Advanced Rendering)** after the name. The effects below work in these styles. The only exception is anti-aliasing.

Open the settings with `Settings ▸ Advanced Graphics Settings`.

-----

## 2. Scene tab

- **Env Texture**: **Browse...** loads an image (PNG, JPEG or HDR) that lights PBR surfaces. **X** removes it. Without a texture, PBR surfaces look flat gray.
- **Enable Shadows**, **SSAO (Ambient Occlusion)** and **Eye Dome Lighting**.
- **Depth Peeling**: fixes the drawing order of overlapping transparent surfaces. It cannot be combined with shadows, SSAO or Eye Dome Lighting; turning one on turns the other off.
- **Anti-Aliasing (MSAA)**.
- **Lighting**: **Intensity**, **Azimuth** and **Elevation** of one main light that follows the camera.

-----

## 3. Atoms tab

Tick **Enable Atom PBR**, then set **Metallic** and **Roughness**. These apply to the whole 3D scene while an Advanced Rendering style is active.

-----

## 4. Presets

**Save** stores the current settings under a name, and **Del** removes a saved preset. **Default** is built in and cannot be overwritten. Settings and presets are kept in `advanced_graphics_settings.json` next to the plugin.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — export high-resolution screenshots
- [Plugin: Blender Export Pro](./Plugin-Blender-Export-Pro) — stylized raytraced rendering in Blender

-----

*This page documents **Advanced Rendering v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
