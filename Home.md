# MoleditPy official plugins wiki

Reference documentation for the official plugin collection distributed for
[MoleditPy](https://github.com/HiroYokoyama/python_molecular_editor).

Author: HiroYokoyama
Repository: https://github.com/HiroYokoyama/moleditpy-plugins

For how to install, update and remove plugins, see
[Using Plugins](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins)
in the main application wiki. This wiki covers what the individual plugins do.

## Wiki pages

* **Catalogue**
  * [Official Plugins](./Official-Plugins) — [JP](./Official-Plugins-JP) — every plugin in the registry, with menu location, features and requirements

* **Detailed guides**
  * [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — [JP](./Plugin-ORCA-Input-Generator-Pro-JP)
  * [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — [JP](./Plugin-ORCA-Result-Analyzer-JP)
  * [PySCF Calculator](./Plugin-PySCF-Calculator) — [JP](./Plugin-PySCF-Calculator-JP)
  * [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) — [JP](./Plugin-Gaussian-Input-Generator-Pro-JP)
  * [CIF Viewer](./Plugin-CIF-Viewer) — [JP](./Plugin-CIF-Viewer-JP)
  * [PMEFF](./Plugin-PMEFF) — [JP](./Plugin-PMEFF-JP)
  * [Job Manager](./Plugin-Job-Manager) — [JP](./Plugin-Job-Manager-JP)
  * [OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — [JP](./Plugin-OPSIN-Name-to-Structure-JP)

## Writing your own plugin

Start from the [plugin template repository](https://github.com/HiroYokoyama/moleditpy-plugin-template)
(press *Use this template* on GitHub): an example plugin with the metadata the
registry reads, headless tests, a check that validates every host API call
against the application source, and a release workflow driven by a `v*.*.*` tag.

For the API itself, see the manual in the main repository:
[PLUGIN_DEVELOPMENT_MANUAL_V4.md](https://github.com/HiroYokoyama/python_molecular_editor/blob/main/docs/PLUGIN_DEVELOPMENT_MANUAL_V4.md).

Getting a released plugin listed here is a separate, manual step — see
[CONTRIBUTING.md](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/CONTRIBUTING.md).

## See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Using Plugins](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins) — installing, updating and removing plugins (main app wiki)
