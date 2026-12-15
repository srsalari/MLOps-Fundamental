# Session 9 Lab — A Secure Docker Image for the API

In Session 8 you ran the FastAPI service on your own laptop. In this lab you put the same service inside a **Docker image**, so it runs exactly the same on any machine (and, in Session 11, on Kubernetes). You build the image **small** (multi-stage), run it as a **non-root** user, and use a `.dockerignore` to keep secret files (like `.env`) out of it. You start it next to MLflow on a Docker network, scan it for vulnerabilities with **Trivy** (offline), fix at least two of them, and finally push `churn-api:0.7.0` to the local registry (`localhost:5001`).

Approximate time: 75 minutes.

## Before you start

1. Your Session 8 project must be in good shape: `main` has the tag `v0.6.0`, the `churn` model has the alias `@champion` in the Registry, and you have not deleted the services from earlier sessions (SeaweedFS and MLflow). In other words, you did not run `docker compose down -v`.
2. Run the readiness check:

```bash
~/mlops-lab/s09/preflight.sh
```

If it reports an error, the message tells you how to fix it. Then update the course repo and keep the path of this folder in a variable:

```bash
git -C ~/mlops-lab pull
```

```bash
K=~/mlops-lab/s09
```

In this session you do all the work in one terminal, because the container runs in the background (`-d`). If you close the terminal, run the `K=...` line again. Windows users run every command inside Ubuntu (WSL2), not PowerShell; Docker is installed inside that same Ubuntu (Session 2) and must be running. macOS users: Docker Desktop (or Colima) must be running.

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| image | A read-only "package" with the program and everything it needs to run (Python, libraries, code) |
| container | A running instance of an image; you can create many containers from one image |
| Dockerfile | The recipe for building an image, line by line (each instruction creates a layer) |
| layer | The result of one Dockerfile instruction; if nothing changed, Docker takes the layer from its cache and does not rebuild it |
| multi-stage build | Several `FROM` lines in one Dockerfile: the first stage needs tools and builds things, the last stage only takes the result; the build tools do not end up in the final image |
| base image | The image we start from; here it is `python:3.12-slim-bookworm` (a small Debian 12) |
| `.dockerignore` | A list of things that are never given to Docker (like `.env`, `.git`, data); this makes the image smaller and safer |
| non-root user | Inside the container, the program runs as a normal user (`app`, ID 10001), not as root; if someone breaks into the program, they can do less damage |
| HEALTHCHECK | A command that Docker runs every few seconds to find out whether the container is healthy (`healthy`) or not |
| Docker network | Containers on the same network can see each other by name (`http://mlflow:5000`) |
| registry | A store for images; we run a local registry on `localhost:5001` |
| CVE | The ID of a known security vulnerability (for example `CVE-2023-45853`) |
| Trivy | A scanner that compares the packages inside an image with a database of CVEs |
| severity | How serious a vulnerability is: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| fixable | A fixed version of the package exists; only these can be solved by upgrading |

Important: the model is **not inside the image**. When the container starts, it downloads the `@champion` model from MLflow (like in Session 8). So the image only has code and libraries, and you do not need to rebuild the image when the model changes.

## End result

- An image named `churn-api:0.7.0` (multi-stage, about 1.29GB, user `app`, with a HEALTHCHECK)
- A container on `http://localhost:8001` next to MLflow, healthy on `/ready`
- A Trivy scan that is green for fixable vulnerabilities (HIGH and CRITICAL)
- The image in the local registry as `localhost:5001/churn-api:0.7.0`
- The code in Git with the version tag `v0.7.0`

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `Dockerfile` | project root | Builds the image in two stages (build and runtime) |
| `dockerignore` | `.dockerignore` in the project root | Lists what must not go into the image (the destination file name starts with a dot) |
| `Makefile` | project root (replaces the Session 8 Makefile) | The new targets `image`, `scan`, `run-image` and `push` |
| `Dockerfile.naive` | for comparison only | The "naive" version; you do not need it to build anything |
| `preflight.sh` | run from this folder | Readiness check before class |

Line-by-line explanation of this session's files: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — Starting state and tools (10 min)

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
git describe --tags
```

Expected: `v0.6.0` (if you merged the Session 8 homework you see something like `v0.6.0-2-g1a2b3c4`; that is fine)

```bash
git switch -c feature/container-image
```

Start the services from earlier sessions (our container must be able to reach MLflow on the `mlops-lab` network):

```bash
cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow
```

```bash
curl -s http://localhost:5050/health
```

Expected: `OK`

```bash
cd ~/work/churn-mlops
```

Now check the scanner:

```bash
trivy --version
```

Expected: a line that starts with `Version: 0.74.0`. (If the command is not found, `trivy` is not installed: run `~/mlops-lab/scripts/install-from-bundle.sh` from the course bundle.)

To work offline, Trivy needs a **vulnerability database** on disk (about 1.5GB). This database comes with the course bundle, and Trivy reads it from the folder that the variable `TRIVY_CACHE_DIR` points to. The `Makefile` of this session sets `TRIVY_CACHE_DIR` to `~/.cache/trivy` by itself, which is where `install-from-bundle.sh` puts the database. Without this variable, Trivy on macOS looks for the database in `~/Library/Caches/trivy` and does not find it. If you put the database somewhere else, pass the variable when you run `make scan`: `make scan TRIVY_CACHE_DIR=/your/path`.

Check that the database is there:

```bash
ls ~/.cache/trivy/db
```

Expected: two files, `metadata.json` and `trivy.db`

One important difference from "online" scans: every Trivy command in this session has the option `--skip-db-update`. It means "do not update the database from the internet; use the one on disk". This is fast, and it also works in class without internet.

## Step 2 — Dockerfile and `.dockerignore` (15 min)

Copy the ready-made files:

```bash
cp $K/Dockerfile .
```

```bash
cp $K/dockerignore .dockerignore
```

```bash
cp $K/Makefile .
```

> If you added other targets to your own `Makefile`, add only the four new targets (`image`, `scan`, `run-image`, `push`) and the variables above them (`IMAGE`, `TAG`, `REGISTRY`, `NETWORK`, `MLFLOW_IN_DOCKER`, `TRIVY_CACHE_DIR`).

Open the `Dockerfile` in your editor. Its structure is this (line-by-line explanation in [CODE.md](CODE.md)):

| Part | Purpose |
| --- | --- |
| `FROM ... AS build` | Stage 1: Python + the `uv` tool; installs the project libraries into `/app/.venv` |
| `COPY pyproject.toml uv.lock README.md`, then `uv sync` | First we copy only the dependency files, so the libraries layer is cached |
| `COPY src` and `uv sync --no-editable` | Then we install our own code |
| `FROM ... AS runtime` | Stage 2: a fresh Python; only the `.venv` folder is copied from stage 1 (`uv` and the build tools do not come along) |
| `useradd --uid 10001 app` and `USER app` | The program runs as a non-root user |
| `ENV ...` | Settings that MLflow and Python need (including `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false`, which you know from Session 8) |
| `HEALTHCHECK` | Calls the `/health` address every 10 seconds |
| `CMD` | Runs uvicorn on `0.0.0.0:8000` (inside a container it must listen on all addresses) |

One note: the `README.md` file is copied too, because your project's `pyproject.toml` has `readme = "README.md"`, and installing the project fails without it.

Also open the `.dockerignore` file. Each line is something that **never** goes into the build: `.git`, `.venv`, `.env`, data (`data/`), models (`models/`), `mlruns/` and caches. The most important lines are `.env` and `.env.*`, because the lab keys are in `.env`.

Now build the image:

```bash
make image
```

Expected (about 50 seconds the first time; numbers and times differ on your machine): somewhere in the output you see lines like these:

```
Prepared 89 packages in 8.23s
Installed 89 packages in 479ms
warning: build_system.requires = ["uv-build>=0.11.11,<0.12.0"] does not contain the current uv version 0.12.15
   Built churn @ file:///app
Bytecode compiled 8293 files in 86ms
```

The `warning: build_system.requires ...` line is harmless. This step downloads packages from the internet (PyPI) or from the course mirror, so it needs a network. If you run `make image` a second time and nothing has changed, all layers come from the cache and it takes only a few seconds.

Check the size of the image:

```bash
docker images churn-api:0.7.0
```

The size column should show about `1.29GB` (older Docker versions call the column `SIZE`; newer versions show `DISK USAGE` and `CONTENT SIZE`). Most of it is the `.venv` (about 840MB, because MLflow, scikit-learn, pandas, matplotlib and pyarrow are heavy).

Check which user the program runs as:

```bash
docker run --rm --entrypoint id churn-api:0.7.0
```

Expected:

```
uid=10001(app) gid=10001(app) groups=10001(app)
```

What is inside `/app`?

```bash
docker run --rm --entrypoint ls churn-api:0.7.0 -a /app
```

Expected:

```
.
..
.venv
```

Only `.venv`: no source code, no `.env`, no `.git`. And the build tool `uv` is not in the final image:

```bash
docker run --rm --entrypoint sh churn-api:0.7.0 -c 'which uv || echo "uv not found"'
```

Expected: `uv not found`

> **Optional (for the curious): compare with the naive Dockerfile.** The file `$K/Dockerfile.naive` is the "first attempt": it does `COPY . .` for everything, runs as root and keeps `uv`. The instructor built it: it was 2.16GB (against 1.29GB), its user was `uid=0(root)`, and the `.env` file was inside the image. The interesting part: Trivy found **no secrets** in that image, even though the lab keys were in `.env`. So a scanner does not protect you from leaking a key; the real protection is the `.dockerignore`. If you want to see it yourself: `docker build -f $K/Dockerfile.naive -t churn-api:naive .` (about one minute and 2GB of disk). You do not need this image for the rest of the lab.

## Step 3 — Run the container next to MLflow (15 min)

```bash
make run-image
```

This target is the same as `docker run -d --name churn-api --network mlops-lab -p 127.0.0.1:8001:8000 -e MLFLOW_TRACKING_URI=http://mlflow:5000 churn-api:0.7.0`. What the options mean:

| Option | Meaning |
| --- | --- |
| `-d` | Run in the background |
| `--name churn-api` | The container name |
| `--network mlops-lab` | Join the same network where MLflow and SeaweedFS are |
| `-p 127.0.0.1:8001:8000` | Port 8000 inside the container becomes port 8001 on your laptop (reachable only from the machine itself) |
| `-e MLFLOW_TRACKING_URI=http://mlflow:5000` | The MLflow address as the container sees it |

Why `http://mlflow:5000` and not `http://localhost:5050`? Inside a container, `localhost` means the container itself, not your laptop. On the `mlops-lab` network, MLflow is known by the name `mlflow` and the internal port 5000; port 5050 is open only on your laptop.

Wait a few seconds (run the next command a few times) until the status is `healthy`:

```bash
docker ps --filter name=churn-api
```

Expected: the `STATUS` column first shows `Up 3 seconds (health: starting)`, and after about 7 to 10 seconds `Up 9 seconds (healthy)`. (Times differ.)

Look at the container log:

```bash
docker logs churn-api
```

Expected (`ts`, `run_id` and `seconds` differ on your machine):

```
INFO:     Started server process [1]
INFO:     Waiting for application startup.
{"ts": "2026-10-23 13:46:04,849", "level": "INFO", "event": "model_loaded", "uri": "models:/churn@champion", "name": "churn", "version": "2", "run_id": "631363babaf845a69a53d08e0de7713b", "seconds": 0.78}
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
{"ts": "2026-10-23 13:46:07,515", "level": "INFO", "event": "request", "method": "GET", "path": "/health", "status": 200, "ms": 1.0}
```

The `model_loaded` line means the model was loaded from MLflow. The last line (`GET /health`) comes from the `HEALTHCHECK`: Docker calls `/health` every 10 seconds, and each call leaves one line in the log. This is normal. The `version` number on your machine is the version of your own `@champion`.

Now call it from outside the container (port 8001):

```bash
curl -s localhost:8001/ready
```

Expected (the version number differs on your machine): `{"status":"ready","model_version":"2"}`

```bash
curl -s -X POST localhost:8001/predict -H 'Content-Type: application/json' -d @examples/customer.json
```

Expected:

```
{"churn_probability":0.9032,"churn":true,"threshold":0.5,"model_version":"2"}
```

This is the same number you got in Session 8 with `make serve` (0.9032). So the container behaves the same.

In the browser, also open `http://localhost:8001/docs`; it is the same Swagger page as in Session 8.

**What if you gave the wrong network?** If you run the container without `--network mlops-lab`, or with the address `localhost:5050`, the log shows a `model_load_failed` line with the message `MLflow server not reachable at ...`. The container stays `healthy` (because `/health` only checks that the program is alive), but `/ready` answers `503`. This is the same liveness versus readiness difference from Session 8.

Now remove the container (you do not need it for the next steps). **Always write the full name**:

```bash
docker rm -f churn-api
```

Expected: `churn-api`

If you want to run it again later, just run `make run-image`.

## Step 4 — Scan with Trivy and fix (20 min)

> This step needs the internet or the course PyPI mirror, for `uv lock` and for rebuilding the image.

First run the scan:

```bash
make scan
```

This target runs `trivy image` with the options `--skip-db-update --offline-scan --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1`. They mean:

| Option | Meaning |
| --- | --- |
| `--skip-db-update --offline-scan` | No internet; use the database on disk |
| `--severity HIGH,CRITICAL` | Only the serious findings |
| `--ignore-unfixed` | Do not count findings that have no fixed version yet (there is nothing we can do about them) |
| `--exit-code 1` | If any finding is left, end with an error (for CI and the quality "gate") |

Expected: the scan **fails**. The output is a long table (because Trivy shows every Python metadata file as one row; most rows have zero findings). Look at the `Total:` lines. The `Python (python-pkg)` section shows about 28 findings (5 CRITICAL and 23 HIGH), and the very end of the output is:

```
make: *** [scan] Error 1
```

`Error 1` means "a fixable vulnerability was found". It is not a problem with the tool; it is exactly what we wanted to see.

A note about the output: most of the Python findings come from two libraries: **`certifi`** and **`pillow`**. (MLflow brings in `pillow` through matplotlib.) If we had scanned the naive image, there would be a third finding: `uv` itself inside the image. In our image there is no `uv` at all, because **multi-stage** left it behind in the build stage. That was our first "fix", made before the scan.

To see the details, show only the CRITICAL findings with the full table (columns for installed version, fixed version and title):

```bash
trivy image --skip-db-update --offline-scan --skip-version-check -q --scanners vuln --severity CRITICAL --table-mode detailed churn-api:0.7.0
```

Expected: two sections. The section `churn-api:0.7.0 (debian 12.15)` with `Total: 2 (CRITICAL: 2)`, and the section `Python (python-pkg)` which shows `certifi` and `pillow` with a "Fixed Version" column. If the fixed-version column has a number, it can be fixed.

### 4-1. The fix: upgrade two libraries

```bash
uv lock --upgrade-package certifi --upgrade-package pillow
```

Expected (your versions may be newer, because `certifi` releases a new version almost every week):

```
Resolved 173 packages in 793ms
Updated certifi v2026.7.22 -> v2026.10.23
Updated pillow v12.3.0 -> v13.0.0
```

This command moves only these two packages to a newer version in `uv.lock` and leaves the rest alone. Look at the change:

```bash
git diff --stat
```

Expected: `uv.lock` changed (about 145 lines). `Makefile` is in the list too, because you copied it in Step 2 and have not committed it yet; that is normal.

Before you rebuild, make sure nothing broke:

```bash
uv run pytest -q
```

Expected: `21 passed` (25 to 70 seconds, depending on your laptop; a few warnings are normal)

Rebuild the image (the libraries layer is rebuilt because `uv.lock` changed, about 40 seconds):

```bash
make image
```

And scan again:

```bash
make scan
```

Expected: this time it **finishes without `Error 1`**. The Python section has zero findings.

Look at the CRITICAL details again:

```bash
trivy image --skip-db-update --offline-scan --skip-version-check -q --scanners vuln --severity CRITICAL --table-mode detailed churn-api:0.7.0
```

Expected (only Debian is left; we shortened the middle columns of the table):

```
churn-api:0.7.0 (debian 12.15)
==============================
Total: 2 (CRITICAL: 2)
│ libsqlite3-0 │ CVE-2025-7458  │ CRITICAL │ affected     │ 3.40.1-2+deb12u2  │ │ sqlite: SQLite integer overflow │
│ zlib1g       │ CVE-2023-45853 │          │ will_not_fix │ 1:1.2.13.dfsg-1   │ │ zlib: integer overflow and resultant heap-based buffer overflow in zipOpenNewFileInZip4_6 │
```

### 4-2. Why do 63 Debian findings remain?

If you remove `--ignore-unfixed`, there are still 63 Debian findings (61 HIGH and 2 CRITICAL). The `Status` column tells you why:

| Status | Meaning |
| --- | --- |
| `affected` | The vulnerability is known and Debian has not released a fix yet |
| `will_not_fix` | Debian decided not to release a fix for this version (usually low risk, or the fix is too costly) |

So we cannot fix them with a change on our side. The real options are: a newer base image (when Debian releases a fix), a different base (for example `distroless`), or **accepting the risk and documenting it** (you do this in the homework). This is why we put `--ignore-unfixed` in the gate: a gate that is always red gets ignored by everyone.

## Step 5 — Registry, push and finish (15 min)

Start a local registry. The name and options are deliberately the same as in the script `scripts/kind-up.sh`, so that in Session 11 (Kubernetes with kind) we can use this same registry again:

```bash
docker run -d --restart=always -p 127.0.0.1:5001:5000 --network bridge --name kind-registry registry:3.1.0
```

(If it says the name `kind-registry` is already in use, you created it before; run `docker start kind-registry` instead.)

```bash
curl -s localhost:5001/v2/_catalog
```

Expected: `{"repositories":[]}`

Now push:

```bash
make push
```

Expected (layer IDs and the digest differ on your machine):

```
c3b6dd5ab597: Pushed
41b2195c3553: Pushed
b3f6342d167d: Pushed
0.7.0: digest: sha256:d70bf27e603914ff237e037c6a9f7156c6966458263ac140ace4da465cbb32bb size: 856
```

This target does two things: `docker tag` (gives the same image the new name `localhost:5001/churn-api:0.7.0`) and `docker push`. Because the registry is on `localhost`, Docker accepts it without extra configuration (`insecure-registries`). The push takes about 2 seconds on Docker Desktop.

```bash
curl -s localhost:5001/v2/_catalog
```

Expected: `{"repositories":["churn-api"]}`

```bash
curl -s localhost:5001/v2/churn-api/tags/list
```

Expected: `{"name":"churn-api","tags":["0.7.0"]}`

Now commit your changes:

```bash
git status --short
```

Expected: only `.dockerignore`, `Dockerfile`, `Makefile` and `uv.lock` (new files with `??`, changed files with `M`)

```bash
git add .dockerignore Dockerfile Makefile uv.lock && git commit -m "feat: container image for the API (multi-stage, non-root)"
```

```bash
git status --short
```

Expected: empty.

```bash
git push -u origin feature/container-image
```

In Gitea (`http://localhost:3000`), create a Pull Request for the branch `feature/container-image` and write this in the description:

```
Container image for the inference API.
Multi-stage build (uv only in the build stage), slim base, non-root user (uid 10001),
.dockerignore keeps .env/.git/data out, HEALTHCHECK on /health.
Trivy (offline DB): fixed certifi and pillow with uv lock; remaining Debian findings have no fix.
Makefile: image, scan, run-image, push.
```

Review and merge it, then:

```bash
git switch main && git pull
```

```bash
git tag -a v0.7.0 -m "Session 9: container image"
```

```bash
git push origin v0.7.0
```

---

## Final check

The checks also need the container. You removed the Step 3 container, so start it again with the final image (MLflow and the local registry must be running too):

```bash
make run-image
```

Wait about 10 seconds until `docker ps --filter name=churn-api` shows `(healthy)`. Then, in the same terminal:

```bash
~/mlops-lab/scripts/verify.sh s09
```

Expected: every line is `[PASS]`. If a line says `[FAIL]`, its text tells you what is missing; see the troubleshooting table. The run takes a little while (it also runs the Trivy scan). Send the output to the instructor together with your homework.

## Definition of Done

- [ ] The branch `feature/container-image` was created and merged into `main` with a Pull Request
- [ ] The multi-stage `Dockerfile` and the `.dockerignore` are committed in the project root
- [ ] `docker run --rm --entrypoint id churn-api:0.7.0` shows user `app` with ID 10001 (not root)
- [ ] The container became `healthy` on the `mlops-lab` network with `make run-image`, and `curl localhost:8001/ready` answered `ready`
- [ ] `/predict` from inside the container gave the same prediction as Session 8 for `examples/customer.json`
- [ ] `make scan` is green (the two libraries `certifi` and `pillow` were upgraded and `uv.lock` was committed)
- [ ] You can explain why 63 Debian findings remain and what `--ignore-unfixed` does
- [ ] `churn-api:0.7.0` is in `localhost:5001` (`tags/list`)
- [ ] The tag `v0.7.0` is on `main` and pushed
- [ ] `~/mlops-lab/scripts/verify.sh s09` reported `PASS` for all checks

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `make scan` or `trivy`: `--skip-db-update cannot be specified on the first run`, or "DB not found" | The Trivy database is not on disk, or it is in a different folder | Check `ls ~/.cache/trivy/db` (it should contain `trivy.db`). Install the database from the course bundle with `~/mlops-lab/scripts/install-from-bundle.sh`, or, if the database is somewhere else, run `make scan TRIVY_CACHE_DIR=/your/path`. With internet: `trivy image --download-db-only --db-repository ghcr.io/aquasecurity/trivy-db` |
| `Error response from daemon: ... port is already allocated` or `address already in use` for 8001 | Another program, or an old `churn-api` container, holds port 8001 | `docker ps -a --filter name=churn-api`; if it is `churn-api` itself: `docker rm -f churn-api`. If it is another program, close it |
| `docker: Error response from daemon: Conflict. The container name "/churn-api" is already in use` | The previous container is still there (even if stopped) | `docker rm -f churn-api`, then `make run-image` again |
| The container is `unhealthy`, or `/ready` answers `503`; `docker logs churn-api` shows `model_load_failed` | MLflow is stopped, or the container is not on the `mlops-lab` network, or the address `localhost:5050` was used | `curl -s http://localhost:5050/health` must print `OK`; then `docker rm -f churn-api` and `make run-image` (the correct network and address are in the Makefile). If the `mlops-lab` network does not exist: `cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow` |
| `/ready` is still `503` after you started MLflow | The model is loaded only when the container starts | `docker rm -f churn-api`, then `make run-image` again |
| `make scan` ends with `make: *** [scan] Error 1` | **This is not an error, it is a result**: a fixable vulnerability was found | Read the table; look at the "Fixed Version" column and upgrade the package with `uv lock --upgrade-package ...` (Step 4) |
| `docker push`: `connection refused` to `localhost:5001` | The registry is not running | `docker ps --filter name=kind-registry`; if it is missing, run `docker start kind-registry` or the `docker run` command from Step 5 |
| `docker run ... --name kind-registry`: `port is already allocated` for 5001 | Another program, or an old registry, holds port 5001 | Look at `docker ps --filter publish=5001`; if you already have `kind-registry`, just `docker start` it; otherwise close the other program |
| `no space left on device`, or the build gets slow and then suddenly stops | The Docker disk is full; this session needs about 5GB of space | Look at `docker system df`. Remove only **your own** images and cache: `docker rmi churn-api:naive` (if you built it) and `docker builder prune`. Do not use `docker system prune`, because it may also delete things that belong to other projects |
| `docker build`: cannot download packages (`failed to resolve`, `connection error`, `Failed to fetch`) | The internet or the PyPI mirror is not reachable | Check your network; in class, ask the instructor which course mirror to use. The base image `ghcr.io/astral-sh/uv:0.12.15` must also be downloaded, or loaded from the course bundle |
| `uv lock --upgrade-package ...` fails or changes nothing | You cannot reach PyPI, or there is no newer version | Check your network; if there is no newer version, run `make scan` to see whether any problem is left at all |
| `Cannot connect to the Docker daemon` | Docker is not running | macOS: start Docker Desktop (or Colima with `colima start`). Ubuntu and WSL: `sudo systemctl start docker`; run the commands inside WSL Ubuntu, not PowerShell |
| `docker build`: `COPY failed ... README.md` or `src: not found` | You are not in the project root, or `.dockerignore` removed a file that was needed | `pwd` must be `~/work/churn-mlops`; compare your `.dockerignore` with `$K/dockerignore` |
| `warning: build_system.requires = ["uv-build...` | The `uv` version differs from the project's build tool | Harmless |
| `verify.sh s09` shows `FAIL` on one of the checks | The image, registry, commit or tag is missing | Read the text of that line; finish the matching step (2 to 5) |
| The tag `v0.7.0` is on an old commit (it was created before the merge) | You created the tag before `git switch main && git pull` | `git tag -d v0.7.0 && git push origin :refs/tags/v0.7.0`, then tag again on the updated `main` and push |

For the next session, keep the local registry (`kind-registry`) and the image, and do not run `docker compose down -v`. The homework is in [HOMEWORK.md](HOMEWORK.md).
