# Plugin: Trajectory Analysis（日本語）

**Trajectory Analysis** は、分子動力学の軌跡と配座の集合を解析します。動径分布関数、平均二乗変位と拡散係数、RMSD と RMSF、回転半径、密度プロファイル、フレームごとのエネルギーです。matplotlib があればそれで（なければ内蔵のプロットで）描画し、CSV と PNG に書き出せます。

> [!WARNING]
> **v0.1.7 以前をお使いの方は v0.1.8 へ更新してください。** 以前のバージョンでは、分子がセルの境界を越える NPT 計算の RMSD・RMSF・回転半径と、参照フレームが stride で飛ばされたときの RMSD が誤ることがありました。2 文字の元素（Cl、Na など）を含む GRO ファイルの質量加重の値は、誤った質量で計算されていました。該当する解析はやり直してください。
>
> **v0.1.6 以前をお使いの方は v0.1.7 へ更新してください。** 以前のバージョンでは、拡散係数が警告なしで誤ることがありました。フレーム間の時間を入力しなかった CP2K のファイルでは 1000 分の 1 になり（fs を ps と読んでいました）、既定で有効なドリフト除去が選択自身の動きを引いていたため、小さすぎる値（溶質 1 分子ではほぼ 0）になっていました。該当するトラジェクトリは解析し直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_trajectory_analysis`](https://github.com/HiroYokoyama/moleditpy_trajectory_analysis) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Analysis ▸ Trajectory Analysis...` |
| 追加の依存関係 | なし。任意で `matplotlib` |

インストール方法については [Official Plugins](./Official-Plugins-JP) を、MD 計算の流れ全体については [MD System Builder](./Plugin-MD-System-Builder-JP) を参照してください。

![RDF of the water example](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_trajectory_analysis/main/docs/images/rdf.png)

-----

## 1. 解析

- **動径分布関数 g(r)**：2 つの選択の間で計算します。周期セルが分かっていれば最小イメージ規約を使い、積算配位数 n(r) も出します。
- **平均二乗変位**（FFT アルゴリズム、すべての時間原点）と、選んだラグ範囲の直線フィットによる **拡散係数**。3 次元または選んだ軸で計算します。
- 任意の参照フレームに対する **RMSD** と、原子ごとの **RMSF**。別のフィット用選択で Kabsch 重ね合わせもできます。
- **回転半径**：質量加重または幾何学的。
- **密度プロファイル**（質量密度または数密度）：セルの軸に沿って。
- ファイル中の **フレームごとのエネルギー**：拡張 XYZ の `energy=`、ORCA の `E -76.3`、xtb/CREST のコメント行、PDB の REMARK、SDF のエネルギープロパティ。

![MSD and diffusion coefficient](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_trajectory_analysis/main/docs/images/msd.png)

-----

## 2. ファイルと選択

| 形式 | フレーム | セル | その他 |
| :--- | :--- | :--- | :--- |
| PDB / ENT | `MODEL` レコード（または `END` 区切り） | `CRYST1` | 残基、REMARK のエネルギー |
| GRO | 連結したフレーム | ボックス行（三斜晶も可） | 残基、`t=` の時刻 |
| XYZ | 連結したフレーム | 拡張 XYZ の `Lattice="..."` | コメント行のエネルギー |
| SDF | 同じ分子のレコード | なし | エネルギープロパティ |

PDB、GRO、XYZ はメモリマップしてフレームごとに索引を作るので、メモリより大きいファイルも扱えます。*Current molecule* を選ぶと、エディターの分子の配座を 1 つずつフレームとして解析します。

選択の書き方：`all`、`none`、元素（`O`、`element O H`）、`resname SOL WAT`、`name OW`、`resid 1-10 15`、`index 0-99`（0 始まり）、グループ `water`、`protein`、`heavy`、`hydrogen`。`and`、`or`、`not` と括弧で組み合わせます（例：`resname SOL and not hydrogen`）。

-----

## 3. 手法についての注意

- **RDF**：フレームごとのペア密度で規格化するので、相関のない系では g(r) は 1 に近づきます。セルがある場合、r の最大値はセルの最小幅の半分未満にしてください。セルがなければ各フレームの外接ボックスを体積とするので、g(r) は定性的な目安にとどまります。
- **MSD**：座標はセルを通してフレームごとにアンラップするので、解析するフレームの間で原子の移動がセル幅の半分未満である必要があります（stride は小さく）。D = 傾き / (2 d) で、Å²/ps と 10⁻⁵ cm²/s で表示します。系全体の重心の移動は既定で除きます。ただし、選択した 1 分子が質量の 10 % を超える場合は除きません（0.1.7）。
- **RMSD / RMSF / Rg**：*Follow atoms through the cell* は、解析する最初のフレームから軌跡をアンラップするので、そのフレームで分子が切れていないことを前提とします。RMSF は重ね合わせた平均位置の周りで計算します。3 つのページの設定は別々に保存されます（0.1.8）。
- **密度**：選んだセル軸の法線方向に沿って、g/cm³ または atoms/Å³ で出します。セルがなければ Å あたりの線密度です。
- **エネルギー** はファイルの単位のまま表示します。

-----

## 4. 典型的なワークフロー

1. `Analysis ▸ Trajectory Analysis...` を開く。
2. **Trajectory**：ファイルを選んで *Load* を押すか、*Current molecule* を選ぶ。
3. **Frames and time**：最初と最後のフレーム、stride、フレーム間の時間（ps）。0 にするとファイル中の時刻（GROMACS の `t=` など）を使います。CP2K の時刻は fs として読み、時刻の後に単位があればそれを使います（0.1.7）。
4. **Periodic cell**：ファイルから、分子の `moleditpy_cell` から、手入力、またはなし。
5. **Analysis**：解析を選び、選択を入力して *Run*（Ctrl+Enter）。時間のかかる計算は進捗を表示し、キャンセルできます。結果は CSV または PNG に書き出します。

GROMACS の結果は、先にバイナリの軌跡を変換してください（例：`gmx trjconv -f md.xtc -s md.tpr -o traj.gro`）。

-----

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [MD System Builder](./Plugin-MD-System-Builder-JP)、[Large System Viewer](./Plugin-Large-System-Viewer-JP)

-----

*このページは **Trajectory Analysis v0.1.8** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
