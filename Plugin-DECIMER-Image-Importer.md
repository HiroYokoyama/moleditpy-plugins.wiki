# Plugin: DECIMER Image Importer

**DECIMER Image Importer** converts chemical structure images (PNG, JPG, JPEG) into editable 2D molecular structures using the [DECIMER](https://github.com/Kohulan/DECIMER-Image_Transformer) (Deep Learning for Chemical Image Recognition) transformer model.

| | |
| :--- | :--- |
| Repository | [`moleditpy_DECIMER_plugin`](https://github.com/HiroYokoyama/moleditpy_DECIMER_plugin) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Import from Image (DECIMER)...` |
| Extra dependencies | `DECIMER`, `Pillow` (on Windows: `tensorflow-cpu` should be installed first to prevent DLL conflicts) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Importing an image

PNG, JPG and JPEG images are supported.

- **Menu**: Choose `File ▸ Import from Image (DECIMER)...`, pick the file with **Browse…**, press **Predict Structure**, check the predicted SMILES and correct it if needed, then press **Load into Editor**.
- **Drag and drop**: Drop an image file onto MoleditPy's main window. The structure is predicted and loaded without further steps.

A progress window is shown while DECIMER works (typically 10–30 seconds on CPU). DECIMER runs in a separate process, so TensorFlow does not clash with the libraries MoleditPy uses. A run is stopped after 10 minutes. This can happen while the model is still downloading; try again.

-----

## 2. Installation

DECIMER relies on TensorFlow.
- **Python**: DECIMER itself needs Python 3.11 or newer.
- **Windows**: Install `tensorflow-cpu` first (`pip install tensorflow-cpu`, then `pip install DECIMER`). This avoids DLL load errors and large CUDA downloads.
- **Linux / macOS**: `pip install DECIMER` is enough.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — parse IUPAC text names into structures
- [Plugin: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw) — paste clipboard structures from ChemDraw

-----

*This page documents **DECIMER Image Importer v2.0.3**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
