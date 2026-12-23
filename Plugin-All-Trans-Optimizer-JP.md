# プラグイン: All-Trans Optimizer

**All-Trans Optimizer** は、アルキル鎖、脂肪族リンカー、直鎖ポリメチレン鎖を、力場によるエネルギー最小化計算を介さずに、幾何学的な全トランス（all-trans / ジグザグ平面配座）構造へと一瞬で直線化するプラグインです。

> [!WARNING]
> **v2026.10.19 以前をお使いの方は v2026.12.24 へ更新してください。** 枝分かれのある分子では、側鎖が主鎖に重なり、原子が重なることがありました。該当する構造を確認してください。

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

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 幾何構造の直線化アルゴリズム

脂肪酸、リン脂質、界面活性剤、アルキル側鎖を持つ有機半導体などの分子を 2D から 3D へ変換すると、炭素鎖がゴーシュ（gauche）配座の折れ曲がりや不自然な巻き込みを起こすことがよくあります。

All-Trans Optimizer は：
- 連続する直鎖状の脂肪族炭素骨格を自動認識。
- 炭素鎖の二面角（トーション角）を厳密に $180^\circ$（アンチペリプラナー / トランス）に回転設定。分子の他の部分に近づきすぎる枝は、代わりに 60° のねじれ形にし、近すぎる接触が残った場合は表示します（2026.12.24）。
- 綺麗な平面ジグザグ配座へと瞬時に引き伸ばします。
- 力場計算による反復緩和ではなく、純粋な座標幾何変換として動作するため、分子サイズにかかわらずミリ秒単位で完了します。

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
