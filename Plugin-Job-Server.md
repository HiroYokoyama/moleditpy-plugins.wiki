# Plugin: Job Server

**Job Server** is a shared job queue for one PC on your network. Trusted users submit calculations from [Job Manager](./Plugin-Job-Manager), the browser or Python, and an administrator runs the server from MoleditPy or the command line. Jobs keep running when MoleditPy closes or the daemon restarts.

> **Never expose Job Server to the public internet.** Use localhost, a private LAN over HTTPS, or a private Tailscale tailnet only — not Tailscale Funnel, router port forwarding, a public reverse proxy or an internet tunnel. Jobs execute arbitrary commands under the service OS account: admit only trusted users, restrict tailnet access, and run it under a low-privilege account. Authentication is not an OS sandbox.

| | |
| :--- | :--- |
| Repository | [`moleditpy_job_server`](https://github.com/HiroYokoyama/moleditpy_job_server) |
| Author | HiroYokoyama |
| Supported OS | Windows, Linux, WSL |
| Supported Python | `>=3.11` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ Job Server...` |
| Extra dependencies | `fastapi`, `uvicorn`, `cryptography`, `psutil`, `packaging` |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it does

### Queue and resources

- The queue has CPU and memory budgets, priorities, dependencies, pause and force run.
- A job that only waits (such as a script watching for a file) can ask for 0 cores and 0 memory and takes no share of the budget.
- A waiting job can be held by its owner or an administrator. A held job does not start, even when forced.
- Administrators can change the reserved cores and memory of a waiting or running job.
- **NVIDIA GPUs**: the administrator sets how many GPUs the server may hand out, and a job asks for a number. A started job is pinned to free devices through `CUDA_VISIBLE_DEVICES`; a waiting job holds until enough are free, and a forced job shares busy ones. `nvidia-smi` is found even when it is not on `PATH` (System32, NVSMI, WSL). Requesting GPUs from [Job Manager](./Plugin-Job-Manager) needs 3.21.0 or later.

CPU, memory and GPU budgets are advisory: they decide when jobs start, not what a job may use, and all jobs share the service OS account.

### Jobs

- Jobs run in detached supervisors tracked by a SQLite ledger, so closing MoleditPy or restarting the daemon does not stop a calculation.
- Each job has a server-wide number (the sortable **No.** column) and can carry a free-text note. Enter the note when submitting from the Web UI or Job Manager; its owner or an administrator can change it later. Everyone signed in can read notes.
- The job lists show when each job was submitted and started. A job that has not started shows a dash. The Web UI opens the shared queue by default.
- A waiting (`PENDING`) job can change or clear its predecessor (`after_job`, `chain_any`): **Change dependency (after job)...** in the dashboard's context and **Queue** menus, the Web UI job page, or `POST /api/v1/jobs/{job_id}/dependency`. Only the owner or an administrator can do this.
- The server keeps a record, `.moleditpy_server_job.json`, in each job folder (submitter, account and machine, notes and activity). Job Manager reads it when a list is rebuilt or restored. **Queue ▸ Write job records to job folders...** writes missing ones.
- A job's folder opens in File Explorer on the server PC, or can be browsed and downloaded from the Web UI or Job Manager. A file that a running job is still writing can be downloaded.

### Commands and input files

- `{memory}` and `{walltime}` give `8GB` and `24:00:00`, as in Job Manager.
- `{1}`, `{2}`, ... are the input files in the order listed, and `{all}` is every file, each its own argument. A number with no file behind it is refused at submission.
- An input named `job.gjf` or `job.com` is refused, because its output would be the server's own `job.log`.
- On Windows, text on stderr does not end a job.
- The Web UI's submit form takes files and folders by drag and drop, the pickers or paste. Rows are numbered as the command sees them and can be reordered, renamed or removed. Uploads show progress and can be stopped and continued.

### Storage limits

- A running job whose folder, scratch files included, passes **Storage per user/job** (1 GiB unless changed) is stopped as FAILED. The reason and the last line of `job.log` give the size, the limit and the setting to raise, and the limit is shown before submission. Larger ORCA or Gaussian jobs reach the default easily.
- The user input quota counts only jobs still uploading, waiting or running, so it frees up as jobs finish.
- Uploads left unfinished for 24 hours are cancelled and removed.

### Accounts and access

- Users and administrators, device keys, password changes and resets, enable, disable and delete, with an activity log.
- No listener starts until you ask, and it binds `127.0.0.1`. LAN and Tailscale access are explicit opt-ins.
- Behind Tailscale Serve, sign-ins are rate-limited per account and per device, with a shared limit of 200 a minute.

### Monitoring and appearance

- The dashboard and web page show CPU and memory use. With GPUs they add a dial with the mean use of all GPUs and a graph with one line per GPU.
- The dashboard keeps three months of load history in memory; older data is averaged more coarsely. Choose 5 min to 24 h with the buttons, or 7 days, 30 days or 3 months from the list. Until you choose, the span widens from 5 minutes to 24 hours as the window stays open.
- The web page has a dark mode. A server background color (`#RRGGBB`) can be set with **View ▸ Background color...**, **Settings ▸ This PC** or `init --theme-color`; text colors are adjusted for contrast, and the Web UI follows.

-----

## 2. Quick start

1. Install the latest Job Server ZIP with the [Plugin Installer](./Plugin-Plugin-Installer).
2. Open `Extensions ▸ Job Server...`. If Python libraries are missing or outdated, it names them and shows the command to install them. Close MoleditPy before you run it.
3. On first use, the setup guide asks for a resource budget and an administrator, then starts the server and signs this window in. A new server's budget starts at this PC's size.
4. To reach it from another PC, follow [Connecting from another PC](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/LAN_SETUP.md).
5. In Job Manager, add a Job Server host and choose **Sign in / register device**.

Closing the window does not stop the daemon. **Server ▸ Stop** stops it and preserves running jobs. A portable MoleditPy build needs a Python selected in **Settings ▸ Daemon Python runtime**.

-----

## 3. Ways to use it

- **Desktop window**: the administrator's console — live CPU and memory dials beside the reservations, the job list, and tabs for users and devices, the activity log and settings. Right-click a job, user or device for its actions.
- **Web UI**: `http://127.0.0.1:8766/` on the server PC, or the address set up for other PCs. Users submit jobs, follow output, browse job folders and manage their account; administrators also get queue controls and user administration.
- **Headless server and command line** (Python 3.11+, no Qt or MoleditPy needed):

  ```sh
  python -m pip install moleditpy-job-server
  moleditpy-job-server init --tls --admin admin
  moleditpy-job-server serve
  ```

  The same commands (`start`, `stop`, `drain`, `login`, `queue`, `jobs`, `users`, ...) administer the server from a terminal, also as `moleditpy -r job_server ...`. The command line signs in as a device of its own and never takes a password as an argument.
- **Python client**: `job_server.client.JobServerClient` submits jobs with resumable, hash-verified uploads and downloads.
- **AI agents** reach the server through Job Manager's script command line; the operating procedure is the [moleditpy-job-manager skill](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/skills/moleditpy-job-manager/SKILL.md).

-----

## 4. Documentation

The repository's `docs/` folder covers [accounts](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/ACCOUNTS.md), [LAN access](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/LAN_ACCESS.md), [HTTPS and Tailscale](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/REMOTE_ACCESS.md), [connecting from a Mac](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/MAC_CLIENT.md), [the headless server](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/HEADLESS.md), [WSL](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/WSL.md), [execution and limits](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/EXECUTION.md) and [security](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/SECURITY.md).

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — the client that submits to Job Server

-----

*This page documents **Job Server v1.13.4**, and was last updated on 2026-12-27. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
