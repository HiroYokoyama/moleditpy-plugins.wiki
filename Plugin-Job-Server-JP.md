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

- **キュー**：CPU とメモリの予算、優先度、依存関係、一時停止、強制実行。待つだけのジョブ（ファイルを監視するスクリプトなど）は 0 コア・0 メモリを指定でき、予算を消費しません。待機中のジョブは、所有者または管理者が保留にできます。保留中のジョブは強制実行でも始まりません。
- **途切れないジョブ**：ジョブは切り離された監督プロセスで動き、SQLite の台帳で追跡するので、MoleditPy を閉じてもデーモンを再起動しても計算は止まりません。
- **アカウント**：ユーザーと管理者、端末鍵、パスワードの変更とリセット、有効化・無効化・削除、操作ログ。
- **ジョブフォルダー**：サーバー PC のエクスプローラーでジョブのフォルダーを開くか、Web UI や Job Manager から閲覧・ダウンロードできます。
- **ジョブのメモと番号**（1.8.0）：各ジョブにサーバー全体で通しの番号（並べ替えできる **No.** 列）が付き、自由記述のメモを持てます。メモは Web UI や Job Manager から投入時に入力し、あとから所有者または管理者が変更できます。サインインしている全員がメモを読めます。管理者は待機中・実行中のジョブの予約コア数とメモリを変更できます。
- **ジョブ記録**（1.9.0）：サーバーはデータベースから各ジョブフォルダーに `.moleditpy_server_job.json` を書き込み（投入者、実行したアカウントとマシン、メモとその履歴、すべての操作記録）、ジョブの変化に合わせて更新します。Job Manager はリストの再構築や復元のときにこれを読みます。1.9.0 より前のジョブには **Queue ▸ Write job records to job folders...** で書き込めます。
- **開始時刻**（1.9.1）：ダッシュボードと Web UI のジョブ一覧に、投入時刻の隣に開始時刻を表示します。ほかの列と同じく並べ替えられ、まだ始まっていないジョブは「—」です。Web UI では共有キューが最初から開いています。
- **NVIDIA GPU**（1.10.0）：ジョブは GPU 数を要求でき、管理者はサーバーが割り当ててよい GPU 数を設定します。開始したジョブは `CUDA_VISIBLE_DEVICES` で空いている GPU に固定されます。待機中のジョブは必要な数が空くまで待ち、強制実行したジョブは使用中の GPU を共有します。`nvidia-smi` は `PATH` になくても見つけます（System32、NVSMI、WSL）。GPU のあるサーバーでは、ダッシュボードと Web ページに GPU カード（全 GPU の平均使用率のダイヤルと、GPU ごとに 1 本の線を描くグラフ）が加わります。[Job Manager](./Plugin-Job-Manager-JP) から GPU を要求するには 3.21.0 以降が必要です。
- **クォータとアップロード**（1.10.3）：ユーザーの入力ファイルの容量クォータは、アップロード中・待機中・実行中のジョブだけを数えます。以前は終わったジョブの入力も数えていたため、一度クォータに達したユーザーは二度と投入できませんでした。24 時間終わらなかったアップロードは取り消し、ステージング用のフォルダーも削除します。実行中のジョブがまだ書き込んでいるファイルもダウンロードできます。Tailscale Serve の背後ではすべてのサインインがループバックアドレスから届くため、そこでのサインインはアカウントごと・端末ごとに回数が制限され、全体では毎分 200 回までです。実行中のジョブのフォルダが、一時ファイルも含めて **Storage per user/job**（既定は 1 GiB）を超えると、FAILED として停止されます。1.13.2 からは、理由と `job.log` の最後の行に、サイズ・上限・変更する設定が書かれ、上限は投入前にも表示されます。大きな ORCA や Gaussian のジョブは既定値を簡単に超えます。Web ページにはダークモードがあります（1.13.1）。
- **コマンド**（1.13.3）：`{memory}` と `{walltime}` は、Job Manager と同じ `8GB`、`24:00:00` の形になります。以前は数字だけだったので、それを前提にしたコマンドは直してください。`job.gjf` と `job.com` という名前の入力は、出力がサーバー自身の `job.log` と重なるため受け付けません。Windows では、stderr への出力でジョブが終わらなくなりました。pip で入れたサーバーでは、1.13.3 より前は、別の環境の Python を使うジョブがサーバー側のパッケージを読み込むことがありました。該当するジョブを確認してください。
- **複数の入力ファイル**（1.11.0）：コマンドの `{1}`、`{2}`、… は並べた順の入力ファイル、`{all}` はすべてのファイル（1 ファイルずつ別の引数）になります。以前は最初のファイルしか埋まらず、入力が複数ある Job Manager のジョブではプログラムに `{2}` という文字列がそのまま渡っていました。対応するファイルがない番号は投入時に拒否します。Web UI の投入画面では、ファイルやフォルダーをドラッグ＆ドロップ、ファイル・フォルダーの選択、貼り付けで追加できます。各行にはコマンドから見た番号が付き、並べ替え・名前の変更・削除ができます。アップロードは全体の進み具合を表示し、途中で止めて続きから再開できます。
- **負荷の履歴と軽いサーバー**（1.12.0）：ダッシュボードの負荷グラフは 3 か月分をメモリーに保持します（ディスクには書きません）。直近 1 時間は 10 秒ごとのサンプルのまま、それより古い分は古いほど粗く平均します（1 日までは 2 分、1 週間までは 10 分、30 日までは 1 時間、90 日までは 3 時間）。各平均ではキュー数の最大値を残します。表示期間のボタンは 5 min から 24 h まで、右端のリストで 7 days、30 days、3 months を選べます。どれかを選ぶまでは、ウィンドウを開いている時間に合わせて 5 分から 24 時間まで自動で広がります。サーバー自身の負荷も減らしました。終了したジョブの結果ファイル一覧は数秒ごとではなく開いたときに 1 回だけ読み、Windows では実行中ジョブの毎秒の確認で全プロセスを列挙しなくなり、フォルダーサイズの計測が大幅に速くなり、nvidia-smi の起動回数が大きく減り、最小化したダッシュボードは問い合わせを止めます。
- **依存関係の後変更と背景色**（1.13.0）：待機中（`PENDING`）ジョブの先行ジョブ（`after_job`）と `chain_any` フラグを、投入後からダッシュボード（右クリックメニュー・**Queue** メニューの **Change dependency (after job)...**）、Web UI のジョブ詳細ページ、または `POST /api/v1/jobs/{job_id}/dependency` で変更・解除できます（自己参照・循環依存の拒否および所有者／管理者チェック付き）。また、サーバーごとの任意の背景色（`theme_color`、`#RRGGBB`）をダッシュボード（**View ▸ Background color...** や **Settings ▸ This PC**）や `init --theme-color` で設定でき、WCAG コントラスト比を満たす配色を自動計算して Web UI にも反映します。
- **既定はローカルのみ**：頼むまでリスナーは起動せず、`127.0.0.1` で待ち受けます。LAN と Tailscale からのアクセスは明示的に有効にします。

CPU・メモリ・GPU の予算は目安です。ジョブをいつ始めるかを決めるもので、ジョブが使える量を制限するものではありません。すべてのジョブはサービス用 OS アカウントを共有します。

-----

## 2. はじめかた

1. [Plugin Installer](./Plugin-Plugin-Installer-JP) で最新の Job Server ZIP をインストールする。
2. `Extensions ▸ Job Server...` を開く。Python ライブラリが足りなければ、その名前を表示します。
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

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — Job Server に投入するクライアント

-----

*このページは **Job Server v1.13.3** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
