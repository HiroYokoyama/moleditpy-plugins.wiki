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

## 1. 機能とワークフロー

論文、特許文書、スライド、Web ページなどに含まれる構造式画像を、手作業で再描画することなく取り込めます：

1. **メニューからのファイル読み込み**: `File ▸ Import from Image (DECIMER)...` から対象画像を選択。
2. **ドラッグ＆ドロップ対応**: ファイルマネージャーから画像ファイル（`.png`, `.jpg`, `.jpeg`）を MoleditPy のメインウィンドウへ直接ドラッグ＆ドロップするだけで自動認識が始まります。
3. **深層学習による推論**: Transformer ベースの DECIMER モデルが結合性や立体化学を解析し、正規化 SMILES を出力します。
4. **自動描画**: 得られた SMILES を RDKit 分子オブジェクトに変換し、2D 座標を自動生成してキャンバス上に展開します。

-----

## 2. アーキテクチャと非同期設計

- **UI をブロックしないバックグラウンド処理**: CPU 環境で 10〜30 秒程度を要する深層学習推論は、独立したバックグラウンドスレッドで非同期に実行されます。進捗バーが表示され、推論中も MoleditPy の UI 操作が固まることはありません。
- **サブプロセス分離**: TensorFlow および DECIMER はクリーンな独立子プロセス内でロード・実行されます。これにより、Windows 環境などで発生しやすい TensorFlow と PySide6 / PyVista 間の C++ ランタイムや DLL シンボルの競合を回避しています。

-----

## 3. インストール要件と注意点

TensorFlow をバックエンドとするため、以下の点にご留意ください：
- **対応 Python**: Python $\ge 3.11$。
- **Windows での推奨インストール手順**: Windows 環境では、巨大な CUDA ライブラリの無駄なダウンロードや GPU DLL の不整合を避けるため、先に `pip install tensorflow-cpu` を実行した上で `pip install DECIMER` をインストールしてください。
- **Linux / macOS**: 通常の `pip install DECIMER` で問題なく依存関係が導入されます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure-JP) — IUPAC 名テキストから化学構造式への変換
- [プラグイン: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw-JP) — ChemDraw クリップボードからの構造貼り付け

-----

*このページは **DECIMER Image Importer v2.0.1** を対象に、2026-10-21 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
