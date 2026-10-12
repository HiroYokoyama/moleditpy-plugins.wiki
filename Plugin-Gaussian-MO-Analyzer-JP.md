# プラグイン: Gaussian MO Analyzer

**Gaussian MO Analyzer** は、Gaussian のフォーマット済みチェックポイントファイル（`.fchk`, `.fch`, `.fck`）から分子軌道係数および基底関数情報を直接読み込み、HOMO、LUMOをはじめとする任意の分子軌道（MO）の 3D 等値面（アイソサーフェス）をオンザフライ計算して可視化するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Gaussian_MO_Analyzer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `.fchk` ファイル関連付け（Gaussian FCHK Loader 経由）および `Plugins ▸ Gaussian MO Analyzer...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, NumPy, PyVista, PyQt6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. オンザフライの分子軌道計算

- **Cube ファイル生成をバイパス**: 外部の `cubegen` ツールなどを呼び出す必要がなく、Python コード内で縮約 Gaussian 基底関数を 3D 格子上で直接評価して等値面をリアルタイム生成します。
- **厳密な数学的一貫性**: 球面調和関数型および直交多項式型の S, P, D, F シェル、および球対称 G シェルに対応。厳密な展開ができない特殊基底関数を含むファイルについては、**誤った形状を黙って描画するのではなく明示的に読み込みを拒否**する安全設計を採用しています。

-----

## 2. 軌道エネルギー準位図と軌道選択

- **HOMO / LUMO の自動判定**: 最高被占軌道（HOMO）および最低空軌道（LUMO）を自動検出し、HOMO-LUMO ギャップを電子ボルト（$\mathrm{eV}$）および Hartree 単位で明示。
- **エネルギー準位図 (MO Diagram)**: 軌道エネルギーの階段状ダイアグラムを表示し、電子占有数（2重占有、不対電子 SOMO、空軌道）を視覚的に確認可能。
- **開殻系のスピン分離**: 非制限計算（UHF / UDFT）における $\alpha$ スピン軌道と $\beta$ スピン軌道を独立して切り替え表示できます。

-----

## 3. 3D 等値面のスタイリング

- **位相の色分け表示**: 正の位相（青色）と負の位相（赤色／黄色）を標準配色で美しくレンダリング。
- **アイソバリュー（等値面閾値）の動的調整**: スライダー操作により、軌道の広がりや節面の現れ方を即座に調整できます。
- **透過率とメッシュ表示**: アイソサーフェスの不透明度を調整し、軌道ローブの内側にある分子骨格（原子・結合）を見通すことができます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer-JP) — `.fchk` ファイルからの振動数解析
- [プラグイン: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader-JP) — `.fchk` ファイルの自動判別ディスパッチャー
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 事前生成された Gaussian `.cube` ファイルの描画

-----

## 現在の動作とデータの扱い

Cube データを描画前に検証し、Cube ビューアーと同じ256 MiB／2,000,000点の読み込み制限を使用します。グリッドのコントロールは各軸125点までです。計算キャッシュは入力内容とグリッド設定を識別し、異なる FCHK 入力が別の計算の Cube を使い回さないようにします。

-----

*このページは **Gaussian MO Analyzer v2026.10.13** を対象に、2026-10-12 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
