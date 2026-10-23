# Plugin: Chat with Molecule Neo (Local) (日本語)

**Chat with Molecule Neo (Local)** は、MoleditPy をローカル稼働の OpenAI互換LLMサーバー（Ollama、LM Studio、vLLM、text-generation-webui 等）へ接続し、機密性の高い分子データを外部クラウドへ送信することなく、完全ローカル／オンプレミス環境で利用できる対話型ケミカルAIアシスタントです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Chat_with_Molecule_Neo_Local`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Plugin ▸ Chat with Molecule Neo (Local)` |
| 追加依存パッケージ | `matplotlib` (数式・LaTeX表示用、任意)。別途ローカルLLM実行環境が必要です。 |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

> [!NOTE]
> 分子構造や会話ログはすべてローカルPCまたは構内LAN内で完結します。ただし、化合物名の自動解決機能が有効な場合は、一般名を同定するために標準InChIKeyのみが公開PubChemデータベースへ照会されます。

-----

## 1. 主な機能

- **幅広いローカルサーバーとの互換性**:
  - OpenAI 互換の `/v1/chat/completions` エンドポイントを提供する任意のサーバー（例: Ollama の `http://localhost:11434/v1`、LM Studio の `http://localhost:1234/v1`）と接続可能。
  - モデル名、コンテキスト長、Temperature などのパラメータを柔軟に設定できます。
- **ローカルでの化学ツール実行（Function Calling）**:
  - 原子インデックス付きSMILESと選択原子情報をプロンプトへ組み込み。
  - ローカルモデルが提案したJSONツール指示を解析し、Reaction SMARTS による構造変更（`apply_transformation`）、部分構造ハイライト、RDKitによる物性記述子計算、計算化学インプット作成を実行。
- **機密保持・エアギャップ環境への対応**:
  - クラウドAIの利用が制限されている企業内の創薬研究部門や、未発表構造を扱う研究室に最適です。
- **LaTeX数式のオフライン描画**:
  - Matplotlib を利用して、ネットワーク接続なしで数式や化学反応式を美麗にタイポグラフィ描画。

-----

## 2. 基本的な操作手順

1. ローカルLLMサーバー（Ollama や LM Studio など）を起動します。
2. `Plugin ▸ Chat with Molecule Neo (Local)` を開きます。
3. 設定パネルで Base URL（例: `http://localhost:11434/v1`）とロードしたモデル名を入力します。
4. チャット欄で構造の加工や最適化、物性予測の指示を完全オフラインで行います。

-----

## 利用上の注意

宛先の表示では localhost とループバックアドレスをローカル、それ以外のカスタムエンドポイントを外部として扱います。応答中の HTTP(S) リンクを開けます。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Chat with Molecule Neo (Gemini) (日本語)](./Plugin-Chat-with-Molecule-Neo-Gemini-JP) — Google Gemini クラウド版
- [Plugin: Chat with Molecule Neo (ChatGPT) (日本語)](./Plugin-Chat-with-Molecule-Neo-ChatGPT-JP) — OpenAI ChatGPT クラウド版
- [Plugin: MCP Server (日本語)](./Plugin-MCP-Server-JP) — 外部AIエージェント連携

-----

*このページは **Chat with Molecule Neo (Local) v2026.10.22** を対象に、2026-10-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
