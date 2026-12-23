# Plugin: Tblite Calculator（日本語）

**Tblite Calculator** は、[tblite](https://github.com/tblite/tblite) ライブラリで GFN-xTB の計算（一点計算、構造最適化、振動数、分子軌道の表示）を行います。既定の一点計算は原子を動かしません。構造最適化と振動数のモード（v0.2.0 から）には ASE が必要です。同じエンジンによる専用の最適化プラグインとして [xTB Optimizer](./Plugin-xTB-Optimizer-JP) もあります。

> [!WARNING]
> **v0.5.2 以前をお使いの方は v0.5.3 へ更新してください。** 振動の再生中や、別の結果を読み込んだ直後に保存したファイルやプロジェクトは、ずれた構造や混ざった構造を含むことがあります。確認して保存し直してください。直線分子で 3N-6 個のモードが出ている振動数は、計算し直してください。IP/EA のレポートには、実際に使った IPEA1-xTB ではなく、画面で選んでいた手法の名前が書かれていました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_tblite_calculator`](https://github.com/HiroYokoyama/moleditpy_tblite_calculator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ Tblite Calculator...` |
| 追加の依存関係 | `tblite` — Windows では conda-forge から入れてください（`mamba install -c conda-forge tblite-python`）。PyPI には Windows 用の wheel がありません。`ase`（`pip install ase`）は構造最適化と振動数にだけ必要です |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![Tblite Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_tblite_calculator/main/docs/screenshot.png)

-----

## 1. 機能

- **手法**：GFN2-xTB、GFN1-xTB、IPEA1-xTB。
- **物性**：全エネルギー、力（最大値・RMS）、Mulliken 電荷、原子ごとのエネルギー、双極子・四極子モーメント、HOMO/LUMO とギャップ付きの軌道エネルギー、Wiberg 結合次数。
- **垂直 IP / EA**：xtb プログラムの `--vipea` と同じ手順による IPEA1-xTB（ΔSCC のエネルギー差から経験的 IPEA シフト 4.8455 eV を引いた値）。
- **溶媒和**：ALPB と GBSA。溶媒の一覧は編集でき、tblite が知っている溶媒名なら入力できます。CPCM/COSMO/PCM は ddX 対応の tblite ビルドが必要で、標準のパッケージには含まれないため選べません。
- **構造最適化**（v0.2.0 から、ASE が必要）：LBFGS、BFGS、FIRE を選べ、ステップの表と収束のグラフをリアルタイムに表示し、Cancel ボタンで中止できます。最適化した座標は、元に戻す操作 1 回分としてエディタに戻ります。
- **振動数**（v0.2.0 から、ASE が必要）：数値ヘッシアンから調和振動数を求め、ZPE と IR 強度も出します。**Vibrations** タブにモードの一覧とスペクトルを表示し、選んだモードを 3D 表示で動かします。構造最適化と振動数は続けて実行できます。
- **分子軌道**（v0.3.0 から）：**Orbitals** タブで軌道を選んで **Show orbital** を押す（または行をダブルクリックする）と、その軌道の +/− の等値面を 3D 表示に描きます。**Save cube…** で Gaussian cube ファイルとして保存できます。等値面の値、不透明度、色、グリッド点数、余白を変えられ、スピン分極した計算では α と β の軌道を分けて一覧・表示します。軌道の評価には ORCA / Gaussian / GAMESS / Molden Result Analyzer と同じエンジンを使います。
- **結果の保存**（v0.4.0 から）：tblite は MoleditPy の中で動き、自分ではファイルを書かないため、**Save results…** で指定した名前に結果を書き出します。`<名前>.txt` は設定・概要・原子ごとの電荷/エネルギー/力・軌道・結合次数・最適化のステップ・IR 強度付きの振動数・最終構造をまとめたテキストのレポート、`<名前>_orbitals.csv` は軌道エネルギーと占有数、`<名前>.molden` は基底関数と MO 係数で、[Molden Analyzer](./Plugin-Molden-Analyzer-JP)、Jmol、Avogadro、Multiwfn、PySCF で開けます。Molden ファイルは、軌道表示と同じ基底関数のチェックを通ったときだけ書き出します。
- **保存メニュー**（v0.5.1 から）：Save results はメニューになり、**Results file (.pmetbl)…** で再び開くための結果ファイルを、**Logs (report, orbital CSV, Molden)…** でレポート・CSV・Molden ファイルを保存します。
- **結果の読み込み**（v0.5.0 から）：Save results で `<名前>.pmetbl` も書き出します。分子・設定・MO 係数や基準振動を含むすべての結果が入っています。**Load results…**、**File > Open**、ウィンドウへのドラッグ＆ドロップで開くと、分子がエディタに戻り、すべてのタブが計算直後と同じ状態になります（軌道表示や振動アニメーションも使えます）。再計算はしません。未保存の変更について確認したうえで、新しい文書として開きます（0.5.3）。
- **グラフ・GIF の保存**（v0.5.0 から）：最適化のグラフや IR スペクトルを PNG・SVG・CSV で、選んだ振動を GIF アニメーションで保存できます（FPS・背景の透過・高画質の設定あり）。変位の矢印の長さは **Arrow scale** で変えられます。
- **軌道の並び順**（v0.5.0 から）：Orbitals タブでは、エネルギー準位図のように高い軌道を上、低い軌道を下に表示します。
- **レイアウト**（v0.4.1）：設定は左のスクロールできる列、結果は右側に表示します。マウスホイールで設定列をスクロールしても値は変わりません。
- **結果の概要パネル**：エネルギーを上に大きく出し、そのほかの値をラベル付きの表に並べます。最適化が収束していないときや虚振動があるときは警告を出し、Copy ボタンで概要をテキストとしてコピーできます。このパネルは AIMNet2 Calculator、OrbMol Calculator と共通で、3 つとも同じ見た目になります。
- **電荷とスピン**：分子（RDKit の形式電荷とラジカル電子）から読むか、手で設定します。Advanced では一様電場とスピン分極も使えます。
- 計算はバックグラウンドのスレッドで行い、ダイアログは操作できるままです。

**振動数について**：tblite の力の差分（0.005 Å の刻み、6N 回の一点計算）から求めるので、最適化した構造で実行してください。停留点でない構造だと、概要に警告が出ます。IR 強度は tblite の双極子を使った二重調和近似で、イオンでは質量中心まわりの双極子を使います。

**分子軌道について**：tblite は基底関数を返さないため、プラグインが tblite 0.8.0 のパラメータ表から GFN2 / GFN1 / IPEA1 の基底関数を組み立て直し、描く前に tblite 自身の重なり行列と照合します。将来の tblite で基底関数やその約束が変わった場合は、間違った軌道を出さずにメッセージを出して表示を止めます。IPEA1 には広がった拡散 s 関数があるため、空軌道が既定の余白 4 Å からはみ出すことがあります。等値面が途中で切れて見えるときは余白を広げてください。0.5.2 からは、共通 MO エンジンの書き出し最適化により `.cube` ファイル出力が約 3〜3.5 倍高速化（出力は完全一致）されました。

-----

## 2. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [xTB Optimizer](./Plugin-xTB-Optimizer-JP) — 同じエンジンによる構造最適化

-----

*このページは **Tblite Calculator v0.5.3** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
