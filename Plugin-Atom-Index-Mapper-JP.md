# Plugin: Atom Index Mapper（日本語）

**Atom Index Mapper** は、MoleditPy で読み込んだ分子の原子番号を、別の構造ファイルの原子順に付け直します。NEB や IRC の計算では 2 つの端点の原子順がそろっている必要がありますが、別々に最適化した反応物と生成物はまずそろっていません（一方の原子 7 がもう一方では原子 12、など）。プラグインは 2 つの構造に共通する結合からどの原子がどれに当たるかを求めるので、反応で変わらない結合はすべて保たれます。結果を参照構造に重ね合わせ、2 つの間の経路を 3D ビューでアニメーション表示することもできます。

> [!WARNING]
> **v0.3.0 以前をお使いの方は v0.3.1 へ更新してください。** 「Order matched」のバッジは元素だけを比べていたため、元素の並びが同じでも、同じ番号の原子が別の原子であるファイルの組が、対応済みに見えました。**Match Indices** を押さずにそのようなファイルから作った経路は、作り直してください。番号を付け直しても、保存済みの拘束は古い原子番号のままでした。拘束付き最適化のダイアログで確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_atom_index_mapper`](https://github.com/HiroYokoyama/moleditpy_atom_index_mapper) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ Atom Index Mapper...` |
| 追加の依存関係 | なし（SciPy があれば割り当てに使用） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![Atom Index Mapper](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_atom_index_mapper/main/img/main.png)

-----

## 1. 機能

- **Match Indices**：読み込んだ分子を参照ファイルの原子順に付け直します。MoleditPy に保存した拘束も新しい番号になります（0.3.1）。
  - *Minimal change*（デフォルト）は、越えるエネルギー障壁が最も少ない対応を探します。候補は、生成・切断する結合の数、次に立体の反転（四面体中心、二重結合のシス/トランス）、次に結合長と結合角の変化、最後に全体の RMSD の順で比べます。単結合まわりの回転などの配座の違いは数えないので、CH2 やメチル基の掌性が反転したり、COOH の 2 つの酸素が入れ替わって見かけのプロトン移動になったりはしません。
  - 次に安い対応が候補として並び、ダブルクリックでそれを使えます。
  - *Closest shape*（以前の方式）と *Distance*（すでに重なっているフレーム同士）も使え、*Pinned pairs*（`1:3, 5:8`、参照:読み込み分子）で対応を固定できます。
  - レポートには、一方の構造にしかない結合（反応で生成・切断する結合）、すべての立体の変化、RMSD、最大変位原子および各原子のずれを表示します。
  - オプションの *Superimpose after matching (Kabsch)*（デフォルト OFF）を使うと、Superimpose タブの *Fit on* 設定に従って番号付け直しと Kabsch 重ね合わせを 1 回の元に戻す操作でまとめて実行できます。
- **3D ビューで手で付け直す**：ピックを有効にして、付けたい順に原子をクリックするか、ピックした原子に新しい番号を付けます（*Swap* または *Move*）。*Hydrogens follow their atom*（デフォルト）では、重原子の水素もその原子と一緒に付け直し、すぐ後ろに並べます。
- **Superimpose**：読み込んだ分子を参照構造に、原子 *i* を原子 *i* に合わせて回転・平行移動します（Kabsch 法）。全原子、重原子、ピックした原子のどれで合わせるか選べます。形は変えません。
- **3D で比較**：参照構造を、読み込んだ分子と同じモデルで（Molecule Comparator と同じく1つのシーンとして）、または細い半透明のスティックで重ねて表示します。デフォルトでは各分子の炭素骨格だけ色を変え、ヘテロ原子は元素の色のままです。両方の原子番号、原子 *i* 同士を結ぶ点線（しきい値を超えて離れた組は赤で表示して数えます）を表示でき、水素を除くこともできます。
- **経路アニメーション**：IDPP または線形補間で 3〜500 フレームをバックグラウンドで作ります（進捗バー、キャンセル可）。補間前の整列方式（*All atoms* / *Heavy atoms* / *Selected atoms* / 現在の座標系を維持する *None*）を選べ、結合長と結合角を保つので原子が飛び出しません。始点（緑）と終点（橙）の間を、結合の生成・切断も含めて再生し、スライダーで動かせます。複数フレームの XYZ として NEB の初期経路に書き出したり、任意のフレームを新しい座標として取り込んだり（遷移状態の初期構造）できます。対応付けの前は、ファイルそのままの番号で経路を作るので、NEB プログラムがそのファイルをどう扱うかを確かめられます。
- **状態バッジ**：参照の読み込み、原子順の一致、重ね合わせ（RMSD 付き）、経路の作成が済んでいるかを表示します。同じ番号の原子が同じ元素でも、結合や立体が違うときは、原子順のバッジがオレンジ色になります（0.3.1）。
- XYZ（複数フレームも可、デフォルトは最後のフレーム）、MOL、SDF、MOL2、PDB を **Browse...** またはウィンドウへのドロップで読み込みます。XYZ の結合は座標から求め、ほかの形式は *Take bonds from the geometry* をチェックしない限りファイルの結合と結合次数を使います。
- どの変更も1回の元に戻す操作で戻せます。付け直した順番は、MoleditPy のエクスポート、保存、入力ジェネレーターにそのまま使われます。

-----

## 2. 典型的なワークフロー

1. 一方の端点を 3D 座標付きで MoleditPy に読み込みます。
2. `3D Edit ▸ Atom Index Mapper...` を開き、もう一方の端点を **Browse...** で選ぶか、ウィンドウにドロップします。
3. **Match Indices** をクリックします。2 つの構造は同じ原子（各元素の数が同じ）でなければならず、違う場合はその差を表示して何も変更しません。結合と立体の変化を確認し、必要なら別の候補を選ぶか **Renumber by Hand** で番号を直します。
4. **Superimpose** で参照構造の座標系に合わせ、**Overlay reference**（と **Connect corresponding atoms**）をチェックして目で比べます。
5. **Path Animation**：**Build Path** のあと **Play** で再生するか、**Export XYZ...** で NEB の入力を書き出します。
6. 構造をエクスポートして（例：`File ▸ Export ▸ XYZ`）計算に使います。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP)、[Reaction Energy Diagram](./Plugin-Reaction-Energy-Diagram-JP)

-----

*このページは **Atom Index Mapper v0.3.1** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
