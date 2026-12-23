# Plugin: Paste 3D to PowerPoint

**Paste 3D to PowerPoint** copies the MoleditPy 3D view to the clipboard as a **native PowerPoint 3D model**. Press Ctrl+V in PowerPoint and the structure arrives as a model that can be rotated on the slide. Add PowerPoint's Turntable animation and it spins during the slide show. It works offline, needs no add-in when presenting and does not drive PowerPoint.

> [!WARNING]
> **Upgrade to v1.0.2 if you used v1.0.1 or earlier.** Earlier versions pasted and exported color-mapped surfaces (mapped ESP surfaces, NICS planes and probe spheres) in one flat color, without a message. Make such slides and files again.

| | |
| :--- | :--- |
| Repository | [`moleditpy_paste_3d_to_powerpoint`](https://github.com/HiroYokoyama/moleditpy_paste_3d_to_powerpoint) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL (the clipboard copy is Windows-only; see §5) |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Export ▸ Copy 3D to PowerPoint`, `Export ▸ Export 3D Scene as glTF (.glb)...`, `Settings ▸ Paste 3D to PowerPoint...` |
| Extra dependencies | None beyond MoleditPy (NumPy, PyVista, PySide6) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it exports

The plugin takes whatever the 3D view shows, so it works with other plugins without plugin-specific code:

- **Molecules** in any 3D style, with element colors and half-colored bonds.
- **[CIF Viewer](./Plugin-CIF-Viewer) crystals**, with unit-cell lines and axes turned into tubes.
- **Orbitals and other isosurfaces** from the cube viewers, with their transparency.
- **Other meshes** that plugins add to the 3D view. Color-mapped surfaces keep their colors (1.0.2).

The pasted model keeps the current viewing direction, colors, gloss and opacity. PowerPoint has only perspective cameras, so a parallel-projection view is pasted with a narrow field of view (10° by default).

Text labels, 2D overlays, point sprites and volume renderings have no mesh and are left out. The status bar reports how many objects were skipped. Atoms and bonds drawn by [Large System Viewer](./Plugin-Large-System-Viewer) have no mesh either; a message says so (1.0.3).

-----

## 2. Usage

1. Rotate the 3D view in MoleditPy to the direction you want.
2. Choose `Export ▸ Copy 3D to PowerPoint`. The entry is also in the Export button's drop-down.
3. In PowerPoint, press Ctrl+V. Drag the model to rotate it on the slide.
4. To make it spin, select the model, choose **Animations ▸ Turntable**, and set **Repeat** to *Until End of Slide*. The animation belongs to the slide, so the clipboard cannot carry it.

`Export ▸ Export 3D Scene as glTF (.glb)...` saves the same model as a file. In PowerPoint, insert it with **Insert ▸ 3D Models ▸ This Device**. Other glTF viewers can open it too.

-----

## 3. Settings

`Settings ▸ Paste 3D to PowerPoint...` opens the settings window. Changes are saved immediately and apply to every later copy.

| Setting | Default | Notes |
| :--- | :--- | :--- |
| Light rig | Neutral white (key, fill, rim) | *PowerPoint default* is PowerPoint's own warm/cool studio rig, which looks brighter. *Single white key light* gives flat, figure-like shading. |
| Brightness | 100 % | Scales every light in the rig (10–300 %). |
| Field of view for parallel projection | 10° | Smaller is flatter. Perspective views keep their own angle. |
| Pasted size | 360 pt | Width and height of the pasted frame. |
| Replace line color | Off (#404040) | Recolors tubes made from lines, so white unit-cell lines show on a white slide. Colored axis lines are recolored too. |

The lighting, field of view and size apply only to the clipboard copy. A `.glb` file carries no camera or lights, so the file export uses only the line color.

-----

## 4. How the paste works

The clipboard receives three formats, and the paste target uses the richest one it understands:

| Format | Used by |
| :--- | :--- |
| `Art::GVML ClipFormat` | PowerPoint and other Office apps. A 3D model with the camera, field of view and lights from the settings. |
| `model/gltf-binary` | Apps that accept a bare glTF model. Uses the default camera. |
| Bitmap | Apps without 3D support. |

Colors are converted from sRGB to the linear values glTF requires. Without this conversion, glTF models look washed out in PowerPoint.

-----

## 5. Platform notes

- **The clipboard copy is Windows-only.** It uses the Windows names of the Office clipboard formats. Mac Office uses different pasteboard types, which this version does not support.
- On macOS and Linux, use `Export ▸ Export 3D Scene as glTF (.glb)...` and insert the file in PowerPoint.
- A slide made on Windows plays unchanged in PowerPoint for Mac.

-----

## 6. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: CIF Viewer](./Plugin-CIF-Viewer) — crystal structures to paste
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — orbitals and densities to paste
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — still images of the 3D view
- [Plugin: glTF Exporter](./Plugin-glTF-Exporter) — the glTF export alone, with `.gltf` and the camera
- [Plugin: Rotation Giffer](./Plugin-Rotation-Giffer) — rotating GIFs, for software without 3D models

-----

*This page documents **Paste 3D to PowerPoint v1.0.3**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
