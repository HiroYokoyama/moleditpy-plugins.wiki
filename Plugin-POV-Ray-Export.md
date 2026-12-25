# Plugin: POV-Ray Export

**POV-Ray Export** exports molecular structures directly as Persistence of Vision Raytracer ([POV-Ray](http://www.povray.org/)) `.pov` scene files for professional, publication-quality ray-traced rendering.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/POV-Ray_Export`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Export to POV-Ray Scene...` |
| Extra dependencies | None for scene export (uses RDKit, NumPy, PySide6 from MoleditPy). POV-Ray is required only to render the resulting `.pov` file. |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key features

- **Camera**: the position, view direction, up vector, field of view and perspective or orthographic projection are taken from the 3D view.
- **Style**: the current style (ball and stick, CPK, stick or wireframe), radii, multiple-bond offsets, colors and background are written as spheres and cylinders.
- **Lighting**: the scene has radiosity, a soft area light and two weaker lights that follow the camera, with glossy, reflective finishes.
- **Every bond is exported**: dative (coordination) bonds read from MOL/SDF files, and zero-order or hydrogen bonds, are written as single cylinders, as MoleditPy's 3D view draws them. Aromatic circles are exported as rings. A 3D style of another plugin is written as ball and stick, with a message.

Export with `File ▸ Export ▸ Export to POV-Ray Scene...` or the **Export 3D** button's menu. The message after export shows a render command for your view size.

-----

## 2. Rendering a scene file

After exporting the `.pov` file from MoleditPy, render it using POV-Ray GUI or the command line:

```bash
# Recommended command-line high-quality antialiased render
povray +W1920 +H1080 +A0.01 +AM2 +R3 molecule.pov
```

Command-line flags explained:
- `+W` / `+H`: Output image width and height in pixels.
- `+A0.01`: Antialiasing threshold (lower = higher quality).
- `+AM2`: Adaptive sampling method 2 (supersampling).
- `+R3`: Recursive subdivision depth for antialiasing.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Blender Export](./Plugin-Blender-Export) — export to Blender Python script
- [Plugin: Blender Export Pro](./Plugin-Blender-Export-Pro) — advanced artistic Blender exporter
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — direct viewport capture

-----

*This page documents **POV-Ray Export v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
