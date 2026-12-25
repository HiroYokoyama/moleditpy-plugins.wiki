# Plugin: Large System Viewer（日本語）

**Large System Viewer** は、大きな系を MoleditPy 自身の 3D 表示で扱います。リボン表示のタンパク質、数十万原子の溶媒和した MD の箱、再生できる複数フレームの PDB / GRO / XYZ / SDF 軌跡です。

> [!WARNING]
> **v1.2.0 以前をお使いの方は v1.2.1 へ更新してください。** 以前のバージョンでは、一部のファイルをメッセージなしで誤って読んでいました。`MODEL` の前に `CRYST1` がある PDB の軌跡（GROMACS の `trjconv`）では各フレームに次のフレームの箱が付き、代替位置の原子はすべて余分な原子として読み込まれ、GRO ファイルの Si、Fe、Cu、Pt、Al、Au、Ag は S、F、C、P になるか、元素なしになっていました。該当するファイルは読み込み直してください。代替位置を含む PDB から保存したプロジェクトは、原子数が変わったため軌跡につながりません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_large_system_viewer`](https://github.com/HiroYokoyama/moleditpy_large_system_viewer) |
| 作者 | HiroYokoyama（13ray0914（Rei Hamaguchi）との共著） |
| 対応 OS | Windows, macOS, Linux, WSL（pip でインストールした MoleditPy。exe/app のパッケージ版は対象外） |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | **Large System (Fast)** 3D スタイル + ツールバー + `Settings ▸ Large System Viewer Settings...`。`View ▸ Along Axis ▸ From +X / +Y / +Z`、`View ▸ Toggle Orthographic Projection`。`.pdb`、`.ent`、`.gro`、`.xyz`、`.sdf` のオープナー |
| 追加の依存関係 | なし |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。溶媒和した箱は MoleditPy の標準スタイルには大きすぎるため、[MD System Builder](./Plugin-MD-System-Builder-JP) ではこのプラグインが必須です。

![A solvated protein trajectory in the Fast style with its periodic box](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_large_system_viewer/main/docs/images/solvated_protein.png)

-----

## 1. 主な機能

- **Large System (Fast) スタイル**：原子と結合を VTK のインポスター描画で GPU 上に描くので、10 万原子でも 1 秒かからずに開き、滑らかに回転できます。3D Style メニューから任意の構造に選べます。
- **切り替え前の確認**：しきい値（既定 2,000 原子）を超える構造がほかのスタイルで来ると、切り替えるか尋ねます。「Do not ask again」で答えを記憶します。
- **表示形式**：Ball and Stick、Spacefill、Licorice、Surface、Ribbon、Ribbon + Ligands。リボンは二次構造、N 末端から C 末端への虹色、鎖ごと、単色で色分けでき、リボンと原子の不透明度も変えられます。**Surface**（1.1.0 から）は van der Waals 半径の球を合わせた表面を格子上で求めたもので、フレームごとに計算し直し、大きな箱では粗い格子を使います。
- **名前付きセレクション**（1.1.0 から）：**Selections** タブに `resname POPC`、`water`、`chain A and resid 12-20`、`element N` のような式を入力します。後ろに `as <名前>` を付けると名前を付けられます。グループごとに表示・非表示、表示形式、不透明度、色を設定できるので、溶媒を半透明や Surface にしたり、リボンの上にリガンドを色付きの Spacefill で重ねたりできます。グループが重なるときは、最後に見た目を変えたグループが優先されます。Ribbon 表示のときに作った、タンパク質の原子を含まないグループ（水、リガンド、イオン）は、すぐ見えるように配位子スタイルで始まります。プロジェクトはグループを記憶します。
- **カメラの向き**（1.1.0 から）：**View ▸ Along Axis ▸ From +X / +Y / +Z** は、ズームを保ったまま、正の軸の方向から現在の中心を見ます。**View ▸ Toggle Orthographic Projection** は MoleditPy 自身の投影モード設定（Settings ▸ 3D）を切り替えるので、再描画しても元に戻らず、設定ダイアログとも一致し、設定として保存されます。
- **軌跡**：複数モデルの PDB、GRO、複数フレームの XYZ、複数レコードの SDF を、先頭・前・再生・次・末尾のボタン、スライダー、フレームレート、ステップ、ループで再生します（1.0.2〜1.0.3 でダークモード向けの再生アイコンに対応）。PDB、GRO、XYZ のフレームはメモリマップしたファイルから必要なときに読むので、長い軌跡でも全体を読み込みません。SDF のレコードはファイルを開くときにすべてメモリに読み込みます。PDB ファイルの代替位置は占有率の最も高いものだけを読み込み、形式電荷と挿入コードも読みます。空の座標欄はエラーにします（1.2.1）。
- **フレームのタイトル**：各フレームのタイトル（XYZ のコメント行、SDF の分子名）を、ツールバーのフレーム番号の横（長いときは省略し、全文はツールチップ）、Frames グループのフレーム番号の下（選択してコピーできます）、ステータスバーに表示します。
- **Save GIF**：ツールバーと Frames グループから、フレームをアニメーション GIF に書き出します。設定はフレームレート、フレームの間引き、背景透明、High Quality（フレームごとの適応パレット）で、ORCA Result Analyzer の GIF 書き出しと同じです。
- **MoleditPy との連携**：一時停止したフレームを現在の分子に書き込むので、計測、3D 画像の書き出し、ほかのプラグインがそのフレームに働きます。表示専用の上限（既定 50,000 原子）を超えるファイルはプラグインだけで表示します。
- **周期ボックス**：GRO のボックス行（三斜晶も可）、PDB の `CRYST1`、拡張 XYZ の `Lattice=` のセルを描き、オフにもできます。ほかのプラグイン（MD System Builder、Cell Editor、結果解析プラグイン）が分子に記録する `moleditpy_cell` プロパティの単位胞も、記録の原点に描くので、原点から始まらない余白付きの溶媒ボックスも正しい位置に表示されます。記録は正しい場合にだけ使います：有限で縮退していない 3×3 の格子で周期方向が1つ以上あり、`pbc` と `origin` があればそれぞれ3つの真偽値と3つの有限値。それ以外は無視します。
- **MoleditPy の見た目**：半径、結合色、CPK 色、ライティング、背景は MoleditPy の 3D 設定に従うか、プラグイン独自の値を使います。
- **分子をつなげて表示**：MD プログラムは原子を箱の中に折り返して書くため、分子が箱の両側に分かれます。原子を箱ベクトルの整数倍だけ動かしてつなげ直すので、セルを横切る結合は描かれません（Box タブ、既定でオン）。
- **ほかのプラグイン向けの Trajectory API**：ほかのプラグインは、このプラグインを import せずに、軌跡の形式の読み込み関数を登録し、構造と軌跡を開き、表示中のものを調べ、フレームの変化の通知を受けられます。[MD Trajectory Viewer](./Plugin-MD-Trajectory-Viewer-JP) はこれを使って XTC、TRR、DCD を読みます。この API は v1.0.0 から安定版です。パッチリリースは修正だけ、マイナーリリースは追加だけで、何かを削除・変更するときは次のメジャーバージョンにします。仕様：[`docs/TRAJECTORY_API.md`](https://github.com/HiroYokoyama/moleditpy_large_system_viewer/blob/main/docs/TRAJECTORY_API.md)。
- **[CIF Viewer](./Plugin-CIF-Viewer-JP) との連携**：大きな CIF のスーパーセルにも Fast スタイルを提案し、CIF Viewer のセル表示を保ちます。

![酢酸イオンと水（3,302 原子）、MD System Builder チュートリアルの 1 ns の計算を 50 ps ごとに Save GIF で書き出したもの](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_large_system_viewer/main/docs/images/water_trajectory.gif)

![Ribbon + Ligands, rainbow coloured, water hidden](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_large_system_viewer/main/docs/images/protein_ribbon.png)

-----

## 2. 設定

設定はタブに分かれ、別ウィンドウまたは右側のパネルに表示し、プラグインの隣の `settings.json` に保存します。タブごとに Reset ボタンがあります。入力欄は一度クリックしてからでないとマウスホイールに反応しません。

| タブ | 設定 |
| :--- | :--- |
| Structure | 表示形式、毎秒フレーム数、ステップ、ループ、往復再生、Dynamic bonds（1.2.0、初期設定はオフ）：フレームごとに結合を判定し直し、反応で結合ができる・切れる様子を表示 |
| Selections | 名前付きグループ：式、表示・非表示、表示形式、不透明度、色 |
| Appearance | MoleditPy の見た目を使うか、原子と結合の大きさ、結合の色、鏡面反射、水素、水、原子の不透明度、Ribbon + Ligands の配位子スタイル |
| Ribbon | 色分け、ヘリックス・シート・コイルと単色の色、幅、滑らかさ、不透明度 |
| Box | ボックスの表示、色、線幅、箱をまたぐ分子をつなげて表示 |
| Behaviour | 大きな構造での動作（尋ねる・常に切り替える・保つ）、しきい値、小さな構造で元のスタイルに戻すか、表示専用の上限、設定の開き方、ツールバーの表示と位置 |

プロジェクト（`.pmeprj`）は軌跡ファイル、フレーム、表示形式、名前付きセレクションを記憶し、読み込み時に軌跡をつなぎ直します。保存したパスにファイルがなければプロジェクトと同じフォルダを探すので、フォルダごと移動したプロジェクトでも軌跡が戻ります。表示専用モードで保存したプロジェクトも、ファイルを開き直します。

-----

## 3. 典型的なワークフロー

1. `.pdb`、`.ent`、`.gro`、`.xyz`、`.sdf` ファイルを開く（File ▸ Open、File ▸ Import、コマンドライン、ドラッグ＆ドロップ）。小さな単一フレームのファイルはこれまでどおり開きます。
2. 大きな構造では **Yes** を選んで Fast スタイルにする。ツールバーが現れ、3D 表示の隣に設定が開きます。
3. 表示形式を選び、ツールバーでフレームを再生する。
4. 必要なら **Selections** タブで名前付きセレクションを加える。たとえば `water as Solvent` を不透明度 15% にすると、溶媒の箱の中のタンパク質が見えます。
5. Fast スタイルをやめるには、MoleditPy の **3D Style** メニューでほかのスタイルを選ぶ。

-----

## 利用上の注意

- STL/OBJ の書き出しには実際のメッシュが必要ですが、Fast スタイルは原子と結合のメッシュを作りません。書き出すときは標準のスタイルに切り替えてください。Ribbon 表示ならリボンを Surface のグループと一緒に書き出せますが、原子で描く名前付きセレクションがあるときは書き出せないので、先にそのグループを非表示にしてください。3D 画像の書き出しは使えます。
- Surface はフレームごとに計算し直すので、大きな Surface があると再生が遅くなります。
- Fast スタイルでは、原子ラベル、芳香環、立体ラベルを描きません。SDF ファイルや MoleditPy の分子で分かっている二重結合・三重結合は平行な円柱で描き、芳香族結合と距離から求めた結合はすべて単結合で描きます。
- 結合は最初のフレームから決めます（距離による判定と PDB の `CONECT`）。構造ファイルの分子はつながっている必要があります。後のフレームで周期境界により分かれた分子は、つなげ直して表示します。
- 二次構造は PDB の `HELIX`/`SHEET` レコードから取ります。それがない MD の出力はコイルとして描きます。バイナリの軌跡（XTC、TRR、DCD）は [MD Trajectory Viewer](./Plugin-MD-Trajectory-Viewer-JP) で読めます。
- 3D で座標を編集すると、どの 3D スタイルでも構造は軌跡から切り離されます。編集は保たれ、再生は止まります。再生するにはファイルを開き直してください。

-----

## 4. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [MD Trajectory Viewer](./Plugin-MD-Trajectory-Viewer-JP)、[MD System Builder](./Plugin-MD-System-Builder-JP)、[Trajectory Analysis](./Plugin-Trajectory-Analysis-JP)、[CIF Viewer](./Plugin-CIF-Viewer-JP)

-----

*このページは **Large System Viewer v1.2.2** を対象に、2026-12-25 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
