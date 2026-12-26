# プラグイン: Gaussian MO Analyzer

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**Gaussian MO Analyzer** は、Gaussian のフォーマット済みチェックポイントファイル（`.fchk`, `.fch`, `.fck`）から分子軌道係数および基底関数情報を読み込み、HOMO や LUMO などの分子軌道（MO）の 3D 等値面を計算して表示するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/_old/Gaussian_MO_Analyzer/gaussian_fchk_mo_analyzer/`、ZIP は [リリース v2026.11.05](https://github.com/HiroYokoyama/moleditpy-plugins/releases/download/v2026.11.05/gaussian_fchk_mo_analyzer.zip) から配布) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.fchk` ファイル関連付け（Gaussian FCHK Loader 経由）および `Plugin ▸ Gaussian MO Analyzer` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, NumPy, PyVista, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 軌道の等値面

FCHK ファイルの基底関数と MO 係数から軌道を計算するので、`cubegen` は不要です。一覧で軌道を選び、**Generate & Visualize** を押します。グリッドは各軸 125 点まで指定できます（既定 40）。

球面とデカルトの S、P、D、F 殻と、球面の G 殻に対応します。それ以外の基底関数を含むファイルは、誤った形を描かないように読み込みを拒否します。

-----

## 2. 軌道の一覧

- alpha 電子数をもとに、HOMO、LUMO とその前後の軌道にラベルを付けます。ファイルにあれば軌道エネルギーも表示します。
- 非制限（UHF / UDFT）のファイルでは alpha 軌道だけを表示します。HOMO と LUMO も alpha 側の値です。

-----

## 3. 見た目の調整

- 既定では、正の部分が赤、負の部分が青です。
- **Isovalue** は、波動関数の振幅の閾値（bohr^-3/2）です。
- **Opacity** を下げると、ローブの内側の原子が見えます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) — 数値検証の範囲と残る制約
- [プラグイン: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer-JP) — `.fchk` ファイルからの振動数解析
- [プラグイン: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader-JP) — `.fchk` ファイルの自動判別ディスパッチャー
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 事前生成された Gaussian `.cube` ファイルの描画

-----

*このページは **Gaussian MO Analyzer v2026.10.31** を対象に、2026-11-03 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
