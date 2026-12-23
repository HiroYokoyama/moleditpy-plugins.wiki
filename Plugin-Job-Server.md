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

- **Queue**: CPU and memory budgets, priorities, dependencies, pause and force run. A job that only waits (a script watching for a file) can ask for 0 cores and 0 memory and takes no share of the budget. A waiting job can be held by its owner or an administrator; a held job does not start, even when forced.
- **Durable jobs**: jobs run in detached supervisors tracked by a SQLite ledger, so closing MoleditPy or restarting the daemon does not stop a calculation.
- **Accounts**: users and administrators, device keys, password changes and resets, enable, disable and delete, with an activity log.
- **Job folders**: open a job's folder in File Explorer on the server PC, or browse and download it from the Web UI or Job Manager.
- **Job notes and numbers** (1.8.0): each job gets a server-wide number (the sortable **No.** column) and can carry a free-text note, entered at submission from the Web UI or Job Manager and changed later by its owner or an administrator. Everyone signed in can read notes. Administrators can change a waiting or running job's reserved cores and memory.
- **Job records** (1.9.0): the server writes `.moleditpy_server_job.json` into each job folder from its database (who submitted it, the account and machine it ran on, its note and note history, every activity row) and keeps it up to date as the job changes. Job Manager reads it back when a list is rebuilt or restored. **Queue ▸ Write job records to job folders...** writes them for jobs from before 1.9.0.
- **Start times** (1.9.1): the dashboard and the Web UI job lists show when each job started beside when it was submitted, sortable like the other columns; a job that has not started shows a dash. The Web UI opens the shared queue by default.
- **NVIDIA GPUs** (1.10.0): a job can ask for GPUs and the administrator sets how many the server may hand out. A job that starts is pinned to free devices through `CUDA_VISIBLE_DEVICES`; a waiting job holds until enough are free, and a forced job shares busy ones. `nvidia-smi` is found even when it is not on `PATH` (System32, NVSMI, WSL). On a server with GPUs the dashboard and web page add GPU cards: a dial with the mean use of every GPU and a graph with one line per GPU. Requesting GPUs from [Job Manager](./Plugin-Job-Manager) needs 3.21.0 or later.
- **Quota and uploads** (1.10.3): the user input storage quota counts only jobs still uploading, waiting or running, so a user who reached it once can submit again as jobs finish. Uploads left unfinished for 24 hours are cancelled and their staging folders removed. A file that a running job is still writing can be downloaded. Behind Tailscale Serve every sign-in arrives from the loopback address, so sign-ins there are rate-limited per account and per device, with a shared limit of 200 a minute. A running job whose folder, scratch files included, passes **Storage per user/job** (1 GiB unless changed) is stopped as FAILED. From 1.13.2 the reason and the last line of `job.log` give the size, the limit and the setting to raise, and the limit is shown before submission. Larger ORCA or Gaussian jobs reach the default easily. The web page has a dark mode (1.13.1).
- **Commands** (1.13.3): `{memory}` and `{walltime}` give `8GB` and `24:00:00`, as in Job Manager; before, they gave plain numbers, so change a command that relied on that. An input named `job.gjf` or `job.com` is refused, because its output would be the server's own `job.log`. On Windows, text on stderr no longer ends a job. On a server installed with pip, Python jobs in an environment of their own could import the server's packages before 1.13.3: check such jobs.
- **Several input files** (1.11.0): `{1}`, `{2}`, ... in a command are the input files in the order they were listed, and `{all}` is every file, each its own argument. Before, only the first file was filled in, so a Job Manager job with several inputs handed the program a literal `{2}`. A number with no file behind it is refused when the job is submitted. The Web UI's submit form takes files and whole folders by drag and drop, the file and folder pickers or paste; rows are numbered as the command sees them and can be reordered, renamed or removed, and uploads show overall progress and can be stopped and continued.
- **Load history and a lighter server** (1.12.0): the dashboard's load lines keep three months in memory, nothing on disk. The last hour is kept at the 10-second sampling; older load is averaged more coarsely with age (2 minutes up to a day, 10 minutes up to a week, an hour up to 30 days, 3 hours up to 90 days), with the busiest queue count of each average kept. The span buttons run from 5 min to 24 h, and a list on the right offers 7 days, 30 days and 3 months; until one is chosen the span widens on its own, from 5 minutes up to 24 hours, as the window stays open. The server itself takes less of the PC: a finished job's files are listed once per opening rather than every few seconds, the per-second check of each running job no longer lists every process on Windows, folder sizes are measured far faster, nvidia-smi is started much less often, and a minimized dashboard stops polling.
- **Editable dependencies and background color** (1.13.0): waiting (`PENDING`) jobs can change or clear their `after_job` predecessor and `chain_any` flag after submission from the dashboard (**Change dependency (after job)...** in the context and **Queue** menus), the Web UI job detail page, or `POST /api/v1/jobs/{job_id}/dependency` (with self/cycle rejection and owner/admin checks). An optional server background color (`theme_color`, `#RRGGBB`) can also be configured from the dashboard (**View ▸ Background color...** or **Settings ▸ This PC**) or `init --theme-color`, with automatic WCAG contrast derivation and live reload to the Web UI.
- **Local by default**: no listener starts until you ask, and it binds `127.0.0.1`. LAN and Tailscale access are explicit opt-ins.

CPU, memory and GPU budgets are advisory: they decide when jobs start, not what a job may use, and all jobs share the service OS account.

-----

## 2. Quick start

1. Install the latest Job Server ZIP with the [Plugin Installer](./Plugin-Plugin-Installer).
2. Open `Extensions ▸ Job Server...`. If Python libraries are missing, it names them.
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

*This page documents **Job Server v1.13.3**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
