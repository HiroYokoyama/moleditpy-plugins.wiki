# Plugin: Structural Updater (日本語)

**Structural Updater** は、2D の図に加えた変更を、分子全体を作り直さずに既存の 3D 構造へ反映するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Structural_Updater`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Settings ▸ Structural Updater...` (メイン画面の変換ボタンとも連動) |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, NumPy, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 変更の反映

1. 図を 3D に変換します。ボタンが **Apply 2D Changes to 3D** に変わります。
2. 2D の図を編集します。
3. **Apply 2D Changes to 3D** を押します。

- 変更していない原子は位置を保つので、調整した二面角や配置はそのまま残ります。追加・変更した部分だけを作成し、MMFF（または UFF）で最適化します。
- すべての原子にすでに位置があるとき（結合距離にある原子の間に金属と配位子の結合を描いた場合など）は、座標をそのまま保ち、力場計算を行いません。
- 一致する原子が少なすぎる場合、最適化に失敗した場合、元の位置が新しい結合や立体化学に合わない場合は、全体を変換し直します。その旨はステータスバーに表示します。
- 削除した原子にかかる 3D の拘束条件は取り除きます。
- 全体を変換し直したいときは、変換ボタンの右クリックメニューからモードを選びます。

-----

## 2. 設定

`Settings ▸ Structural Updater...` の項目は **Enable Plugin** だけです。オフにすると、ボタンは通常どおり分子全体を変換します。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Step Optimizer (日本語)](./Plugin-Step-Optimizer-JP) — インタラクティブなステップ実行力場最適化
- [Plugin: Bond Editor (日本語)](./Plugin-Bond-Editor-JP) — 3Dでの直接結合操作
- [Plugin: Group Template (日本語)](./Plugin-Group-Template-JP) — 3Dモデルへの定型官能基の直接導入

-----

*このページは **Structural Updater v2026.12.24.1** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
