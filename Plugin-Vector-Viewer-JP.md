# プラグイン: Vector Viewer

**Vector Viewer** は、MoleditPy の 3D 分子座標系上に、双極子モーメントベクトル、外部電場方向、原子間力ベクトルなどの 3 次元有向矢印（ベクトル）を配置・可視化し、画像としてエクスポートできるプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Vector_Viewer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ Vector Viewer...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PySide6, PyVista を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 3D ベクトルの配置と設定

- **ベクトルの始点指定**: 分子の重心位置、特定の原子核座標、または任意の $(x, y, z)$ 座標を矢印の始点（アンカー）として設定可能。
- **成分と大きさの制御**: 直交成分（$v_x, v_y, v_z$）または極座標方向と長さを指定し、ベクトルのスケールを微調整。
- **矢印のスタイリング**: 矢印のコーン先端角度、軸シリンダーの太さ、カラーを自由にカスタマイズ。

-----

## 2. 主な用途

- **分子双極子モーメントの可視化**: 量子化学計算などで求めた双極子ベクトル（$\vec{\mu}$）を Debye 単位でスケーリング表示し、分子の電荷偏りを視覚的に明示。
- **外部場ベクトルの図示**: 分子に印加される外部静電場や磁場の方向を論文・プレゼン図用に描画。
- **力・変位の表示**: 非平衡状態における原子間力勾配や主要な構造変化方向の表示。

-----

## 3. エクスポート

- ベクトルが重畳された 3D 画面を、指定解像度の PNG 画像として直接エクスポート可能です。

-----

## 利用上の注意

有限のベクトル3成分を入力します。矢印は分子の質量で重みづけした重心を中心に表示し、現在の分子に追従します。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 高解像度スクリーンショット出力
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — ベクトル方向に合わせたカメラ視点設定

-----

*このページは **Vector Viewer v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
