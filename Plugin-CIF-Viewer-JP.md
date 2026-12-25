# プラグイン: CIF Viewer

**CIF Viewer** は `.cif` ファイル専用の可視化ビューアです：単位格子/スーパーセルのレンダリング、熱楕円体表示、ディスオーダーを考慮した結合判定を備え、パースには [pymatgen](https://pymatgen.org/) を使用します（pymatgen が無い場合は内蔵パーサーにフォールバックします）。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_cif_viewer`](https://github.com/HiroYokoyama/moleditpy_cif_viewer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `View ▸ CIF Viewer Panel`（ドックパネル）+ `.cif` ファイルオープナー + **Thermal Ellipsoids** 3D スタイル |
| 追加の依存関係 | pymatgen, RDKit, PySide6, PyVista, NumPy |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 概要

`.cif` ファイルを開く、またはドラッグ&ドロップすると、**Structure**、**Info**、**Supercell**、**Ellipsoids**、**Cell / Axes** の5つのタブを持つコントロールパネルがドッキングされます。プラグインは独自の3Dスタイル（"Thermal Ellipsoids"）を登録するため、メインアプリのスタイルセレクタから通常のボール&スティック表示と楕円体表示を切り替えられます。

-----

## 2. Structure タブ

- 現在のファイル名を表示するファイルローダー。
- 複数の構造を含む CIF 用の構造選択テーブル。
- ディスオーダーのある構造では **Disorder Part** で表示するパートを選びます。
- **Display Mode**：**Whole Molecule**（既定）、**Asymmetric Unit**、**Packing**。
- **Display Style**：**Show hydrogen atoms**（重水素と三重水素を含む）、**Show bonds**、**Determine bond order (RDKit)**（既定はオフ。全パート表示中は使えず、**Max number of atoms**（既定 300）までが対象）。
- 結合判定は、共有結合半径の和に許容誤差 0.45&nbsp;Å を加えた値で行います（重元素の固体も対象）。占有率、ディスオーダーグループ、ディスオーダーアセンブリを考慮します。
- サマリーボックス：単位格子の原子数、表示中の原子数、推定結合数、現在のスーパーセルの繰り返し数。表示のエラーもここに出ます。
- **Export Current View CIF...** は、表示中のスーパーセル（複製や結合の修正で加わった原子を含む）を新しい `.cif` ファイルに書き出します。占有率は保持し、混合サイト（例：同じ位置に Fe 0.3 / Ni 0.7）は元素ごとに 1 行ずつ書き出します。
- CIF には正の格子長と、0°～180° の角度が必要です。上限は 1 ファイル 64 MiB、展開後 100,000 原子、周期的な結合解析は 5,000 サイトです。
- **占有率と混合サイト** — すべての原子について、部分占有率をファイルから読み取ります。1 つの位置を 2 つの元素が共有する場合は占有率の高い元素を描画し、粉末パターンと書き出しには全組成を使います。
- **フォールバック読み込み** — pymatgen で読めないファイルは内蔵リーダーが読み込みます。CIF の引用符規則に従うため、`C1'` や `O5''` のようなプライム付きラベル（ヌクレオチド、糖）も読み込め、異方性変位パラメータのループが先にあっても座標のループを見つけます。ファイルの対称性も適用します。このリーダーを使ったことや、省いたもの・仮定したものがあれば、ファイル名の下に表示します。

-----

## 3. Info タブ

CIF ファイルからパースされた読み取り専用・選択可能な結晶学的メタデータで、3つのボックスにグループ分けされています。

| グループ | 項目 |
| :--- | :--- |
| Crystal & Unit Cell | 空間群（名前と番号）、結晶系、格子定数 a/b/c/α/β/γ、体積、Z、Z'、密度、μ、F(000) |
| Data Collection | 温度、波長、結晶サイズ、θ 範囲、hkl 範囲、収集/独立反射数、R(int)、完全性 |
| Refinement | 精密化手法、反射/パラメータ/拘束の数、GOOF、R1、wR2、R1（全データ）、wR2（全データ）、最大シフト、Flack パラメータ、差フーリエピーク/ホール |

CIF に無い項目は `N/A` と表示されます。**Simulate Powder Pattern (XRD)...** ボタン（構造が読み込まれると有効化）をクリックすると、現在の構造からシミュレートした粉末X線回折パターンを計算・プロットする別のダイアログが開きます — Structure タブでディスオーダーの変種が選択されている場合は、その変種を使ってシミュレーションします。全パートを表示している場合、各パートは精密化された占有率で散乱し、混合サイトは含まれるすべての元素から散乱します。

-----

## 4. Supercell タブ

- a/b/c の繰り返し数を指定する 3 つのスピンボックス（範囲 0.1～8、既定 1）。矢印は 0.1 刻みで、横の `+1`/`-1`/`+0.5`/`-0.5` ボタンでまとめて増減できます。**小数**の繰り返し数では、両端の面で切り落としたスラブになり、切断面をまたぐ分子もそのまま切れます。
- **Keep molecules connected**（既定はオン）は、セル境界で分かれる分子を補完します。大きな Packing 表示ではオフにしてください。
- **Apply** と、**1x1x1** / **2x2x2** / **3x3x3** のプリセット。

-----

## 5. Ellipsoids タブ

**Thermal Ellipsoids** レンダリングスタイルのコントロール：

- **Show Circles** トグル。楕円体の輪郭円のカラーピッカー（デフォルト黒）と幅スピンボックス（1–10、デフォルト 2）付き。
- **Probability %** スピンボックス（1.0–99.9%、デフォルト 50.0%）— 標準的な結晶学的変位楕円体の確率レベルです。
- **Fix Hydrogen Atom Size** トグルと **H Scale (%VDW)** スピンボックス（1–100%、デフォルト 20%）— CIF ファイルは水素の異方性変位パラメータを精密化しないことが多いためです。等方性で精密化された原子は球として描画され、他の原子の楕円体を使うことはありません。
- **Switch to Ellipsoids Style** ボタン。メインツールバーのスタイルチェックマークも更新します。

Thermal Ellipsoids スタイルが選択されている状態で CIF 以外の分子がアクティブになった場合、ビューアは Ball-and-Stick を使います。

-----

## 6. Cell / Axes タブ

- **Show Unit Cell** トグルと、オプトインの **Scale Cell Box to Supercell** チェックボックス（デフォルトでは、スーパーセルが大きくても描画される箱は常に単一の 1×1×1 セルを表します）。
- a/b/c 個別の **Axes** トグル、軸の太さ（1–12、デフォルト 5）、フォントのドロップダウン（arial/courier/times）、フォントサイズ（8–48、デフォルト 20）。
- 5つのカラーピッカー：軸 A、軸 B、軸 C、セルの辺、原点の球。
- 結晶軸方向へのワンクリックカメラ整列のための、2×3 の視点方向ボタングリッド（a, b, c, -a, -b, -c）。

-----

## 7. 典型的なワークフロー

1. `.cif` ファイルを開く（`File ▸ Import` またはドラッグ&ドロップ — `.cif` オープナーは自動登録されています）— CIF Viewer パネルが自動的にドッキングされます。
2. Info タブでパースされた空間群、格子定数、精密化統計を確認する。
3. Supercell タブで必要な a/b/c の繰り返し数を設定し、高分子や拡張構造を扱う場合は **Keep molecules connected** を切り替え、結合と水素の表示は Structure タブで調整する。
4. 変位楕円体レンダリングが必要なら Ellipsoids タブから Thermal Ellipsoids スタイルに切り替え、確率レベルと水素スケールを調整する。
5. Cell / Axes で単位格子の箱を表示し、公表用のビューのために結晶軸に沿ってカメラを整列する。
6. 現在レンダリングされているスーパーセルを新しいファイルとして保存したい場合は **Export Current View CIF...** を、回折パターンを比較したい場合は Info タブから Simulate Powder Pattern (XRD) を使用する。

-----

## 8. プラグイン開発者向け

ほかのプラグインは `mw.moleditpy_cif_viewer`（`api_version` 1、`structure()`、`path()`）を通じて、読み込まれている構造を取得できます。契約の内容は `cif_viewer/api.py` に記載されています。File > New（または別のファイルを開くこと）で CIF は読み込み解除され、`structure()` は None を返します。

-----

## 9. 関連ページ

- [Official Plugins](./Official-Plugins-JP) — プラグイン全カタログ
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export-JP)

-----

*このページは **CIF Viewer v2.1.6** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
