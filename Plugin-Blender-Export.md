# Plugin: Blender Export

**Blender Export** generates clean, self-contained Python scripts for [Blender](https://www.blender.org/) (`bpy`) that reconstruct MoleditPy's current 3D molecular model as a ball-and-stick scene, requiring no Blender installation on the local machine.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Blender_Export`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Export to Blender Script...` |
| Extra dependencies | None (uses RDKit, NumPy, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Script-based export without Blender dependencies

- **Independent generation**: Operates purely by generating a `.py` script text file; MoleditPy never imports Blender modules.
- **Ready to render**: Open Blender, load the script in the Scripting tab, and run it. It builds UV sphere meshes for atoms, cylinder meshes for bonds, assigns CPK-colored Principled BSDF materials, sets up camera framing, and creates three-point studio lights.
- **Every bond is exported**: dative (coordination) bonds read from MOL/SDF files, and zero-order or hydrogen bonds, are written as single-bond cylinders, as MoleditPy's 3D view draws them. Only double and triple bonds get multiple cylinders. Colors match the 3D view, and aromatic circles are exported as rings. A 3D style of another plugin is written as ball and stick, with a message (2026.12.24). Running the script deletes the objects of the open scene; set `CLEAR_SCENE = False` to keep them. Orthographic pictures made with 2026.11.20 or earlier can be cut off at the top and bottom.
- **Distinction from Blender Export Pro**: This bundled plugin creates clean, classical scientific ball-and-stick models, whereas the separate [Blender Export Pro](./Plugin-Blender-Export-Pro) plugin provides 36 artistic deformation styles (origami, glass, claymation, neon) and in-app live preview.

-----

## 2. Rendering in Blender

Run the generated script headlessly from any command line with Blender:
```bash
blender --background --python molecule_render.py --render-output //output_frame --render-format PNG -f 1
```

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Blender Export Pro](./Plugin-Blender-Export-Pro) — advanced artistic Blender exporter
- [Plugin: POV-Ray Export](./Plugin-POV-Ray-Export) — export to POV-Ray scene files
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — direct viewport capture

-----

*This page documents **Blender Export v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
