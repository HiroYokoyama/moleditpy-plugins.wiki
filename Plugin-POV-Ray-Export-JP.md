# Plugin: POV-Ray Export (日本語)

**POV-Ray Export** は、MoleditPyの分子構造を Persistence of Vision Raytracer ([POV-Ray](http://www.povray.org/)) の `.pov` シーンファイルとして書き出し、学術論文・学会発表向けのプロフェッショナルなレイトレーシング画像をレンダリングできるようにするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/POV-Ray_Export`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `File ▸ Export ▸ Export to POV-Ray Scene...` |
| 追加依存パッケージ | シーン出力自体には追加不要 (MoleditPy環境の RDKit, NumPy, PySide6 を利用)。レンダリングには別途 POV-Ray 本体が必要です。 |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **カメラ**: 位置、視線の向き、上方向、画角、透視投影・平行投影を 3D ビューから取ります。
- **スタイル**: 現在のスタイル（ボール＆スティック、CPK、スティック、ワイヤーフレーム）、半径、多重結合の間隔、色、背景色を、球と円柱として書き出します。
- **照明**: ラジオシティ、柔らかい影の出る面光源と、カメラに追従する弱い光源 2 つを使い、光沢と反射のある質感にします。
- **すべての結合を出力**: MOL/SDF から読み込んだ配位結合（dative）や、ゼロ次・水素結合も、MoleditPy の 3D 表示と同じく単結合の円柱として書き出します。芳香環の円も輪として書き出します。他のプラグインの 3D スタイルは、メッセージを出してボール＆スティックで書き出します。

`File ▸ Export ▸ Export to POV-Ray Scene...` または **Export 3D** ボタンのメニューから書き出します。書き出し後のメッセージに、画面の大きさに合わせたレンダリングコマンドが表示されます。

-----

## 2. シーンファイルのレンダリング

出力された `.pov` ファイルは、POV-Ray GUI で開いて解像度を選択するか、コマンドラインから直接レンダリングできます:

```bash
# 高品質アンチエイリアシング付き推奨レンダリングコマンド
povray +W1920 +H1080 +A0.01 +AM2 +R3 molecule.pov
```

コマンドライン引数の意味:
- `+W` / `+H`: 出力画像サイズ（幅・高さ px）。
- `+A0.01`: アンチエイリアス閾値（小さいほど高画質）。
- `+AM2`: 適応型スーパーサンプリング（Adaptive Sampling Method 2）。
- `+R3`: アンチエイリアスの再帰分割深度。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Blender Export (日本語)](./Plugin-Blender-Export-JP) — Blender Python スクリプトへのエクスポート
- [Plugin: Blender Export Pro (日本語)](./Plugin-Blender-Export-Pro-JP) — 高度なアートスタイル対応Blenderエクスポーター
- [Plugin: High Resolution Imager (日本語)](./Plugin-High-Resolution-Imager-JP) — ビューポート高解像度直接キャプチャ

-----

*このページは **POV-Ray Export v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
