# Session 3 Lab — Docker Basics and Object Storage (SeaweedFS S3)

In this lab you try Docker by hand (image, container, port, volume), start the SeaweedFS service with Docker Compose, create two buckets named `dvc` and `mlflow` with the AWS CLI, and upload and download the `churn.csv` file. Session 4 (DVC) and Session 6 (MLflow) work on this same storage.

Approximate time: 75 minutes.

## Before you start

1. Your Session 2 project works: the `~/work/churn-mlops` folder, four passing tests, the version tag `v0.1.0` and the repo on Gitea.
2. Docker Desktop (or Colima) is running and has at least 8 GB of memory.
3. Update the course repo:

```bash
git -C ~/mlops-lab pull
```

4. The `.env` file is next to `docker-compose.yml` (it was created in Session 2):

```bash
ls ~/mlops-lab/compose/.env
```

Expected: the file name itself is printed. If you see `No such file`:

```bash
cp ~/mlops-lab/compose/.env.example ~/mlops-lab/compose/.env
```

5. Check that your laptop is ready:

```bash
~/mlops-lab/scripts/preflight.sh s03
```

Expected: the last line is `READY for session 3`. If you see a `WARN` about a port, another program or container is using that port; its name is on the same line and you must stop it. The `[Later sessions]` section only shows tools for later sessions and does not affect the result. If you see `FAIL`, the fix is written at the end of that line.

6. The four images for today are on your laptop (`seaweedfs`, `gitea`, `nginx` and `python`):

```bash
docker images | grep -E "nginx|python|seaweedfs|gitea"
```

You should also see `nginx 1.28-alpine` and `python 3.12-slim-bookworm`. There is no internet in class; if they are missing, load them from the course pack with `docker load` (the instructor will help).

7. Ports 8333, 9333, 8888, 8081 and 8082 are free on your laptop. We do not use port 8080 today; it is reserved for the ingress in the Kubernetes sessions.

Steps 1 to 3 do not need the `churn-mlops` project; they only need Docker. Steps 4 and 5 run inside `~/work/churn-mlops`. Windows students run all commands inside WSL Ubuntu, not PowerShell, and create folders inside the WSL file system (such as `~/work`), not in `/mnt/c`.

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| image | The recipe and ingredients of a program; it is read-only and does not change |
| container | A box started from an image and running; it disappears with `rm` |
| port mapping | `-p 8081:80` connects port 8081 of your laptop to port 80 inside the container; the left side is always the laptop, the right side is the container |
| bind mount | Showing a folder of your laptop inside the container; with `:ro` it is read-only |
| volume | A separate Docker "flask" for data; it does not go away when the container is removed |
| Docker Compose | The `docker-compose.yml` file is like an order form: which image, which port, which volume |
| S3 | Object storage: each file is an "object" with a "key", inside a bucket |
| bucket | The top-level folder in S3; we create two: `dvc` and `mlflow` |
| endpoint | The address of the storage; for us `http://localhost:8333` (`--endpoint-url`) |
| checksum | The fingerprint of a file; two files with the same fingerprint are the same file |

The three SeaweedFS ports: 8333 for S3, 9333 for the Master admin page, 8888 for the Filer page.

## End result

- SeaweedFS is `healthy` and port 8333 answers
- Two buckets named `dvc` and `mlflow`
- The `churn.csv` file was uploaded and downloaded back, with the same checksum
- The data is still there after `docker compose down` and `up`
- The `.env.example` file is in Git, the `.env` file is outside Git, and one Pull Request is merged

## Files in this folder

This session has no ready-made file to copy; you build everything yourself. The only new project file is `.env.example`, which you write in Step 4.

| File | Destination in project | Purpose |
| --- | --- | --- |
| `docker-compose.yml` | `~/mlops-lab/compose/` | The SeaweedFS service (already there; do not change it) |
| `.env.example` | Root of `~/work/churn-mlops` | An example of the S3 settings with `CHANGE_ME`; it goes into Git |
| `.env` | Root of `~/work/churn-mlops` | The real settings with keys; it never goes into Git |

---

## Step 1 — The first containers (12 min)

First check that Docker is running and see the versions:

```bash
docker version -f '{{.Server.Version}}'
```

```bash
docker compose version
```

```bash
docker images
```

The Python printed from inside the container is separate from the Python on your laptop; this is an isolated environment:

```bash
docker run --rm python:3.12-slim-bookworm python -c "import sys; print(sys.version)"
```

Expected (the exact version may differ slightly):

```
3.12.15 (main, Oct  6 2026, 02:08:14) [GCC 12.2.0]
```

Start an nginx web server. `-d` means in the background, and `--name web` means the container is named `web`:

```bash
docker run -d --name web -p 8081:80 nginx:1.28-alpine
```

Expected: a long ID is printed.

```bash
docker ps
```

Expected: a `web` line with `Up ... seconds` and a `PORTS` column that has `8081->80/tcp`.

```bash
curl -sI localhost:8081 | head -1
```

Expected:

```
HTTP/1.1 200 OK
```

(If you do not have `curl`, open `http://localhost:8081` in your browser.)

Logs, and running a command inside the container:

```bash
docker logs web
```

```bash
docker exec web nginx -v
```

Expected: `nginx version: nginx/1.28.3`

Now stop the container, then remove it, and look at the list after each one:

```bash
docker stop web
```

```bash
docker ps -a
```

Expected: the `web` container with status `Exited (0)` is still in the list. `stop` means switching off, not deleting.

```bash
docker rm web
```

```bash
docker ps -a
```

Expected: the list is empty (only the header row).

> For `stop` and `rm`, always write the full container name. Docker also accepts an ID prefix, and a single letter may delete a different container.

## Step 2 — Port and volume experiments (13 min)

### a) Two containers on one port

A laptop port is like a phone number: two people cannot have the same number.

```bash
docker run -d --name web1 -p 8081:80 nginx:1.28-alpine
```

```bash
docker run -d --name web2 -p 8081:80 nginx:1.28-alpine
```

Expected: the error `Bind for 0.0.0.0:8081 failed: port is already allocated`. This error is correct and expected.

```bash
docker run -d --name web3 -p 8082:80 nginx:1.28-alpine
```

```bash
docker ps -a
```

Expected: `web1` and `web3` with `Up`, and `web2` with status `Created`. The `web2` container stayed even though it failed, and must be removed:

```bash
docker rm -f web1 web2 web3
```

### b) Bind mount

Create a simple page on your laptop:

```bash
mkdir -p ~/work/s03 && cd ~/work/s03 && mkdir site
```

```bash
echo '<h1>hello</h1>' > site/index.html
```

Mount the `site` folder read-only (`:ro`) inside nginx. The path must be absolute, which is why `$PWD` is used:

```bash
docker run -d --name demo2 -p 8081:80 \
    -v "$PWD/site:/usr/share/nginx/html:ro" nginx:1.28-alpine
```

```bash
curl -s localhost:8081
```

Expected: `<h1>hello</h1>` (the same file from your laptop). Also open `http://localhost:8081` in your browser.

Now try to write something inside the container:

```bash
docker exec demo2 sh -c 'echo x > /usr/share/nginx/html/new.txt'
```

Expected:

```
sh: can't create /usr/share/nginx/html/new.txt: Read-only file system
```

```bash
docker rm -f demo2
```

### c) Data with and without a volume

A container is like a disposable cup; whatever you pour in is gone after `rm`. First without a volume (name it exactly `demo1`):

```bash
docker run --name demo1 python:3.12-slim-bookworm \
    sh -c 'mkdir -p /data && echo run-1 > /data/note.txt'
```

```bash
docker rm demo1
```

```bash
docker run --rm python:3.12-slim-bookworm cat /data/note.txt
```

Expected:

```
cat: /data/note.txt: No such file or directory
```

The data went away with the container. Now with a volume (a separate flask):

```bash
docker volume create notes
```

```bash
docker run --rm -v notes:/data python:3.12-slim-bookworm \
    sh -c 'echo run-1 > /data/note.txt'
```

```bash
docker run --rm -v notes:/data python:3.12-slim-bookworm cat /data/note.txt
```

Expected: `run-1`. Both containers are gone, but the data stayed.

```bash
docker volume ls
```

Expected: one volume named `notes` with `DRIVER` equal to `local` (if there are also `mlops-lab_...` volumes, do not touch them).

```bash
docker volume rm notes
```

This is why the SeaweedFS and Gitea data lives on a volume, not inside the container.

## Step 3 — SeaweedFS with Compose (12 min)

Last time we started Gitea with one command; today we use the same command for the file storage. Always write the service name; `docker compose up` without a name starts all services, including MLflow, which we do not need yet and which uses memory.

```bash
cd ~/mlops-lab/compose
```

```bash
docker compose up -d seaweedfs
```

Expected: four lines, `Creating`, `Created`, `Starting`, `Started`, for `seaweedfs`.

```bash
docker compose ps
```

After about 10 to 15 seconds the `STATUS` column should become `Up ... (healthy)`. If it is not `healthy` yet, wait 30 seconds and run the command again.

```bash
docker compose logs --tail 60 seaweedfs | grep S3
```

Expected: a line with `Start Seaweed S3 API Server` and `at http port 8333`. You may also see an error line about `Failed to load IAM configuration`; it does not matter for this lab, and S3 works with our keys.

```bash
curl -s localhost:9333/cluster/status
```

Expected:

```
{"IsLeader":true,"Leader":"seaweedfs:9333.19333"}
```

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:8333
```

Expected: `403`. This number is not a problem; it means S3 is up and does not allow access without a key. A problem would be getting no answer at all.

Open `http://localhost:9333` in your browser; the Master page should show `Leader` filled in.

## Step 4 — S3 with the AWS CLI (16 min)

All commands in this step run inside your project. First, a new branch:

```bash
cd ~/work/churn-mlops && git switch -c feature/s3-storage
```

Create the `.env.example` file with an editor (`code .env.example` or `nano`). Write exactly these five lines, with `CHANGE_ME` (do not write a real key here):

```text
# Copy to .env  - never commit .env
S3_ENDPOINT_URL=http://localhost:8333
AWS_ACCESS_KEY_ID=CHANGE_ME
AWS_SECRET_ACCESS_KEY=CHANGE_ME
AWS_DEFAULT_REGION=us-east-1
```

The file name is exactly `.env.example`. The `.env.example` file is only an example and goes into Git. The real `.env` file holds the keys and is never committed (it has been in `.gitignore` since Session 1).

```bash
cp .env.example .env
```

Now open the `.env` file in your editor and replace the two `CHANGE_ME` values with `S3_ACCESS_KEY` and `S3_SECRET_KEY` from the file `~/mlops-lab/compose/.env`. These are lab keys. After saving, make sure no extra space or line was added at the end of the values.

Add the AWS CLI as a development dependency of the project (the pinned course version):

```bash
uv add --dev awscli==1.46.1
```

```bash
uv run aws --version
```

Expected: a line that starts with `aws-cli/1.46.1`. With `uv run` you may see messages like `Building churn` or `Installed 1 package`; this is normal.

Load the `.env` variables in this terminal and define a shortcut named `s3`. `--endpoint-url` is the address of our storage; if you leave it out, the AWS CLI goes to Amazon, not to our SeaweedFS:

```bash
set -a; source .env; set +a
```

```bash
s3() { uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 "$@"; }
```

> The `s3` function disappears when you close the terminal. In a new terminal, run the two commands above again.

```bash
s3 ls
```

Expected: nothing is printed (the list is empty at first).

Create two buckets. Copy the names, do not type them; a typo silently creates a new bucket in SeaweedFS:

```bash
s3 mb s3://dvc && s3 mb s3://mlflow
```

Expected:

```
make_bucket: dvc
make_bucket: mlflow
```

```bash
s3 ls
```

Expected (the times will differ):

```
2026-10-15 20:34:54 dvc
2026-10-15 20:34:55 mlflow
```

If you do not have the file `data/raw/churn.csv`, create it first (if you have it, this command is not needed):

```bash
make data
```

Expected: a line that starts with `wrote 5000 rows`.

Upload the file and list it:

```bash
s3 cp data/raw/churn.csv s3://dvc/raw/churn.csv
```

```bash
s3 ls s3://dvc/ --recursive
```

Expected (the size and time on your system may differ; in the instructor's test it was 201202 bytes):

```
2026-10-15 20:35:00     201202 raw/churn.csv
```

Download the file and prove with a checksum that it came back intact. We put the downloaded file outside the project (in `~/work`) so that it does not enter Git:

```bash
s3 cp s3://dvc/raw/churn.csv ../churn-copy.csv
```

```bash
shasum -a 256 data/raw/churn.csv ../churn-copy.csv
```

(On Linux and WSL, if `shasum` is missing, use `sha256sum`.) Expected: two lines where the hash string is exactly the same in both. The hash value depends on your data; what matters is that they are identical.

Open `http://localhost:8888/buckets/` (the Filer page) in your browser; you see the same two buckets. So we saw the same object in two ways.

## Step 5 — Persistence, cleanup and Pull Request (20 min)

The last 5 minutes of this step are the Definition of Done check.

### a) The data stays after down and up

```bash
cd ~/mlops-lab/compose
```

```bash
docker compose down
```

```bash
docker volume ls
```

Expected: the containers and the `mlops-lab` network are removed, but two volumes remain:

```
mlops-lab_gitea-data
mlops-lab_seaweedfs-data
```

> Never run `docker compose down -v`. The `-v` option also deletes the volumes, which means both the SeaweedFS data and the Gitea repos from Session 2.

```bash
docker compose up -d seaweedfs gitea
```

```bash
docker compose ps
```

Expected: both services `Up`, and `seaweedfs` `(healthy)` after a few seconds. Wait until it is `healthy`; otherwise the next command gives a connection error.

```bash
cd ~/work/churn-mlops
```

```bash
set -a; source .env; set +a
```

```bash
s3() { uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 "$@"; }
```

```bash
s3 ls s3://dvc/ --recursive
```

Expected: the same `raw/churn.csv` with the same size is back. The data stayed because the volume was never deleted.

### b) Git cleanup

```bash
git status --short
```

Expected: the `.env` file is not in the list; you see only `pyproject.toml`, `uv.lock` and `.env.example` (marked with `??`).

Optional (2 minutes) to see the guard in action: set aside a good copy of `.env.example`, put the real key into it and commit.

```bash
cp .env.example ~/work/env.example.good
```

```bash
cp .env .env.example
```

```bash
git add .env.example && git commit -m 'chore: add env example'
```

Expected: the hook blocks the commit; in the output you see `block hard-coded secrets` with `Failed`, followed by the file name and line number. (The warning `Unstaged files detected` is normal.) Now restore the file and clear the stage:

```bash
cp ~/work/env.example.good .env.example
```

```bash
git reset
```

```bash
rm ~/work/env.example.good
```

Make sure `.env.example` has `CHANGE_ME` again:

```bash
grep -c CHANGE_ME .env.example
```

Expected: `2`

### c) Commit and push

```bash
git add .env.example pyproject.toml uv.lock
```

```bash
git commit -m "chore: add S3 env example and awscli"
```

Expected: in the output, the hook named `block hard-coded secrets` shows `Passed`.

```bash
git push -u origin feature/s3-storage
```

Expected: the tests run before the push (up to 30 seconds the first time), and at the end a line like `Create a new pull request for 'feature/s3-storage'` appears with a Gitea address.

### d) Pull Request in Gitea

At `http://localhost:3000`, create a Pull Request from the `feature/s3-storage` branch to `main`. Three files should be changed, and `.env.example` should show only `CHANGE_ME` values. Write a title and a description (what and why). Review each other's work with a partner, then merge using Create merge commit with Delete Branch ticked. Then on your laptop:

```bash
git switch main && git pull
```

```bash
git branch -d feature/s3-storage
```

---

## Definition of Done

Run the command below inside `~/work/churn-mlops`. SeaweedFS must be running (`docker compose ps` in the `compose` folder).

```bash
~/mlops-lab/scripts/verify.sh s03
```

Expected (the size of `churn.csv` on your system differs):

```
[PASS] Docker engine and Compose v2 answer
[PASS] SeaweedFS S3 answers at http://localhost:8333
[PASS] .env exists and holds real lab keys (not CHANGE_ME)
[PASS] awscli pinned in pyproject.toml; pyproject.toml and uv.lock tracked
[PASS] buckets dvc and mlflow exist
[PASS] s3://dvc/raw/churn.csv exists and its size equals data/raw/churn.csv
       churn.csv in S3: 201202 bytes
[PASS] .env.example is tracked (CHANGE_ME), .env is NOT tracked and is ignored
[PASS] the lab secret is in no tracked file and in no commit
[PASS] Pull Request merged: local main == origin main (Gitea) and has .env.example
s03: 9/9 checks passed   (commit ..., branch main)
```

Send the output, together with the output of `git rev-parse --short HEAD` and your homework, to the instructor. The homework is in [HOMEWORK.md](HOMEWORK.md).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `failed to connect to the docker API ... is the daemon running` | Docker is not running | Open Docker Desktop (or run `colima start`) and run `docker ps` again |
| `Bind for 0.0.0.0:8081 failed: port is already allocated` | Port 8081 is taken by another container or program | Run `docker ps`; remove the previous container by its full name, or use port 8082 |
| `Conflict. The container name "/web" is already in use` | A container with this name already exists | `docker rm web` (the full name) |
| `Unable to find image ... locally` | The name or tag is wrong, or the image was not loaded | Compare with `docker images`; run `docker load` from the course pack |
| `curl` is not available on Windows | WSL without curl | Open `http://localhost:8081` in your browser |
| The `site` path was given as a relative path and did not work | Docker needs an absolute path | Write `"$PWD/site:..."` |
| `no configuration file provided: not found` | You are not inside the `compose` folder | `cd ~/mlops-lab/compose` |
| `port is already allocated` for 8333, 9333 or 8888 | Another program (such as MinIO or an old SeaweedFS) holds the port | `lsof -i :8333` (on Linux, `ss -ltnp`) |
| The status stays `Up` for a while but does not become `healthy` | SeaweedFS has not finished starting | Wait 30 seconds, then `docker compose logs seaweedfs` |
| Memory is low | SeaweedFS takes about 150 MB | Run `docker compose stop gitea` temporarily; set Docker memory to 8 GB |
| `Unable to locate credentials` | You did not source `.env`, or this is a new terminal | Run `set -a; source .env; set +a` and define the `s3` function again |
| `SignatureDoesNotMatch` | The secret is wrong (a typo, or an extra space or line) | Compare with `~/mlops-lab/compose/.env` |
| `InvalidAccessKeyId` | The key is wrong | The same comparison |
| `Could not connect to the endpoint URL` | SeaweedFS is not up, or the address is wrong | Run `docker compose ps`; the address must be `http` (not `https`) and port 8333 |
| `NoSuchBucket` | You have not run `mb` | `s3 mb s3://dvc` |
| `BucketAlreadyOwnedByYou` | The bucket already exists | No problem |
| `s3 ls` shows an extra bucket | You mistyped the name and `cp` succeeded (SeaweedFS gives no error) | Show the extra bucket name to the instructor and delete it together; next time copy the name |
| `uv add` gives an error | There is no internet or offline pack | Run `uv sync` and tell the instructor |
| `shasum: command not found` | Linux | Use `sha256sum` instead |
| The `.env` file shows up in `git status` | The file name is wrong, or it is not in `.gitignore` | `git check-ignore -v .env` should show the `.gitignore` line |
| The `.env` file was staged by accident | `git add .` | `git restore --staged .env` |
| The commit is rejected (`block hard-coded secrets` shows `Failed`) | A real key is in `.env.example` | Put the values back to `CHANGE_ME` and `git add` again |
| The push is rejected (`non-fast-forward` or a failing test) | Read the message; it is usually `pytest` | Run `uv run pytest -q` and fix the error |
| `Authentication failed` during push | The Gitea username | The username is `student`, not the email |
| `verify.sh s03` says the `local main == origin main` check failed | The PR is not merged yet, or you did not run `git pull` | Merge the PR, then run `git switch main && git pull` |
| Everything is gone after `down -v` | The `-v` option deleted the volumes | Your `~/work/churn-mlops` folder is fine; tell the instructor, recreate the Gitea repo, and repeat Step 4 to fill SeaweedFS again |

Keep SeaweedFS and the buckets for the next session (do not run `docker compose down -v`). Session 4 works with DVC on this same `dvc` bucket.
