# 共通メンテナンスツール

プラグイン開発者向けの管理方針です。インストール済みプラグインに新しい実行時依存関係は追加しません。

| 対象 | 正本 | バージョン |
| --- | --- | --- |
| API チェッカーとレジストリ用ランナー | [moleditpy-plugins/api-checker](https://github.com/HiroYokoyama/moleditpy-plugins/tree/main/api-checker) | エンジン 1.1.3 |
| Zenodo・通常プラグインの release・periodic materialize | [moleditpy-common-tools](https://github.com/HiroYokoyama/moleditpy-common-tools) | ツール一式 1.0.0 |

API チェッカーの正本は既存のプラグインレポに残します。Ruff の lint・format を通してから各レポへコピーします。レジストリ用 `check_api.py` は同じエンジンを呼び、解析ロジックを重複保持しません。1.1.3 は Python 3.9 対応を維持しながら、各レポの importlib ローダーで dataclass の初期化が失敗する問題を修正しています。

## 検証済みの版を固定してコピー

実行時に別プラグインを import したり、毎回 upstream の `main` を取得したりせず、検証済みコードをコピーします。`scripts/common-tools.lock.json` にツールの版・固定コミット・LF 正規化後の SHA-256 を記録します。API チェッカーは別の `scripts/api-checker.lock.json` で正本の版・コミット・ハッシュを記録します。コピー先だけの修正や再整形は行いません。

レポごとの差は設定ファイルに分離します。

- `zenodo-config.json`：既存の公開レコード ID と、設定済みの場合は Sandbox 用の別 ID。アクセストークンは保存しません。
- `release-config.json`：版を読むソース、配布名、パッケージ、ライセンス文書、除外指定、リリース名。
- `materialize-config.json`：既存の固定済み periodic submodule からコピーするモジュールと配置先。

CI が通った共通ツールのクリーンなチェックアウトから、対象を指定して更新します。

```bash
python tools/sync_consumers.py --workspace /path/to/DEV_MAIN --repo moleditpy_orca_input_generator_pro --write
```

`--write` がなければ差分確認のみです。コピー・設定・lock を一緒にコミットします。各レポの `scripts/COMMON_TOOLS.md` も参照してください。

## 共通処理のテストは正本だけ

メンテナンススクリプトの単体テストは共通ツールレポに集約し、関連ファイルの変更時に Python 3.9 / Ubuntu 24.04 の1ジョブで実行します。API エンジンの単体テストはコレクションの `tests_api_checker/` に置き、専用の Python 3.9 ジョブで1回実行します。各プラグインの Python マトリックスへ同じ単体テストを複製しません。

各プラグイン自身の API 適合チェック・連携確認は残します。共通処理のテストは Zenodo 通信を模擬し、ドラフト作成や公開を行いません。

## 配布形式と例外

単一スクリプト版は `.py` と必要な文書を直接添付します。パッケージ版は従来の ZIP 構成・ファイル名・追加ライセンス文書を維持します。版の確認は手動タグ作成より前に行い、設定されたパッケージ作成・公開・レジストリ通知に共通処理を使います。管理スクリプトだけの変更では、プラグイン本体の版上げやリリースは不要です。

テンプレートレポも同じ構成です。単一ファイル版を作る場合は、`examples/single_file/` のワークフローと、その設定を `scripts/release-config.json` としてコピーします。

メインアプリのリリースは独立させ、`python_molecular_editor/.github/workflows/release.yml` を共通化しません。Zenodo ヘルパーの共有とは別です。Rust・サーバー固有のビルドや独立した PyPI ジョブも各レポに残します。wheel の配布は PyPI 公開品を対象とし、ネイティブビルド途中の内部成果物とは区別します。

コレクションの ZIP は GitHub Releases で生成します。他プラグインの作業完了を理由に、コレクションの「最終タグ」を自動作成しません。コレクションの公開は明示された依頼に従います。

## ワークスペースの文書

ルートの `CLAUDE.md` にも同じ方針を記載します。この文書だけを `moleditpy_workspace-files` に反映する依頼では、`CLAUDE.md` だけをコピー・コミットします。調査キャッシュ、ローカル設定、認証情報、ジョブ一覧、計算データは公開対象に含めません。

関連：[English](./Shared-Maintenance-Tools)、[Official Plugins](./Official-Plugins-JP)、[共通ツール README](https://github.com/HiroYokoyama/moleditpy-common-tools/blob/main/README.md)。
