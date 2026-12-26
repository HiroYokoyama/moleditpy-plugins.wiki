# プラグイン: QTAIM Analyzer

**QTAIM Analyzer** は、ORCA や Gaussian が書き出した波動関数ファイル（`.wfn`・`.wfx`）から、電子密度のトポロジー（QTAIM、AIM 解析）を調べるプラグインです。結合・環・かごの臨界点を探して性質を一覧にし、ボンドパスとともにメインウィンドウの 3D 表示に描きます。ρ と ∇²ρ の 2D マップを描き、原子ベイスンの積分から原子電荷と共有電子数も求めます。外部プログラムは要りません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_qtaim_analyzer`](https://github.com/HiroYokoyama/moleditpy_qtaim_analyzer) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ QTAIM Analyzer...` |
| 追加依存関係 | なし（MoleditPy 本体に含まれる NumPy、Matplotlib、PySide6、PyVista、RDKit のみ） |

![QTAIM Analyzer](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_qtaim_analyzer/main/img/qtaim_analyzer.png)

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 使い方

1. 波動関数ファイルを書き出します。ORCA では計算後に `orca_2aim 名前` を実行します。Gaussian ではルートに `Output=WFN` を加え、入力の最後にファイル名を書きます。有効内殻ポテンシャル（ECP）を使う場合は `Output=WFX` にしてください（§6 参照）。
2. `Extensions ▸ QTAIM Analyzer...` を選び、**Open WFN/WFX File...** でファイルを開くか、このウィンドウにファイルをドロップします。開いていたドキュメントは、ファイルの分子に置き換わります。未保存の変更があれば、先に確認が出ます。開いたファイルは MoleditPy の現在のファイルにはなりません。
3. 計算する項目にチェックを入れ、**Calculate** を押します。最初は **Critical points and bond paths** がオンです。**Atomic charges and shared electrons** は時間がかかるためオフになっています。どちらも後から追加でき、計算済みの項目はグレーアウトします。
4. 表の行を選ぶと、その臨界点が 3D 表示で強調されます。**Unselect** で解除できます。**Export CSV...** は表示中の表を保存します。

時間のかかる計算では進捗を表示し、途中でキャンセルできます。臨界点の探索は、小さな分子なら 1 秒未満、60 原子で約 12 秒です。

-----

## 2. 臨界点

| 列 | 意味（原子単位、パスの長さは Å） |
| :--- | :--- |
| CP, Atoms | 臨界点の名前と、ボンドパスが結ぶ原子 |
| rho, Laplacian | 電子密度 ρ とそのラプラシアン ∇²ρ |
| Ellipticity | 楕円率 λ₁/λ₂ − 1（結合臨界点のみ） |
| G, V, H | 運動・ポテンシャル・全エネルギー密度 |
| \|V\|/G | ポテンシャルエネルギー密度と運動エネルギー密度の比 |
| Path / A | ボンドパスの長さ |

臨界点の数が Poincaré–Hopf の関係 *n* − *b* + *r* − *c* = 1 を満たすかどうかを、表の下に表示します。満たさない場合は、見つかっていない点があります。

-----

## 3. 原子電荷と共有電子数

ρ の勾配の経路が横切らない面で分子を原子ベイスンに分け、それぞれの中で密度を積分します。水で数秒、ベンゼンで約 12 秒かかります。

| 列 | 意味 |
| :--- | :--- |
| Electrons, Charge | ベイスン内の電子数と、核電荷から電子数を引いた電荷 |
| Localization | ベイスン内にとどまる電子数（局在化指標） |
| Integral of Laplacian | 厳密なベイスンでは 0。境界面の誤差の目安 |
| Delocalization | 2 原子が共有する電子数（非局在化指標）。0.01 以上を表示 |

電荷の精度は約 0.002 です。電子数の合計と分子の電子数の比較を、表の下に表示します。

-----

## 4. 2D マップ

**2D Map...** は、3 つの原子を通る平面に ρ または ∇²ρ を描きます。**From Selected Point** は、表で選んだ臨界点のまわりの原子を選びます。**Offset** で平面を法線方向に動かせます。既定の配色では、∇²ρ のマップの赤と実線が正、青と破線が負で、負の領域に電子密度が集中しています。

臨界点とボンドパスは、計算済みで平面の近くにあるものを表示します。**Show in 3D view** でメインウィンドウの平面上にもマップを表示できます。**Export CSV...** は値を、**Save Image...** は PNG・SVG・PDF を保存します。

-----

## 5. 表示とプロジェクト

**Model** では分子の表示を、AIM モデル（小さな原子と細い棒）、通常の表示、半透明、非表示から選びます。**Drawing Settings...** では、3D 表示の色・大きさ・不透明度・ラベル、2D マップの色・線の太さ・大きさ、ボンドパスを破線にする ρ のしきい値を設定します。その中の **Atom labels** をオンにすると、表や 2D マップと同じ原子名（C1、H2 など）が 3D 表示に出ます。**Save As...** で、この画面の設定をプリセットとして保存できます。設定はウィンドウを閉じるときに保存され、次回以降に引き継がれます。

結果はファイルの構造に対するものなので、メインウィンドウで原子を動かすと描画は隠れます。Undo で元に戻すと、再び表示されます。

ウィンドウを開いたままプロジェクトを保存すると、結果と波動関数ファイルのフルパスが保存されます。プロジェクトを開くと、再計算せず、元のファイルがなくても結果を表示します。マップは保存されません。

書き出した CSV の先頭には、プラグインのバージョンと波動関数ファイルの名前がコメント行（`#`）で入ります。別のバージョンで計算した結果なら、そのバージョンも入ります。pandas では `comment="#"` で読み飛ばせます。画像にはメタデータとしてバージョンが入ります。

-----

## 6. 制限

- 基底関数は g 関数までです。それより高い関数を含むファイルは開けません。
- ECP を使った計算で、置き換えた内殻電子の密度が入るのは Gaussian の `.wfx` だけです。ORCA はどちらの形式にも書き出しません。内殻の密度がない場合、その原子の近くの値は信頼できず、ウィンドウにもそう表示します。さらに、LANL2DZ のヨウ素のように原子の位置に密度の極大がない場合は、ベイスン積分ができません。
- DFT の非局在化指標には単一行列式の式を使います。電子相関を含む方法では近似値です。
- 陰イオンのように密度が大きく広がる系では、原子核から 9 bohr より外の電子をわずかに取りこぼします。電子数の合計で確認できます。

計算方法、検証、文献は [AIM_CALCULATION.md](https://github.com/HiroYokoyama/moleditpy_qtaim_analyzer/blob/main/docs/AIM_CALCULATION.md) にあります。結果は慎重に検証していますが、利用する前にご自身でも確認してください。

-----

## 7. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Multiwfn Console](./Plugin-Multiwfn-Console-JP) — インストール済みの Multiwfn による解析
- [プラグイン: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) — ORCA の計算のそのほかの結果
- [プラグイン: Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer-JP) — Gaussian の計算のそのほかの結果

-----

*このページは **QTAIM Analyzer v0.6.0** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
