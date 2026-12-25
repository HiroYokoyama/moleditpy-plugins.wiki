# Compatibility, licensing and security

Maintained plugins use MoleditPy `>=5.0.0, <6.0.0` and PySide6. Do not load PyQt6 plugins into the same process. Check each page and registry entry for its Python range.

For MoleditPy 4 use [`2026.10.19-MoleditPy_4`](https://github.com/HiroYokoyama/moleditpy-plugins/tree/2026.10.19-MoleditPy_4); for 3 use [`2026.06.19-MoleditPy_3`](https://github.com/HiroYokoyama/moleditpy-plugins/tree/2026.06.19-MoleditPy_3); for 2 use [`2026.03.31-MoleditPy_2`](https://github.com/HiroYokoyama/moleditpy-plugins/tree/2026.03.31-MoleditPy_2). Historical tags support reproducibility and do not receive security fixes. External plugins have their own releases.

Independent plugins may choose their own licenses. Eligible maintained first-party code uses LGPL-3.0-or-later. NMR Predictor (nmrshiftdb2), NMR 2D Predictor (nmrshiftdb2) and PySCF Calculator use GPL-3.0-only; OpenBabel Conversion Tool and Open Babel Optimizer use GPL-2.0-or-later. Cell Editor uses GPL-3.0-or-later. Molibrary's plugin is LGPL while its separate server is GPLv3. Third-party libraries, models and data retain their own terms. Read the [licensing scope](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/LICENSING.md) and each distribution's notices.

Plugins execute with the user's permissions and are not sandboxed. Plugin Installer SHA-256 checks confirm that the downloaded file is unchanged from the reviewed version recorded in the registry. A mismatch blocks installation, keeping the installed file tied to the version that was reviewed. Report privately under the [Security Policy](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/SECURITY.md).

Plugin Installer and Plugin Explorer show the license recorded in the registry. **Not specified** means that license information is unavailable. Check the project notices for dependency and data licenses. Authors may declare `PLUGIN_LICENSE`; see the [plugin contribution guide](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/CONTRIBUTING.md).
