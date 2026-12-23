# Plugin: Blender Export (日本語)

**Blender Export** は、MoleditPyの現在の3D分子モデルをボール＆スティック形式で完全再現するスタンドアロンな [Blender](https://www.blender.org/) 用 Python スクリプト (`bpy`) を生成するプラグインです。MoleditPyを実行している環境にBlenderがインストールされている必要はありません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Blender_Export`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `File ▸ Export ▸ Export to Blender Script...` |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, NumPy, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. Blender非依存のスクリプト生成

- **完全独立生成**: `.py` スクリプトのテキストファイルを書き出すだけなので、MoleditPy側で Blender モジュールをインポートする必要がありません。
- **そのままレンダリング可能**: 生成されたスクリプトを Blender の「Scripting」タブで開いて実行すると、原子のUV球メッシュ、結合の円柱メッシュ、CPKカラーに基づいたPrincipled BSDFマテリアル、カメラ自動フレーミング、3点スタジオ照明が自動構築されます。
- **すべての結合を出力**: MOL/SDF から読み込んだ配位結合（dative）や、ゼロ次・水素結合も、MoleditPy の 3D 表示と同じく単結合の円柱として書き出します。複数の円柱になるのは二重結合と三重結合だけです。色は 3D 表示と一致し、芳香環の円も輪として書き出します。他のプラグインの 3D スタイルは、メッセージを出してボール＆スティックで書き出します（2026.12.24）。スクリプトを実行すると、開いているシーンのオブジェクトは削除されます。残すには `CLEAR_SCENE = False` にします。2026.11.20 以前の平行投影の画像は、上下が切れていることがあります。
- **Blender Export Pro との違い**: 本バンドルプラグインは論文・発表用のクリーンな科学的ボール＆スティックモデルを生成します。一方、独立版の [Blender Export Pro](./Plugin-Blender-Export-Pro-JP) は36種類のアートスタイル（折り紙、ガラス、粘土アニメ、ネオン等）やアプリ内プレビュー機能を備えています。

-----

## 2. Blenderでのレンダリング

Blender がインストールされた環境であれば、コマンドラインからヘッドレス（GUIなし）で直接レンダリングすることも可能です:
```bash
blender --background --python molecule_render.py --render-output //output_frame --render-format PNG -f 1
```

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Blender Export Pro (日本語)](./Plugin-Blender-Export-Pro-JP) — 高度なアートスタイル対応Blenderエクスポーター
- [Plugin: POV-Ray Export (日本語)](./Plugin-POV-Ray-Export-JP) — POV-Rayシーンファイルへのエクスポート
- [Plugin: High Resolution Imager (日本語)](./Plugin-High-Resolution-Imager-JP) — ビューポート高解像度直接キャプチャ

-----

*このページは **Blender Export v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
