# プラグイン: High Resolution Imager

**High Resolution Imager** は、ディスプレイモニターの物理的な画面解像度に制限されることなく、MoleditPy の 3D 分子ビューアから 4K、8K、または 300/600 DPI の印刷規格に適合した超高解像度画像を直接レンダリング・書き出すエクスポートプラグインです。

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

## 1. オフスクリーン・スーパーサンプリング描画

- **モニター解像度からの完全な独立**: PyVista のオフスクリーンレンダリングバッファを利用し、ノート PC や標準モニター環境であっても、$3840 \times 2160$（4K）や $7680 \times 4320$（8K）、あるいは学術論文の印刷用解像度（300〜600 DPI）を自由に指定してレンダリング可能。
- **画角と視点の一致**: 画面上で調整したカメラ位置、視野角（FOV）、パースペクティブ設定を正確に引き継ぎ、見えている通りの構図で高解像度化します。

-----

## 2. エクスポートオプション

- **背景透過出力**: アルファチャンネル付きの背景透過 PNG 画像を出力可能。学術論文原稿、PowerPoint プレゼンテーション、ポスター発表資料などに背景色を気にせず美しく貼り付けられます。
- **画像フォーマット**: PNG, JPEG, TIFF, BMP 形式に対応。JPEG と BMP は透過に対応しないため、透過を選んだ場合は白背景になります（2026.12.23。以前は既定の背景で JPEG の保存が失敗していました）。SVG は指定した大きさになりますが、中身はビットマップです。3D 表示より縦長の画像で左右が切れることはなくなりました（2026.12.24）。
- **ジャギーの解消**: 高解像度でのスーパーサンプリングにより、原子球の輪郭や光沢ハイライトのジャギーが極限まで滑らかになります。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Rotation Giffer](./Plugin-Rotation-Giffer-JP) — 3D 回転アニメーション GIF の書き出し
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 物理ベースレンダリングと環境遮蔽
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — 正確なカメラアングルの再現

-----

*このページは **High Resolution Imager v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
