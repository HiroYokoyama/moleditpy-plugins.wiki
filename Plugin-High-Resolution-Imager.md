# Plugin: High Resolution Imager

**High Resolution Imager** captures publication-ready screenshots of MoleditPy's 3D molecular viewport at arbitrary user-defined resolutions (up to 4K, 8K, or print-DPI standards) independent of your computer monitor's physical dimensions.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/High_Resolution_Imager`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ High Resolution Screenshot...` |
| Extra dependencies | None (uses PyVista, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Offscreen supersampled rendering

- **Monitor-independent resolution**: Render 3D images at dimensions far exceeding physical display boundaries (e.g. $3840 \times 2160$, $7680 \times 4320$, or 300/600 DPI print resolutions) using PyVista off-screen rendering buffers.
- **Aspect ratio preservation**: Locks the current camera viewpoint, field-of-view, and perspective projection so the exported image exactly frames what is seen on screen.

-----

## 2. Image export options

- **Transparent background**: Export PNG images with clean alpha channel transparency, ready for immediate inclusion into journal manuscripts, PowerPoint slides, or posters.
- **Format support**: Save directly to PNG, JPEG, TIFF, or BMP. JPEG and BMP have no transparency and get a white background when it is selected (2026.12.23; before, JPEG export failed with the default background). An SVG file has the chosen size but still contains a bitmap. Pictures narrower than the 3D view are no longer cut at the sides (2026.12.24).
- **Antialiased edges**: High-resolution supersampling naturally smooths atomic silhouettes and specular highlights.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Rotation Giffer](./Plugin-Rotation-Giffer) — export animated rotating GIFs
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — PBR shading and ambient occlusion
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — reproducible camera angles

-----

*This page documents **High Resolution Imager v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
