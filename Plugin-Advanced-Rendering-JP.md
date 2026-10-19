# プラグイン: Advanced Rendering

**Advanced Rendering** は、MoleditPy の 3D ビューア（PyVista）に物理ベースレンダリング（PBR: Physically Based Rendering）、スクリーンスペース環境遮蔽（SSAO）、Eye-Dome Lighting（EDL）、デプスピーリング、および詳細なスタジオ照明制御を導入する高度グラフィックスプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Advanced_Rendering`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Settings ▸ Advanced Graphics Settings`（および 3D レンダリングスタイル一覧） |
| 追加依存関係 | なし（MoleditPy 環境の PyVista, PySide6, NumPy を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. ポストプロセスエフェクトと描画機能

現代的な VTK グラフィックスパイプラインを統合しています：
- **物理ベースレンダリング (PBR)**: 原子球や結合シリンダーの表面に、リアルな金属光沢（Metallic）、粗さ（Roughness）、環境光反射を適用。
- **スクリーンスペース環境遮蔽 (SSAO)**: 原子同士の接触部や分子内部の空隙にリアルなソフトシャドウ（接触影）を落とし、立体的な奥行き感を大幅に向上。
- **Eye-Dome Lighting (EDL)**: 輪郭やエッジの幾何形状を強調するノンフォトリアリスティックシェーディング。
- **デプスピーリング (Depth Peeling)**: 半透明オブジェクトの多重透過時に発生する描画順序のアーティファクトを解消。
- **アンチエイリアシング**: MSAA および FXAA によるジャギーのない滑らかな描画。

-----

## 2. スタジオ照明と環境設定

- **マルチライト構成**: キーライト、フィルライト、バックライトの強度と色温度を個別に制御可能。
- **シャドウマッピング**: 平面や分子間における方向性シャドウの投影。
- **フロアグリッド・反射**: プレゼンテーションや論文投稿図向けの床面反射効果。

-----

## 3. プリセットとパフォーマンス

- Low, Medium, High, Ultra などの品質プリセットを用意しており、内蔵 GPU やノート PC 環境でも快適なフレームレートを維持できるように最適化されています。
- ツールバーの 3D スタイル選択メニューからワンクリックで切り替え可能。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 高解像度スクリーンショット出力
- [プラグイン: Blender Export Pro](./Plugin-Blender-Export-Pro-JP) — Blender による本格的なレイトレーシングレンダリング

-----

*このページは **Advanced Rendering v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
