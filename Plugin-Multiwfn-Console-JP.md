# プラグイン: Multiwfn Console

**Multiwfn Console** は、お使いの PC に入っている [Multiwfn](http://sobereva.com/multiwfn) を MoleditPy から操作するプラグインです。その Multiwfn のメニューを検索できるツリーで表示し、コンソールで実行します。実行した手順はレシピとして保存して別のファイルにも使え、出力ファイルは MoleditPy で開けます。Multiwfn 本体は含まれません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_multiwfn_console`](https://github.com/HiroYokoyama/moleditpy_multiwfn_console) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Analysis ▸ Multiwfn Console...` |
| 追加依存関係 | MoleditPy 本体以外は不要。Multiwfn は別途インストール |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 使い方

1. `Analysis ▸ Multiwfn Console...` を選び、Multiwfn の実行ファイルと入力ファイルを指定します。出力フォルダは必要なら指定します。入力欄が空なら、MoleditPy で開いているファイルが自動で入ります（Multiwfn が読める形式のみ）。使われるのはディスク上のファイルで、保存していない編集は反映されません。入力ファイルは、ウィンドウのどこかにドロップしても指定できます。
2. メインメニューとそのサブメニューを、お使いの Multiwfn から読み取ってツリーに表示します。検索欄に入力すると絞り込めます。さらに下のメニューは、その項目を開いたときに読み取り、以後は検索にもかかります。
3. 項目をダブルクリックすると、そこまで Multiwfn を進めます。続きの質問にはコンソールで答えます。**Finish** は Multiwfn を終了させ、**Stop** はすぐに止めます。
4. 出力ファイルを選び、**Open in MoleditPy** を押します。XYZ、MOL、SDF 以外のファイルを開くには、対応するプラグインが必要です。`.cub` なら [Cube File Viewer](./Plugin-Cube-File-Viewer-JP) などです。

表示される項目は入力ファイルによって変わります。メニューはプラグインに組み込まれておらず、ディスクにも保存しないので、Multiwfn を更新すると新しいメニューがそのまま表示されます。

| 項目の横の表示 | 意味 |
| :--- | :--- |
| *runs at once* | 追加の質問なしに実行されます |
| *asks for input* | コンソールでの入力が必要です |
| *not available for this file* | 必要なデータが入力ファイルにありません |
| *may open a window: run it* | Multiwfn の画面が開く可能性があるため、先に読み取りません |

-----

## 2. レシピ

**Save Steps...** は実行した手順に名前を付けて保存し、**Run** は現在の入力ファイルで同じ手順を繰り返します。レシピは項目を番号ではなく文字で探します。項目がメニューにない場合や、数値の回答が誤って項目の選択になる場合は、何も送らずに止まり、続きは手で操作できます。

レシピとパスは `settings.json` に保存され、Plugin Installer でプラグインを更新しても残ります。

-----

## 3. 出力とクラッシュ

実行ごとにフォルダを作り、入力ファイルのコピー、出力ファイル、`CITATIONS.txt`、`multiwfn_console.log` を入れます。ログには、バージョン、コマンド、入力と出力のすべてが残ります。**Open Log** で開けます。

Multiwfn は別のプロセスとして動きます。クラッシュしても MoleditPy は動き続け、それまでのログとファイルも残りますが、内容は途中までの場合があります。

Multiwfn 自身の画面はそのまま表示されます。**Suppress most Multiwfn windows** を有効にするとほとんど開かなくなりますが、それでも開く機能があります。画面が開いている間も MoleditPy は使えます。画面は **RETURN** ボタンで閉じてください。X で閉じると Multiwfn が終了します。

-----

## 4. 引用

Multiwfn とこのプラグインの両方を引用してください。Multiwfn は、使用したら必ず次の 2 報を引用するよう求めています。多くの機能には、さらに引用すべき文献があります。

- T. Lu, F. Chen, *J. Comput. Chem.* **33**, 580–592 (2012), [doi:10.1002/jcc.22885](https://doi.org/10.1002/jcc.22885)
- T. Lu, *J. Chem. Phys.* **161**, 082503 (2024), [doi:10.1063/5.0216272](https://doi.org/10.1063/5.0216272)
- H. Yokoyama, Multiwfn Console for MoleditPy, Zenodo (2026), [doi:10.5281/zenodo.25656929](https://doi.org/10.5281/zenodo.25656929)

画面の **Please cite** には、実行中に Multiwfn が示した文献が並びます。すべてとは限らないので、Multiwfn 付属の `How to cite Multiwfn.pdf` も確認してください。このプラグインは Multiwfn とは独立したもので、Multiwfn の作者による確認や推奨を受けたものではありません。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — Multiwfn が書く Cube ファイルを表示
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 電子密度の面を ESP で色分けするなど、2 つの Cube ファイルを組み合わせて表示
- [プラグイン: Molden Analyzer](./Plugin-Molden-Analyzer-JP) — Multiwfn を使わずに Molden ファイルから軌道と電子密度を表示

-----

*このページは **Multiwfn Console v0.1.3** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
