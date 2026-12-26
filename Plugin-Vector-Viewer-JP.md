# プラグイン: Vector Viewer

**Vector Viewer** は、双極子モーメントや電場などの入力したベクトルを、3D ビューの分子上に矢印で表示するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Vector_Viewer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Vector Viewer` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PySide6, PyVista を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. ベクトルの入力

3 成分（$v_x, v_y, v_z$）を空白またはカンマ区切りで貼り付け、**Update View** をクリックするか Enter を押します。`1.5D-01` のような Fortran 形式の指数も使えます。**Reverse Vector** で矢印の向きを反転します。

矢印は現在の分子に属します。別の分子を読み込むと矢印は消え、入力欄も空になります。

-----

## 2. 配置と見た目

- **Anchor（基準点）**: 質量中心（初期値）、幾何重心、核電荷中心、座標原点。ゴースト原子とダミー原子は数えません。電荷を持つ分子の双極子は計算時の原点に依存するので、計算プログラムの原点に合わせて選んでください。
- **Position（配置）**: 基準点に矢印の中点（初期値）、根元、先端のどれを置くかを選びます。
- **Scale**: ベクトル 1 単位あたりの矢印の長さ（0.1～10）。単位の変換はしません。
- **Width**: 軸の太さ（Å）。矢印の長さによらず一定です。
- **Resolution**（解像度）、**Opacity**（不透明度、初期値 0.5）、**Color**（色、初期値は緑）。

-----

## 3. エクスポート

**Export to PNG** は、3D ビューを現在の大きさで保存します。**Transparent Background**（背景透過）は初期状態でオンです。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 高解像度スクリーンショット出力
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — 軸方向・等角投影ビュー、回転、ズーム、視点の保存

-----

*このページは **Vector Viewer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
