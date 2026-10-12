# Plugin: Chat with Molecule Neo (ChatGPT)

**Chat with Molecule Neo (ChatGPT)** embeds OpenAI ChatGPT (GPT-4o, GPT-4o-mini, o1) directly into MoleditPy. It automatically injects molecular graph topology and selection context into prompts and executes chemistry tools via structured function calling to transform structures, compute descriptors, and draft calculation inputs.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Chat_with_Molecule_Neo_ChatGPT`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugin ▸ Chat with Molecule Neo (ChatGPT)` |
| Extra dependencies | `matplotlib` (optional, for LaTeX equation rendering) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **OpenAI API Integration**:
  - Supports GPT-4o, GPT-4o-mini, GPT-4-turbo, and reasoning models via your personal OpenAI API key.
- **Automated Molecular Context**:
  - Injects atom-mapped SMILES, heavy-atom indices, and PubChem compound names into the prompt context.
  - Senses user-selected atoms to perform site-specific edits without ambiguous text descriptions.
- **Chemistry Tool Execution**:
  - Applies Reaction SMARTS transformations (`apply_transformation`).
  - Highlights specific atoms or functional groups matching SMARTS (`highlight_substructure`).
  - Calculates Lipinski and physicochemical descriptors (`calculate_descriptors`).
  - Generates parallel-ready ORCA and Gaussian input scripts.
  - Queries PubChem by name and loads structures automatically.
- **Rich LaTeX Rendering**:
  - Renders math, thermodynamics equations, and reaction kinetics cleanly using Matplotlib typography.

-----

## 2. Typical Workflow

1. Open `Plugin ▸ Chat with Molecule Neo (ChatGPT)`.
2. Enter your OpenAI API key in settings.
3. Draw or load a scaffold, then chat naturally with ChatGPT about reaction pathways, synthetic modifications, or spectroscopic expectations.
4. Review tool proposals and watch your 3D molecular model update in real time.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Chat with Molecule Neo (Gemini)](./Plugin-Chat-with-Molecule-Neo-Gemini) — Google Gemini variant
- [Plugin: Chat with Molecule Neo (Local)](./Plugin-Chat-with-Molecule-Neo-Local) — local LLM variant
- [Plugin: MCP Server](./Plugin-MCP-Server) — external Model Context Protocol server

-----

## Current behavior and data handling

External links in chat output are opened only for HTTP or HTTPS destinations. Other URI schemes are not launched from generated chat content.

-----

*This page documents **Chat with Molecule Neo (ChatGPT) v2026.10.09**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
