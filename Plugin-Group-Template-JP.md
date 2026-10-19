# プラグイン: Group Template

**Group Template** は、MoleditPy の 2D エディタ向けに 310 種類の頻出置換基・官能基略記の検索可能パレットを提供するプラグインです。標準結合長での描画、リアルタイムホバープレビュー、および元の元素を上書きしない直感的な結合配置が可能です。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_group_template`](https://github.com/HiroYokoyama/moleditpy_group_template) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ Group Template...`（専用のツールバーボタンも追加されます） |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 収録グループ（全310種）

化学実験や計算で頻出する官能基を網羅しています：
- **アルキル・アリール基**: Me, Et, i-Pr, t-Bu, Ph, Bn, Mes, Tol, ナフチル基, ビフェニル基
- **保護基**: Boc, Cbz, Fmoc, Ts, Ms, Tf, Ac, Bz, TBS, TBDPS, TMS, TIPS, PMB, トリチル基
- **複素環フラグメント**: ピリジル基, チエニル基, フリル基, オキサゾリル基, チアゾリル基, インドリル基, キノリル基, モルホリノ基, ピペリジノ基
- **生体関連分子**: 各種アミノ酸側鎖（天然・非天然）、核酸塩基（アデニン, シトシン, グアニン, チミン, ウラシル）、糖鎖構造
- **ホウ素化・クロスカップリング**: Bpin, Bneop, $-\mathrm{BF}_3\mathrm{K}$ 塩, スズ化合物, ホスフィン配位子（$\mathrm{PPh}_2, \mathrm{PCy}_2$）

-----

## 2. 結合セマンティクス：`*` アタッチメントポイント

パレット上のサムネイルには、置換基が結合するアタッチメント位置がアスタリスク（`*`）で明示されています：

- **既存の原子をクリック**: 置換基はその原子に新規結合として接続され、**クリックされた原子の元素はそのまま維持されます**。例えば、窒素原子をクリックして `Ph` を選ぶと $\mathrm{N}-\mathrm{Ph}$ が形成され、窒素が炭素に化けてしまうことはありません。
- **空白スペースをクリック**: 置換基は `*` ダミー原子を持った状態でそのままキャンバス上に配置され、未結合の結合手を明確に保ちます。

MoleditPy 本体の User Templates（クリックした原子そのものをテンプレートの1番目の原子で置き換える仕様）と明確に区別されており、元素意図しない置換ミスを防ぎます。

-----

## 3. インクリメンタル検索と配置

- **瞬時フィルタリング**: 略記（例: `Boc`）、化学名、組成式を入力するだけで、310 種の中から目的のグループを瞬時に絞り込めます。
- **ライブホバープレビュー**: キャンバス上でマウスを重ねると、エディタの標準結合距離と自然な結合角度に沿った半透明のプレビューが表示されます。
- **完全な Undo 連動**: グループの配置は通常の原子追加処理として登録されるため、**Ctrl+Z** でいつでも直前の配置を取り消せます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Reaction Sketcher](./Plugin-Reaction-Sketcher-JP) — 2D 反応式描画ツール
- [プラグイン: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure-JP) — IUPAC 名から完全な化学構造へ自動変換

-----

*このページは **Group Template v2.0.0** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
