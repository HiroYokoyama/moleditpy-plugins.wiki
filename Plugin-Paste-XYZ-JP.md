# Plugin: Paste XYZ (日本語)

**Paste XYZ** は、ダイアログに貼り付けた XYZ 座標テキストから 3D 分子を作るプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Paste_XYZ`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `File ▸ Paste XYZ...` |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 座標の貼り付け

1. XYZ 座標をクリップボードにコピーします。
2. `File ▸ Paste XYZ...` を選びます。
3. 入力欄にテキストを貼り付け（`Ctrl+V`）、**Load** を押します。

読み込んだ分子は、現在の図と分子を置き換えます。未保存の変更があれば、先に保存するかどうかを確認します。読み込んだ分子はまだファイルに結び付いていないので、次の保存ではファイル名を指定します。

-----

## 2. 読み取る内容

- `元素記号 X Y Z` の形の行を読み取ります。ヘッダー、コメント、文章、空行は読み飛ばします。原子の行に見えるのに座標が読めないか有限値でない場合は、メッセージを表示して読み込みを中止します。
- 先頭行に原子数がある場合は、その数だけ読みます。複数フレームのテキストでは最初のフレームだけが貼り付けられます。行が足りないときは、そのまま読み込むかを尋ねます。
- ゴースト原子や未知のラベル（`Bq` や `X` など）はダミー原子になります。

-----

## 3. 結合と電荷

結合と結合次数は構造から決定します。**File > Open** と同じく、まず電荷 0 を試し、合わなければ電荷を尋ねます。電荷の入力画面の **Skip chemistry** は、原子間距離だけから結合を推定します。ゴースト原子や、RDKit が結合次数を決められない金属がある場合も、距離から推定します。本体の XYZ 読み込み設定も適用されます。

-----

## 4. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 座標テーブルの直接編集とXYZ操作
- [Plugin: Paste from ChemDraw (日本語)](./Plugin-Paste-from-ChemDraw-JP) — ChemDrawからのクリップボード直接貼り付け
- [Plugin: OpenBabel Conversion Tool (日本語)](./Plugin-OpenBabel-Conversion-Tool-JP) — 多様なファイル形式の変換・読み込み

-----

*このページは **Paste XYZ v2026.12.26** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
