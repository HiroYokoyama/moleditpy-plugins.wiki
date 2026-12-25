# Plugin: Blender Export Pro

**Blender Export Pro** generates stylized, artistically deformed 3D scenes for [Blender](https://www.blender.org/) by writing standalone Blender Python (`bpy`) scripts, supported by 36 bundled presets and a real-time live preview style within MoleditPy.

| | |
| :--- | :--- |
| Repository | [`moleditpy_blender-export-pro`](https://github.com/HiroYokoyama/moleditpy_blender-export-pro) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ Blender Export Pro…`, `File ▸ Export ▸ Export to Blender Script (.py)…` / `Export to 3D Model (.glb / .usda)…`, and the 3D style `Blender Export Pro (Preview)` |
| Extra dependencies | None (Blender does not even need to be installed on the machine running MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Script generation without Blender runtime dependency

The plugin creates a self-contained Python script using Blender's Python API (`bpy`):
- **No `bpy` import needed in MoleditPy**: The exporter operates purely through template generation, so you do not need Blender installed on the workstation running MoleditPy.
- **Run anywhere**: Take the generated `.py` file to any machine with Blender and run `blender --background --python render.py` or paste it into Blender's Scripting workspace.

-----

## 2. 36 bundled aesthetic presets

Choose from 36 production presets spanning scientific, artistic, and whimsical aesthetics:
- **Scientific**: Classic Ball-and-Stick (with dual-split bond colors), Space-Filling CPK, Wire Model, Gradient Bonds.
- **Artistic & Graphic**: Toon Comic, Cute Cartoon, Chalkboard Sketch, Paper Origami, Low-Poly Toy.
- **Materials**: Glass Sculpture, Ice Crystal, Claymation, Velvet Plush, Wax Crayon, Ceramic Figurine, Gummy Candy, Soap Bubble.
- **Specialty & Lighting**: Neon Glow, Chrome Showroom, Gold Jewelry, Copper Steampunk, Holographic Display, Disco Party, Lava Lamp.
- **Ring representations**: Aromatic Plates, Stained Glass Rings, Hexagon Outlines, Glass Plate Rings.

-----

## 3. The dialog

**Quick Start**, at the top:
- Pick a **Style** preset and click **Apply**. A preset replaces the look settings. Labels, hidden hydrogens, settings of single atoms, bonds and rings, and the render and export settings are kept.
- **Show in 3D View** turns on the preview; **Standard View** turns it off.
- **Export Blender Script…** writes the `.py` script. **Export 3D Model (.glb / .usda)…** writes a glTF or USD model that needs no Blender.

**Advanced Settings** opens these tabs:
- **Atoms**: size, color, shape, and hiding of atoms, including single selected atoms.
- **Bonds**: thickness, colors, shape and hidden bonds. Multiple bonds are drawn with two or three lines, also in `.glb` and `.usda` files; untick **Render double/triple bonds** for single cylinders.
- **Rings**: ring plates and settings for single rings.
- **Deformation**: noise, bend, twist, subdivision and smooth shading.
- **Material**: material preset, colors, roughness and element colors. `.glb` files carry the material too; the status bar names what a file format cannot hold.
- **Labels**: atom labels.
- **Scene**: lighting, camera, turntable frames, background or HDRI, render engine, samples, resolution and image output.
- **Export Options**: target Blender version, scene clearing, collection name and exporting only the selected atoms.
- **Preset Files**: save and load your own presets as JSON, or reset everything.

Settings of single atoms, bonds and rings belong to the molecule they were made for. They are not used while its atoms have changed.

-----

## 4. Live in-app preview

The 3D style **Blender Export Pro (Preview)** shows the styled molecule before export, and follows setting changes. It does not show the ground plane, HDRI images, melted metaballs, or more than two subdivision levels.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Blender Export](./Plugin-Blender-Export) — standard ball-and-stick Blender exporter
- [Plugin: POV-Ray Export](./Plugin-POV-Ray-Export) — raytracing export for POV-Ray
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — direct viewport rendering

-----

*This page documents **Blender Export Pro v2.1.0**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
