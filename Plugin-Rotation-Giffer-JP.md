# プラグイン: Rotation Giffer

**Rotation Giffer** は、カメラが分子の周りを回るアニメーション GIF を 3D ビューから保存するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_rotation_giffer`](https://github.com/HiroYokoyama/moleditpy_rotation_giffer) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ Generate Rotation GIF...` |
| 追加依存関係 | `Pillow`（GIF の書き出しに必要。通常は PyVista と一緒に入ります） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. GIF の作成

`File ▸ Export ▸ Generate Rotation GIF...`（**Export 3D** ボタンのメニューにもあります）を選び、設定して **Generate GIF** をクリックします。動くのはカメラだけで、分子は変わりません。作成後、カメラは元の位置に戻ります。画像の大きさは 3D ビューと同じです。**Cancel** は、ファイルを書かずに中止します。

-----

## 2. 設定

| 設定 | 初期値 | 説明 |
| :--- | :--- | :--- |
| Rotation Axis | Z Axis (Global) | 全体座標の X・Y・Z、または視線基準の Roll、Elevation（ピッチ）、Azimuth（ヨー） |
| Inverse Rotation | オフ | 回転方向を逆にします |
| Total Rotation | 360° | 10～3600°。360° の倍数なら継ぎ目なくループします |
| Total Frames | 36 | 5～360。多いほど滑らかで、ファイルは大きくなります |
| Speed | 5 FPS | 1～50 FPS。GIF が記録できる 1/100 秒単位の最も近い速度に丸めます |
| Transparent Background | オン | 背景を透明にします |
| High Quality Colors & Anti-Aliasing | オン | 大きく描いて輪郭を滑らかにし、色のパレットを最適化します |

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Auto Rotator](./Plugin-Auto-Rotator-JP) — 3D 画面上での自動連続回転
- [プラグイン: Animated XYZ Giffer](./Plugin-Animated-XYZ-Giffer-JP) — 構造変化・反応軌道アニメーションの GIF 出力
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 超高解像度静止画レンダリング

-----

*このページは **Rotation Giffer v2.0.2** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
