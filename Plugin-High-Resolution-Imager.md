# Plugin: High Resolution Imager

**High Resolution Imager** saves a picture of MoleditPy's 3D view at a size you choose, independent of your screen size.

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

## 1. Taking a screenshot

Choose `File ▸ Export ▸ High Resolution Screenshot...`. It is also in the **Export 3D** button's menu.

- **Width** and **Height**: 100 to 20000 pixels (1920 × 1080 by default), or the presets **2K (1080p)**, **4K (2160p)** and **8K (4320p)**. Very large sizes can fail for lack of graphics memory.
- The picture uses the current viewing direction. If it is narrower in shape than the 3D pane, the view is widened so that nothing is cut off at the sides.

-----

## 2. Background and formats

- **Transparent Background** (default): PNG and TIFF files are transparent. Other formats get a white background.
- **Current Background**, or **Custom Color** picked with **Select Color**.
- Formats: PNG, JPEG, BMP, TIFF and SVG. An SVG file has the chosen size but holds a bitmap, not vector shapes.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Rotation Giffer](./Plugin-Rotation-Giffer) — export animated rotating GIFs
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — PBR shading and ambient occlusion
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — reproducible camera angles

-----

*This page documents **High Resolution Imager v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
