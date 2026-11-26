# Plugin: Atom Index Mapper（日本語）

**Atom Index Mapper** は、MoleditPy で読み込んだ分子の原子番号を、別の構造ファイルの原子順に付け直します。NEB や IRC の計算では 2 つの端点の原子順がそろっている必要がありますが、別々に最適化した反応物と生成物はまずそろっていません（一方の原子 7 がもう一方では原子 12、など）。プラグインは 2 つの構造に共通する結合からどの原子がどれに当たるかを求めるので、反応で変わらない結合はすべて保たれます。結果を参照構造に RMSD 最小で重ね合わせることもできます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_atom_index_mapper`](https://github.com/HiroYokoyama/moleditpy_atom_index_mapper) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ Atom Index Mapper...` |
| 追加の依存関係 | なし（SciPy があれば割り当てに使用） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![Atom Index Mapper](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_atom_index_mapper/main/img/main.png)

-----

## 1. 機能

- **Match Indices**：読み込んだ分子の番号を参照ファイルの順に付け直します。
  - *Connectivity*（既定）：最大の共通結合骨格を断片ごとに使って原子を対応づけるので、断片が結合・解離する反応でも各断片の結合が保たれます。対称な選び方（環の反転、tert-ブチル基など）が複数あるときは、最もよく重なるものを使います。
  - 水素は結合している重原子に従い、配置で対応づけます。原子間を移動するプロトンは距離で対応づけます。
  - *Distance*：同じ元素で最も近い原子どうしを対応づけます。すでに重なっている構造（同じ経路のフレームなど）向けです。
  - *Pinned pairs*（`1:3, 5:8`、参照:読み込み）：配置からは決まらない選択を指定します。
  - レポートには、一方の構造にだけある結合（反応で生じる結合と切れる結合）、重ね合わせ後の RMSD、各原子のずれを表示します。
- **番号を手で 1 つ変える**：3D 表示で原子を 1 つ選び、新しい番号を入力して適用します。*Swap* はその番号を持っていた原子と入れ替え、*Move* は原子をその位置に移して間の原子を 1 つずつずらします。
- **Superimpose**：Kabsch 法で、読み込んだ分子を原子 *i* と原子 *i* が重なるよう参照構造に回転・移動します。全原子、重原子だけ、選択した原子のどれでフィットするか選べます。形は変えず、前後の RMSD を表示します。
- XYZ（複数フレームも可、既定は最後のフレーム）、MOL、SDF、MOL2、PDB を読みます。XYZ の結合は配置から決め、ほかの形式は *Take bonds from the geometry* をオンにしない限りファイルの結合を使います。
- どちらの操作も 1 回の元に戻す操作です。付け直した順序が、MoleditPy の書き出し、保存、入力ジェネレーターに渡る順序になります。

-----

## 2. 典型的なワークフロー

1. 一方の端点を 3D 座標付きで MoleditPy に読み込む。
2. `3D Edit ▸ Atom Index Mapper...` を開き、**Browse...** でもう一方の端点を選ぶ。
3. **Match Indices** を押す。2 つの構造は同じ原子（元素ごとに同じ数）を含む必要があり、違えばその差を表示して何も変えません。必要なら番号を手で直します。
4. 必要なら **Superimpose** で参照構造の座標系にそろえる。補間した NEB の経路が短くなります。
5. 構造を書き出して（例：`File ▸ Export ▸ XYZ`）計算に使う。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP)、[Reaction Energy Diagram](./Plugin-Reaction-Energy-Diagram-JP)

-----

*このページは **Atom Index Mapper v0.0.1** を対象に、2026-11-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
