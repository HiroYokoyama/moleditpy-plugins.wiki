# プラグイン: Gaussian MO Analyzer

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**Gaussian MO Analyzer** は、Gaussian のフォーマット済みチェックポイントファイル（`.fchk`, `.fch`, `.fck`）から分子軌道係数および基底関数情報を直接読み込み、HOMO、LUMOをはじめとする任意の分子軌道（MO）の 3D 等値面（アイソサーフェス）をオンザフライ計算して可視化するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Gaussian_MO_Analyzer/gaussian_fchk_mo_analyzer/`、ZIP は [Releases](https://github.com/HiroYokoyama/moleditpy-plugins/releases/latest) から配布) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.fchk` ファイル関連付け（Gaussian FCHK Loader 経由）および `Plugins ▸ Gaussian MO Analyzer...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, NumPy, PyVista, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. オンザフライの分子軌道計算

- **Cube ファイル生成をバイパス**: 外部の `cubegen` ツールなどを呼び出す必要がなく、Python コード内で縮約 Gaussian 基底関数を 3D 格子上で直接評価して等値面をリアルタイム生成します。
- **厳密な数学的一貫性**: 球面調和関数型および直交多項式型の S, P, D, F シェル、および球対称 G シェルに対応。厳密な展開ができない特殊基底関数を含むファイルについては、**誤った形状を黙って描画するのではなく明示的に読み込みを拒否**する安全設計を採用しています。

-----

## 2. 軌道エネルギー準位図と軌道選択

- **HOMO / LUMO**: alpha 電子数がある場合、その占有境界に基づいて軌道リストへラベルを付けます。
- **軌道エネルギー**: FCHK にある alpha 軌道エネルギーを表示します。
- **開殻系**: UHF / UDFT でも表示対象は alpha 軌道です。beta 軌道の切り替え表示には対応していません。HOMO / LUMO も alpha チャネルの値です。

-----

## 3. 3D 等値面のスタイリング

- **位相の色分け表示**: 既定では正の振幅が赤、負の振幅が青です。
- **等値面閾値**: スピンボックスで波動関数振幅の閾値（$\mathrm{bohr^{-3/2}}$）を調整します。
- **透過率とメッシュ表示**: アイソサーフェスの不透明度を調整し、軌道ローブの内側にある分子骨格（原子・結合）を見通すことができます。

-----

## 利用上の注意

Cube の読み込みは256 MiB、2,000,000グリッド点まで対応します。グリッド生成は各軸125点まで指定できます。キャッシュした Cube は入力内容とグリッド設定に対応します。

-----

数値検証の範囲と残る制約は [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) を参照してください。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer-JP) — `.fchk` ファイルからの振動数解析
- [プラグイン: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader-JP) — `.fchk` ファイルの自動判別ディスパッチャー
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 事前生成された Gaussian `.cube` ファイルの描画

-----

*このページは **Gaussian MO Analyzer v2026.10.31** を対象に、2026-11-03 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
