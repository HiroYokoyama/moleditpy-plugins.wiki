# プラグイン: Rotation Giffer

**Rotation Giffer** は、MoleditPy の 3D 分子構造が滑らかに回転する高品質アニメーション GIF を書き出すエクスポートプラグインです。カメラ公転による完璧なループアニメーション、スーパーサンプル・アンチエイリアシング（SSAA）、最適化カラーパレット、および背景透過出力に対応しています。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_rotation_giffer`](https://github.com/HiroYokoyama/moleditpy_rotation_giffer) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ Generate Rotation GIF...` |
| 追加依存関係 | `Pillow`（背景透過マスクおよび高品質カラーパレット減色処理に推奨） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. カメラ公転と完全なループ

Auto Rotator と同様に、分子の幾何構造を変更するのではなく **カメラ視点を分子の周囲で公転** させてフレームを描画します：
- **シームレスなループ**: 360度の回転が継ぎ目なく滑らかにループ再生されます。
- **照明の一貫性**: 回転に伴ってハイライトや影が不自然に動かず、分子の立体感が美しく保たれます。

-----

## 2. 詳細なアニメーション設定

- **回転軸の選択**: 絶対座標軸（$X, Y, Z$）または視線相対軸（Roll, Pitch/Elevation, Yaw/Azimuth）から選択可能。
- **回転方向の反転**: ワンクリックで時計回り／反時計回りを切り替え。
- **総回転角度**: $10^\circ$ から $3600^\circ$（10回転）まで柔軟に設定可能。
- **フレーム数とフレームレート**: 総フレーム数（例: 36, 72, 120 フレーム）と再生速度（FPS: 1秒あたりのコマ数）を個別に調整でき、ファイルサイズと滑らかさのバランスを最適化できます。FPS の設定はすべての GIF に適用されます（2.0.1）。速度は最大 50 FPS で、GIF が記録できる 1/100 秒単位の最も近い値に丸めます（2.0.2）。作成中の **Cancel** は、ファイルを書かずに中止します。
- **解像度**: 画像の幅と高さを自由に設定。

-----

## 3. レンダリング品質と背景透過

- **SSAA（Super Sample Anti-Aliasing）**: 高解像度で内部描画した上で縮小処理を施すことで、原子球や結合シリンダーのジャギーを徹底的に抑制。作成後はメイン画面のアンチエイリアスを元に戻します。2.0.1 以前では、GIF 作成後に保存したメイン画面の画像の輪郭が粗いことがあります。
- **適応的カラー減色**: 256色の GIF パレットへの変換時に最適なカラー量子化を行い、グラデーションのバンディングノイズを防ぎます。
- **背景透過エクスポート**: 背景をマスクした透過 GIF を生成可能。スライド資料や Web ページに貼り付けた際、背景色に自然になじみます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Auto Rotator](./Plugin-Auto-Rotator-JP) — 3D 画面上での自動連続回転
- [プラグイン: Animated XYZ Giffer](./Plugin-Animated-XYZ-Giffer-JP) — 構造変化・反応軌道アニメーションの GIF 出力
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 超高解像度静止画レンダリング

-----

*このページは **Rotation Giffer v2.0.2** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
