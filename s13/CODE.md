# Session 13 Code Walkthrough

In this session the Python code of the model and the API does not change. The new things fall into four groups: three workflow files for CI, the `monitoring/` folder for Prometheus and Grafana, three small Python scripts, and new Makefile targets.

Files of this session:

- The `.gitea/workflows/` folder: three files `ci.yaml`, `ml-ci.yaml` and `retrain.yaml` (Steps 1 and 2).
- The `monitoring/` folder: `docker-compose.yml`, the Prometheus config (`prometheus.yml` and `alerts.yml`), the Grafana config (`provisioning/`) and the dashboard file `churn-api.json` (Steps 3 and 5).
- The `scripts/` folder: `pr_comment.py`, `loadgen.py` and `drift_report.py`.
- The `tests/` folder: `test_pr_comment.py` and `test_drift_summary.py`.
- The `Makefile`: the new targets.
- The file `preflight.sh`: the readiness check before class (it is not teaching code and is not explained here).

The comments inside the files are short; this file explains everything in more detail.

---

## Basic concept: what is a workflow?

A workflow is a YAML file that tells Gitea "when this happens, do these things in order". It has three layers:

```text
workflow   (one file)       on: which event starts it
  job      (one machine)    runs-on: which kind of runner
    step   (one command)    run: the shell command itself
```

Every **job** runs in a fresh container (from the image `mlops/ci-job:1.0`) and is thrown away when it ends. For this reason a job remembers nothing from the previous run: every time it checks out the project again and installs the libraries again. (We only keep the library cache, in a volume.)

---

## File `.gitea/workflows/ci.yaml`

**What the file does:** for every push to `main` and every Pull Request, it runs five stages: lint, test, build, scan and (only on `main`) push.

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:
```

- `name`: the name you see in the Actions tab.
- `on.push.branches: [main]`: it starts on every push to `main`.
- `on.pull_request`: it starts on every Pull Request (when it is opened and on every new push to the PR branch).

```yaml
env:
  GITEA_INTERNAL: http://gitea:3000
  UV_LINK_MODE: copy
  MLFLOW_DISABLE_AGENT_HINT: "1"
```

- `env` at workflow level: variables that all steps see.
- `GITEA_INTERNAL`: the address of Gitea **from the job container's point of view**. Inside the job, `localhost` is the job itself, not the laptop. The job is on the Docker network named `mlops-lab` and sees Gitea by the service name `gitea`.
- `UV_LINK_MODE: copy`: `uv` should copy files, not hard-link them (the cache and the project are on two separate volumes and links do not work).
- `MLFLOW_DISABLE_AGENT_HINT`: turns off extra MLflow messages.

```yaml
jobs:
  ci:
    runs-on: ubuntu-latest
```

- One job named `ci`. The value `runs-on: ubuntu-latest` is a **label**; our runner maps this label to the image `mlops/ci-job:1.0` (in `compose/gitea-runner/config.yaml`).

```yaml
      - name: checkout
        run: |
          git init -q .
          git remote add origin "http://ci:${{ secrets.GITHUB_TOKEN }}@gitea:3000/${{ github.repository }}.git"
          git fetch -q --depth=1 origin "${{ github.sha }}"
          git checkout -q FETCH_HEAD
          git log --oneline -1
```

- The first step must bring the code into the job. Usually `uses: actions/checkout@v4` is used for this, but `uses:` downloads from the internet (GitHub). We write four plain `git` commands.
- `${{ ... }}` is an **expression** that Gitea fills in before running. `github.repository` is `student/churn-mlops` and `github.sha` is the exact hash of the commit.
- `secrets.GITHUB_TOKEN`: a temporary token that Gitea creates for this run and then revokes. The name `GITHUB_TOKEN` is for compatibility with GitHub. This token is turned into `***` in the log.
- The option `--depth=1`: fetch only that one commit (faster).

```yaml
      - name: install dependencies
        run: uv sync --frozen
      - name: lint
        run: make lint
      - name: test
        run: make test
```

- `uv sync --frozen`: install exactly the libraries in `uv.lock`, and fail if `uv.lock` does not match `pyproject.toml` (instead of silently changing it).
- `make lint` and `make test` are **the same** commands you run on your laptop. This is deliberate: CI must not be "another version" of the work. If it is green on the laptop and red in CI, the difference is in the environment, not in the command.

```yaml
      - name: build image
        run: make image TAG=ci-${GITHUB_SHA::7}
      - name: scan image (Trivy)
        run: make scan TAG=ci-${GITHUB_SHA::7}
```

- `make image` is the same build as in Session 9. The job is given the laptop's Docker socket, so this build runs on the laptop's own Docker (not a Docker inside Docker).
- `TAG=ci-${GITHUB_SHA::7}`: the tag is made from the first seven characters of the commit hash (for example `ci-1a2b3c4`). Our `0.7.0` version is manual; the CI version is tied to the commit so we always know which code an image came from.
- Trivy checks whether a `.trivyignore` file exists next to the project. If it does, any CVE ID inside it is not reported; this is a conscious exception and must have a comment and a date. In this session we have no such file: with the pin `mlflow 3.17.2` the three earlier findings (seen with the pin `3.16.0`) disappeared. If the scan turns red, first upgrade the library.
- `make scan` is the same Trivy as in Session 9, with the offline database inside the job image. For any `HIGH` or `CRITICAL` vulnerability that has a fix, it returns exit code 1 and the job stops (the next step does not run).

```yaml
      - name: push image
        if: github.ref == 'refs/heads/main'
        run: make push TAG=ci-${GITHUB_SHA::7}
```

- `if:` is a condition on this one step. For a push to main, `github.ref` is `refs/heads/main`; for a PR it is something else. So the code of a PR does not enter the registry yet.
- `make push` sends to `localhost:5001`. Because the laptop's Docker is used, `localhost` is the laptop itself.

---

## File `.gitea/workflows/ml-ci.yaml`

**What the file does:** on every PR that changes something about the model, it rebuilds the model and compares the metrics with `main`.

```yaml
on:
  pull_request:
    paths:
      - "params.yaml"
      - "dvc.yaml"
      - "src/**"
      - "data/**"
      - ".gitea/workflows/ml-ci.yaml"
```

- `paths`: this workflow starts only when the PR changed one of these paths. A README change does not need retraining.

```yaml
env:
  MLFLOW_TRACKING_URI: sqlite:///ci-mlflow.db
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
  AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

- `MLFLOW_TRACKING_URI: sqlite:///ci-mlflow.db`: the run that CI creates is recorded in a temporary database inside the job. Every PR does not pour experimental runs onto the main MLflow server. (The Session 6 `evaluate.py` code accepts any address; it only checks that the server exists for an `http` address.)
- Two S3 keys: DVC reads the standard `AWS_*` variables. The values come from the repository's secrets, not from code.

The important steps:

```yaml
      - name: checkout (the PR code and the main branch for the comparison)
        run: |
          ...
          git fetch -q origin main:refs/remotes/origin/main "${{ github.sha }}"
```

- This time two things are needed: the PR code and the `main` branch (for the comparison). `refs/remotes/origin/main` is the name `dvc metrics diff` later uses to find `main`.

```yaml
      - name: point DVC at the S3 server inside the Docker network
        run: uv run dvc remote modify --local storage endpointurl http://seaweedfs:8333
```

- In `.dvc/config` the address is `http://localhost:8333` (correct for the laptop). Inside the job it must be `http://seaweedfs:8333`. The option `--local` writes it into `.dvc/config.local`, which exists only in this job and does not go into Git.

```yaml
      - name: pull the data
        run: uv run dvc pull data/raw/churn.csv.dvc
      - name: retrain (dvc repro)
        run: uv run dvc repro
```

- It fetches only the raw data, then runs the three DVC stages (preprocess, train, evaluate).

```yaml
      - name: compare the metrics with main
        run: |
          uv run dvc metrics diff origin/main --all --md | tee metrics-diff.md
```

- `dvc metrics diff origin/main`: compares the `metrics.json` of the `main` branch with the new version made in this job. `--md` means Markdown table output and `--all` means unchanged metrics are shown too. `tee` writes to the screen and to a file at the same time.

```yaml
      - name: comment on the pull request
        env:
          GITEA_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          REPO: ${{ github.repository }}
          PR_NUMBER: ${{ github.event.pull_request.number }}
        run: uv run python scripts/pr_comment.py metrics-diff.md
```

- The script `pr_comment.py` gets its information from these three variables. `github.event.pull_request.number` is the PR number.

---

## File `.gitea/workflows/retrain.yaml`

**What the file does:** it builds the model with the latest data and registers it as `@challenger`.

```yaml
on:
  schedule:
    - cron: "0 3 * * 1"
  workflow_dispatch:
```

- `cron: "0 3 * * 1"`: five fields: minute, hour, day of month, month, day of week. It means "minute 0, hour 3, every day of the month, every month, on Mondays". The time is in **the UTC time of the Gitea server**.
- `workflow_dispatch`: the `Run Workflow` button in Gitea. The `schedule` and `workflow_dispatch` definitions only work when the file is on the default branch (`main`).

```yaml
env:
  MLFLOW_TRACKING_URI: http://mlflow:5000
```

- This time the run is recorded on the **main** MLflow server (the `mlflow` service on the Docker network), because we want the new model version to be in the Registry.

```yaml
      - name: retrain and log the run to MLflow
        run: uv run dvc repro --force
      - name: register the new model as @challenger
        run: |
          RUN=$(uv run python scripts/list_runs.py | awk 'NR==2 {print $1}')
          echo "newest run: $RUN"
          uv run python -m churn.registry register --run "$RUN"
          uv run python -m churn.registry show
```

- The option `--force`: run the stages again even if nothing changed (retrain means train fresh).
- The output of `list_runs.py` is a table; `awk 'NR==2 {print $1}'` takes the first column of the second row, that is, the ID of the newest run.
- `registry register` creates a new version and sets only `@challenger`. This workflow deliberately has **no** `promote`.

---

## File `scripts/pr_comment.py`

**What the file does:** it writes a comment on the PR, or if it already wrote one, it updates that one.

- `MARKER = "<!-- metrics-diff -->"`: a hidden marker (an HTML comment, not visible in Gitea) placed at the start of the comment text.
- `build_body(table)`: builds the final text: the marker, a heading and the table. If the table is empty, it puts a simple message. This function is **pure** (it takes text and returns text), so it is tested without a network.
- `find_comment(comments)`: in the list of comments, it returns the first one that has `MARKER`, or `None`.
- `call(method, url, token, payload)`: one HTTP request to the Gitea API with `urllib` (the standard library, so no extra install is needed). The header `Authorization: token ...` sends the job's token.
- `main()`: reads the list of the PR's comments. If a comment with the marker exists, it does `PATCH` (edit); otherwise `POST` (create).

Why the marker? Without it every new push would add a new comment, and after ten pushes you would have ten comments.

## File `scripts/loadgen.py`

**What the file does:** it sends fake traffic to `/predict`.

- `customer(rng, bad)`: builds a random customer. With `bad=True` it sets `tenure_months` to `-5`, which breaks the input contract (`ge=0`) and the API answers `422`.
- `send(url, body)`: sends a `POST` and returns only the **status code**. 4xx and 5xx errors arrive as exceptions in `urllib`; here they are caught and the number is returned. If the API does not answer at all, the code is `0`.
- `main()`: takes the speed with `--rps`, the duration with `--seconds` and the share of bad requests with `--bad-rate`. `random.Random(seed)` makes the traffic repeatable. At the end it prints the count of each status code.

## File `scripts/drift_report.py`

**What the file does:** it compares the data of two versions with Evidently.

- `fetch(rev, folder)`: with `dvc get . data/raw/churn.csv --rev TAG` it gets the data file **as it was at that tag** from SeaweedFS, without changing your working folder (unlike `git checkout` and `dvc checkout`).
- `summarize(snapshot)`: turns Evidently's output into simple rows. "Distance" methods (such as Wasserstein and Jensen-Shannon) say drift when the number is **greater than or equal to** the threshold; "statistical test" methods that give a p-value say drift when the number is **smaller** than the threshold. This function is also pure and has tests.
- In `main()` the three key lines:

```python
snapshot = Report([DataDriftPreset()]).run(cur, ref)
snapshot.save_html(str(out))
rows = summarize(snapshot.dict())
```

- `DataDriftPreset()` is a ready-made package that, for each column, chooses a drift test suitable for the column type. `run(cur, ref)`: **current data first, then the reference.** Do not swap the order. `save_html` writes the standalone report; `dict()` gives the same numbers for printing in the terminal.
- The import of the Evidently library is inside `main()`, not at the top of the file, so tests and CI can import `summarize` without installing Evidently.

---

## The `monitoring/` folder

### `docker-compose.yml`

Three services:

- `churn-api-mon`: the Session 9 API (`image: churn-api:0.7.0`). It uses `MODEL_URI` from the environment, which defaults to `models:/churn@champion`. `make api-break` temporarily sets this variable to `models:/churn/99`.
- `prometheus`: an image with a pinned version. `--storage.tsdb.retention.time=2d` keeps the data for 2 days. `--web.enable-lifecycle` allows a reload with `POST /-/reload`.
- `grafana`: the lab password through `GF_SECURITY_ADMIN_PASSWORD`. It has two read-only mounts: `provisioning/` (config) and `dashboards/` (dashboards).

The `networks.default` section with `external: true`: it joins a network that already exists (`mlops-lab`, the same network as MLflow and Gitea), not a new one. That is why the API can see `http://mlflow:5000`. The `LAB_NETWORK` variable is only for testing.

### `prometheus/prometheus.yml`

- `scrape_interval: 5s`: read `/metrics` every 5 seconds (in practice 15 seconds is common; 5 is for class so the charts fill quickly).
- `scrape_configs`: two **jobs**. `churn-api` at the address `churn-api-mon:8000/metrics` (the compose service name and the port inside the container) and `prometheus`, which reads itself. The `job` label on every sample is the name of this job (in PromQL: `{job="churn-api"}`).
- `rule_files`: the alerts file.

### `prometheus/alerts.yml`

```yaml
- alert: ChurnApiDown
  expr: up{job="churn-api"} == 0
  for: 15s
```

- `up` is a metric Prometheus creates by itself for every target: 1 means the scrape succeeded, 0 means it failed.
- `for: 15s`: the condition must be true for 15 seconds in a row for the alert to go from `Pending` to `Firing`. This prevents false alarms.
- We have no Alertmanager; the status is only visible on the `/alerts` page.

### `grafana/provisioning/`

- `datasources/prometheus.yml`: tells Grafana that a data source with `uid: prometheus-lab` exists at the address `http://prometheus:9090`. The `uid` is fixed so the dashboard file can point to it.
- `dashboards/dashboards.yml`: says to read the dashboards from the folder `/var/lib/grafana/dashboards`.

### `grafana/dashboards/churn-api.json`

The dashboard is one JSON file: a list of `panels`, each with a `title`, a `type` and `targets`, where each target is a PromQL expression. The four main expressions:

```text
Rate     sum(rate(http_requests_total{job="churn-api",handler!="/metrics"}[1m]))
Errors   sum(rate(http_requests_total{...,status="5xx"}[1m])) / sum(rate(http_requests_total{...}[1m]))
Duration histogram_quantile(0.95, sum by (le) (rate(http_request_duration_highr_seconds_bucket{job="churn-api"}[1m])))
Up       min(up{job="churn-api"})
```

- `http_requests_total`: a counter. `rate(...[1m])` means "on average over the last minute, how much it went up per second".
- `handler!="/metrics"`: leaves Prometheus's own scrapes out of the count.
- `status="5xx"`: the instrumentator library groups the codes: `2xx`, `4xx`, `5xx`.
- `histogram_quantile(0.95, ...)`: from the **time buckets** (`_bucket`) it estimates the time that 95% of requests are faster than. `le` means "less than or equal", and each bucket is the number of requests faster than a given time.
- Why Git? Because you review the dashboard like code, restore it, and bring it up again on another laptop. If you change a panel in the Grafana interface and press Save, the file does not change (`allowUiUpdates` only allows changes in the interface); to keep the change you must export the JSON and put it in the file.

---

## The `Makefile` (new targets)

| Target | What it does |
|---|---|
| `runner-up` | `docker compose --profile ci up -d gitea-runner` in `~/mlops-lab/compose` |
| `mon-up` | `docker compose -f monitoring/docker-compose.yml up -d` |
| `mon-down` | The same with `down` (never `-v`) |
| `mon-status` | `docker compose ps` and the status of the Prometheus targets (variable `PROM_URL`) |
| `api-break` | `MODEL_URI=models:/churn/99 ... up -d churn-api-mon`: recreates the API with a model that does not exist |
| `api-fix` | The same without `MODEL_URI`, so it uses `@champion` |
| `load` | `loadgen.py` with `RPS`, `DURATION` and `BAD` |
| `drift` | `uv run --group drift python scripts/drift_report.py` |

Variables: `MON` (the compose command), `API_URL` (default `http://localhost:8003`), `PROM_URL` (default `http://localhost:9090`), `RPS`, `DURATION`, `BAD`.

## Tests

- `tests/test_pr_comment.py`: the comment body starts with the marker, an empty table gets a message, and `find_comment` finds the comment that has the marker.
- `tests/test_drift_summary.py`: a distance method with a number greater than the threshold is drift, and a p-value method with a number smaller than the threshold is drift. Both run without a network and without Evidently, so they also run in `make test` and in CI.
