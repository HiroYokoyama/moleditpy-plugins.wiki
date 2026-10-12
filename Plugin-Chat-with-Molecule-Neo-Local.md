# Plugin: Chat with Molecule Neo (Local)

**Chat with Molecule Neo (Local)** connects MoleditPy to locally-hosted, OpenAI-compatible large language models (such as Ollama, LM Studio, vLLM, or text-generation-webui) for privacy-preserving, on-premise chemical AI assistance without transmitting proprietary molecular structures to external cloud APIs.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Chat_with_Molecule_Neo_Local`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugin ▸ Chat with Molecule Neo (Local)` |
| Extra dependencies | `matplotlib` (optional, for LaTeX equation rendering). Requires a local LLM server running locally or over LAN. |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

> [!NOTE]
> Molecular structures and chat history remain entirely on your local machine or local network. However, note that if compound name resolution is enabled, standard InChIKeys are queried against the public PubChem database to identify common names.

-----

## 1. Key Features

- **Local Server Compatibility**:
  - Connects to any endpoint exposing an OpenAI-compatible `/v1/chat/completions` API (e.g. `http://localhost:11434/v1` for Ollama, `http://localhost:1234/v1` for LM Studio).
  - Configurable model identifiers, context length, temperature, and streaming toggles.
- **Local Chemistry Function Calling**:
  - Injects atom-mapped SMILES context and user atom selections.
  - Parses JSON tool proposals to run local structural edits (`apply_transformation`), highlight motifs, compute RDKit descriptors, and draft input decks.
- **Data Privacy & Air-Gapped Chemistry**:
  - Ideal for pharmaceutical discovery, confidential corporate IP, or air-gapped laboratory workstations where cloud LLMs are forbidden.
- **LaTeX Math Rendering**:
  - Offline rendering of chemical equations and formulas via Matplotlib.

-----

## 2. Typical Workflow

1. Start your local LLM server (e.g., run `ollama run llama3` or load a model in LM Studio).
2. Open `Plugin ▸ Chat with Molecule Neo (Local)`.
3. Configure the Base URL (e.g., `http://localhost:11434/v1`) and Model Name in the settings panel.
4. Interact with the local LLM to inspect, mutate, or optimize your molecular models completely offline.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Chat with Molecule Neo (Gemini)](./Plugin-Chat-with-Molecule-Neo-Gemini) — Google Gemini cloud assistant
- [Plugin: Chat with Molecule Neo (ChatGPT)](./Plugin-Chat-with-Molecule-Neo-ChatGPT) — OpenAI ChatGPT cloud assistant
- [Plugin: MCP Server](./Plugin-MCP-Server) — Model Context Protocol endpoint for external agents

-----

## Current behavior and data handling

The local/external privacy indication is based on the parsed destination host: localhost and loopback IP addresses are treated as local, while other custom endpoints are external. Links in responses launch only HTTP(S) destinations.

-----

*This page documents **Chat with Molecule Neo (Local) v2026.10.09**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
