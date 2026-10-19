# Plugin: Chat with Molecule Neo (ChatGPT) (日本語)

**Chat with Molecule Neo (ChatGPT)** は、OpenAI の ChatGPT（GPT-4o, GPT-4o-mini 等）を MoleditPy に統合した対話型ケミカルAIアシスタントです。分子のトポロジーグラフや選択原子を自動認識し、関数呼び出し（Function Calling）によって構造変換や物性計算、計算化学インプット作成を直接実行します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Chat_with_Molecule_Neo_ChatGPT`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Plugin ▸ Chat with Molecule Neo (ChatGPT)` |
| 追加依存パッケージ | `matplotlib` (数式・LaTeX表示用、任意) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **OpenAI API とのシームレスな統合**:
  - ご自身の OpenAI API キーを使用して、GPT-4o、GPT-4o-mini、GPT-4-turbo 等の高性能モデルを利用可能。
- **分子構造と選択状態の自動反映**:
  - 原子インデックス付きSMILESとPubChem化合物名を自動付加してプロンプトを構築。
  - 画面上でハイライト選択されている原子の位置情報を認識し、特定部位に対する置換・官能基変換を的確に指示可能。
- **化学ツールの自律実行**:
  - Reaction SMARTS による化学変換（`apply_transformation`）。
  - 部分構造のハイライト（`highlight_substructure`）。
  - 分子記述子・物性計算（`calculate_descriptors`）。
  - ORCA および Gaussian のインプット生成（並列コア数・メモリ指定対応）。
  - PubChem からの化合物名検索・直接ロード。
- **LaTeX数式のレンダリング**:
  - チャット欄内のTeX形式の数式や反応エネルギー式を Matplotlib を介して美麗に画像レンダリング。

-----

## 2. 基本的な操作手順

1. `Plugin ▸ Chat with Molecule Neo (ChatGPT)` を開きます。
2. 設定タブで OpenAI API キーを入力・保存します。
3. 編集中の分子について、合成ルートの提案や誘導体の設計、量子化学計算の設定などをチャットで質問します。
4. ChatGPT が提案したツール実行を承認・適用することで、ワークスペース上の分子モデルが直接書き換わります。

-----

## 利用上の注意

チャット応答中の HTTP・HTTPS リンクを開けます。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Chat with Molecule Neo (Gemini) (日本語)](./Plugin-Chat-with-Molecule-Neo-Gemini-JP) — Google Gemini 版
- [Plugin: Chat with Molecule Neo (Local) (日本語)](./Plugin-Chat-with-Molecule-Neo-Local-JP) — ローカルLLM 版
- [Plugin: MCP Server (日本語)](./Plugin-MCP-Server-JP) — 外部 Model Context Protocol 連携

-----

*このページは **Chat with Molecule Neo (ChatGPT) v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
