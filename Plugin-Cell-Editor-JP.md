# Plugin: Cell Editor（日本語）

**Cell Editor** は、現在の分子を結晶として編集します。単位胞パラメーター、空間群の対称性、対称操作と対称要素、MoleditPy 自身の 3D ビューでの原子のドラッグを扱います。CelleditPy を MoleditPy に移植したものです。生成した単位胞全体がホストの現在の分子になり、単位胞は `moleditpy_cell` プロパティに記録されるので、単位胞を扱うほかのプラグイン（周期系の入力ジェネレーター、Large System Viewer、MD ツール）がそのまま使えます。

> [!WARNING]
> **v0.5.6 以前をお使いの方は v0.5.7 へ更新してください。** 以前のバージョンでは、メッセージなしで構造が変わることがありました。負のスケールと直交座標の POSCAR、3 つのスケールを持つ POSCAR、列の順番が異なる拡張 XYZ、元素記号の列がない CIF の `HO1` や `CD1` などのラベルを誤って読み、**Set Vacuum** はセルの境界をまたぐ層を引き裂き、左手系のセルや行列式が負のスーパーセル行列は鏡像を作り、原子や結合の編集で電荷・同位体・芳香族結合が消えていました。該当するファイルは読み込み直し、書き出したものは作り直してください。
>
> **v0.5.5 以前をお使いの方は v0.5.6 へ更新してください。** 以前のバージョンでは、エラーなしで誤った結晶が表示・書き出しされることがありました。`P 21/n` のような標準でない設定の CIF が標準設定の対称操作で展開されること、丸めた座標（0.3333、0.6667）で書かれた特殊位置の原子が 3 個に増えること、パネルを開き直すと MoleditPy で変更した分子がエディターの古い構造で上書きされることです。該当するファイルは読み込み直し、書き出したものは作り直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_cell_editor`](https://github.com/HiroYokoyama/moleditpy_cell_editor) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | GPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ Cell Editor...`（メインウィンドウ右側のパネルを開閉） |
| 追加の依存関係 | `spglib`（なくても使えますが P 1 のみ） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 機能

- **単位胞の編集**：a/b/c と α/β/γ を直接設定します。原子は直交座標の位置を保ちます。自動フィットで、原子を含む最小の大きさ（ファンデルワールス半径を考慮、角度は維持）に単位胞を縮小・拡大します。ファンデルワールス半径の余白は a、b、c 軸にも加わるので、同じ操作でも以前より大きな単位胞になることがあります（0.5.7）。
- **空間群**：spglib の 230 の空間群すべて。エディターは非対称単位を持ち、そこから単位胞全体を生成します。単位胞の入力欄は晶系の制約（立方晶の a = b = c、六方晶の γ = 120° など）を守ります。CIF の対称操作はファイルの設定のまま使い、保存する CIF とプロジェクトでもその設定を保ちます（0.5.6）。
- **対称操作**：すべての操作を xyz 表記で表示します。操作を選ぶとそれが生成する原子を強調し、生成された原子を選ぶとその元になった操作と原子を表示します。
- **3D の対称要素**（View タブ、既定はオフ）：回転軸・らせん軸、鏡映面・映進面、反転中心、回反軸を単位胞内に描きます。
- **直接ドラッグ**：メインの 3D ビューで原子をつかみ、カメラ面内で動かします。空間群があるときは、生成された原子を動かすと元の原子が動き、等価な原子がすべて追従します。離すと1回の元に戻す操作として確定し、Esc で取り消します。
- **構造の操作**：単位胞への平行移動・回転、軸への合わせ込み、単位胞内への折り返し、境界で分かれた分子の復元、クリックによる原子の削除。
- **原子・結合・グループの編集**：非対称単位の表（分率座標または直交座標。0.5.0 から行選択で原子と対称等価原子を 3D で強調表示）、元素置換（**Replace Element**）、距離による自動検出付きの結合エディター、つながった1分子だけの平行移動と回転。
- **Move atoms with the cell** は、P 1 以外の空間群では既定でオンです（0.6.0）。格子定数を変えても分率座標が保たれ、原子は特殊位置に留まります。
- **Build タブ**（0.4.0）：結晶プロトタイプ（sc、fcc、bcc、hcp、diamond、rocksalt、zincblende、CsCl、fluorite、wurtzite、perovskite、rutile、graphene、h-BN）、**Find Symmetry**（spglib）、基本セル・Niggli セル、整数スーパーセル行列、任意の軸に真空層を置く `(hkl)` スラブ作成。
- **スーパーセル表示**：na × nb × nc に並べて表示するか、**Apply Supercell as New Cell** で並べた構造を P 1 の作業セルにします（10,000 原子まで）。10,000 原子を超える表示は断ります（0.5.7）。
- **入出力形式**：CIF、POSCAR/CONTCAR、拡張 XYZ の読み込み、および CIF（空間群と非対称単位のサイト付き）、POSCAR、Quantum ESPRESSO カード、拡張 XYZ の書き出し（0.4.0）。
- **プロジェクト保存**（0.5.1）：単位胞、非対称単位、空間群、結合を MoleditPy のプロジェクトファイル（`.pmeprj`）に保存・復元します。
- **元に戻す／やり直し**：パネル内で 50 段階。ホストの Ctrl+Z はホスト側の履歴を操作します。

-----

## 2. 典型的なワークフロー

1. MoleditPy で分子または結晶を開き、`3D Edit ▸ Cell Editor...` を選びます。`moleditpy_cell` の記録がある分子はその単位胞を使い、ない場合は分子のまわりに真空の単位胞を合わせます。
2. 単位胞、空間群、原子を編集します。変更はすぐにホストへ反映されるので、3D ビューには常に単位胞全体が表示されます。
3. **Apply to MoleditPy** で、ホストの元に戻す地点を記録し、プロジェクトを変更済みにします。
4. 記録された単位胞を使う周期系の入力ジェネレーター（VASP、Quantum ESPRESSO、CP2K、Gaussian の PBC）に渡すか、CIF として保存します。

単位胞の境界をまたぐ結合は描かず、**Wrap** を使わない限り表示位置を単位胞内に折り返しません。0.5.1 から単位胞と空間群は MoleditPy のプロジェクトファイル（`.pmeprj`）に保存され、再度開いたときに復元されます。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [CIF Viewer](./Plugin-CIF-Viewer-JP)、[Slab Builder](./Plugin-Slab-Builder-JP)、[Large System Viewer](./Plugin-Large-System-Viewer-JP)
- [VASP Input Generator](./Plugin-VASP-Input-Generator-JP)、[Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator-JP)、[CP2K Input Generator](./Plugin-CP2K-Input-Generator-JP)

-----

*このページは **Cell Editor v0.6.0** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
