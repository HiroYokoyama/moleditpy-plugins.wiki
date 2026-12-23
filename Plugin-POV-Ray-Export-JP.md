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

- **カメラ・画角の完全同期**: MoleditPyのVTKプロッタから、現在のカメラ位置、視線注視点（look-at）、アップベクトル、画角（FOV）、透視投影／平行投影（orthographic）の設定を自動取得してシーンに忠実に反映します。
- **表示スタイルの再現**: 現在のスタイル（ボール＆スティック、スティック、ワイヤーフレーム）、結合半径、多重結合のオフセット比率、原子半径、背景色を POV-Ray の球や円柱プリミティブに変換します。
- **物理マテリアルとスタジオライティング**: 拡散反射、鏡面ハイライト、Phongシェーディング、環境光、複数光源によるバランスの良いスタジオライティングを自動構成します。
- **多重結合の平面アライメント**: 二重結合や三重結合は、隣接原子の幾何学的平面法線を自動計算し、同一平面上に美しく平行配置されます。
- **すべての結合を出力**: MOL/SDF から読み込んだ配位結合（dative）や、ゼロ次・水素結合も、MoleditPy の 3D 表示と同じく単結合の円柱として書き出します。色は 3D 表示と一致し、芳香環の円も輪として書き出します。他のプラグインの 3D スタイルは、メッセージを出してボール＆スティックで書き出します（2026.12.24）。2026.11.20 以前の透視投影の画像は、3D 表示と大きさが異なります。
- **高画質出力プリセット**: 現在の解像度に応じたアンチエイリアシング付きコマンドライン引数をエクスポート完了時に案内します。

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
