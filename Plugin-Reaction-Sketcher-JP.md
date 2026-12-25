# プラグイン: Reaction Sketcher

**Reaction Sketcher** は、MoleditPy の 2D キャンバス上に化学反応式描画ツール群を統合し、矢印、電子移動（巻矢印）、反応条件テキスト、括弧、試薬などの描画を可能にするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_reaction_sketcher_plugin`](https://github.com/HiroYokoyama/moleditpy_reaction_sketcher_plugin) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ Reaction Sketcher...`（反応モードの開始と終了） |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 反応モード

`Extensions ▸ Reaction Sketcher...` を選ぶと、2D キャンバスの左にツールバー、上にプロパティバーが表示されます。反応図の要素は分子と同じキャンバスに置きます。反応図の要素を含むプロジェクトを開くと、反応モードになります。

-----

## 2. 矢印

- **反応矢印**: 右向き、破線、「No Rxn」、平衡、共鳴、逆合成。
- **巻矢印**: 電子対用の両頭矢印と、1 電子用の片羽矢印。制御点をドラッグして形を整えます。
- 直線の矢印と線は 15° 刻みにそろいます。**Alt** を押しながら描くと自由な角度になります。

-----

## 3. テキストと化学式

- **Text** で文字を、**Plus**・**Minus** で記号を置きます。テキストはダブルクリックで編集します。
- **Chem** は、選んだテキストを化学式の書式にします（例: `H2SO4` は H₂SO₄）。下付きは `_{...}`、上付きは `^{...}` と書くこともできます。
- **Sub** / **Sup** で下付き・上付きにします（編集中は **Ctrl+=** / **Ctrl+Shift+=**）。
- フォント、サイズ、**B** / **I** / **U**、色、線の太さはプロパティバーで設定します。**More...** で詳細設定を開きます。

-----

## 4. 括弧、図形、線

ツールボタンを右クリックするか、選択中のボタンをもう一度クリックすると、選択肢が開きます。

- **Bracket**: 選択肢で、角・丸・波括弧を両側または片側で選びます。
- **Circle**: 選択肢で、実線・破線の長方形や楕円、直線・破線・曲線・フリーハンドの線を選びます。

-----

## 5. 編集

- 要素を**右クリック**すると削除します。**Shift+右クリック**でメニューを開きます。
- **Ctrl+ドラッグ**で選択範囲をコピーします。**Shift+ドラッグ**は水平か垂直にだけ動かします。**Ctrl+A** はすべて選択します。
- **Ctrl+G** でグループ化、**Ctrl+U** で解除します。**Ctrl+G** は反応モードの中だけで効きます。テキスト編集中の **Ctrl+U** は下線になります。
- **Ctrl+Shift+→** は、選んだ構造の右に反応矢印を追加し、その先へ構造をコピーします。
- 整列ボタンは上、下、左、右、中央にそろえます。分布ボタンは等間隔に並べます。
- 反転ボタンは、選択範囲をその中心で左右または上下に反転します。片側の括弧は向きが入れ替わり（`[` → `]`）、テキストは読める向きのままです。
- 描画の操作はすべて Undo/Redo できます。

-----

## 6. Show C（炭素表示）

**Show C** は、骨格の炭素を暗黙の水素とともにラベル表示します。炭素を選択していると、その炭素だけを切り替えます。何も選択していなければ、すべての炭素が対象です。この設定はプロジェクトファイルに保存されます。

-----

## 7. 書き出し

- プロパティバーに **Export PNG**、**Export SVG**、**Copy SVG** があります。
- **Copy 2D Image** は **Ctrl+Alt+C** です（Ctrl+Shift+C は MoleditPy の Clear All です）。反応モードを抜けると、このショートカットは外れます。
- 反応モード中は、`File ▸ Export ▸ 2D Formats`（PNG、SVG）に反応図の要素も含まれます。

-----

## 8. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Group Template](./Plugin-Group-Template-JP) — 2D エディタ用置換基パレット
- [プラグイン: 3D Molecule on 2D](./Plugin-3D-Molecule-on-2D-JP) — 2D キャンバス上への 3D 分子配置

-----

*このページは **Reaction Sketcher v4.1.1** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
