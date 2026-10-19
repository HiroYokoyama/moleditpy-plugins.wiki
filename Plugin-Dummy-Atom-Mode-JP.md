# Plugin: Dummy Atom Mode (日本語)

**Dummy Atom Mode** は、2D分子描画エディタにダミー原子（`*` / ワイルドカード、原子番号0）描画モードを追加し、ツールバーからダミー原子や置換基接続アンカーを配置できるようにするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Dummy_Atom_Mode`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | プラグインツールバー上のボタン `Dummy Atom *` |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **ダミー原子（ワイルドカード）のサポート**: `*` 記号を RDKit の原子番号 0（ダミー原子）として安全にマップし、ポリマーの繰り返し単位、置換基接続アンカー、任意の官能基修飾位置を2D上で描画可能にします。
- **ツールバー連携**: プラグインツールバーにトグルボタン `Dummy Atom *` を追加し、2D描画シーンの入力モードと双方向に同期します。
- **専用のCPKカラー表示**: 通常の元素と明確に区別できるよう、ダミー原子には専用の中立グレー（`#808080`）が割り当てられ、2Dスケッチおよび3Dビューポート（PyVista）の双方で自然に描画されます。
- **安全なRDKit連携**: RDKit の C++ コンストラクタを安全にフックしているため、ダミー原子を含む分子でも原子価エラーによるクラッシュを回避します。

-----

## 2. 基本的な操作手順

1. ツールバーの **Dummy Atom \*** ボタンをクリックしてダミー原子入力モードにします。
2. 2Dキャンバス上をクリックしてダミー原子を配置するか、既存の骨格から結合を伸ばして配置します。
3. テンプレート接続のアンカーや、量子化学計算用の参照中心（ゴースト原子など）として活用できます。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Group Template (日本語)](./Plugin-Group-Template-JP) — アンカー位置への定型官能基の結合
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 3Dでのゴースト原子・カスタムラベル設定
- [Plugin: NICS Placer (日本語)](./Plugin-NICS-Placer-JP) — 磁気遮蔽テンソル計算用Bqゴースト原子の自動配置

-----

*このページは **Dummy Atom Mode v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
