# Plugin: Strain Homodesmotic Reaction Generator（日本語）

**Strain Homodesmotic Reaction Generator** は、ひずんだ分子や強く拘束された分子の局所的な結合環境を検出し、ホモデスモティック反応またはアイソデスミック反応の下書きのための小さな参照分子を提案します。釣り合いは混合整数線形計画法で取ります。式は量子化学のエネルギーでひずみエネルギーを求めるための下書きで、何が釣り合い、何をまだ確認すべきかをレポートが示します。

> [!WARNING]
> **v0.12.1 以前をお使いの方は v0.12.2 へ更新してください。** 書き出した TXT と CSV の式「SE = sum(E_products) − sum(E_reactants)」は、ひずみエネルギーではなく安定化エネルギーの式でした。この式で求めたひずみエネルギーは符号が逆です（大きさは正しい値です）。また **Load Species** は、確認なしに参照分子を開いている分子の横に追加していました。この方法で作った入力ファイルに、参照分子だけが入っているか確認してください。
>
> **v0.12.0 以前をお使いの方は v0.12.1 へ更新してください。** 以前のバージョンでは、共役分子（シクロオクタテトラエン、1,3-ジエン、スチレン、フェニルアセチレンなど）の、共役が失われる反応も「Homodesmotic」と表示することがありました。その反応エネルギーは、ひずみだけを表しません。発表の前に分類を確認してください。反応式とエネルギーは変わりません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_strain_homodesmotic_reaction_generator`](https://github.com/HiroYokoyama/moleditpy_strain_homodesmotic_reaction_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Analysis ▸ Strain Homodesmotic Reaction Generator` |
| 追加の依存関係 | `numpy`, `scipy` |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![Strain Homodesmotic Reaction Generator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_strain_homodesmotic_reaction_generator/main/img/main.png)

-----

## 1. 機能

- **結合環境**：ケトン、アルデヒド、カルボン酸、エステル、アミドと尿素、第一級・第二級・第三級アミン、エーテル、伸長したアルカンを検出して釣り合いを取ります。
- **MILP**：SciPy で最適な釣り合い用の化学種の組を求めます。厳密な解がなければ、未解決の下書きとして報告し、元素だけで黙って釣り合わせることはしません。
- **1 つの分子は 1 つの化学種**：化学種は正準 SMILES で比べるので、同じ分子を別の書き方で書いても矢印の両側で打ち消し合います。レポートには入力した SMILES をそのまま示します。
- **自分の化学種**：釣り合い用の化学種を追加し、**Required** で必ず使わせたり、ある環境に提案された参照分子を置き換えたり、計算できない化学種を除外したりできます。反応の種類は結果の式から求め直すので、置き換えで釣り合いが崩れればそう報告します。
- **Test Equation**：任意の反応式（レポートからコピーした行も可）を入力し、同じ分類器で判定します。原子だけでなく電荷も釣り合う必要があります。「Hypohomodesmotic」（0.12.1）は、炭素の基は釣り合うが C-C 結合の種類が釣り合わないことを示し、エネルギーに共役の変化が含まれることがあります。
- **1 つの表** に、参照分子、釣り合い用の化学種、自分の入力を含む下書き全体を表示します。任意の列で並べ替え、化学種を MoleditPy に読み込み、CSV、HTML、TXT に書き出せます。HTML は色分け（対象と参照の核、釣り合い用の核、追加した化学種、自分の化学種、未解決の化学種）を保ちます。化学種を読み込むときは、開いている分子を置き換えるか、横に追加するかを確認します。E/Z の指定がないアルケンはレポートに示します（0.12.2）。

-----

## 2. 典型的なワークフロー

1. 分子を開くか描き、`Analysis ▸ Strain Homodesmotic Reaction Generator` を選ぶ。
2. **Analyze** を押し、検出した環境、釣り合い用の化学種、未解決の項目を確認する。
3. 別の分子を使うには **Add Species...**（釣り合い用の化学種。**Required** も可。または参照分子の置き換え）を押す。**Edit Selected...** と **Remove Selected** はソルバーが選んだ行にも使え、参照分子の置き換え、選ばれた化学種の採用や除外、除外の解除ができます。
4. もう一度 **Analyze** を押して、保留中の変更を適用する。**Source** 列に各行の由来と、受け入れられなかった指定が表示されます。
5. レポートを書き出し、式を使う前にすべての化学種のエネルギーを計算する。

参考文献：S. E. Wheeler, K. N. Houk, P. v. R. Schleyer, W. D. Allen, *J. Am. Chem. Soc.* **2009**, *131*, 2547–2560.

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP)、[Reaction Energy Diagram](./Plugin-Reaction-Energy-Diagram-JP)

-----

*このページは **Strain Homodesmotic Reaction Generator v0.12.2** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
