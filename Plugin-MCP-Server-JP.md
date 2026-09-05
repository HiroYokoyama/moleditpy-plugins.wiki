# プラグイン: MCP Server

**MCP Server** は、MoleditPy を [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) サーバーとして稼働させ、AI アシスタントや LLM エージェント（Claude Desktop, Claude Code, Google Antigravity, Cursor, Windsurf, VS Code Copilot など）から分子構造の参照・編集・解析をリアルタイムに行えるようにするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-mcp_server`](https://github.com/HiroYokoyama/moleditpy-mcp_server) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `Plugins ▸ MCP Server ▸ Start Server` / `▸ Stop Server` / `▸ Status...` |
| 追加依存関係 | なし（Python 標準ライブラリによる軽量 JSON-RPC / SSE サーバー） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 概要とアーキテクチャ

Model Context Protocol (MCP) は、AI モデルをローカルの開発環境やツールと安全に接続するためのオープン標準プロトコルです：
- `http://127.0.0.1:7891` 上で軽量な HTTP / Server-Sent Events (SSE) デーモンとして常駐。
- MCP に対応した各種 AI クライアントから、追加の専用プラグインなしで MoleditPy を直接制御可能。
- 外部ネットワークからの接続を遮断し、ローカルホスト（127.0.0.1）にのみ安全にバインドします。

-----

## 2. AI に提供される主なツール（Capabilities）

接続した AI アシスタントは、以下の構造化ツール群を実行できます：

### 分子の照会と探索
- `get_current_molecule`: 現在の分子の SMILES、組成式、分子量、原子・結合テーブル、3D 直交座標を取得。
- `get_selected_atoms`: ユーザーが選択中の原子番号と元素種を取得。
- `find_files`: ワークスペース内の化学ファイル（`.mol`, `.xyz`, `.cif`, `.inp`, `.out` など）を検索。

### 分子構造の編集
- `load_molecule_by_name`: PubChem をオンライン検索（例: 「イブプロフェンを読み込んで」）し、即座にキャンバスへ展開。
- `load_file`: ローカルの幾何構造ファイルをエディタに直接開く。
- `run_python`: RDKit の `rdkit.Chem.Mol` オブジェクトに対して任意の Python / RDKit スクリプトを実行。
- `convert_2d_to_3d`: 力場による立体構造生成と 3D 最適化を実行。

### 3D 可視化とカメラ制御
- `highlight_atoms`: 3D ビューア上で特定の原子や官能基を着色ハイライト。
- `fit_camera`: 分子全体または選択部位が見やすいようにカメラ視点を自動調整。

### 安全性と Undo 統合
- AI によるすべての分子変更操作は、MoleditPy 本体の Undo スタックに自動登録されます。AI の提案や修正が意図と異なった場合でも、**Ctrl+Z** でいつでも安全に元に戻せます。

-----

## 3. 各種 AI クライアントの設定

Claude Desktop などの設定ファイル（例: `claude_desktop_config.json`）に以下の設定を追加します：

```json
{
  "mcpServers": {
    "moleditpy": {
      "url": "http://127.0.0.1:7891/sse"
    }
  }
}
```

MoleditPy のメニューから `Plugins ▸ MCP Server ▸ Start Server` を選ぶか、`Plugins ▸ MCP Server ▸ Status...` で起動時の自動開始を設定できます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — ローカル REST API を備えたクラスタ計算投入管理
- [プラグイン: Python Console](./Plugin-Python-Console-JP) — アプリ内対話型 Python コンソール

-----

*このページは **MCP Server v1.5.3** を対象に、2026-09-05 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
