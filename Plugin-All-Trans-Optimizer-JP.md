# プラグイン: All-Trans Optimizer

**All-Trans Optimizer** は、アルキル鎖、リンカー、高分子鎖を、力場によるエネルギー最小化をせずに、伸びた全トランス（ジグザグ）配座にするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/All-Trans_Optimizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ All-Trans Optimizer` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit を使用） |

プラグインの全一覧は [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 炭素鎖の直線化

2D から 3D への変換や大まかな作図では、長い鎖にゴーシュ配座の折れ曲がりや巻き込みがよく残ります。**3D Edit ▸ All-Trans Optimizer** で、まとめて伸ばせます。3D 座標のある分子が必要です。

- C、N、O、P、S、Si の鎖にある、回転できる主鎖の結合（環に含まれない単結合）が対象です。
- 二面角を $180^\circ$（トランス）にします。最も長い鎖を先に伸ばします。分子の他の部分にぶつかる枝は、代わりに 60° のねじれ形にします。
- 幾何学的に座標を変えるだけで、エネルギー最小化はしません。元に戻せます。
- 近すぎる接触が残ったときは、最短の距離を表示します。使う前に構造を最適化してください。

-----

## 2. 主な活用場面

- **脂質・界面活性剤の配向準備**: 脂質二重膜、単分子膜、ミセルモデルの構築前に炭素鎖を綺麗に伸ばす。
- **高分子オリゴマー**: ポリエチレンやスペーサー鎖の直線化。
- **DFT 最適化の前処理**: 複雑に絡まった長鎖アルキル基をほどいてから、高精度な DFT 計算や半経験的最適化へ投入する。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Complex Molecule Untangler](./Plugin-Complex-Molecule-Untangler-JP) — 空間的な重なりや立体衝突の解消
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — 多様な立体配座の網羅的探索
- [プラグイン: Step Optimizer](./Plugin-Step-Optimizer-JP) — ステップごとの力場構造最適化

-----

*このページは **All-Trans Optimizer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
