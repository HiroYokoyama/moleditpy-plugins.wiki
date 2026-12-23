# プラグイン: HOMA Analyzer

**HOMA Analyzer** は、MoleditPy の 3D 構造にあるすべての環について、芳香族性の指標 **HOMA**（Harmonic Oscillator Model of Aromaticity）を計算するプラグインです。3D 表示の各環の中心に値を表示し、HOMA で色分けした球も置けます。環の一覧は右側のパネルに表示され、環の一覧と環の結合長を CSV に書き出せます。直前の構造最適化が力場によるものだった場合は、力場の結合長が HOMA に向かないことを警告します。

> [!WARNING]
> **v0.1.6 以前をお使いの方は v0.1.7 へ更新してください。** ラベルをオフにした状態で原子を動かすと、表と 2 種類の CSV は古い値のままでした。そのように構造を編集した場合は、書き出し直してください。MMFF で最適化した構造（アズレン、2-ピリドンなど）では、「Aromatic」列が「no」になることもありました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_homa_analyzer`](https://github.com/HiroYokoyama/moleditpy_homa_analyzer) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Analysis ▸ HOMA Analyzer` |
| 追加依存関係 | なし（MoleditPy 本体に含まれる NumPy、PySide6、PyVista、RDKit のみ） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 使い方

1. 構造を作るか読み込み、3D 表示にします。量子化学計算で最適化した構造を使ってください（§4 参照）。
2. `Analysis ▸ HOMA Analyzer` を選びます。メインウィンドウの右側にパネルが開きます。
3. 値は表と、3D 表示の環の中心で読めます。構造が描き直されたり再最適化されたりすると、パネルは自動で計算し直します。**Recalculate** で手動でも計算し直せます。
4. 表の行を選ぶと、その環の結合が 3D 表示で黄色い管で強調されます。**Clear selection** で選択を外します。
5. **Export CSV...** で環の一覧を保存します。**Export bond lengths...** は環の結合 1 本につき 1 行で保存します。対象は選択中の環、何も選んでいなければすべての環です。

| 列 | 意味 |
| :--- | :--- |
| Ring | 環の番号。3D のラベルと対応します |
| Atoms | 結合順に並べた環の原子（原子番号は 1 から） |
| Size | 環の原子数 |
| HOMA | HOMA の値。パラメータのない結合を含む環は *n/a*（ツールチップに結合の種類を表示） |
| EN, GEO | HOMA = 1 − EN − GEO の分解。すべての結合が同じ種類の環のみ |

どちらの CSV も、先頭に直前の最適化手法と、あれば構造についての警告を書きます。結合長のファイルには、結合の原子・種類・長さ・R<sub>opt</sub>・α と、その結合の項 α(R<sub>opt</sub> − R)²/*n* が入ります。環ごとに項を合計して 1 から引くと、その環の HOMA になります。

-----

## 2. 3D 表示の設定

表の下のタブで、3D 表示に何を出すかを設定します。変更はすぐに反映され、次回以降も保たれます。

| タブ | 設定（既定値） |
| :--- | :--- |
| Labels | 表示（オン）、フォント（Arial。インストール済みの任意のフォント）、サイズ（18 pt）、**B** / *I* / <u>U</u>（太字オン）、色（固定の白、または HOMA のグラデーション）、小数桁数（3） |
| Spheres | 表示（オフ）、色（HOMA のグラデーション、または固定色）、半径（0.30 Å）、不透明度（60 %） |
| Gradient | カラーマップ（`coolwarm`。Mapped Cube Viewer と同じ一覧）、範囲（0〜1、**Fit to rings**）、凡例: 表示・タイトル・向き・目盛りの数・文字サイズ・文字色 |

グラデーションを使うラベルと球は、同じカラーマップと範囲を共有するので、凡例 1 つで両方を表せます。ラベルは Qt で描くため、インストール済みの任意のフォントと下線が使え、分子の手前に表示されます。

-----

## 3. 計算方法

結合 *n* 本の環について、HOMA = 1 − (1/*n*) Σ α<sub>j</sub>(R<sub>opt,j</sub> − R<sub>i</sub>)² です。パラメータは Krygowski（1993）の C–C、C–N、C–O、C–P、C–S、N–N、N–O を使います。それ以外の結合を含む環は *n/a* です。すべての結合が同じ種類の環は、Krygowski と Cyrański（1996）に従って EN（平均結合長の伸び）と GEO（結合交替）に分けます。環は RDKit の最小環集合（SSSR）で、結合長は 3D 座標から求めます。

式・パラメータ・EN/GEO の分解・引用文献は、文献と Crossref に照らして独立に確認しました。テストでは、文献値のベンゼン（C–C 1.397 Å で HOMA 0.979）と、ORCA の B3LYP/def2-SVP で最適化したベンゼン（HOMA 0.968）を再現し、r2SCAN-3c で最適化したナフタレン（0.812。文献値 0.802）とフェナントレン（外側の環 0.885、中央の環 0.535。MMFF94s では中央の環が 0.788）も確かめます。パラメータ表と文献の一覧は [README](https://github.com/HiroYokoyama/moleditpy_homa_analyzer#method) にあります。

-----

## 4. 構造についての警告

HOMA は結合長から計算するので、構造の精度がそのまま結果の精度になります。パネルは MoleditPy が記録した直前の最適化手法を読み、それが力場（MMFF94、MMFF94s、UFF、GAFF、Ghemical、PMEFF、力場による拘束付き最適化）の場合、または最適化せずに 3D 化しただけの場合に警告を出します。ファイルから読み込んだ構造や、量子化学計算のプラグインで最適化した構造では警告を出しません。MoleditPy 5.1.2 以降は記録された手法が構造に合わせて更新されるので、パネルはそれをそのまま使います。5.1.1 以前は新しい構造を読み込んでも直前の手法が残るため、パネルはその手法が表示中の構造のものかを確かめます。この場合、やり直しで戻した構造や `.pmeprj` から開いた力場の構造では警告が出ません。これら以外の名前で後から追加された力場は判定できません。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NICS Placer](./Plugin-NICS-Placer-JP) — 同じ環の中心に置く、磁気的な芳香族性の指標のプローブ
- [プラグイン: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer-JP) — NICS の結果の読み取り
- [プラグイン: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — HOMA に必要な構造最適化

-----

*このページは **HOMA Analyzer v0.1.7** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
