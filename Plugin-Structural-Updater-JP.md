# Plugin: Structural Updater (日本語)

**Structural Updater** は、2D分子エディタで置換基や結合を変更した際、既存の3D立体配座全体を壊すことなく、変更部分のみをインテリジェントに既存の3Dモデルへ反映・局所最適化するプラグインです。

> [!WARNING]
> **v2026.12.23 以前をお使いの方は v2026.12.24 へ更新してください。** 1 回の **Apply 2D Changes to 3D** で立体化学と他の部分を同時に変えると、3D 構造が別の異性体になることがありました。既存の原子どうしに引いた結合は 3D で閉じていませんでした。原子を削除した後も、拘束の原子番号は古いままでした。該当する構造と最適化を確認してください。
>
> **v2026.10.27 以前をお使いの方は v2026.12.23 へ更新してください。** 以前のバージョンでは、原子を削除した後の 2 回目の **Apply 2D Changes to 3D** で、原子が隣の原子の位置に置かれていました。該当する構造は 3D 変換をやり直してください。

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

## 1. 主な機能

- **既存3D構造の形状保持**:
  - 通常の変換処理では、2D側で小さな官能基を1つ変更するだけで分子全体の3D座標が再生成され、手動で合わせた二面角やドッキング配座が失われてしまいます。
  - 本プラグインは2Dと3Dの原子IDマッピング（`_original_atom_id`）を追跡し、変更されていない骨格部分の空間座標を完全に固定します。すべての原子に 3D の位置があるとき（結合距離にある金属と配位子を結んだ場合も含む）は、座標をそのまま保ち、力場計算を行いません（2026.12.24.1）。
  - 新たに追加された原子や置換基のみを局所的に埋め込みます。
- **拘束付き力場最適化**:
  - 骨格を固定した状態で、新規追加部分のみに対して UFF / MMFF 力場による拘束付き最適化を実行し、歪みのない結合長と角度を自動形成します。
- **変換ボタンの動的表示**:
  - 3D構造が存在する場合、変換ボタンのテキストが自動的に **「Apply 2D Changes to 3D」** へ変化し、局所更新モードが動作していることを視覚的に明示します。
- **自動フォールバック**:
  - トポロジーの大規模な変更など局所最適化が困難な場合は、自動的に安全な全体再変換へと切り替わります。

-----

## 2. 設定ダイアログ

メニューの `Settings ▸ Structural Updater...` から設定を開きます:
- **Enable Plugin**: プラグインの有効／無効を切り替えられます。無効にするとMoleditPy標準の常時全体3D変換に戻ります。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Step Optimizer (日本語)](./Plugin-Step-Optimizer-JP) — インタラクティブなステップ実行力場最適化
- [Plugin: Bond Editor (日本語)](./Plugin-Bond-Editor-JP) — 3Dでの直接結合操作
- [Plugin: Group Template (日本語)](./Plugin-Group-Template-JP) — 3Dモデルへの定型官能基の直接導入

-----

*このページは **Structural Updater v2026.12.24.1** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
