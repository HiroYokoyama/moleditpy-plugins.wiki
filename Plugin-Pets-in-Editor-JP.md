# Pets in Editor

[English](./Plugin-Pets-in-Editor) · [公式プラグイン](./Official-Plugins-JP)

MoleditPy 4.x のアプリ全体にアニメーションペットを表示するプラグインです。オーバーレイはマウス操作を通過させ、分子データを変更しません。

## インストールと操作

リリース ZIP を MoleditPy の Plugin Manager からインストールするか、`pets_in_editor` フォルダーを `~/.moleditpy/plugins/` にコピーして、再起動またはプラグインの再読み込みを行います。追加の Python 依存関係や Codex のインストールは不要です。

操作はすべて **Plugins ▸ Pets in Editor** にあります。

| コマンド | 動作 |
| :--- | :--- |
| Toggle Pet Visibility | オーバーレイの表示・非表示を切り替えます。 |
| Import Pet | マニフェストとスプライトシートを取り込みます。 |
| Settings | ペット、表示、サイズ、移動速度、活動レベルを設定します。アニメーションのプレビューと Reset があり、Save で適用、Cancel で現在の設定を保持します。 |

ツールバーボタンはありません。活動レベルは Lazy、Normal、Energetic から選べます。移動速度をゼロにすると、同じ位置で idle アニメーションを表示します。サイズ・速度・活動レベルを変更しても位置は保持されます。プラグインの再読み込みでは登録済みオーバーレイを閉じるため、ペットが重複しません。

## ペットの取り込み

参照先スプライトシートが隣にある `pet.json`、または 1 個の `pet.json` とそのシートを含む ZIP を選択します。取り込んだデータは `~/.moleditpy/pets/<id>/` にコピーされます。他のアプリのペットディレクトリは検索しません。

PNG と WebP のシートに対応します。

| レイアウト | サイズ | セル |
| :--- | :--- | :--- |
| 標準 | 1536 × 1872 | 8 × 9、各セル 192 × 208 |
| `spriteVersionNumber: 2` | 1536 × 2288 | 8 × 11、各セル 192 × 208 |

マニフェストの任意の `frame`、`animations` データにも対応します。バージョン 2 の視線方向用の行 9〜10 は受け付けますが、現在このプラグインではそのポーズを動かしません。

## アニメーションと設定

ペットはエディターの範囲内に留まり、ウィンドウを非表示・最小化すると停止します。本体の 2D→3D 変換・最適化中は waiting、3D 原子やグループのドラッグ中は review を表示します。マウスを重ねるとクリックを遮らず、その場でジャンプします。明示的な計算エラーで failed、完了メッセージで waving、キャンセルでは一時的に idle に戻ります。これらは見た目のフィードバックです。計算結果の判断には計算機能自身の結果ダイアログを使用してください。

個人設定はプラグイン内の `pets_in_editor/settings.json` に保存され、リリース ZIP には含まれません。オーバーレイは MoleditPy に関連付けた透明な Qt ツールウィンドウです。ネイティブ OpenGL/VTK 表示の上に重ねる動作は、特に Linux/Wayland などのウィンドウマネージャーによって異なることがあります。

## 参照

- [ソースと README](https://github.com/HiroYokoyama/moleditpy_pets_in_editor)
- [リリースのダウンロード](https://github.com/HiroYokoyama/moleditpy_pets_in_editor/releases)
- [プラグインのインストールと管理](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins)

-----

*このページは **Pets in Editor v0.3.1** について記載し、最終更新日は 2026-10-12 です。現在のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を確認してください。*
