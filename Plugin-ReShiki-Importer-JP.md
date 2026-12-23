# プラグイン: ReShiki Importer

**ReShiki Importer** は、[ReShiki](https://reshiki.com/) の図面ファイル（`.rsk`）を MoleditPy の 2D エディタで開き、ReShiki でコピーした構造を貼り付けるプラグインです。原子・結合・電荷・ラジカル・くさび/破線の立体表記を保持します。ReShiki で構造を描き、MoleditPy に取り込んで、そのまま 3D 変換や入力ファイル作成に進めます。Haworth 投影式と Fischer 投影式の立体中心は R/S ラベルとして取り込みます（0.5.2）。

> [!NOTE]
> **ReShiki は別の作者による独立したアプリケーションです。** 開発者は Ameyanagi 氏で（[reshiki.com](https://reshiki.com/)、ソースは [Ameyanagi/ReShiki](https://github.com/Ameyanagi/ReShiki)）、ライセンスは MIT OR Apache-2.0 です。本プラグインは ReShiki の一部ではなく、ReShiki のファイル形式とクリップボード形式を読み取るだけで、ReShiki のコードは一切含みません。インポーターの不具合は ReShiki ではなく、本プラグインのリポジトリへ報告してください。

> [!WARNING]
> **v0.5.1 以前をお使いの方は v0.5.2 へ更新してください。** 以前のバージョンでは、Haworth 投影式や Fischer 投影式で描いた糖の立体中心が、メッセージなしで失われ、3D 変換で任意のジアステレオマーができていました。読み込み直し、3D 構造と計算をやり直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_reshiki_importer`](https://github.com/HiroYokoyama/moleditpy_reshiki_importer) |
| 作者（プラグイン） | HiroYokoyama |
| 元のアプリケーション | [ReShiki](https://reshiki.com/)（Ameyanagi 氏） |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Import ▸ Import .rsk (ReShiki Importer)...` および `Edit ▸ Paste from ReShiki`（Ctrl+Alt+V） |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 開く・貼り付ける

- **`.rsk` ファイルを開く**: `File ▸ Import ▸ Import .rsk (ReShiki Importer)...`、MoleditPy のウィンドウへのドラッグ＆ドロップ、またはコマンドライン（`moleditpy drawing.rsk`）で開けます。図面は現在の 2D 構造を置き換え（1回の Undo で戻せます）、取り込んだ内容と除外した内容がステータスバーに表示されます。
- **ReShiki から貼り付け**: ReShiki でコピー（Ctrl+C）し、`Edit ▸ Paste from ReShiki` を選ぶか **Ctrl+Alt+V**（macOS では **Cmd+Option+V**）を押します。構造は現在の図面のビュー中央に追加されます（1回の Undo で戻せます）。ReShiki 独自のクリップボードデータを読み取ります（Windows・macOS・Linux ではネイティブ形式、ネイティブのクリップボードがない環境ではテキスト形式）。

-----

## 2. 取り込まれる内容

| ReShiki | MoleditPy |
| :--- | :--- |
| 原子、電荷、ラジカル | そのまま |
| 単結合・二重結合・三重結合 | そのまま |
| 芳香族結合（円で描いた環を含む） | RDKit で割り当てたケクレ構造 |
| くさび、中抜きくさび、太線単結合 | くさび（Wedge） |
| 破線、破線単結合 | 破線（Dash） |
| 略号（Ph、OMe など） | 展開した構造 |
| 配位結合、部分結合 | 単結合（報告あり） |
| 四重結合 | 三重結合（報告あり） |

座標は MoleditPy の結合長に合わせてスケーリングされ、ビューの中央に配置されます。

**除外される内容（報告あり）:** 反応矢印、テキスト、図形、反応スキーム、同位体ラベル、π 錯体の重心原子とその結合、水素相互作用の結合、ジェネリック構造の部位（原子リスト、リンクノードの範囲、繰り返し単位）、3D モデル。ReShiki が結晶の原子間距離から推定した結合は取り込みますが、化学的に検証されていない旨を注記します。エディタが扱うのは分子であり、図ではないためです。MoleditPy の 2D エディタには水素数を指定する欄がありません。0.5.3 から、ReShiki と水素数が変わる原子の数をメッセージに表示します。以前に読み込んだ金属ヒドリドは確認してください。

**対応フォーマット:** 0.5.1 から、ReShiki ドキュメント形式バージョン 62（ReShiki 0.18.0）に基づいて作成されています。より新しいファイルも、インポーターが知るバージョンより新しい旨の注記付きで取り込めます。

-----

## 利用上の注意

ReShiki 文書形式62（ReShiki 0.18.0）に対応します。新しい形式は可能な範囲で読み込み、未対応の内容をメッセージに表示します。0.5.0 から、ラジカル電子が 3 個以上の原子（形式 37 以降で可能）はそのまま取り込み、黙って通さずにステータスバーの注記で件数を示します。0.5.1 から、つながった芳香環系ごとにケクレ構造を割り当てるため、ケクレ化できない環が 1 つあっても図全体の芳香環が単結合になることはありません。中性のシクロペンタジエニルのような奇数電子の環には、電子数どおりラジカル電子を 1 つ置きます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — 全プラグインのカタログ
- [プラグイン: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw-JP) — ChemDraw でコピーした構造の貼り付け
- [ReShiki](https://reshiki.com/) — 描画アプリケーション本体と、その[ビジュアルマニュアル](https://reshiki.com/guide/first-molecule/)

-----

*このページは **ReShiki Importer v0.5.3** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
