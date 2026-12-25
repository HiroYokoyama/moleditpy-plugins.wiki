# Plugin: Quantum ESPRESSO Result Analyzer（日本語）

> [!WARNING]
> **v1.2.1 以前をお使いの方は v1.2.2 へ更新してください。** v1.2.1 以前には、エラーを出さずに誤った値を表示する不具合（`Wrong results`）がありました。
> - **バンドギャップ**：スピンの上下が縮退した系（`nspin = 2` の非磁性・反強磁性）で「spin-flip」と表示していました。フェルミ準位が 2 つあり、スピン間でバンド端が逆転した系は金属と判定していました。
> - **一部の座標だけを固定した原子（`if_pos`）の POSCAR 出力**：VASP は固定の指定を格子ベクトルの方向に適用するため、格子ベクトルが x・y・z 軸に沿わないセルでは、計算と違う方向が固定されていました。該当するファイルは出力し直してください。
> - **原子ごとの PDOS・ファットバンド**：数字で終わる元素種名を使うと、`Fe` の 11 番目の原子と `Fe1` の 1 番目の原子を足し合わせていました。
> - **フェルミ準位が 2 つある系の下向きスピンの `bands.x`** を高い方の準位でずらしていました。また、入力のコメントアウトされた設定（`! prefix = 'old'`）を有効な設定として読んでいました。
> - **すべて 100 cm⁻¹ 未満のフォノン**を、`matdyn.x` の入力が隣にない場合に、eV 単位のバンド構造として開いていました。
> - **最後の k 点の途中で切れた出力**で上のバンドが抜け、終了した計算の一部を「Running」と表示していました。
>
> **v1.2.0 以前をお使いの方は v1.2.1 へ更新してください。** v1.2.0 以前には、磁化固定（`tot_magnetization`）のスピン分極計算で誤った表示になる不具合（`Wrong results`）がありました。
> - **スピンチャネル間で HOMO/LUMO が逆転した系の DOS 電子数**（`occupations='fixed'` で一方のスピンの LUMO が他方の HOMO より低い場合）：両スピンに `homo + 5σ` を適用し、低い LUMO 側の非占有状態まで電子数に含めていました。
> - **フェルミ準位が 2 つある `dos.x` プロット**：「Zero at E_F」オン時にスピン上下を別オフセットでずらす一方、Integrated DOS は高い方のフェルミ準位基準で描いていたため、低い側のスピン曲線と Integrated DOS の横軸がずれていました。
>
> **v1.1.1 以前をお使いの方は v1.1.2 へ更新してください。** v1.1.1 以前には、エラーを出さずに誤った値を表示する不具合（`Wrong results`）がありました。
> - FIRE や減衰セル動力学の計算が収束と判定されませんでした。
> - `max_seconds` や exit ファイルで停止した計算を「正常終了」と表示していました。
> - スピン分極系のスピン間ギャップを「直接」と表示していました。
> - ファットバンド・`bands.x`・フォノンのウィンドウで経路の飛びが抜けていました。
> - `*****` で桁あふれしたフィールドにより、ポストプロセスの行が抜けたりずれたりしていました。
> - リスタートした MD・relax 計算を SCF として読んでいました。
> - `dynmat.x` のモードを別の振動数に対応づけていました。
> - フェルミ準位が 2 つある `dos.x` で両スピンをずらしていました。
>
> **v0.4.1 以前をお使いの方は v0.4.2 へ更新してください。** 以前のバージョンには、非磁性のスピン軌道相互作用（`lspinorb = .true.`）計算を 1 バンド 2 電子として扱う問題、バンド重なり系で負のバンドギャップを出す問題、SOC PDOS の Element/Atom 合算時に $j$ で分割される問題、SOC `projwfc.x` fat-bands の失敗、`/` を含む引用符パスやデフォルト名での `fleig` 質量重み付け抜け、および `if_pos` 固定原子の力や `vc-relax` の k 点重みの不具合（0.3.2 以前）などの `Wrong results` がありました。

**Quantum ESPRESSO Result Analyzer** は、Quantum ESPRESSO の `pw.x` 出力（`.out`、`.log`、`.pwo`）を読み込み、MoleditPy の 3D ビューの横にモードレスの解析ウィンドウで表示します。構造と単位胞、スーパーセル表示、SCF 推移、バンド構造とバンドギャップ、DOS、力、最適化/MD 軌跡、およびポストプロセス出力（`projwfc.x`、`dos.x`、`bands.x`、`matdyn.x`、`ph.x`/`dynmat.x`、`epsilon.x`）に対応し、実際の Quantum ESPRESSO 7.0・7.4.1 出力で検証しています。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_quantum_espresso_result_analyzer`](https://github.com/HiroYokoyama/moleditpy_quantum_espresso_result_analyzer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.out` / `.log` / `.pwo` のオープナー + `Extensions ▸ Quantum ESPRESSO Result Analyzer` |
| 追加の依存関係 | RDKit, PySide6-Essentials, matplotlib, Pillow |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![MoleditPy with the analyzer open on a silicon vc-relax run, shown as a 3 x 3 x 3 supercell](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_quantum_espresso_result_analyzer/main/img/main.png)

-----

## 1. 解析機能

- **構造・単位胞・スーパーセル**：最終構造と単位胞ボックスを MoleditPy の 3D ビューに表示し、`moleditpy_cell` として分子に記録します（**File ▸ Attach Unit Cell**）。最大 `10 × 10 × 10` のスーパーセル表示に対応します（`1x1x1` / `2x2x2` / `3x3x3` のショートカット付き。ボックスは元の単位胞のままで、**Box: cell / Box: whole** でスーパーセル全体のボックスに切り替えられます）。
- **Properties**：計算種別、QE バージョン、終了状態、MPI プロセス数 / OpenMP スレッド数、エネルギー内訳、BFGS ステップ数、k 点、フェルミ準位 / 最高占有準位、計算時間、空間群（オプションの spglib がある場合）。
- **SCF の推移**：ジョブ中のすべての SCF について、反復ごとの全エネルギー・推定精度・磁化をプロットします。
- **バンド・バンドギャップ・DOS**：k 経路に沿った固有値（隣接する `.in` の `K_POINTS` の `!` コメントや立方晶 `ibrav` 既定値から高対称点ラベルを自動付与）、VBM/CBM マーカー付きの直接・間接バンドギャップ（スピン分極系ではスピン間ギャップも表示）、`bands` 計算の VBM・CBM の有効質量（端の両側のバンドの曲率から）、スピン分解対応の幅広げ DOS。
- **力**：原子ごとの力（Ry/Bohr、`if_pos` で固定された成分を除外）と、エネルギー・力・圧力の収束しきい値グラフ（`etot_conv_thr`、`forc_conv_thr`、`press_conv_thr`）。
- **最適化 / MD**：`relax`、`vc-relax`、`md`、`vc-md` のステップごとのエネルギー推移・3D 再生・GIF 出力。`vc-relax` の **Cell** タブ（格子定数・角度・体積）および MD 用の **MD** タブ（温度、運動・ポテンシャル・保存エネルギー、1 ps あたりのドリフト）と **RDF / MSD** タブ（任意の元素対の g(r) と配位数、元素ごとの平均二乗変位と拡散係数）。
- **ポストプロセス**：同じフォルダにある `projwfc.x`（PDOS、ファットバンド、Löwdin 電荷）、`dos.x`（DOS と積分 DOS）、`bands.x`（バンド対称性表現）、`matdyn.x`（フォノン分散、フォノン DOS、全 QE `ibrav` ブラベー格子対応の位相 `exp(iq·R)` 付きスーパーセル振動アニメーション）、`ph.x`/`dynmat.x`（Γ 点の IR/Raman モード）、`epsilon.x`（誘電関数・EELS。1.3.0 からは、そこから計算した屈折率・吸収係数・反射率も、エネルギーまたは波長に対して表示）、`fpol` 付きの `ph.x`（虚数振動数での分極率を出力どおりに表示、1.3.0）、`pp.x` の cube / XSF（面平均、積分、スラブの真空準位と仕事関数、電荷密度差、cube 出力）、`neb.x`（反応座標に沿った各像のエネルギーを直線で結んで表示、最も高い像からの障壁、各像の 3D 表示）の出力を自動検出して表示します。
- **エクスポート**：表・グラフの CSV、グラフ PNG、GIF アニメーション、および **File ▸ Export Structure** / **Save Frame** からの CIF（P1）・POSCAR（`if_pos` を Selective dynamics として格子ベクトル方向で保持。表せない場合は出力時に知らせます）出力。
- **コマンドライン（ヘッドレス）**：`moleditpy -r quantum_espresso_result_analyzer parse FILE [--json] [-s SECTION]` および `xyz FILE [--all] [-o PATH]` により、GUI を開かずにサマリー・JSON 出力や XYZ 軌跡の抽出ができます。

大きな出力は、キャンセル可能な進捗ダイアログを表示しつつ、バックグラウンドのスレッドで読み込みます。`.out` と `.log` はほかのプログラムと共通の拡張子なので、まずヘッダーを確認し、ほかのプログラムの出力はそれを扱うプラグインに渡します。

-----

## 2. 利用上の注意

分子軌道（MO）ウィンドウはありません。`pw.x` は平面波基底を用いるため軌道係数を出力しないため、軌道や電荷密度を可視化する場合は `pp.x` で `.cube` ファイルを生成してください。ポストプロセスのウィンドウで解析でき、Cube File Viewer で描画できます。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator-JP)、[Cell Editor](./Plugin-Cell-Editor-JP)、[Large System Viewer](./Plugin-Large-System-Viewer-JP)

-----

*このページは **Quantum ESPRESSO Result Analyzer v1.3.1** を対象に、2026-12-25 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
