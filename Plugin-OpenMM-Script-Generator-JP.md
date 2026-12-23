# Plugin: OpenMM Script Generator（日本語）

**OpenMM Script Generator** は、単独で動く OpenMM の実行スクリプト、周期ボックス付きの PDB、独自分子用の OpenMM ForceField XML を書き出します。保存前にすべてのファイルをライブでプレビューできます。OpenMM はプラグインの依存関係ではなく、スクリプトの実行にだけ必要です。

> [!WARNING]
> **v0.2.4 以前をお使いの方は v0.2.5 へ更新してください。** 以前のバージョンでは、メッセージなしで誤った系が書き出されることがありました。箱の境界で切れた分子は切れたまま書かれ（OpenMM はつなぎ直しません）、異性体用の moleditpy-mdff ファイルも受け付けて、別の分子の結合と電荷を使っていました。該当するファイルは作り直し、計算をやり直してください。
>
> **v0.2.2 以前をお使いの方は v0.2.3 へ更新してください。** ダイアログを開いたまま 3D ビューで原子を動かすと、最後のプレビュー時の座標が保存されることがありました。該当するファイルは書き出し直してください。非対称単位しか読めなかった結晶、空孔、部分占有、重水素についても警告が表示されるようになりました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_openmm_script_generator`](https://github.com/HiroYokoyama/moleditpy_openmm_script_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ OpenMM Script...` |
| 追加の依存関係 | なし。確認機能と OpenFF/GAFF の低分子には任意で `openmm`、`openmmforcefields` |

インストール方法については [Official Plugins](./Official-Plugins-JP) を、MD 計算の流れ全体については [MD System Builder](./Plugin-MD-System-Builder-JP) を参照してください。

![Dialog with the summary preview](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_openmm_script_generator/main/docs/images/dialog_summary.png)

-----

## 1. 書き出すファイル

- `run_<name>.py`：すべての設定を先頭の `CONFIG` ブロックにまとめた 1 本の Python スクリプト。必要なのは OpenMM だけです（指定したときは openmmforcefields も）。
- `<name>.pdb`：残基名・原子名付きの系。周期ボックスでは `CRYST1` レコード、`TER` レコード、非標準残基の `CONECT` を含みます。ループが欠けたタンパク質では、各部分の末尾に `TER` を書くので（0.2.4）、OpenMM が切れ目をまたいで結合を作りません。以前のバージョンでは、このようなタンパク質を扱えませんでした。
- `<name>_mdff.xml`：moleditpy-mdff ファイルを指定したとき、それを変換した OpenMM ForceField XML。
- `<name>_<RES>.sdf`：openmmforcefields でパラメータを付ける低分子残基ごとの SDF。

```bash
python run_system.py                  # 最小化して実行
python run_system.py --check          # 系を作って報告するだけ
python run_system.py --platform CPU --steps 1000 --no-minimize
```

スクリプトは系を作る前に、どの力場も扱わない残基を名指しし、何を追加すればよいかを示します。

-----

## 2. 力場

- タンパク質には組み込みの **Amber14**（ff14SB、核酸、脂質、GLYCAM）または **CHARMM36**。対応する水とイオンのファイル（TIP3P、TIP3P-FB、SPC/E、TIP4P-Ew、TIP4P-FB、OPC、OPC3、TIP4P/2005、TIP5P）。
- 低分子は **moleditpy-mdff** ファイル（[Force Field Builder](./Plugin-Force-Field-Builder-JP)）から ForceField XML に変換。
- または **openmmforcefields**（OpenFF/SMIRNOFF、GAFF）。

**mdff の変換**：分子タイプごとに 1 つの残基テンプレートを作り、`createSystem(residueTemplates=...)` で名前を指定して固定します。原子ごとに固有の原子タイプを持たせるので、電荷と Lennard-Jones パラメータは mdff の値そのものです。OpenMM はテンプレートを結合グラフだけで照合するため、対称に等価な原子はどの順にも当てはまり得ます。そこで、すべての対称操作で変わらない項は XML に入れ、そうでない項（非対称な電荷、角度、ねじれ、1 つの中心に複数ある improper、重複する結合、拘束）はスクリプトが `createSystem` の後に原子名で追加します。ファイルの 1-4 スケーリングは組み込みの力場と一致している必要があり（Amber 0.8333/0.5、CHARMM 1.0/1.0）、OpenMM が受け付けない組み合わせはダイアログが拒否します。スクリプトで水素や仮想サイトも加える場合は OpenMM 8.1 以降が必要です（0.2.5）。

**Force Field Builder のタンパク質**（0.1.3）は変換しません。その分子タイプには `Amber ff14SB (proteins)` の印があり、これは `amber14-all.xml` と同じ力場なので、タンパク質の原子は通常の PDB 残基として書き出し、OpenMM 自身の残基テンプレートで割り当てます。ファイル中のほかの分子タイプは上のとおり変換します。CHARMM36 を選んでいる場合、このようなファイルはエラーになります。

-----

## 3. ボックスと計算条件

- **ボックス**：分子の `moleditpy_cell` または CIF Viewer のセル（OpenMM の縮約した向きに回転、三斜晶も可）、余白付きのボックス、長さの直接指定、またはボックスなし。`moleditpy_cell` の記録は正しい場合にだけ使います：有限で縮退していない 3×3 の格子、`pbc` があればちょうど3つの真偽値（省略時は全方向周期）、`origin` があれば3つの有限値。形式が崩れた記録は推測で補わずに無視します（以前は不正な `pbc` を全方向周期として読んでいました）。
- **計算条件**：PME、LJ-PME、Ewald、カットオフの静電相互作用、分散補正、拘束、剛体の水、水素質量の再配分（HMR）、Langevin middle または Verlet 積分器、温度、摩擦係数、時間刻み、Monte Carlo 圧力浴、最小化、ステップ数。
- **出力**：DCD、拡張 XYZ（`Lattice=` 付き）、PDB 軌跡、状態データの CSV、チェックポイント、プラットフォーム（CUDA、OpenCL、CPU、Reference）と精度。
- **プリセット**：真空での簡易テスト、溶媒和 NVT、溶媒和 NPT、HMR で 4 fs の NPT。自分のプリセットも保存できます。
- **保存前の確認**：ボックスに対するカットオフ、水モデルの不足、mdff の 1-4 スケーリングと合わない力場、分子と一致しない mdff ファイル、パラメータのない残基。CHARMM36 と LJ-PME、または moleditpy-mdff ファイルとの組み合わせは断ります（0.2.5）。
- **Check with OpenMM**：OpenMM の入った Python があれば、別プロセスで `run_<name>.py --check` を実行し、系を作って力の一覧と初期エネルギーを表示します。

設定とセルはプロジェクトに保存します。

![OpenMM check](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_openmm_script_generator/main/docs/images/dialog_openmm_check.png)

-----

## 4. 典型的なワークフロー

1. [MD System Builder](./Plugin-MD-System-Builder-JP) で系を組み立てる。非標準の分子があれば [Force Field Builder](./Plugin-Force-Field-Builder-JP) でパラメータを付ける。
2. `File ▸ Export ▸ OpenMM Script...` を開き、プリセットを選ぶか *System*、*Simulation*、*Output* タブを設定し、`.mdff.json` を読み込む。
3. プレビューを確認し、必要なら **Check with OpenMM** を押す。
4. **Save files...** で保存し、OpenMM のある環境で `python run_<name>.py` を実行する（`conda install -c conda-forge openmm` または `pip install openmm`）。

-----

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [MD System Builder](./Plugin-MD-System-Builder-JP)、[Force Field Builder](./Plugin-Force-Field-Builder-JP)
- [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator-JP)、[LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator-JP)

-----

*このページは **OpenMM Script Generator v0.2.5** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
