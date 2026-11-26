# Plugin: Project Notes

**Project Notes** keeps Markdown notes inside your MoleditPy project, alongside the molecule.

| | |
| :--- | :--- |
| Repository | [`moleditpy_project_notes`](https://github.com/HiroYokoyama/moleditpy_project_notes) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `View ▸ Note Editor...` |
| Extra dependencies | none |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Usage

- Open `View ▸ Note Editor...` to write a note.
- Switch between **Edit** (Markdown source) and **Preview** (rendered Markdown); the preview follows your edits.
- Editing a note marks the project as modified. **Save Project**, Ctrl+S (Cmd+S on macOS) in the editor, or the application's own save stores the molecule and the notes together.
- Opening a project that contains notes opens the editor automatically.
- Closing the editor keeps the text in memory; save the project to keep the changes.
- Starting a new project or opening another file clears the previous project's notes.
- To remove a note, delete all its text and save the project.

-----

## 2. Storage

The notes are stored in the project's `plugins` data through the save and load handlers; no separate Markdown file is needed:

```json
{
  "Project Notes": {
    "schema_version": 1,
    "markdown": "# Notes\n\nExperimental conditions"
  }
}
```

The Markdown is a plain string, neither Base64-encoded nor encrypted (use [Encrypted Project Pro](./Plugin-Encrypted-Project-Pro) for that). Resource loading and automatic link opening are disabled in the preview.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Metadata Saver](./Plugin-Metadata-Saver)

-----

*This page documents **Project Notes v1.0.0**, and was last updated on 2026-11-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
