# プラグイン: 3D Molecule on 2D

**3D Molecule on 2D** は、MoleditPy の 2D キャンバスに奥行きを表示し、キャンバス上で分子を 3 次元的に回転できるようにするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_3d-molecule-on-2d`](https://github.com/HiroYokoyama/moleditpy_3d-molecule-on-2d) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Settings ▸ 3D Molecule on 2D...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. ツールバー

プラグインツールバーに 3 つのボタンが追加されます。

- **Clean Up 3D**: 2D の図を 3D 構造に合わせて並べ直します。使える 3D 構造がない場合は、先に作成します。
- **Rotate 3D**: オンの間、原子や結合をドラッグすると、その分子が中心の周りに回転します。ほかの分子は動きません。
- **3D on 2D Settings...**: 設定画面を開きます。

-----

## 2. 奥行きの表示

奥にある原子と結合ほど白く薄く表示します。奥行きは分子ごとに判定します。この表示は、書き出した 2D 画像にも反映されます。

-----

## 3. 設定

`Settings ▸ 3D Molecule on 2D...` で開きます。

| 設定 | 初期値 | 説明 |
| :--- | :--- | :--- |
| Enable Plugin | オン | プラグインを有効にします |
| Show 3D Depth Cues (Whiting) | オン | 上記の奥行き表示 |
| Strength | 80% | 薄くする強さ |
| Embed without Hydrogens (Cleaner) | オン | 重原子から 3D 構造を作ります |
| Force Direct Conversion | オフ | 2D 座標をそのまま使います。上の項目がオンのときに選べます |
| 3D-to-2D Scale | 50 | 3D 座標から作る図の大きさ（10～200） |

-----

## 4. 保存と書き出し

- 各原子の奥行きと設定はプロジェクトファイルに保存します。Undo/Redo でも奥行きを保ちます。
- 図からの MOL 書き出しには Z 座標が含まれます。
- [Reaction Sketcher](./Plugin-Reaction-Sketcher-JP) と一緒に使えます。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Reaction Sketcher](./Plugin-Reaction-Sketcher-JP) — 2D 反応式描画
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — 3D ビューアの視点保存・再現
- [プラグイン: Auto Rotator](./Plugin-Auto-Rotator-JP) — 3D ビューアの自動連続回転

-----

*このページは **3D Molecule on 2D v4.0.2** を対象に、2026-10-28 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
