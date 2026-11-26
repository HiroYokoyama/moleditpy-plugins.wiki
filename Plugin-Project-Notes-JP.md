# Plugin: Project Notes（日本語）

**Project Notes** は、Markdown のメモを分子と一緒に MoleditPy のプロジェクトに保存します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_project_notes`](https://github.com/HiroYokoyama/moleditpy_project_notes) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `View ▸ Note Editor...` |
| 追加の依存関係 | なし |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 使い方

- `View ▸ Note Editor...` を開いてメモを書きます。
- **Edit**（Markdown のソース）と **Preview**（表示）を切り替えられます。プレビューは編集に追従します。
- メモを編集するとプロジェクトは変更ありになります。**Save Project**、エディターでの Ctrl+S（macOS では Cmd+S）、またはアプリの保存で、分子とメモを一緒に保存します。
- メモを含むプロジェクトを開くと、エディターが自動で開きます。
- エディターを閉じても文字はメモリに残ります。変更を残すにはプロジェクトを保存してください。
- 新しいプロジェクトを始めるか別のファイルを開くと、前のプロジェクトのメモは消えます。
- メモを削除するには、文字をすべて消してプロジェクトを保存します。

-----

## 2. 保存形式

メモは保存・読み込みハンドラーでプロジェクトの `plugins` データに保存するので、別の Markdown ファイルは要りません。

```json
{
  "Project Notes": {
    "schema_version": 1,
    "markdown": "# Notes\n\nExperimental conditions"
  }
}
```

Markdown はただの文字列で、Base64 化も暗号化もしません（暗号化には [Encrypted Project Pro](./Plugin-Encrypted-Project-Pro-JP) を使ってください）。プレビューでは外部リソースの読み込みとリンクの自動オープンを無効にしています。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Metadata Saver](./Plugin-Metadata-Saver-JP)

-----

*このページは **Project Notes v1.0.0** を対象に、2026-11-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
