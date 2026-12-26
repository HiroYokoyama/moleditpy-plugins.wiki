# Plugin: Job Server（日本語）

**Job Server** は、ネットワーク上の 1 台の PC で動く共有ジョブキューです。信頼できるユーザーが [Job Manager](./Plugin-Job-Manager-JP)、ブラウザー、Python から計算を投入し、管理者は MoleditPy またはコマンドラインからサーバーを運用します。MoleditPy を閉じてもデーモンを再起動しても、ジョブは動き続けます。

> **Job Server を絶対に公開インターネットへ出さないでください。** localhost、HTTPS のプライベート LAN、プライベートな Tailscale tailnet だけで使い、Tailscale Funnel、ルーターのポート転送、公開リバースプロキシ、インターネットトンネルは使わないでください。ジョブはサービス用 OS アカウントで任意のコマンドを実行します。信頼できるユーザーだけを登録し、tailnet のアクセスを制限し、権限の低いアカウントで動かしてください。認証は OS のサンドボックスではありません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_job_server`](https://github.com/HiroYokoyama/moleditpy_job_server) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, Linux, WSL |
| 対応 Python | `>=3.11` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ Job Server...` |
| 追加の依存関係 | `fastapi`, `uvicorn`, `cryptography`, `psutil`, `packaging` |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. できること

### キューと資源

- CPU とメモリの予算、優先度、依存関係、一時停止、強制実行があります。
- 待つだけのジョブ（ファイルを監視するスクリプトなど）は 0 コア・0 メモリを指定でき、予算を消費しません。
- 待機中のジョブは、所有者または管理者が保留にできます。保留中のジョブは強制実行でも始まりません。
- 管理者は、待機中・実行中のジョブの予約コア数とメモリを変更できます。
- **NVIDIA GPU**：管理者はサーバーが割り当ててよい GPU 数を設定し、ジョブは必要な数を要求します。開始したジョブは `CUDA_VISIBLE_DEVICES` で空いている GPU に固定されます。待機中のジョブは必要な数が空くまで待ち、強制実行したジョブは使用中の GPU を共有します。`nvidia-smi` は `PATH` になくても見つけます（System32、NVSMI、WSL）。[Job Manager](./Plugin-Job-Manager-JP) から GPU を要求するには 3.21.0 以降が必要です。

CPU・メモリ・GPU の予算は目安です。ジョブをいつ始めるかを決めるもので、ジョブが使える量を制限するものではありません。すべてのジョブはサービス用 OS アカウントを共有します。

### ジョブ

- ジョブは切り離された監督プロセスで動き、SQLite の台帳で追跡します。MoleditPy を閉じてもデーモンを再起動しても、計算は止まりません。
- 各ジョブにはサーバー全体で通しの番号（並べ替えできる **No.** 列）が付き、自由記述のメモを持てます。メモは Web UI や Job Manager から投入時に入力し、あとから所有者または管理者が変更できます。サインインしている全員がメモを読めます。
- ジョブ一覧には投入時刻と開始時刻が表示されます。まだ始まっていないジョブは「—」です。Web UI では共有キューが最初に開きます。
- 待機中（`PENDING`）のジョブは、先行ジョブ（`after_job`、`chain_any`）を変更・解除できます。ダッシュボードの右クリックメニューと **Queue** メニューの **Change dependency (after job)...**、Web UI のジョブ詳細ページ、`POST /api/v1/jobs/{job_id}/dependency` を使います。所有者または管理者だけが操作できます。
- サーバーは各ジョブフォルダーに記録ファイル `.moleditpy_server_job.json`（投入者、アカウントとマシン、メモ、操作記録）を書きます。Job Manager はリストの再構築や復元のときにこれを読みます。記録がないジョブには **Queue ▸ Write job records to job folders...** で書き込めます。
- ジョブフォルダーは、サーバー PC ではエクスプローラーで開けます。Web UI や Job Manager からは閲覧・ダウンロードできます。実行中のジョブが書き込み中のファイルもダウンロードできます。

### コマンドと入力ファイル

- `{memory}` と `{walltime}` は、Job Manager と同じ `8GB`、`24:00:00` の形になります。
- `{1}`、`{2}`、… は並べた順の入力ファイル、`{all}` はすべてのファイル（1 ファイルずつ別の引数）です。対応するファイルがない番号は投入時に拒否します。
- `job.gjf` と `job.com` という名前の入力は、出力がサーバー自身の `job.log` と重なるため受け付けません。
- Windows では、stderr への出力があってもジョブは終了しません。
- Web UI の投入画面では、ファイルやフォルダーをドラッグ＆ドロップ、選択ダイアログ、貼り付けで追加できます。各行にはコマンドから見た番号が付き、並べ替え・名前の変更・削除ができます。アップロードは進み具合を表示し、途中で止めて再開できます。

### 容量の制限

- 実行中のジョブのフォルダーが、一時ファイルも含めて **Storage per user/job**（既定は 1 GiB）を超えると、FAILED として停止されます。理由と `job.log` の最後の行に、サイズ・上限・変更する設定が書かれます。上限は投入前にも表示されます。大きな ORCA や Gaussian のジョブは既定値を簡単に超えます。
- ユーザーの入力ファイルのクォータは、アップロード中・待機中・実行中のジョブだけを数えるので、ジョブが終わると空きます。
- 24 時間終わらなかったアップロードは取り消して削除します。

### アカウントと接続

- ユーザーと管理者、端末鍵、パスワードの変更とリセット、有効化・無効化・削除、操作ログがあります。
- 指示するまでリスナーは起動せず、`127.0.0.1` で待ち受けます。LAN と Tailscale からのアクセスは明示的に有効にします。
- Tailscale Serve の背後では、サインインの回数がアカウントごと・端末ごとに制限され、全体では毎分 200 回までです。

### 監視と表示

- ダッシュボードと Web ページは CPU とメモリの使用状況を表示します。GPU があるサーバーでは、全 GPU の平均使用率のダイヤルと、GPU ごとに 1 本の線を描くグラフが加わります。
- ダッシュボードは負荷の履歴を 3 か月分メモリーに保持し、古いデータほど粗く平均します。ボタンで 5 min から 24 h、右のリストで 7 days、30 days、3 months を選べます。選ぶまでは、ウィンドウを開いている時間に合わせて 5 分から 24 時間まで自動で広がります。
- Web ページにはダークモードがあります。サーバーの背景色（`#RRGGBB`）は、**View ▸ Background color...**、**Settings ▸ This PC**、`init --theme-color` で設定できます。文字色はコントラストに合わせて調整され、Web UI にも反映されます。

-----

## 2. はじめかた

1. [Plugin Installer](./Plugin-Plugin-Installer-JP) で最新の Job Server ZIP をインストールする。
2. `Extensions ▸ Job Server...` を開く。Python ライブラリが足りないか古い場合は、その名前とインストール用のコマンドを表示します。コマンドは MoleditPy を閉じてから実行してください。
3. 初回はセットアップガイドが資源の予算と管理者を尋ね、サーバーを起動してこのウィンドウでサインインします。新しいサーバーの予算は、この PC の大きさから始まります。
4. 別の PC から使うには、[別の PC からの接続](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/LAN_SETUP_JP.md) の手順に従う。
5. Job Manager で Job Server のホストを追加し、**Sign in / register device** を選ぶ。

ウィンドウを閉じてもデーモンは止まりません。**Server ▸ Stop** で止めても、実行中のジョブは保たれます。ポータブル版の MoleditPy では、**Settings ▸ Daemon Python runtime** で Python を選ぶ必要があります。

-----

## 3. 使い方の種類

- **デスクトップウィンドウ**：管理者のコンソールです。予約の隣に CPU とメモリのライブ表示、ジョブ一覧、ユーザーと端末、操作ログ、設定のタブがあります。ジョブ、ユーザー、端末を右クリックすると操作が出ます。
- **Web UI**：サーバー PC では `http://127.0.0.1:8766/`、ほかの PC では設定したアドレス。ユーザーはジョブの投入、出力の確認、ジョブフォルダーの閲覧、自分のアカウントの管理ができ、管理者はキューの操作とユーザー管理もできます。
- **ヘッドレスサーバーとコマンドライン**（Python 3.11 以上。Qt と MoleditPy は不要）：

  ```sh
  python -m pip install moleditpy-job-server
  moleditpy-job-server init --tls --admin admin
  moleditpy-job-server serve
  ```

  同じコマンド（`start`、`stop`、`drain`、`login`、`queue`、`jobs`、`users` など）でターミナルからサーバーを管理でき、`moleditpy -r job_server ...` としても使えます。コマンドラインは独自の端末としてサインインし、パスワードを引数で受け取ることはありません。
- **Python クライアント**：`job_server.client.JobServerClient` で、再開可能でハッシュ検証付きのアップロードとダウンロードを使ってジョブを投入できます。
- **AI エージェント** は Job Manager のスクリプト用コマンドラインからこのサーバーを使います。手順は [moleditpy-job-manager スキル](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/skills/moleditpy-job-manager/SKILL.md) にあります。

-----

## 4. ドキュメント

リポジトリの `docs/` に、[アカウント](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/ACCOUNTS.md)、[LAN アクセス](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/LAN_ACCESS.md)、[HTTPS と Tailscale](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/REMOTE_ACCESS.md)、[Mac からの接続](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/MAC_CLIENT.md)、[ヘッドレスサーバー](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/HEADLESS.md)、[WSL](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/WSL.md)、[実行と制限](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/EXECUTION.md)、[セキュリティ](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/SECURITY.md) の説明があります（英語）。

-----

## 5. 関連項目

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — Job Server に投入するクライアント

-----

*このページは **Job Server v1.13.4** を対象に、2026-12-27 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
