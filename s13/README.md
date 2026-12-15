# Session 13 Lab — Smart CI, Monitoring and Drift

Up to Session 12 you built the service, packaged it and ran it on Kubernetes. But you still run everything **by hand**: you must remember to run lint and test, you build and scan the image yourself, and if the service breaks you only find out when someone tells you. In this session you automate three things.

First, **CI**: every time code reaches `main`, a machine (a runner on Gitea Actions) runs lint, test, build, scan and push in order. Second, **ML-specific CI**: every Pull Request that changes a model parameter retrains the model and writes a table of metric changes as a comment on that PR; and a scheduled workflow (retrain) builds a fresh model and marks it `@challenger`. Third, **monitoring**: Prometheus collects the API's numbers, Grafana shows them as three charts (Rate / Errors / Duration), and finally Evidently shows you how much the data-v2 dataset differs from data-v1 (**data drift**).

Approximate time: 75 minutes.

## Before you start

1. Your Session 12 project must be healthy: `main` contains the tag `v0.10.0` (the `chart/` folder, the file `k8s/ingress.yaml` and the helm targets in the Makefile).
2. The lab services must be running: SeaweedFS, MLflow and Gitea (`docker compose ps` in `~/mlops-lab/compose`). You must not have run `docker compose down -v`.
3. The local registry (`localhost:5001`) must be running and must contain `churn-api:0.7.0` (from Sessions 9 and 11). The image `churn-api:0.7.0` should also be on your laptop (`docker image ls churn-api`).
4. The cluster from Sessions 11 and 12 does **not** need to be running. This session only needs Docker. If you are short on memory, stop `kind` (`docker stop mlops-control-plane`).
5. **Docker memory of at least 6 GB.** At the peak of the class these all run together: MLflow, SeaweedFS and Gitea (already running), the runner and one container per job, and Prometheus, Grafana and the API. This session's new share is about 1 to 1.2 GB (see the measurement table in Step 3).
6. **You need internet or a PyPI mirror.** Every CI job fetches the project's libraries with `uv sync`, and `docker build` does the same. Without internet, ask the instructor (the instructor prepares a mirror or a cache).
7. The image for the jobs, `mlops/ci-job:1.0`, must be on your laptop (it is installed from the course's offline bundle with `~/mlops-lab/scripts/install-from-bundle.sh`). Without it the runner does not start any job.
8. Run the readiness check:

```bash
~/mlops-lab/s13/preflight.sh
```

If it reports an error, its message tells you the fix. Then update the course repo:

```bash
git -C ~/mlops-lab pull
```

> Windows users run all commands inside WSL Ubuntu, not PowerShell.

## Concepts at a glance

| Concept | One sentence |
| --- | --- |
| **CI** (Continuous Integration) | Every code change is tested automatically, so a failure is found right away, not next week |
| **Gitea Actions** | CI built into Gitea; YAML files in the `.gitea/workflows/` folder define what runs and when |
| **runner** | A program that takes a job from Gitea and runs it in a fresh container. Here it is `laptop-runner` with an image named `mlops/ci-job:1.0` |
| **pipeline** | The chain lint, test, build, scan and push. If one step turns red, the next steps do not run |
| **metrics-diff** | A table of "what the metric was on main and what it became on this PR". The person deciding on the Merge sees a number, not a guess |
| **scheduled retrain** | A workflow that runs on a clock (cron) or with a button, rebuilds the model and only marks it `@challenger`. Promoting to `@champion` is still a human's job |
| **RED** | Three questions for every service: **R**ate (how many requests per second), **E**rrors (what percentage fail), **D**uration (how long they take) |
| **Prometheus** | Every 5 to 15 seconds it visits the service's `/metrics` address and stores the numbers with the time (the pull method) |
| **Grafana** | Asks Prometheus and draws charts. Our dashboard is a JSON file in Git, not manual clicks |
| **alert rule** | A Prometheus question; if its answer is "yes" for some time, the alert turns on (`firing`) |
| **data drift** | Today's data differs from the data the model was trained on. Evidently measures this difference column by column |

The path of a change in this session:

```text
git push  ->  Gitea  ->  runner (container mlops/ci-job)  ->  lint -> test -> build -> scan -> push (registry 5001)
Pull Request that changes params.yaml  ->  dvc repro  ->  metrics-diff comment on the PR
API (container)  <-- /metrics --  Prometheus (9090)  -->  Grafana (3001)
data-v1  +  data-v2  ->  Evidently  ->  reports/drift-v1-v2.html
```

## End result

- The `.gitea/workflows/` folder with three workflows: `ci.yaml`, `ml-ci.yaml` and `retrain.yaml`
- A running runner and one green CI run on `main` that pushed an image named `churn-api:ci-<sha>` to the registry
- A Pull Request with an automatic metrics-diff comment, and a retrain run that marked the new model version `@challenger`
- The `monitoring/` folder with Prometheus, Grafana and the API; the dashboard "Churn API: RED metrics" that loads from a JSON file
- The report `reports/drift-v1-v2.html` from Evidently
- A sample alert (`ChurnApiDown`) that you saw turn on
- All of this in your project, with the version tag `v0.11.0`

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| File `.gitea/workflows/ci.yaml` | Same path | Base pipeline: lint, test, build, scan, push |
| File `.gitea/workflows/ml-ci.yaml` | Same path | Retrain on every PR and the metrics-diff comment |
| File `.gitea/workflows/retrain.yaml` | Same path | Scheduled (or button-triggered) retrain and registering `@challenger` |
| `monitoring/` | Same path | Compose and Prometheus config, Grafana config and the dashboard JSON file |
| `scripts/pr_comment.py` | `scripts/` folder | Write or update a comment on a PR through the Gitea API |
| `scripts/loadgen.py` | `scripts/` folder | Generate fake traffic for the dashboard |
| `scripts/drift_report.py` | `scripts/` folder | Drift report with Evidently |
| `tests/test_pr_comment.py`, `tests/test_drift_summary.py` | `tests/` folder | Tests for these two scripts (no network) |
| `Makefile` | Project root (replaces the Session 12 Makefile) | New targets `runner-up`, `mon-up`, `mon-down`, `mon-status`, `api-break`, `api-fix`, `load`, `drift` |
| `preflight.sh` | Run from this folder | Readiness check before class |

Line-by-line explanation of all the files: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — The runner and the base CI pipeline (18 min)

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
git describe --tags
```

Expected: `v0.10.0` (if you merged the Session 12 homework you see something like `v0.10.0-2-g1a2b3c4`; that is fine)

```bash
git switch -c feature/ci-monitoring
```

### Copy the session files

```bash
S=~/mlops-lab/s13
```

```bash
cp -r $S/.gitea $S/monitoring .
```

```bash
cp $S/scripts/*.py scripts/ && cp $S/tests/*.py tests/ && cp $S/Makefile .
```

Look at everything once:

```bash
ls .gitea/workflows
```

Expected: `ci.yaml  ml-ci.yaml  retrain.yaml`

Open `ci.yaml` in your editor and read it. Two important points: (1) the checkout step is written with plain `git`, not `uses: actions/checkout`, because `uses:` downloads from the internet and does not work in class. (2) The `push image` step runs only on `main` (`if: github.ref == 'refs/heads/main'`); the code of a PR does not enter the registry yet.

### First start the runner

The runner must register with Gitea once. For this, Gitea gives a **registration token**. Create the token and put it in the `.env` file of the course repo (that file is not in Git):

```bash
cd ~/mlops-lab/compose
```

> **Important:** Run the commands in this section **in one terminal, one after another**. The `TOKEN` variable exists only in the terminal where it was created; in another terminal it is empty and the runner fails with `token is empty`.

```bash
TOKEN=$(docker exec -u git gitea gitea actions generate-runner-token)
```

Check the length of the token (do not show the token itself to anyone):

```bash
echo "${#TOKEN}"
```

Expected: `40`. If you see `0`, the previous command failed; read its message.

This is **one command**, and the `mv` at the end runs as part of it (if the token is empty, nothing is written). Do not run `mv` separately:

```bash
[ -n "$TOKEN" ] && grep -v '^RUNNER_TOKEN=' .env > .env.tmp && echo "RUNNER_TOKEN=$TOKEN" >> .env.tmp && mv .env.tmp .env
```

```bash
grep -c '^RUNNER_TOKEN=.' .env
```

Expected: `1` (the token line exists and is not empty).

```bash
cd ~/work/churn-mlops && make runner-up
```

The `runner-up` target is in this session's Makefile, which you copied above. If you see `No rule to make target 'runner-up'`, the files were not copied (see the troubleshooting table).

Expected: a few lines `Container gitea-runner ... Started` (or `Recreated` if it was started earlier with an empty token) and `Started` at the end. See the registration in the log:

```bash
docker logs --tail 4 gitea-runner
```

Expected (times differ):

```text
level=info msg="Runner registered successfully."
SUCCESS
level=info msg="Starting runner daemon"
level=info msg="runner: laptop-runner, with version: v0.6.1, with labels: [ubuntu-latest], declare successfully"
```

If the runner was already registered once, the line `Runner registered successfully` does not appear and you see only `Starting runner daemon` and `declare successfully`; that is also correct.

In Gitea (`http://localhost:3000`), go to the user menu, **Site Administration**, then **Actions** and **Runners**: `laptop-runner` with the status `Idle` should be in the list.

### Two secrets for CI

Tomorrow's CI must fetch the DVC data from SeaweedFS. We **do not put the keys in the code**; we keep them in Gitea as secrets. The values are the ones you already have in the project's `.env`:

```bash
grep '^AWS_' .env
```

In Gitea open the `churn-mlops` repository: **Settings**, **Actions**, **Secrets**, **Add Secret**. Create two secrets, with exactly these names and values (take the values from the output above):

| Secret name | Value |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | The value of `AWS_ACCESS_KEY_ID` from `.env` |
| `AWS_SECRET_ACCESS_KEY` | The value of `AWS_SECRET_ACCESS_KEY` from `.env` |

After you save a secret it is never shown again, and in the job log it appears as `***`.

### The first pipeline run

```bash
make lint && make test
```

Expected: `All checks passed!` and then `26 passed` (two new test files were added; the exact count may differ a little). If it is not green on your laptop, CI will not be green either.

```bash
git add -A && git commit -m "ci: Gitea Actions pipeline, metrics-diff, retrain, monitoring"
```

```bash
git push -u origin feature/ci-monitoring
```

In Gitea, create a Pull Request for the branch `feature/ci-monitoring` (title: `CI and monitoring`). A little later, on the same PR page (or the **Actions** tab of the repository) you see two runs: `ci` and `ml-ci` (because the file `ml-ci.yaml` itself changed, it also starts). The runner takes only one job at a time, so the second one waits. Click the `ci` run and look at the steps:

```text
checkout  ->  install dependencies  ->  lint  ->  test  ->  build image  ->  scan image (Trivy)  ->  (push image: skipped on a PR)
```

Our timings (Apple Silicon laptop, home internet): installing libraries 20 to 40 seconds, lint 1 second, test about 15 seconds, build about 1.5 minutes, scan about 20 seconds; in total 2 to 3 minutes for the first run.

> **About the scan (Trivy):** Trivy takes the scan step very seriously. With a fresh database and the old pin `mlflow 3.16.0`, it reported three vulnerabilities (`CVE-2026-116692`, `CVE-2026-116690` and `CVE-2026-53995`) that are fixed in the 3.17 versions. The course raised the pin to `mlflow 3.17.2` and these three disappeared with that upgrade (checked on the lock file; the image scan in CI should be green). If your scan turns red, read the log table, look at the `Library` and `Fixed Version` columns and upgrade the library (`uv lock --upgrade-package NAME`). The exception file `.trivyignore` is only the last resort: for a vulnerability that has no fix yet, with a comment and a date, and with the instructor's approval. Never delete the scan step itself from the workflow.

When `ci` turns green, Merge the PR (Merge in Gitea). The Merge starts a new `ci` run on `main`, this time with the push step. After a few minutes, look at the registry:

```bash
curl -s http://localhost:5001/v2/churn-api/tags/list
```

Expected: something like `{"name":"churn-api","tags":["0.7.0","ci-1a2b3c4"]}` (the first seven characters of the commit hash on `main`).

```bash
git switch main && git pull
```

---

## Step 2 — ML-specific CI: metrics-diff and retrain (17 min)

### A PR that changes the model

```bash
git switch -c feature/tune-c
```

Change the value of `C` (regularization strength) to `0.5`. This command changes only the `C:` line, whatever value it has now:

```bash
sed -i.bak 's/^  C: .*$/  C: 0.5/' params.yaml && rm params.yaml.bak
```

```bash
git diff params.yaml
```

Expected: one line `-  C: ...` with your current value (for example `0.1` or `0.01`) and one line `+  C: 0.5`.

Note: you do not need to run `make train` yourself. CI retrains the model on its own. Just commit the parameter change and push it:

```bash
git commit -am "feat: try C=0.5" && git push -u origin feature/tune-c
```

In Gitea, create a Pull Request from `feature/tune-c` to `main`. Two runs start (`ci` and `ml-ci`). Open the `ml-ci` run and look at the steps: `pull the data` fetches the data from SeaweedFS, `retrain (dvc repro)` runs the three DVC stages (this time the run is recorded in a temporary MLflow database inside the job, not on the main server), and `compare the metrics with main` builds the table.

After about two minutes, refresh the PR page itself. You see a comment from the user `gitea-actions`:

```text
### Metrics change

| Path         | Metric   | origin/main   | workspace   | Change   |
|--------------|----------|---------------|-------------|----------|
| metrics.json | f1       | 0.701         | 0.6991      | -0.0019  |
| metrics.json | roc_auc  | 0.7493        | 0.7493      | 0.0      |
```

(Your numbers may differ in the last digits.) The `origin/main` column is the number from the main branch and the `workspace` column is the number from this PR. The Merge decision is now based on numbers: `f1` got slightly worse, `roc_auc` did not change.

Change the same branch once more to see that the comment is not repeated, it is **updated**:

```bash
sed -i.bak 's/^  C: .*$/  C: 0.2/' params.yaml && rm params.yaml.bak && git commit -am "feat: try C=0.2" && git push
```

After the new `ml-ci` run, the same comment (not a new one) shows the `C=0.2` numbers. The script `scripts/pr_comment.py` does this with a hidden marker `<!-- metrics-diff -->` in the comment text.

Do **not Merge** this PR; close it (Close). It was only for seeing the metrics-diff. Then:

```bash
git switch main
```

### Scheduled retrain

Read the file `.gitea/workflows/retrain.yaml`. The `on:` section has two ways to start: `schedule` with `cron: "0 3 * * 1"` (every Monday at 3 AM, server UTC time) and `workflow_dispatch` (a button). In class we do not wait for Monday; we run it with the button. In Gitea open the repository: **Actions**, in the left list click **retrain**, the **Run Workflow** button, branch `main`, **Run Workflow**.

Note: Gitea accepts a manual run of a workflow only when the file is on the default branch (`main`). We merged it in Step 1.

After about one minute (less than a minute when the libraries are already downloaded) the run turns green. The result is on the main MLflow server:

```bash
make models
```

Expected: a **new version** (for example 3) with the alias `@challenger`, and `@champion` still in its place:

```text
version run           C roc_auc     f1 gate    aliases
      1 1d127c83    0.1  0.7493  0.701 passed
      2 f0ed36f4   0.01  0.7489 0.7033 passed  @champion
      3 73a1aa0d    0.1  0.7493  0.701 -       @challenger
```

(Your IDs and numbers differ.) Two points. First, the data and parameters are the same, so the retrain gives the same metrics: this means the pipeline is **reproducible** (Session 5). Second, the workflow deliberately does not run `make promote`: the machine prepares the model, but the decision to promote to `@champion` belongs to the Session 7 gate and a human.

---

## Step 3 — Monitoring with Prometheus and Grafana (20 min)

Since Session 8 our API has a `/metrics` address (the library `prometheus-fastapi-instrumentator` and two metrics of our own). Until now nobody has read it. Now Prometheus reads it.

You do not need to change the API code. First look at what is inside `/metrics`. We start the monitoring API (next to Prometheus and Grafana):

```bash
make mon-up
```

Expected: a few lines `Container ... Started` for `churn-api-mon`, `prometheus` and `grafana`. If Prometheus and Grafana are downloaded from the internet the first time, it takes a few minutes (about 1.8 GB; the instructor has usually loaded them beforehand).

```bash
make mon-status
```

Expected (after about 12 seconds):

```text
NAME                              IMAGE                     ...   STATUS                    PORTS
mlops-monitoring-churn-api-mon-1  churn-api:0.7.0           ...   Up 20 seconds (healthy)   127.0.0.1:8003->8000/tcp
mlops-monitoring-grafana-1        grafana/grafana:13.0.12   ...   Up 20 seconds             127.0.0.1:3001->3000/tcp
mlops-monitoring-prometheus-1     prom/prometheus:v3.13.4   ...   Up 21 seconds             127.0.0.1:9090->9090/tcp
churn-api up
prometheus up
```

The last two lines mean Prometheus has two targets and both are `up`.

```bash
curl -s http://localhost:8003/ready
```

Expected: `{"status":"ready","model_version":"2"}` (the version of your `@champion`).

A look at the raw metrics (only the line about `/predict`):

```bash
curl -s http://localhost:8003/metrics | grep '^http_requests_total'
```

Expected: a few rows like `http_requests_total{handler="/health",method="GET",status="2xx"} 1.0`. Every request adds one to this **counter**. A counter only goes up; Prometheus uses `rate()` to calculate how fast it goes up.

### Create traffic

Without traffic the dashboard is empty. Open a second terminal and send 10 percent bad requests (which get `422`) together with good requests:

```bash
cd ~/work/churn-mlops && make load RPS=5 DURATION=120 BAD=0.1
```

Expected at the end (after 120 seconds): a status codes line with about 600 requests, most of them 200

Continue in the first terminal. Open Prometheus: `http://localhost:9090`. In the Expression box type this and click **Execute**:

```text
sum(rate(http_requests_total{handler!="/metrics"}[1m]))
```

Expected: a number around `5` (requests per second). The **Graph** tab draws its chart.

### The Grafana dashboard

Open Grafana: `http://localhost:3001`. The user name is `admin` and the password is `mlops-lab` (for the lab only). From the left menu choose **Dashboards** and then **Churn API: RED metrics**. You did not build this dashboard by hand: Grafana read the file `monitoring/grafana/dashboards/churn-api.json` when it started (the files in `provisioning/` tell Grafana which data source and which folder to use).

Read the four numbers at the top:

| Panel | Meaning |
| --- | --- |
| Requests per second (R) | About `5` req/s in the normal state |
| 5xx error ratio (E) | `0%`: we have no server-side errors |
| Latency p95 (D) | A few milliseconds (about 14 ms on our laptop): 95% of requests are faster than this |
| API up | `1` |

The chart "Errors: share of 4xx and 5xx" shows the 4xx line at about `10%` (these are our bad requests). This error is the **caller's fault**, not the service's. Always keep 4xx and 5xx separate: for alerts, 5xx is usually the one that matters.

### Break the service and see the error on the dashboard

```bash
make api-break
```

This command restarts the API with a model that does not exist (`models:/churn/99`). The service is alive but has no model:

```bash
curl -s -i http://localhost:8003/ready | head -1
```

Expected: `HTTP/1.1 503 Service Unavailable`

```bash
make load RPS=5 DURATION=40
```

Expected: `status codes: {503: 200}` (all the good requests got 503; you may also see one or two `0`, meaning the moment when the API had not come up yet). On the dashboard, the **5xx error ratio** goes up to `100%` and turns red. This is what wakes up your manager in a real environment.

```bash
make api-fix
```

After a few seconds the service is back (`curl http://localhost:8003/ready` shows `ready` again). Send healthy traffic again so the chart recovers: `make load DURATION=30`.

> **Memory:** our measurement with `docker stats` after a few minutes of work: Prometheus about 55 to 130 MB, Grafana about 180 to 520 MB, the API about 135 to 180 MB, the runner about 20 MB. In total about 0.4 to 0.8 GB (without the CI jobs, each of which temporarily takes 100 to 500 MB).

---

## Step 4 — A drift report with Evidently (10 min)

The model was trained on data-v1. The data-v2 dataset (Session 4) has newer customers who are more expensive and less loyal. The question: "Is the new data so different that we should not trust the model?" Evidently compares column by column.

First create a new branch (do not change `main` directly):

```bash
git switch -c feature/drift
```

The library is not one of the project's **main** libraries (it adds about 230 MB to `.venv` and must not be in the service image); so it is installed in a separate group named `drift`:

```bash
uv add --group drift "evidently==0.7.23"
```

Expected: a few dozen lines `+ name==version` and at the end `Installed ... packages`. Two files, `pyproject.toml` and `uv.lock`, changed (the first by 3 lines, the second by about a thousand lines).

Evidently version `0.7.23` (the latest) does not work with pandas version `3.1`. If the project's pandas was installed recently, it is probably `3.1`. Keep pandas at version `3.0` (if you already have `3.0`, this command changes nothing):

```bash
uv add "pandas>=3.0.5,<3.1"
```

The HTML report is about 4 MB and does not belong in Git:

```bash
echo "reports/" >> .gitignore
```

The script reads the data from SeaweedFS with `dvc get` and needs the S3 keys. `uv run` does not read the `.env` file by itself; so load the keys in this terminal:

```bash
set -a; . ./.env; set +a
```

```bash
make drift
```

Expected (the first time takes a few seconds longer; we saw 9 seconds):

```text
reference data-v1: 5000 rows   current data-v2: 8000 rows
column             method                             score  drift
tenure_months      Wasserstein distance (normed)     0.5846  YES
monthly_charges    Wasserstein distance (normed)     0.7171  YES
contract           Jensen-Shannon distance           0.0031  no
internet_service   Jensen-Shannon distance           0.0101  no
payment_method     Jensen-Shannon distance           0.0071  no
support_calls      Jensen-Shannon distance           0.0147  no
churn              Jensen-Shannon distance           0.1163  YES
3 of 7 columns drifted
report: reports/drift-v1-v2.html  (open it in a browser)
```

The script gets the data of both tags with `dvc get` from SeaweedFS (so MLflow is not needed, but SeaweedFS must be running). Open the report:

```bash
open reports/drift-v1-v2.html
```

(On Linux and WSL: `xdg-open reports/drift-v1-v2.html`, or open the file in the Windows browser with Explorer.)

In the report you see "Drift is detected for 42.86% of columns (3 out of 7)" at the top and, for each column, two distribution charts (reference and current). Things you should be able to explain:

- `tenure_months` and `monthly_charges` have **drift**: the customers in version 2 have less history and pay more. This is the same change we made with `--drift` in Session 1.
- The `churn` column (the label) also changed a little: the churn rate went up.
- The categorical columns (`contract`, `payment_method`...) are almost unchanged.
- 3 columns out of 7 have drift, and this is less than **50%**; so Evidently does **not** report "dataset drift" for the whole dataset. The 50% threshold is the default; in practice you set it yourself for your project.
- Drift means "the data changed", not "the model got worse". To know the model got worse you need the real labels to arrive (months later). Drift is an early warning.

---

## Step 5 — One alert, commit and tag (10 min)

The file `monitoring/prometheus/alerts.yml` has a sample rule: `ChurnApiDown` turns on if Prometheus cannot read the API for 15 seconds. Check that Prometheus has read it:

```bash
curl -s http://localhost:9090/api/v1/rules | grep -o '"name":"ChurnApiDown"'
```

Expected: `"name":"ChurnApiDown"`

Open the page `http://localhost:9090/alerts`: ChurnApiDown is green (`Inactive`). Now stop the API:

```bash
docker stop mlops-monitoring-churn-api-mon-1
```

Refresh the alerts page every few seconds. We saw this: after about 12 seconds `Pending` (yellow), after about 24 seconds `Firing` (red). The delay comes from `for: 15s` in the rule and `scrape_interval: 5s`: Prometheus wants to be sure whether the failure is temporary. In a real environment, Alertmanager sends an email or a message at this moment; we only look at the status.

```bash
docker start mlops-monitoring-churn-api-mon-1
```

After 15 seconds the alert is green again. Writing a second rule (error rate) is the **homework**.

### Commit and tag

Git status:

```bash
git status --short
```

Expected: `M .gitignore`, `M pyproject.toml`, `M uv.lock`. (The files `.gitea`, `monitoring` and so on were committed in Step 1.) If anything else is left, first look at what it is.

```bash
git add -A && git commit -m "feat: drift report with Evidently (dependency group drift)"
```

```bash
git push -u origin feature/drift
```

Create a Pull Request. The `ml-ci` comment does not appear (the ML files did not change), but `ci` runs; wait for it to turn green, Merge, then:

```bash
git switch main && git pull
```

```bash
git tag -a v0.11.0 -m "Session 13: CI, monitoring and drift"
```

```bash
git push origin v0.11.0
```

---

## Check that you are done

Prometheus and Grafana must be running (`make mon-up`), and you must have already seen traffic and an error (Step 3). Then:

```bash
~/mlops-lab/scripts/verify.sh s13
```

This check reads from the Gitea API and asks for your **Gitea user name and password** in the terminal (the password is not shown or saved). Expected: all lines are `[PASS]` (16 checks). If a line is `[FAIL]`, the text under it tells you what is missing; see the troubleshooting table. Send the output to the instructor together with the homework.

## Definition of Done

- [ ] The branch `feature/ci-monitoring` was created and entered `main` through a Pull Request
- [ ] The runner is `Idle` in Gitea and you know why a job runs in a fresh container
- [ ] The `ci` run on `main` is green and `curl http://localhost:5001/v2/churn-api/tags/list` shows a tag named `ci-...`
- [ ] You can say why we did not use `uses: actions/checkout` in the workflows
- [ ] On a PR that changed `params.yaml`, you saw the metrics-diff comment and understood that the second push updates the comment
- [ ] You ran the `retrain` workflow with the button and `make models` showed a new `@challenger`
- [ ] You know why retrain does not change `@champion` by itself
- [ ] `make mon-status` showed both targets `up` and you saw the dashboard "Churn API: RED metrics" in Grafana
- [ ] With `make api-break` you saw the 5xx error on the dashboard and fixed it with `make api-fix`
- [ ] You can say in one sentence the difference between 4xx and 5xx and the meaning of R, E and D
- [ ] You brought `ChurnApiDown` to `Firing` by stopping the API
- [ ] `reports/drift-v1-v2.html` was created and you can say which columns have drift and why "dataset drift" was not reported
- [ ] `~/mlops-lab/scripts/verify.sh s13` gave `PASS` for all checks
- [ ] The tag `v0.11.0` is on `main` and pushed

## Troubleshooting

General rule: for CI, **first read the log of that step** in Gitea (Actions, the run, the red step). For monitoring: `make mon-status` and `docker logs NAME`.

| Symptom | Cause | Fix |
| --- | --- | --- |
| A run in Gitea stays `Waiting` or `Queued` forever | The runner is not running or is not registered | `docker ps --filter name=gitea-runner`. If missing: `make runner-up`. Log: `docker logs --tail 20 gitea-runner`. In Gitea (Site Administration, Actions, Runners) it must be `Idle` |
| The runner log keeps showing `Error: token is empty` and `Waiting to retry` | The line `RUNNER_TOKEN=` in `~/mlops-lab/compose/.env` is empty; usually creating `TOKEN` and writing it to `.env` were done in two different terminals | In one terminal: `cd ~/mlops-lab/compose`, create the token again, `echo "${#TOKEN}"` must give `40`, run the command that writes to `.env`, then `docker compose --profile ci up -d --force-recreate gitea-runner` |
| `make: *** No rule to make target 'runner-up'` | This session's Makefile has not been copied into the project yet, or you are on the wrong branch | `git branch --show-current` must be `feature/ci-monitoring`; copy the files. Or directly: `cd ~/mlops-lab/compose && docker compose --profile ci up -d gitea-runner` |
| `make: *** No rule to make target 'lint'` (or another target) | The terminal is still in `~/mlops-lab/compose`, not in the project | Check `pwd`, then `cd ~/work/churn-mlops` and try again |
| Runner log: `Cannot ping the Gitea instance server` or `Failed to register` | The token is empty or old | Create the token again (Step 1) and `make runner-up`; if needed, once `docker compose --profile ci up -d --force-recreate gitea-runner` in `~/mlops-lab/compose` |
| The job immediately fails with `failed to create container` or `Duplicate mount point: /var/run/docker.sock` | An old runner `config.yaml` mounts the socket again by itself | `git -C ~/mlops-lab pull` (the file has been fixed), then `docker compose --profile ci up -d --force-recreate gitea-runner` |
| Job: `Error response from daemon: No such image: mlops/ci-job:1.0` or `pull access denied` | The job image is not on your laptop and not on the internet either | `docker image ls mlops/ci-job`. Install it from the offline bundle (`install-from-bundle.sh`) or ask the instructor |
| Checkout step: `Unable to clone http://localhost:3000/actions/checkout ... connection refused` | You wrote `uses: actions/checkout@v4` in the workflow | Delete it and put in the four lines `git init`, `remote add`, `fetch`, `checkout` from `ci.yaml`. `uses:` downloads from the internet (or from an `actions/checkout` repository inside Gitea, which we do not have) |
| Checkout: `fatal: unable to access 'http://localhost:3000/...'` | You wrote the repository address with `localhost`. Inside the job container, `localhost` is the job itself | Use the internal address `http://gitea:3000` (as in `ci.yaml`) |
| `install dependencies` step: `Failed to fetch` or `error sending request for url (https://pypi.org/...)` | The job cannot reach PyPI | Internet or the instructor's mirror. With a mirror: put `UV_DEFAULT_INDEX` in the workflow's `env:` section |
| `lint` step is red: `Would reformat` or `E501` | The code you pushed also fails lint on your laptop | Run `make lint` on your laptop, then `uv run ruff format .` and commit again |
| `test` step is red but green on the laptop | A file the test needs is not in Git (for example it is in `.gitignore`) | `git status --ignored` and `git ls-files`; CI sees only what was committed |
| `build image` step: `failed to resolve source metadata for docker.io/docker/dockerfile:1` | The first line of the `Dockerfile` (`# syntax=docker/dockerfile:1`) asks Docker Hub every time; with no internet or an unstable connection, the build breaks | Delete the first line of the Dockerfile (we do not use its special feature) and commit |
| `build image` step: `Cannot connect to the Docker daemon` | The socket did not reach the job | `docker compose --profile ci up -d --force-recreate gitea-runner`. In Docker Desktop, `/var/run/docker.sock` must exist |
| `scan image` step is red and in the table the `Library` is a system package (`apt`, `openssl`, `libssl3`...) and the Target has type `debian` | The base image `python:3.12-slim-bookworm` on your laptop is old | `docker pull python:3.12-slim-bookworm`, then in Gitea click **Re-run all jobs** on the run |
| `scan image` step is red with a `CRITICAL` or `HIGH` table | Trivy found a vulnerability that has a fix, and the old library is still in use | Read the table: look at the `Library` and `Fixed Version` columns and upgrade the library: `uv lock --upgrade-package NAME` and then commit. Do not remove the scan step |
| `push image` step: `connection refused` to `localhost:5001` | The local registry is stopped | `docker ps --filter name=kind-registry`; if stopped: `docker start kind-registry` (or `make k8s-up`) |
| `push image` did not run at all | It is not on a PR; it runs only on `main` (`if:`) | This is normal. After the Merge, look at the run on `main` |
| `ml-ci`, `pull the data` step: `bad DVC file name 'data/raw/churn.csv.dvc' is git-ignored` | The line `data/` is back in the project's `.gitignore` (Session 4 said to delete it). You did not see it on the laptop because the pointer file was already in Git | `git check-ignore -v --no-index data/raw/churn.csv.dvc` shows the line. Change that line to `data/processed/`, commit and push; the run repeats on the same PR by itself |
| `ml-ci`: `dvc pull` error `Unable to locate credentials` or `403` | The secrets are missing or their names are wrong | In Settings, Actions, Secrets exactly `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. Then re-run the workflow |
| `ml-ci`: `dvc pull` cannot connect to `localhost:8333` | The step `point DVC at the S3 server` was deleted | The address inside the Docker network is `http://seaweedfs:8333`, not `localhost` |
| `ml-ci`: `unknown Git revision origin/main` | The `main` branch was not fetched | Restore the same line `git fetch ... origin main:refs/remotes/origin/main` |
| `ml-ci` is green but there is no comment on the PR | Posting the comment failed, or the PR is from a fork | Log of the step `comment on the pull request`: `HTTP Error 403` means the token is not allowed (in this lab the PR is from the same repository and it should work) |
| `ml-ci` did not run at all | The PR's changes do not match `paths:` (for example only the README changed) | This is normal. Change `params.yaml` or a file in `src/` |
| retrain: you do not see the `Run Workflow` button | The file is not on the repository's default branch (the Step 1 PR is not merged yet), or the repository's default branch is not `main` | Merge the Step 1 PR. In Gitea: Settings, Branches, Default Branch must be `main` |
| retrain: `MLflow server not reachable at http://mlflow:5000` | MLflow is stopped | `cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow` and run again |
| `make mon-up`: `network mlops-lab declared as external, but could not be found` | The lab network does not exist (the compose services never came up) | `cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow` |
| `make mon-up`: `port is already allocated` for 9090 or 3001 or 8003 | Another program has that port (preflight warns about this) | `docker ps --filter publish=9090`. Change the port temporarily: `PROMETHEUS_PORT=9091 make mon-up` (and `GRAFANA_PORT`, `API_PORT`) |
| Prometheus: target `churn-api` is `down` | The API did not come up, or it did not load the model and keeps restarting | `docker logs mlops-monitoring-churn-api-mon-1`. If it cannot find `MLflow`: `docker compose up -d mlflow` in `~/mlops-lab/compose` |
| `curl http://localhost:8003/ready` gives `503` | There is no `@champion`, or MLflow was stopped | `make models` and, if needed, `make promote`, then `make api-fix` |
| The Grafana dashboard is empty or shows `No data` | There is no traffic, or the time range is too large | `make load DURATION=60`; at the top right set the range to `Last 5 minutes`. A red `Query error` under each panel means the data source; look at `http://localhost:9090/targets` |
| Grafana: `Datasource prometheus-lab was not found` | The folder `monitoring/grafana/provisioning` is missing or mounted wrongly | Run `docker compose -f monitoring/docker-compose.yml up -d --force-recreate grafana` in the project folder and check the file `datasources/prometheus.yml` |
| Nothing changed after editing `alerts.yml` | Prometheus reads the file only at start or on reload | `curl -X POST http://localhost:9090/-/reload` and then `http://localhost:9090/rules` |
| `make load`: `No such file ... scripts/loadgen.py` | The session files were not copied | `cp $S/scripts/*.py scripts/` (and `S=~/mlops-lab/s13`) |
| `make drift`: `Failed to spawn: dvc` or `No module named 'evidently'` | The `drift` group is not installed | `uv add --group drift "evidently==0.7.23"`; always run with `make drift` (or `uv run --group drift ...`) |
| `make drift`: `ImportError: cannot import name 'infer_dtype_from_object'` | pandas is version `3.1` and Evidently 0.7.23 does not work with it | `uv add "pandas>=3.0.5,<3.1"` and run `make drift` again |
| `make drift`: `dvc get` with `returned non-zero exit status 255` (or `403 Forbidden`) | The S3 keys are not loaded in this terminal | `set -a; . ./.env; set +a` and run `make drift` again |
| `make drift`: `dvc get` error `No storage files available` or `Unable to locate credentials` | The data of one of the tags is not in SeaweedFS, or the S3 keys are not in `.dvc/config.local` | `uv run dvc status -c` and `git tag` (you should see `data-v1` and `data-v2`). Session 4, Steps 3 and 5 |
| `make drift` prints `SyntaxWarning: invalid escape sequence` messages | A harmless library warning (only the first time, when files are compiled) | Ignore it; our script silences them, and you only see them if something printed before the import |
| `verify.sh s13` gives `FAIL` on the CI, ml-ci and retrain checks, but it is green in Gitea | Without a password, verify cannot read the Gitea API (no terminal, or an empty Enter) | Run it in a normal terminal and enter the password, or `GITEA_USER=student GITEA_PASSWORD='...' ~/mlops-lab/scripts/verify.sh s13` (do not leave the password in the terminal history; the prompt is better) |
| `verify.sh s13`: no 5xx seen or traffic is low | You saw the dashboard but did not run `make api-break` and `make load` | Repeat Step 3 from "Break the service and see the error on the dashboard" |
| Windows: commands give strange errors | You are using PowerShell | Run all commands inside WSL Ubuntu |
| The tag `v0.11.0` is on an old commit | You created the tag before `git switch main && git pull` | `git tag -d v0.11.0 && git push origin :refs/tags/v0.11.0`, then tag again and push on the updated `main` |

**Keep:** do not delete the lab services, the registry and the runner until Session 14 (`docker compose down -v` is forbidden). Session 14 is an end-to-end run from a clean clone and needs this same project. When you are finished, you can turn off monitoring to save memory:

```bash
make mon-down
```

The homework is in [HOMEWORK.md](HOMEWORK.md).
