# Pets in Editor

[English](./Plugin-Pets-in-Editor) · [公式プラグイン](./Official-Plugins-JP)

MoleditPy 5.x のアプリ全体にアニメーションペットを表示するプラグインです。オーバーレイはマウス操作を通過させ、分子の編集と並行して動きます。

## インストールと操作

リリース ZIP を MoleditPy の Plugin Manager からインストールするか、`pets_in_editor` フォルダーを `~/.moleditpy/plugins/` にコピーして、再起動またはプラグインの再読み込みを行います。MoleditPy の Qt 環境を使い、ペットのパッケージを直接取り込めます。

操作はすべて **Plugins ▸ Pets in Editor** にあります。

| コマンド | 動作 |
| :--- | :--- |
| Toggle Pet Visibility | オーバーレイの表示・非表示を切り替えます。 |
| Import Pet | マニフェストとスプライトシートを取り込みます。 |
| Settings | ペット、表示、サイズ、移動速度、活動レベルを設定します。アニメーションのプレビューと Reset があり、Save で適用、Cancel で現在の設定を保持します。 |

活動レベルは Lazy、Normal、Energetic から選べます。移動速度をゼロにすると、同じ位置で idle アニメーションを表示します。サイズ・速度・活動レベルを変更しても位置は保持されます。

## ペットの取り込み

参照先スプライトシートが隣にある `pet.json`、または 1 個の `pet.json` とそのシートを含む ZIP を選択します。取り込んだデータは `~/.moleditpy/pets/<id>/` にコピーされます。

PNG と WebP のシートに対応します。

| レイアウト | サイズ | セル |
| :--- | :--- | :--- |
| 標準 | 1536 × 1872 | 8 × 9、各セル 192 × 208 |
| `spriteVersionNumber: 2` | 1536 × 2288 | 8 × 11、各セル 192 × 208 |

マニフェストの任意の `frame`、`animations` データにも対応します。バージョン 2 のシートでは標準の移動・活動アニメーションを使用します。

## アニメーションと設定

ペットはエディターの範囲内に留まり、ウィンドウを非表示・最小化すると停止します。本体の 2D→3D 変換・最適化中は waiting、3D 原子やグループのドラッグ中は review を表示します。マウスを重ねるとクリックを遮らず、その場でジャンプします。明示的な計算エラーで failed、完了メッセージで waving、キャンセルでは一時的に idle に戻ります。計算結果は計算機能自身の結果表示で確認してください。

個人設定はプラグイン内の `pets_in_editor/settings.json` に保存されます。オーバーレイの配置は、特に Linux/Wayland などのウィンドウマネージャーによって異なることがあります。

## 参照

- [ソースと README](https://github.com/HiroYokoyama/moleditpy_pets_in_editor)
- [リリースのダウンロード](https://github.com/HiroYokoyama/moleditpy_pets_in_editor/releases)
- [プラグインのインストールと管理](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins)

| | |
| :--- | :--- |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| 対応 Python | `>=3.9, <3.15` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |

-----

*このページは **Pets in Editor v1.0.0** について記載し、最終更新日は 2026-11-14 です。現在のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を確認してください。*
