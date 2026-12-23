# Plugin: Reaction Energy Diagram（日本語）

**Reaction Energy Diagram** は、論文品質の反応エネルギー図を専用のウィンドウで描きます。計算結果を次々に開きながら化合物のエネルギーを集め、各準位を化合物の和として書き、SVG、PDF、EPS、PNG、TIFF で書き出します。MoleditPy でほかのファイルを開いても **File ▸ New** をしても図は消えないので、多くの出力ファイルから値を集められます。

> [!WARNING]
> **v0.3.3 以前をお使いの方は v0.3.4 へ更新してください。** 以前のバージョンでは、メッセージなしで誤ったエネルギーが図に入ることがありました。別のフォルダーにある同名の出力ファイルは 1 つの化合物になって最後のファイルのエネルギーを使い、異常終了や未収束の計算も正常な結果として読み、遷移状態の直前の準位にエネルギーがないとさらに前の準位から障壁を測っていました。該当する図の値を確認してください。
>
> **v0.3.2 以前をお使いの方は v0.3.3 へ更新してください。** 以前のバージョンでは、Gaussian と GAMESS のファイルから常に最後の SCF エネルギーを読んでいました。MP2、結合クラスター、ダブルハイブリッド、ONIOM、G4、CBS-QB3 のジョブでは、これはその手法のエネルギーではなく、障壁が大きくずれることがありました。保存済みの図の数値は変わらないので、該当するファイルを読み直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_energy_diagram`](https://github.com/HiroYokoyama/moleditpy_energy_diagram) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ Reaction Energy Diagram...` + `.pmeedg` のオープナーとドロップハンドラー |
| 追加の依存関係 | `matplotlib` |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![Reaction Energy Diagram](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_energy_diagram/main/img/main.png)

-----

## 1. 機能

- **化合物**：ORCA、Gaussian、GAMESS の出力から Hartree 単位のエネルギー（電子エネルギー *E*、エンタルピー *H*、ギブズエネルギー *G*。ファイル中の最後の値）を読みます。**From Open Document** は MoleditPy で開いている出力を読み、同じファイルを読み直すと同じ名前の化合物を更新します。エネルギーは手入力もできます。Gaussian と GAMESS では、そのジョブの手法のエネルギーを読み、Source 列に手法を表示します。その値を出力する前に止まった電子相関・複合法のジョブは受け付けません（0.3.3）。異常終了や未収束の出力には印を付け、同名のファイルは別の化合物として扱います（0.3.4）。
- **From Result Analyzer**：[ORCA](./Plugin-ORCA-Result-Analyzer-JP)、[Gaussian](./Plugin-Gaussian-Result-Analyzer-JP)、[GAMESS](./Plugin-GAMESS-Result-Analyzer-JP) の Result Analyzer があれば、それが読んだ値（最終 SCF エネルギー、E + ZPE、U、H、G、ZPE・エンタルピー・ギブズの補正）を選べます（高精度の一点計算に低精度の `Gcorr` を足す、など）。
- **準位**：入力単位の数値、または化合物の式（`cat + sub`、`TS1 - cat`、`2*monomer`、`{Pd(PPh3)2} + L`）。最初に表示されている経路の最初の準位（**Style ▸ Zero ▸ First level of each pathway** では各経路の最初の準位）を基準に、kcal/mol、kJ/mol、eV、Hartree で表示します。
- **経路**：複数の経路をそれぞれの色で描き、表示・非表示を切り替えられます。新しい経路は現在の経路のステップを複製します。準位は極小か遷移状態で、順番どおりか指定した位置に置けるので、経路どうしでステップを共有したり飛ばしたりできます。
- **マウスでの配置**：ラベル、値、構造、障壁の値をドラッグで動かせます。右クリックで非表示・編集・元に戻すができ、準位をクリックすると表の該当行を示します。
- **文字の重なりを回避**：経路どうしのエネルギーが近いとき、既定の位置にあるラベルと値は互いに重ならない位置へずれます（値は自分の準位の上、ラベルの下へ移ります）。準位を共有する経路が同じ値を同じ場所に描く場合は 1 つだけ表示します。ドラッグで動かしたものはそのままです。Style タブでオフにできます。
- **拡大・縮小**：Ctrl+ホイールでマウス位置を中心に拡大・縮小します。**View ▸ Zoom In / Zoom Out / Actual Size / Fit to Window**（`Ctrl++`、`Ctrl+-`、`Ctrl+0`、`Ctrl+9`）も使えます。書き出しには影響しません。ホイールで図をスクロールでき、設定欄はクリックしてからでないとホイールで値が変わりません。
- **元に戻す／やり直し**：**Edit ▸ Undo**（`Ctrl+Z`）と **Redo**（`Ctrl+Y` / `Ctrl+Shift+Z`）。ラベルのドラッグも含め、すべての編集が対象です。
- **値を表としてコピー**：**Edit ▸ Copy Values as Table** で、各準位の値と各化合物のエネルギーをタブ区切りでコピーします。表計算ソフトや SI の表にそのまま貼れます。
- **スタイル**：すべての文字要素のフォント・サイズ・色。既定は IUPAC の量記号（Δ*G*、Δ*G*‡）で、ラベルには matplotlib の数式も使えます。数値の書式。破線・点線・実線・滑らかな曲線・なしのコネクター。各遷移状態の手前の極小からの障壁の矢印。SMILES（または MoleditPy で読み込んだ分子）から描く 2D 構造。`A + B`（+ の前後に空白）と書くと、複数の分子を同じ縮尺で + でつないで描きます。軸、凡例、図の大きさ、背景。**Reset Style to Defaults** ですべて元に戻せます。2D 構造は設定した大きさで描きます（0.3.4）。以前は 1.39 倍に描かれていたので、古い図の見た目を保つには「Structure size」を 1.39 倍にしてください。
- 画面の図は書き出しと同じ大きさです。SVG は文字を文字のまま保ち、PDF と EPS はフォントを埋め込みます。
- **ファイル**：図は `.pmeedg` として保存し、MoleditPy で直接開けるほか、メインウィンドウへのドラッグ＆ドロップでも開けます。図のウィンドウに `.pmeedg` をドロップすると開き、出力ファイルをドロップすると化合物として追加されます。`.pmeprj` プロジェクトの中にも保存できます。保存していない図もセッション間で保たれます。
- **独立したウィンドウ**：図のウィンドウはメインウィンドウに従属せず、どちらも前面にできます。MoleditPy を閉じると一緒に閉じます。

-----

## 2. 典型的なワークフロー

1. `Extensions ▸ Reaction Energy Diagram...` を開く。
2. **Compounds** タブで *G*、*H*、*E* を選び、**From Output Files...** で出力を追加するか、計算を順に見ながら **From Open Document** を使う。
3. **Levels** タブでステップごとに準位を追加する（例：出発点は `cat + sub`、遷移状態は `TS1`）。
4. **Style** タブで見た目を整え、ラベルをドラッグで配置して、**File ▸ Export Image...** または **Copy Image** を使う。
5. **File ▸ Save** で `.pmeedg` ファイルを保存する。

ウィンドウは単独でも動きます：`python -m energy_diagram [file.pmeedg]`。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)、[Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer-JP)、[GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer-JP)、[Atom Index Mapper](./Plugin-Atom-Index-Mapper-JP)

-----

*このページは **Reaction Energy Diagram v0.3.4** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
