# プラグイン: Advanced Rendering

**Advanced Rendering** は、MoleditPy の 3D ビューに、物理ベースレンダリング（PBR）の質感、照明の調整、環境遮蔽や影などの描画効果を追加するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Advanced_Rendering`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Settings ▸ Advanced Graphics Settings`（および 3D レンダリングスタイル一覧） |
| 追加依存関係 | なし（MoleditPy 環境の PyVista, PySide6, NumPy を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. スタイルと設定画面

3D スタイルの選択欄に **Ball & Stick**、**CPK**、**Wireframe**、**Stick** の 4 つが、名前の後ろに **(Advanced Rendering)** を付けて追加されます。下記の効果はこれらのスタイルで働きます。例外はアンチエイリアスだけです。

設定画面は `Settings ▸ Advanced Graphics Settings` で開きます。

-----

## 2. Scene タブ

- **Env Texture**: **Browse...** で、PBR の表面を照らす画像（PNG、JPEG、HDR）を読み込みます。**X** で外します。テクスチャがないと、PBR の表面は平らな灰色に見えます。
- **Enable Shadows**（影）、**SSAO (Ambient Occlusion)**（環境遮蔽）、**Eye Dome Lighting**。
- **Depth Peeling**: 重なった半透明の面の描画順を正します。影、SSAO、Eye Dome Lighting とは併用できず、一方をオンにすると他方はオフになります。
- **Anti-Aliasing (MSAA)**。
- **Lighting**: カメラに追従する主光源 1 つの **Intensity**（強さ）、**Azimuth**（方位角）、**Elevation**（仰角）。

-----

## 3. Atoms タブ

**Enable Atom PBR** をオンにして、**Metallic**（金属度）と **Roughness**（粗さ）を設定します。Advanced Rendering のスタイルを使っている間、3D シーン全体に適用されます。

-----

## 4. プリセット

**Save** で現在の設定に名前を付けて保存し、**Del** で削除します。**Default** は組み込みで、上書きできません。設定とプリセットは、プラグインと同じ場所の `advanced_graphics_settings.json` に保存されます。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 高解像度スクリーンショット出力
- [プラグイン: Blender Export Pro](./Plugin-Blender-Export-Pro-JP) — Blender による本格的なレイトレーシングレンダリング

-----

*このページは **Advanced Rendering v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
