# Session 14 Lab — End-to-End Run from a Clean Clone, Runbook and Demo

Over the last thirteen sessions you built the Churn project piece by piece. Today's question: **is this project really yours, or does it only work on your laptop and from your memory?** Can a new teammate who has only the repository address bring the service up? We answer with a simple experiment: we clone the repository into a completely fresh folder (no `.venv`, no `.env`, no data cache) and run everything from the beginning. Anything that is missing shows up at that moment.

Then we use a scored checklist to measure how "production ready" the project is, complete the Runbook and the README, tag version `v1.0.0` and give a five-minute Demo.

Approximate time: 75 minutes.

## Before you start

1. Your Session 13 project must be healthy: `~/work/churn-mlops` on `main` with the tag `v0.11.0` (CI, the `monitoring/` folder, the drift report). **Do not touch** this folder; today you work in a fresh clone.
2. These must be running: the lab services (SeaweedFS, MLflow, Gitea), the local registry (`localhost:5001`), the cluster from Sessions 11 and 12 with Traefik and the release named `churn-api`, and (if it exists) the monitoring from Session 13. You must not have run `docker compose down -v`.
3. **Docker memory of at least 6 GB.** We measured the whole chain (MLflow, SeaweedFS, registry, cluster, monitoring and one API) together: about 3.6 GB.
4. Internet or a PyPI mirror: a fresh clone runs `uv sync` from scratch and downloads the libraries the first time (about 70 seconds in our test).
5. The Prometheus and Grafana images (and the others) should already be on your laptop. Without them the first run downloads about 1.75 GB (about 3 minutes in our test).
6. Readiness check:

```bash
~/mlops-lab/s14/preflight.sh
```

If it reports an error, its message tells you the fix. Then update the course repo:

```bash
git -C ~/mlops-lab pull
```

> Windows users run all commands inside WSL Ubuntu, not PowerShell.

## Concepts at a glance

| Concept | One sentence |
| --- | --- |
| **clean clone** | A folder that has only the Git content. Anything that did not come from Git (keys, data, venv) must arrive from the right place, or the project is not reproducible |
| **readiness checklist** | 34 items, 100 points; each item is measured with one command (file `PRODUCTION-READINESS.md`) |
| **Runbook** | An operations document: how to start, stop, restart and roll back the service and where to look at the logs. For someone who woke up at 3 AM and does not know the project |
| **Demo** | Five minutes that show the project works, breaks and recovers. Every claim has evidence on the screen |
| **version `v1.0.0`** | The mark of "this version is delivered"; a tag on `main` |

Today's path:

```text
Gitea  ->  git clone (~/work/churn-clean)  ->  .env + dvc pull + dvc repro --force
   ->  lint, test, image 1.0.0, scan, container  ->  registry  ->  helm upgrade (kind) -> Traefik
   ->  Prometheus/Grafana + drift  ->  readiness_check.sh  ->  RUNBOOK, DEMO, tag v1.0.0  ->  Demo
```

## End result

- The folder `~/work/churn-clean`, cloned from scratch, that ran the whole chain
- The image `churn-api:1.0.0` in the registry and on the cluster
- A readiness score of 80 or more from `scripts/readiness_check.sh`
- `README.md`, `RUNBOOK.md` and `DEMO.md` complete (no placeholders left)
- The tag `v1.0.0` on `main`, and a five-minute Demo

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `scripts/readiness_check.sh` | `scripts/` folder | Automatic scoring of the 34 items |
| `RUNBOOK.md` | Project root (replaces the small Session 10 file) | A ready Runbook for the Churn service; you only fill in the placeholders |
| `DEMO.md` | Project root | The text of the five-minute Demo with timing |
| `README.project.md` | Project root, named `README.md` | The first page of the repository (it was empty until now) |
| `Makefile` | Project root (replaces the Session 13 Makefile) | New targets `demo-check` and `readiness` |
| `PRODUCTION-READINESS.md` | Read only | The list of items, points, session and the check command |
| `STORYTELLING.md` | Read only | Demo guide, résumé sentences, defense questions |
| `preflight.sh` | Run from this folder | Readiness check before class |

Explanation of the files: [CODE.md](CODE.md).

---

## Step 1 — Clean clone, data and pipeline (18 min)

We read the repository address from the old project (read only) and clone into a fresh folder:

```bash
git clone "$(git -C ~/work/churn-mlops remote get-url origin)" ~/work/churn-clean
```

```bash
cd ~/work/churn-clean && git describe --tags
```

Expected: `v0.11.0` (or something like `v0.11.0-2-g1a2b3c4` if you merged the homework).

Now see what is **not** there:

```bash
ls -a
```

Expected: the Git files are there (`Makefile`, `chart`, `monitoring`, `.env.example`, ...) but no `.env`, no `.venv`, no `models/`, and in `data/raw/` only `churn.csv.dvc` (the pointer).

### The keys: the `.env` file

The keys do not come in Git (Session 3). Copy the example and take the lab keys from `~/mlops-lab/compose/.env`:

```bash
cp .env.example .env
```

```bash
KEY=$(sed -n 's/^S3_ACCESS_KEY=//p' ~/mlops-lab/compose/.env); SECRET=$(sed -n 's/^S3_SECRET_KEY=//p' ~/mlops-lab/compose/.env)
```

```bash
grep -v -e '^AWS_ACCESS_KEY_ID=' -e '^AWS_SECRET_ACCESS_KEY=' .env > .env.tmp && mv .env.tmp .env
```

```bash
printf 'AWS_ACCESS_KEY_ID=%s\nAWS_SECRET_ACCESS_KEY=%s\n' "$KEY" "$SECRET" >> .env
```

```bash
cat >> .env <<'EOF'
MLFLOW_TRACKING_URI=http://localhost:5050
MLFLOW_DISABLE_AGENT_HINT=1
MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false
EOF
```

```bash
set -a; source .env; set +a
```

> Do not print the secret on the screen with `cat .env` (a screen-sharing session or a video recording may be going on).

### Libraries and the DVC keys

```bash
uv sync
```

Expected: a few dozen lines `+ name==version` and at the end `Installed ... packages`. (`.venv` is built from zero; about 70 seconds the first time.)

The file `.dvc/config` is in Git (the remote address), but the keys are not. The two Session 4 commands:

```bash
uv run dvc remote modify --local storage access_key_id "$AWS_ACCESS_KEY_ID"
```

```bash
uv run dvc remote modify --local storage secret_access_key "$AWS_SECRET_ACCESS_KEY"
```

### Data, model and pipeline

```bash
uv run dvc pull
```

Expected: `5 files fetched and 4 files added` (the numbers may differ a little; that is fine). This command brings both the data and `models/model.joblib` from S3.

```bash
uv run dvc repro
```

Expected: `Data and pipelines are up to date.` and **no new run is created in MLflow**. This is DVC's correct behavior: everything is the same as recorded in `dvc.lock`. But we want to prove that this code builds the same numbers on a fresh machine, so we force the run:

```bash
uv run dvc repro --force
```

Expected (about one minute): the three stages run and at the end you see something like `{'roc_auc': 0.7493, 'f1': 0.701}` and the line `mlflow: run ... logged to experiment 'churn'`.

```bash
uv run dvc metrics show
```

Expected: `metrics.json  0.701  0.7493` (your numbers are the ones in `~/work/churn-mlops/metrics.json`). **If the two numbers are equal, reproducibility is proven.**

```bash
make runs
```

Expected: a table of runs and a new run at the end. (Do not run `make register` and `make promote`: your current `@champion` is healthy. On a completely new machine with an empty MLflow these two commands are needed; the instructor shows this.)

> **Time:** you should be here by minute 18.

---

## Step 2 — Quality, image, scan and running the container (12 min)

```bash
make lint
```

Expected: `All checks passed!` and `... files already formatted`.

```bash
make test
```

Expected: `26 passed` (or more if you added tests; about 30 seconds).

The image is built with the **new tag `1.0.0`** so it does not get mixed up with the old `0.7.0`:

```bash
make image TAG=1.0.0
```

Expected: a few minutes at most; at the end `naming to docker.io/library/churn-api:1.0.0`.

```bash
make scan TAG=1.0.0
```

Expected: tables whose `Vulnerabilities` column is `0`, and no `Error`. If it turns red, read the table and upgrade the library that has a `Fixed Version` (see the troubleshooting table).

Run the container next to MLflow. (We do **not** run `make run-image` here: it has a fixed name and port and would clash with your old container.)

```bash
docker run -d --name churn-clean-api --network mlops-lab -p 127.0.0.1:8011:8000 -e MLFLOW_TRACKING_URI=http://mlflow:5000 churn-api:1.0.0
```

```bash
curl -s http://localhost:8011/ready
```

Expected (after about 10 seconds; if you see `connection reset`, wait a few seconds): `{"status":"ready","model_version":"2"}`. The version number is that of your `@champion`.

```bash
curl -s -X POST http://localhost:8011/predict -H 'Content-Type: application/json' -d @examples/customer.json
```

Expected: `{"churn_probability": ... ,"churn": ... ,"threshold":0.5,"model_version":"2"}`.

Remove the test container (only this one, by its full name) and push the image to the registry:

```bash
docker rm -f churn-clean-api
```

```bash
make push TAG=1.0.0
```

Expected: `1.0.0: digest: sha256:... size: ...`.

> **Time:** you should be here by minute 30.

---

## Step 3 — Kubernetes, Helm and Traefik (15 min)

The cluster and Traefik are from Sessions 11 and 12. If they are stopped: `docker start kind-registry mlops-control-plane`.

```bash
kubectl --context kind-mlops get nodes
```

Expected: one node with the status `Ready`.

Upgrade the previous release with the new image. This also creates a **new Helm revision**:

```bash
make helm-deploy STAGE=dev HELM_ARGS="--set image.tag=1.0.0"
```

Expected: `STATUS: deployed` and `REVISION: <number>`.

```bash
curl -s http://churn.localhost:8080/ready
```

```bash
make helm-status
```

Expected: in the `helm list` table the `UPDATED` column is recent, and the pod is `1/1 Running` (or however many replicas you have).

```bash
kubectl --context kind-mlops -n churn get deployment churn-api -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

Expected: `localhost:5001/churn-api:1.0.0`. This means the live service is from the image built in the clean clone.

### Failure and rollback (the core of the Demo)

Deliberately give a model that does not exist. With `--timeout 30s` we do not wait long:

```bash
make helm-deploy STAGE=dev HELM_ARGS="--set image.tag=1.0.0 --set config.modelUri=models:/churn/99 --timeout 30s"
```

Expected (after 30 seconds): `Error: UPGRADE FAILED: ... context deadline exceeded` and `make: *** [helm-deploy] Error 1`. This error is **expected**.

```bash
kubectl --context kind-mlops -n churn get pods
```

Expected: a new pod `0/1 Running` (the readiness probe fails) **and** the previous pod `1/1 Running`.

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://churn.localhost:8080/ready
```

Expected: `200`. The user did not see the failure. Now find the healthy revision:

```bash
make helm-status
```

In the `helm history` table, find the revision that was `deployed` before the error (not the revision with the status `failed`). Roll back:

```bash
make helm-rollback REV=<good-revision-number>
```

Expected: `Rollback was a success! Happy Helming!` and in `make helm-status` a new revision with the description `Rollback to ...`.

```bash
curl -s http://churn.localhost:8080/ready
```

> **Time:** you should be here by minute 45.

---

## Step 4 — Monitoring, drift and the readiness score (13 min)

```bash
make mon-status
```

If you see the two lines `churn-api up` and `prometheus up`, the Session 13 monitoring is running. If not:

```bash
API_TAG=1.0.0 make mon-up
```

Create traffic and open Grafana (`http://localhost:3001`, user `admin`, password `mlops-lab`, dashboard "Churn API: RED metrics"):

```bash
make load RPS=10 DURATION=30 BAD=0.1
```

Expected: `status codes: {200: ..., 422: ...}` and the Rate goes up on the dashboard.

The drift report (the first time takes a few dozen seconds, because Evidently is installed):

```bash
make drift
```

Expected: a table of columns, `3 of 7 columns drifted` and the file `reports/drift-v1-v2.html`.

### The readiness score

Copy the session files:

```bash
S=~/mlops-lab/s14
```

```bash
cp $S/scripts/readiness_check.sh scripts/ && cp $S/Makefile .
```

Read the list of items in `$S/PRODUCTION-READINESS.md` once, then:

```bash
TAG=1.0.0 scripts/readiness_check.sh
```

Expected: 6 groups A to F, green `PASS` lines and red `FAIL` lines with a "how to fix it" under each one. It takes about 40 seconds (pytest and Trivy). The three CI points (`O2`) are `SKIP`ped without the Gitea password; to measure them:

```bash
export GITEA_USER=student; read -rs -p "Gitea password: " GITEA_PASSWORD; export GITEA_PASSWORD; echo
```

```bash
TAG=1.0.0 scripts/readiness_check.sh
```

(Replace `student` with your own Gitea user name. The password you type is not shown and not saved anywhere. When you finish, run `unset GITEA_PASSWORD`.)

What to expect at this point: about 80 points; the items `X1` to `X3` and `X5` are red because you do not have the documents yet. That is the next step.

> **Time:** you should be here by minute 58.

---

## Step 5 — Documents, version v1.0.0 and the Demo (17 min)

### The documents (7 min)

Work on a new branch:

```bash
git switch -c release/v1.0.0
```

```bash
cp $S/RUNBOOK.md $S/DEMO.md . && cp $S/README.project.md README.md
```

Open the three files in an editor and:

1. Replace every placeholder (a "less than" sign, the capital word FILL, a colon and a hint) with **your own** text and numbers. Take the numbers from this session's outputs (metrics, score, p95 from Grafana).
2. Delete the guide paragraph at the top of each file (the one that says "delete this paragraph").
3. In `RUNBOOK.md`, write a real incident you saw today (for example the error with the model that does not exist) in the `Known incidents` table.

While anything is left of the placeholders, this command shows the remaining lines:

```bash
grep -n 'FILL' README.md RUNBOOK.md DEMO.md
```

Expected: no output. Then check the score again:

```bash
make readiness TAG=1.0.0
```

Expected: `X1`, `X2` and `X3` green, a score of 90 or more (about 97 without the CI check; 100 with green CI).

### Commit, merge and tag (3 min)

```bash
git add README.md RUNBOOK.md DEMO.md scripts/readiness_check.sh Makefile
```

```bash
git commit -m "docs: README, RUNBOOK, DEMO and readiness check (capstone)"
```

```bash
git push -u origin release/v1.0.0
```

In Gitea create a Pull Request. Watch the `ci` run, Merge, then:

```bash
git switch main && git pull
```

```bash
git tag -a v1.0.0 -m "Capstone: churn mini production"
```

```bash
git push origin v1.0.0
```

### Demo and defense (7 minutes for each pair; the rest watch)

Work in pairs. Each person: a five-minute Demo from `DEMO.md` (the instructor keeps time), then a question from the list in `STORYTELLING.md` part 3 (from the instructor or your partner). Run `make demo-check` ten minutes before. Order: the first person gives the Demo and the second asks the question; then swap.

---

## Check that you are done

```bash
TAG=1.0.0 ~/mlops-lab/scripts/verify.sh s14
```

Expected: 7 checks, all `[PASS]`. If a line is `[FAIL]`, the text under it tells you what is missing. Send the output to the instructor.

## Definition of Done

- [ ] `~/work/churn-clean` was created from a clean clone and ran without touching the old project
- [ ] You know why, after the clone, you had neither `.env` nor `config.local`, and why this is correct
- [ ] `dvc repro --force` gave the same `roc_auc` and `f1` as the old project
- [ ] You know why `dvc repro` ran nothing after `dvc pull`
- [ ] The image `churn-api:1.0.0` was built, scanned and pushed, and the release on the cluster uses this image
- [ ] You saw the failure (a model that does not exist), the service still returned 200, and you recovered with `helm rollback`
- [ ] You ran `scripts/readiness_check.sh` and can say which items were red and why
- [ ] `README.md`, `RUNBOOK.md` and `DEMO.md` are filled in (no placeholders)
- [ ] The readiness score is 80 or more
- [ ] `TAG=1.0.0 ~/mlops-lab/scripts/verify.sh s14` gave `PASS` for all checks
- [ ] The tag `v1.0.0` is on `main` and pushed
- [ ] You gave the five-minute Demo and answered one defense question

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `git clone` error `Could not resolve host` or `Connection refused` | Gitea is stopped | `cd ~/mlops-lab/compose && docker compose up -d gitea` |
| `dvc pull`: `403` or `Unable to locate credentials` | `.dvc/config.local` is missing (it never comes with a clone) | `set -a; source .env; set +a`, then the two `dvc remote modify --local` commands from Step 1 |
| `dvc pull`: `Could not connect to the endpoint URL` | SeaweedFS is stopped or another program has port `8333` | `docker compose ps` in `~/mlops-lab/compose`; `docker compose up -d seaweedfs` |
| `dvc pull`: `Missing cache files` and `Checkout failed for following targets: models/model.joblib` | In the main project you ran `dvc repro` and committed `dvc.lock` but did not run `dvc push`; the model is only on your laptop | In `~/work/churn-mlops`: `set -a; source .env; set +a` and `uv run dvc push`; then in `~/work/churn-clean` run `uv run dvc pull` again |
| `uv sync` is slow or `error sending request` | PyPI is not reachable | Internet or the instructor's mirror (`UV_DEFAULT_INDEX`) |
| `dvc repro` says `up to date` and there is no new run in MLflow | The correct DVC behavior after `dvc pull` | `uv run dvc repro --force` |
| `dvc repro --force`: `MLflow server not reachable` | MLflow is stopped or you did not `source` `.env` | `set -a; source .env; set +a`; `curl http://localhost:5050/health` |
| `make image`: `failed to resolve source metadata for docker.io/docker/dockerfile:1` | The first line of the Dockerfile asks Docker Hub and the internet is down | Delete the line `# syntax=docker/dockerfile:1` and commit (Session 13) |
| `make scan` is red with a `CVE` ID | The old library is still in use; the `Fixed Version` column shows the fix | Read the `Library` and `Fixed Version` columns; `uv lock --upgrade-package NAME` and then commit. Do not remove the scan step |
| `make scan`: `unable to initialize the DB` or `--skip-db-update ... no such file` | The Trivy database is not in `~/.cache/trivy` | `~/mlops-lab/scripts/install-from-bundle.sh` or ask the instructor |
| `make scan` on macOS: `--skip-db-update cannot be specified on the first run` | On a Mac, Trivy keeps the database in `~/Library/Caches/trivy`, but the Makefile looks for it in `~/.cache/trivy` | Once: `ln -s ~/Library/Caches/trivy ~/.cache/trivy` and run `make scan` again |
| `docker run`: `Conflict. The container name "/churn-clean-api" is already in use` | The previous run is still there | `docker rm -f churn-clean-api` |
| `curl localhost:8011/ready` gives `503` | There is no `@champion` or MLflow was stopped | `make models`; bring MLflow up, then remove the container with `docker rm -f` and run it again |
| `helm-deploy`: `no matches for kind` or `Kubernetes cluster unreachable` | The cluster is stopped | `docker start kind-registry mlops-control-plane`; `kubectl --context kind-mlops get nodes` |
| The pod is `ImagePullBackOff` | You did not run `make push TAG=1.0.0` or the registry is stopped | `curl localhost:5001/v2/churn-api/tags/list` must show `1.0.0`; `docker start kind-registry` |
| `curl churn.localhost:8080` does not answer | Traefik or the Ingress is missing, or another program has port 8080 | `kubectl --context kind-mlops -n traefik get pods`; `make ingress-up`; on Linux/WSL (older): `curl -H 'Host: churn.localhost' localhost:8080/ready` |
| `helm-deploy` with the missing model waits a long time | You did not write `--timeout 30s` in `HELM_ARGS` (the default is 120 seconds) | `HELM_ARGS="... --timeout 30s"` |
| `helm rollback`: `release has no deployed ...` or it does not know the revision number | A wrong number | `make helm-status` and pick a revision with the status `deployed` or `superseded` from before the failure |
| `make mon-up`: `port is already allocated` | The Session 13 monitoring is still running | `make mon-status`; if both are `up`, you do not need to start it again |
| `make drift`: `No module named 'evidently'` | You ran it with plain `python` | Always use `make drift` |
| `readiness_check.sh`: the service and cluster items are red | The addresses are not the defaults or the service is stopped | `make demo-check`; set the variables `SERVICE_URL` and `KCTX` as described at the top of the script |
| `readiness_check.sh`: `S5` is red with "image or trivy missing" | You did not pass `TAG` (the default is `0.7.0`) | `TAG=1.0.0 scripts/readiness_check.sh` |
| `readiness_check.sh`: `R6` is red (`dvc status` is not clean) | You did not run `dvc pull` or `dvc repro` | `uv run dvc pull` and `uv run dvc status` |
| `readiness_check.sh`: `X4` is red | A file changed and is not committed | `git status`; commit (Step 5) |
| `verify.sh s14`: `s14_tag` is red | You created the tag on the `release/...` branch or did not Merge the PR | After the Merge: `git switch main && git pull`, then create the tag and `git push origin v1.0.0` |
| Windows: commands give strange errors | You are using PowerShell | Run all commands inside WSL Ubuntu |

**Keep:** do not delete the services after the session either. `~/work/churn-clean` is your delivered project; keep or archive the folder `~/work/churn-mlops` whenever you like. To save memory you can turn off monitoring:

```bash
make mon-down
```

## After the course

- Optional homework: a 3-minute Demo video ([HOMEWORK.md](HOMEWORK.md)).
- The second course (MLOps Production and Enterprise On-Prem): the same project with real AWS S3 storage, hardened Kubernetes, GitOps with ArgoCD, KServe, canary, HITL and policy. The session slides have the full map and the On-Prem to Cloud mapping table.
