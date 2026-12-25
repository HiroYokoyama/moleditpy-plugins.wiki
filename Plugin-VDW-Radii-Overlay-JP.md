# プラグイン: VDW Radii Overlay

**VDW Radii Overlay** は、分子全体を包む 1 つの半透明のファンデルワールス表面をモデルに重ねる 3D スタイルを追加するプラグインです。分子の体積や立体的な混み合いを確認できます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/VDW_Radii_Overlay`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | 3D スタイル `vdw_overlay`、設定は `Plugin ▸ VDW Radii Overlay` |
| 追加依存関係 | なし（MoleditPy 環境の PyVista, NumPy, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. スタイルの使い方

3D スタイルの選択欄で **vdw_overlay** を選びます。下地のモデルの上に、すべての原子のファンデルワールス球を包む 1 つの表面を描きます。表面の色は最も近い原子の色で、[Atom Colorizer](./Plugin-Atom-Colorizer-JP) で付けた色も反映します。

-----

## 2. 設定

`Plugin ▸ VDW Radii Overlay` で設定画面を開きます。変更はすぐに反映され、保存されます。

| 設定 | 初期値 | 説明 |
| :--- | :--- | :--- |
| Occupancy | 0.3 | 表面の不透明度（0～1） |
| Resolution (Å) | 0.125 | 格子の間隔（0.05～0.50）。小さいほど滑らかで、遅くなります |
| Base model | Default | **Default** はボール＆スティック。**Stick** は表面が見やすくなります |

**Reset to Defaults** で初期値に戻します。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 物理ベースレンダリングと深度制御
- [プラグイン: Atom Colorizer](./Plugin-Atom-Colorizer-JP) — 原子のカスタム着色

-----

*このページは **VDW Radii Overlay v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
