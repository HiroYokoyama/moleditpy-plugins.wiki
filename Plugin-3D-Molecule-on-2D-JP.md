# プラグイン: 3D Molecule on 2D

**3D Molecule on 2D** は、MoleditPy の 2D スケッチキャンバス上に 3D 深度表現（奥行きフェード）と直感的な 3D 回転機能を統合し、2D 作図を行いながら分子を 3 次元的に回転・配置できるようにするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_3d-molecule-on-2d`](https://github.com/HiroYokoyama/moleditpy_3d-molecule-on-2d) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Settings ▸ 3D Molecule on 2D...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 統合された 3D 深度表現（デプスキュー）

- **距離フェード**: 視線平面に対する各原子・結合の $z$ 座標に基づき、手前の原子は明瞭な元素色、奥の原子は徐々に白っぽく減衰（フェード）させて描画します。2D キャンバス上でありながら、立体的な立体配座や重なり具合を一目で把握できます。
- **フェード強度の調整**: 設定ダイアログからデプスキューの強弱を自由に変更可能。コントラストや論文用出力の好みに合わせて調整できます。
- **シーン全体／分子別の適用モード**: キャンバス上の全分子に対して一括で深度を適用するか、各分子ごとに個別に深度を正規化するかを選択できます。

-----

## 2. 2D キャンバス上でのインタラクティブな 3D 回転

- **直接ドラッグによる回転**: 原子や結合をドラッグすることで、分子の重心を中心に 3 次元空間内で自在に回転できます。
- **分子ごとの独立回転**: 複数の分子が描かれているキャンバスにおいて、周囲の分子を動かさずに特定の分子だけを回転させることが可能です。反応基質と触媒の接近配座や錯体構造のレイアウト調整に威力を発揮します。
- **トラックボール操作**: カーソルの水平・垂直移動に追従する自然な回転フィーリング。

-----

## 3. 連携と互換性

- **Reaction Sketcher との完全併用**: Reaction Sketcher プラグインの反応矢印やテキスト注釈、括弧と同一キャンバス上で破綻なく共存します。
- **プロジェクト保存**: 回転姿勢や深度設定はセーブ/ロードハンドラにより MoleditPy プロジェクトファイルにそのまま保存されます。
- **画像出力**: 2D キャンバスを PNG や SVG でエクスポートする際にも、深度フェード効果が美しく反映されます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Reaction Sketcher](./Plugin-Reaction-Sketcher-JP) — 2D 反応式描画
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — 3D ビューアの視点保存・再現
- [プラグイン: Auto Rotator](./Plugin-Auto-Rotator-JP) — 3D ビューアの自動連続回転

-----

*このページは **3D Molecule on 2D v4.0.0** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
