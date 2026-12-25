# プラグイン: DECIMER Image Importer

**DECIMER Image Importer** は、画像ファイル（PNG, JPG, JPEG）に描かれた化学構造式を深層学習モデル [DECIMER](https://github.com/Kohulan/DECIMER-Image_Transformer)（Deep Learning for Chemical Image Recognition）を用いて自動認識し、編集可能な 2D 分子構造として MoleditPy に取り込むプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_DECIMER_plugin`](https://github.com/HiroYokoyama/moleditpy_DECIMER_plugin) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Import from Image (DECIMER)...` |
| 追加依存関係 | `DECIMER`, `Pillow`（Windows では DLL 衝突防止のため `tensorflow-cpu` の事前インストールを推奨） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 画像の読み込み

対応する画像形式は PNG、JPG、JPEG です。

- **メニュー**: `File ▸ Import from Image (DECIMER)...` を選び、**Browse…** で画像を指定します。**Predict Structure** を押し、表示された SMILES を確認し、必要なら修正してから **Load into Editor** を押します。
- **ドラッグ＆ドロップ**: 画像ファイルを MoleditPy のメインウィンドウにドロップすると、認識から読み込みまで自動で行います。

認識中は進捗ウィンドウを表示します（CPU では通常 10〜30 秒）。DECIMER は別プロセスで動くため、TensorFlow が MoleditPy の使うライブラリと衝突しません。10分を過ぎると処理を打ち切ります。モデルのダウンロード中に起こることがあるので、もう一度試してください。

-----

## 2. インストール

DECIMER は TensorFlow を使います。
- **Python**: DECIMER 本体には Python 3.11 以降が必要です。
- **Windows**: 先に `tensorflow-cpu` をインストールします（`pip install tensorflow-cpu` の後に `pip install DECIMER`）。DLL の読み込みエラーや、大きな CUDA のダウンロードを避けられます。
- **Linux / macOS**: `pip install DECIMER` だけで構いません。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure-JP) — IUPAC 名テキストから化学構造式への変換
- [プラグイン: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw-JP) — ChemDraw クリップボードからの構造貼り付け

-----

*このページは **DECIMER Image Importer v2.0.3** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
