# プラグイン: High Resolution Imager

**High Resolution Imager** は、MoleditPy の 3D ビューを、画面の大きさに関係なく指定した解像度の画像として保存するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/High_Resolution_Imager`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ High Resolution Screenshot...` |
| 追加依存関係 | なし（MoleditPy 環境の PyVista, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 画像の保存

`File ▸ Export ▸ High Resolution Screenshot...` を選びます。**Export 3D** ボタンのメニューにもあります。

- **Width** と **Height**: 100～20000 ピクセル（初期値 1920 × 1080）。プリセット **2K (1080p)**、**4K (2160p)**、**8K (4320p)** も使えます。大きすぎると、グラフィックスメモリ不足で失敗することがあります。
- 画像は現在の視線の向きで作ります。画像が 3D 画面より縦長の場合は、左右が切れないように視野を広げます。

-----

## 2. 背景と形式

- **Transparent Background**（初期値）: PNG と TIFF は背景が透明になります。それ以外の形式は白背景になります。
- **Current Background**（現在の背景）、または **Select Color** で選ぶ **Custom Color**。
- 形式は PNG、JPEG、BMP、TIFF、SVG です。SVG は指定した大きさになりますが、中身はベクター図形ではなくビットマップです。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Rotation Giffer](./Plugin-Rotation-Giffer-JP) — 3D 回転アニメーション GIF の書き出し
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 物理ベースレンダリングと環境遮蔽
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — 正確なカメラアングルの再現

-----

*このページは **High Resolution Imager v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
