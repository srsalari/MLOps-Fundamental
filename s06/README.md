# Session 6 Lab — MLflow Tracking and Connecting It to the Project

In this lab you start the MLflow server with Compose (metadata in SQLite, artifacts on SeaweedFS), change the `evaluate` stage of the DVC pipeline so that it logs every run to MLflow, run several `dvc exp run` experiments, and compare the results in the UI.

Approximate time: 75 minutes.

## Before you start

1. Your Session 5 project must be healthy: the three-stage pipeline works, `main` contains the tag `v0.3.0`, and SeaweedFS and Gitea are running.
2. Update the course repo and remember the path of this folder:

```bash
git -C ~/mlops-lab pull
```

```bash
K=~/mlops-lab/s06
```

3. Check that the project is healthy:

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
uv run dvc status
```

Expected: `Data and pipelines are up to date.`

All commands below run in the folder `~/work/churn-mlops`, unless it says otherwise. If you closed your terminal, run the `K=...` line again.

Edit files with VS Code (`code .`) or `nano`.

## Concepts at a glance

| Term | Meaning in MLflow |
| --- | --- |
| experiment | A group of runs; we have one, named `churn` |
| run | One execution; every time `evaluate` runs, one run is logged |
| param | An input of the run (like `train.C`), logged once |
| metric | A result number (like `roc_auc`) |
| tag | A text label (like the md5 of the data) |
| artifact | An output file of the run (like `metrics.json` and the model) |

The server architecture in this lab:

| Part | Where it is |
| --- | --- |
| backend store (param, metric, tag) | A SQLite file inside the volume of the `mlflow` container |
| artifact store (files) | The bucket `s3://mlflow` on SeaweedFS |
| Client access to artifacts | Through the server itself (`--serve-artifacts`); the client on your laptop does not need an S3 key |

## End result

- The MLflow server at `http://localhost:5050` with an experiment named `churn`
- Four runs (one from `dvc repro` and three from `dvc exp run`) with param, metric, tag, `metrics.json` and the model
- The artifacts on `s3://mlflow` in SeaweedFS
- The code in Git with the release tag `v0.4.0`

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `churn/evaluate.py` | `src/churn/` | The same `evaluate` stage, plus logging a run to MLflow (replaces the old file) |
| `scripts/list_runs.py` | `scripts/` | Prints a table of the runs in the terminal |
| `tests/test_tracking.py` | `tests/` | Three tests for logging a run (no server needed) |
| `Makefile` | project root | The new target `make runs` |

Line-by-line explanation of this session's code: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — Start the MLflow server (10 min)

```bash
cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow
```

The first time, Compose builds the image `mlops/mlflow-server:3.17.2`; this takes a few minutes. Check the status:

```bash
docker compose ps
```

Expected: two services, `seaweedfs` (with `healthy`) and `mlflow` in the state `Up`; the ports are `127.0.0.1:8333` for S3 and `127.0.0.1:5050` for MLflow.

```bash
curl -s http://localhost:5050/health
```

Expected: `OK`

Go back to the project and create a new branch:

```bash
cd ~/work/churn-mlops && git switch -c feature/mlflow-tracking
```

Add three variables to the project's `.env` file (this file is in `.gitignore`):

```bash
cat >> .env <<'EOF'
MLFLOW_TRACKING_URI=http://localhost:5050
MLFLOW_DISABLE_AGENT_HINT=1
MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false
EOF
```

| Variable | Purpose |
| --- | --- |
| `MLFLOW_TRACKING_URI` | The server address; if this variable is missing, our code uses this value as the default |
| `MLFLOW_DISABLE_AGENT_HINT` | Turns off the extra hint line that MLflow 3.16 prints at import |
| `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD` | Downloads artifacts through the server; without it, `load_model` hangs from your laptop (see Troubleshooting) |

```bash
set -a; source .env; set +a
```

Run this command again in every new terminal (as in Session 4). Now look at the SeaweedFS buckets:

```bash
uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 ls
```

Expected: both buckets `dvc` and `mlflow` are in the list. If `mlflow` is missing, create it:

```bash
uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 mb s3://mlflow
```

Open your browser at `http://localhost:5050`. In MLflow version 3.16, at the top of the sidebar there are two buttons: **GenAI** and **Model training**. The UI first shows the GenAI page (Traces, Judges, ...); click **Model training** to see the list of runs. At this point there is only an experiment named `Default`; the first run creates `churn`. If the "MLflow Assistant" panel opens, close it with the X.

> **Note:** The screenshots and outputs of this session were taken with MLflow 3.16.0. The course pin is now 3.17.2, and the first view of the UI (the GenAI and Model training buttons) has not yet been re-checked on 3.17.2.

## Step 2 — Connect the code to MLflow (10 min)

Add MLflow to the project with the exact version:

```bash
uv add mlflow==3.17.2
```

Expected: at the end of the package list you see `+ mlflow==3.17.2` (about 48 new packages). The files `pyproject.toml` and `uv.lock` change.

Copy the ready-made files:

```bash
cp $K/churn/evaluate.py src/churn/ && cp $K/scripts/list_runs.py scripts/ && cp $K/tests/test_tracking.py tests/ && cp $K/Makefile .
```

> If you added another target to your own `Makefile`, add only the `runs` target from the new file to it.

Add two lines to `.gitignore`. If MLflow does not know the server address (for example in the CLI without `.env`), it creates the file `mlflow.db` in the current folder, and the tests may create the folder `mlruns`:

```bash
printf 'mlflow.db\nmlruns/\n' >> .gitignore
```

Now read `src/churn/evaluate.py`. These are its functions:

| Function | Purpose |
| --- | --- |
| `score` | Unchanged from Session 5 |
| `flatten` | Turns the nested `params.yaml` into keys like `train.C`, `eval.threshold`, ... |
| `data_md5` | Reads the md5 of the raw data from the file `data/raw/churn.csv.dvc` |
| `check_server` | If the server does not answer, stops right away with a clear message |
| `log_run` | Logs the params, metrics, tags, two files and the model to MLflow |

What is logged in every run:

| Type | Value |
| --- | --- |
| params | All of `params.yaml` (`data.test_size`, `train.C`, `eval.threshold`, ...) |
| metrics | `roc_auc` and `f1` |
| tags | `data_md5` (the data version); MLflow itself logs the Git commit and branch as `mlflow.source.git.*` |
| artifacts | `metrics.json` and `params.yaml` |
| model | `mlflow.sklearn.log_model` with a `signature` (the types of the input and output columns) and an `input_example` (five sample rows) |

Two design decisions:

- **The server is required.** If `evaluate` silently skipped logging when there is no server, `dvc repro` would look successful but the run would be lost. So `check_server` stops with a clear error. The tests do not need a server: they set `MLFLOW_TRACKING_URI` to a temporary SQLite file.
- **`mlflow` is only in `evaluate.py`**, and `dvc.yaml` does not change. The file `evaluate.py` is already a dependency of the `evaluate` stage.

```bash
uv run ruff check . && uv run ruff format --check .
```

Expected: `All checks passed!` and `files already formatted`.

```bash
uv run pytest -q
```

Expected: all tests green; three more tests than in Session 5. It takes about half a minute, and two `warning` lines about SQLAlchemy and numeric columns are normal.

## Step 3 — The first run from the pipeline (15 min)

```bash
uv run dvc status
```

```
evaluate:
	changed deps:
		modified:           src/churn/evaluate.py
```

DVC knows that only `evaluate` changed. `preprocess` and `train` do not run again:

```bash
uv run dvc repro
```

Expected (summary; a few `INFO` lines and one `UserWarning` from MLflow are also printed, and they are harmless):

```
'data/raw/churn.csv.dvc' didn't change, skipping
Stage 'preprocess' didn't change, skipping
Stage 'train' didn't change, skipping
Running stage 'evaluate':
> uv run python -m churn.evaluate
2026/10/15 20:41:49 INFO mlflow.tracking.fluent: Experiment with name 'churn' does not exist. Creating a new experiment.
{'roc_auc': 0.7493, 'f1': 0.701}
🏃 View run C=0.1 thr=0.5 at: http://localhost:5050/#/experiments/1/runs/0d53991549b34f3483520bcf5f68aba4
🧪 View experiment at: http://localhost:5050/#/experiments/1
mlflow: run 0d539915 logged to experiment 'churn' at http://localhost:5050
Updating lock file 'dvc.lock'
```

The metric is the same as in Session 5; the pipeline did not change, it is just logged now. Your run ID is different. See the table in the terminal:

```bash
make runs
```

```
  run_id          name   C threshold  roc_auc    f1
0d539915 C=0.1 thr=0.5 0.1       0.5   0.7493 0.701
```

### What you see in the UI

At `http://localhost:5050`, in **Model training** mode, open the experiment `churn` and click the name of the run:

- **Overview:** the Metrics section with `roc_auc` and `f1`; the Parameters section with six params; Tags with `data_md5`; the Source section with the branch name and the commit. Because you have not committed the code yet, the commit is `2834c33` (or the last commit of your `main`), that is, the one before this change.
- **Artifacts:** two files, `metrics.json` and `params.yaml`.
- **Logged models:** one model named `model` with the status Ready. In MLflow 3 the model is at the same level as the run and is stored in its own folder, not under the `artifacts` of that run. Click the model to see `MLmodel`, the `signature` and the `input_example`.

### The artifacts on S3

```bash
uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 ls s3://mlflow/ --recursive
```

Expected:

```
2026-10-15 20:41:50         38 1/0d53991549b34f3483520bcf5f68aba4/artifacts/metrics.json
2026-10-15 20:41:50        120 1/0d53991549b34f3483520bcf5f68aba4/artifacts/params.yaml
2026-10-15 20:41:53       1418 1/models/m-725474ca4ea1430a9f56dc2b61c960f0/artifacts/MLmodel
2026-10-15 20:41:53       2304 1/models/m-725474ca4ea1430a9f56dc2b61c960f0/artifacts/conda.yaml
2026-10-15 20:41:53        372 1/models/m-725474ca4ea1430a9f56dc2b61c960f0/artifacts/input_example.json
2026-10-15 20:41:53      97937 1/models/m-725474ca4ea1430a9f56dc2b61c960f0/artifacts/model.skops
2026-10-15 20:41:53        107 1/models/m-725474ca4ea1430a9f56dc2b61c960f0/artifacts/python_env.yaml
2026-10-15 20:41:53       1854 1/models/m-725474ca4ea1430a9f56dc2b61c960f0/artifacts/requirements.txt
2026-10-15 20:41:53        767 1/models/m-725474ca4ea1430a9f56dc2b61c960f0/artifacts/serving_input_example.json
```

The paths: the first number is the experiment number; then `<run_id>/artifacts/` for the files of the run and `models/<model_id>/artifacts/` for the model. The model is saved in the `skops` format (not pickle). The files are not on your laptop: the client sends them to the server, and the server writes them to `s3://mlflow`.

### `dvc repro` and runs: an important trap

```bash
uv run dvc repro
```

```
Stage 'evaluate' didn't change, skipping
Data and pipelines are up to date.
```

```bash
make runs
```

There is still one run. Logging to MLflow is a **side effect** and DVC does not know about it: DVC runs `evaluate` only when its inputs changed, so with no change there is no new run. Do you want a new run? Change a parameter (Step 4).

Commit the code and `dvc.lock` (the new hash of `evaluate.py` is recorded in `dvc.lock`):

```bash
git add pyproject.toml uv.lock dvc.lock src/churn/evaluate.py scripts tests Makefile .gitignore
```

```bash
git commit -m "feat: log every evaluation run to MLflow"
```

## Step 4 — Three experiments and a comparison (25 min)

`dvc exp run -S` changes a parameter temporarily and runs the pipeline; because `evaluate` runs too, each experiment creates a new run in MLflow. As in Session 5, go back to the committed state after each experiment, or the parameters pile up on top of each other.

The first experiment:

```bash
uv run dvc exp run -S train.C=0.01
```

Expected (summary; the DVC experiment name in your run is different):

```
Reproducing experiment 'bared-bout'
'data/raw/churn.csv.dvc' didn't change, skipping
Stage 'preprocess' didn't change, skipping
Running stage 'train':
> uv run python -m churn.train
train: fitted on 6400 rows with {'C': 0.01, 'max_iter': 500}
Running stage 'evaluate':
> uv run python -m churn.evaluate
{'roc_auc': 0.7489, 'f1': 0.7033}
🏃 View run C=0.01 thr=0.5 at: http://localhost:5050/#/experiments/1/runs/c57f5f0ee5454bf6a6430cd33ef70255
mlflow: run c57f5f0e logged to experiment 'churn' at http://localhost:5050

Ran experiment(s): bared-bout
Experiment results have been applied to your workspace.
```

```bash
git restore params.yaml dvc.lock metrics.json && uv run dvc checkout
```

Two more experiments, each one after the go-back command:

```bash
uv run dvc exp run -S train.C=1
```

```bash
git restore params.yaml dvc.lock metrics.json && uv run dvc checkout
```

```bash
uv run dvc exp run -S train.C=10
```

```bash
git restore params.yaml dvc.lock metrics.json && uv run dvc checkout
```

You already have the value `train.C=0.1` in the run from Step 3. The table in the terminal:

```bash
make runs
```

Expected (the IDs are different, the numbers are not):

```
  run_id           name    C threshold  roc_auc     f1
a612d9d0   C=10 thr=0.5   10       0.5   0.7493 0.6987
8642ddf9    C=1 thr=0.5    1       0.5   0.7493 0.6991
c57f5f0e C=0.01 thr=0.5 0.01       0.5   0.7489 0.7033
0d539915  C=0.1 thr=0.5  0.1       0.5   0.7493 0.7010
```

DVC shows the same comparison too (to compare with MLflow):

```bash
uv run dvc exp show --no-pager --only-changed --md --drop '^data/|^models/|^src/|Created'
```

```
| Experiment               | roc_auc   | f1     | train.C   |
|--------------------------|-----------|--------|-----------|
| workspace                | 0.7493    | 0.701  | 0.1       |
| feature/mlflow-tracking  | 0.7493    | 0.701  | 0.1       |
| ├── 6456413 [blind-sign] | 0.7493    | 0.6987 | 10        |
| ├── 13017cf [felon-dent] | 0.7493    | 0.6991 | 1         |
| └── 220ab5c [bared-bout] | 0.7493    | 0.7033 | 0.01      |
```

The difference between the two tools: DVC ties an experiment to a **commit and parameters** and reproduces the files. MLflow shows all the runs in one **UI** with charts, artifacts and models. The DVC experiment name (like `blind-sign`) is not logged in MLflow; you find the run from its param and its time.

### Compare in the UI

1. In the browser, go to `http://localhost:5050` and open the **Model training** section; then find the experiment named `churn`.
2. Tick the four runs with the checkboxes and click the **Compare** button (next to Rename and Delete).
3. On the comparison page the params and metrics are side by side; read `train.C`, `roc_auc` and `f1`.
4. Go back to the list of runs and use the chart icon (the second icon above the list) to see the chart of the runs. From the **Columns** menu you can add params and metrics to the list table.

Read three things:

- `roc_auc` is almost constant for `train.C` from 0.01 to 10 (0.7489 to 0.7493).
- The best `f1` belongs to `C=0.01` (0.7033) and the worst to `C=10` (0.6987); the differences are small.
- All four runs were logged on the same data and the same split: `data_md5` is the same. Compare this in Tags.

### If you repeat an experiment

```bash
uv run dvc exp run -S train.C=0.01
```

```
Stage 'train' is cached - skipping run, checking out outputs
Stage 'evaluate' is cached - skipping run, checking out outputs
```

DVC has the result of this same combination in its run-cache and does not run the code; so **no new run appears in MLflow**. If you want a duplicate run on purpose:

```bash
uv run dvc exp run -S train.C=0.01 --force
```

And to log the same state of the working folder again, without running the other stages:

```bash
uv run dvc repro --force --single-item evaluate
```

After either of them, run `git restore params.yaml dvc.lock metrics.json && uv run dvc checkout`.

## Step 5 — Commit, Pull Request and check (15 min)

The working folder must be clean (the experiments stay only inside DVC):

```bash
git status --short
```

Expected: no output. Now the state of the remote, and the push:

```bash
uv run dvc status --cloud
```

Expected: `Cache and remote 'storage' are in sync.` (This session has no new output for `dvc push`.)

```bash
git push -u origin feature/mlflow-tracking
```

In Gitea, create a Pull Request and write this in the description:

```
evaluate logs params, metrics, tags, metrics.json and the model to MLflow (experiment churn).
4 runs: train.C 0.01/0.1/1/10, roc_auc 0.7489-0.7493, f1 0.6987-0.7033.
```

Review and merge it, then run:

```bash
git switch main && git pull
```

```bash
git tag -a v0.4.0 -m "Session 6: MLflow tracking"
```

```bash
git push origin v0.4.0
```

```bash
uv run dvc repro
```

Expected: all stages say `didn't change, skipping`.

---

## Definition of Done

```bash
~/mlops-lab/scripts/verify.sh s06
```

Expected:

```
[PASS] MLflow server answers at http://localhost:5050
[PASS] experiment 'churn' exists
[PASS] at least 3 finished runs with roc_auc, f1 and train.C
       runs with metrics: 4
[PASS] latest run has metrics.json and a model on the artifact store (S3)
[PASS] mlflow pinned in pyproject.toml; evaluate.py, uv.lock and dvc.lock committed
[PASS] tag v0.4.0 exists locally and on Gitea
s06: 6/6 checks passed
```

You can change the server address: `MLFLOW_TRACKING_URI=http://... ~/mlops-lab/scripts/verify.sh s06`. Send the output to the instructor together with your homework. The homework is in [HOMEWORK.md](HOMEWORK.md).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `MLflow server not reachable at http://localhost:5050 (ConnectionError).` and then `exited with 1` | The MLflow server is stopped | `cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow`, then `curl -s http://localhost:5050/health` |
| `Invalid Host header - possible DNS rebinding attack detected` | The address or port is not `localhost:5050` (for example another name, or a changed port); the server accepts only the hosts in the `--allowed-hosts` list | Use `http://localhost:5050`; for another address, add it to `--allowed-hosts` in `compose/docker-compose.yml` and run `docker compose up -d mlflow` |
| `load_model` or `download_artifacts` hangs with no error (for minutes) | For downloads, the server gives a signed address `http://seaweedfs:8333/...` that your laptop cannot reach | Set `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false` in `.env` and run `set -a; source .env; set +a` again |
| The UI shows the Overview/Traces (GenAI) page and you cannot see the runs | The 3.16 UI starts in GenAI mode | Click **Model training** at the top of the sidebar |
| `dvc repro` or `dvc exp run` succeeded but there is no new run in MLflow | The `evaluate` stage did not run: `didn't change, skipping` or `is cached - skipping run` | Change a parameter, or use `uv run dvc repro --force --single-item evaluate` |
| A file `mlflow.db` appeared in the project folder | An MLflow command (for example `uv run mlflow runs list`) ran without `MLFLOW_TRACKING_URI` and wrote to a local database | `set -a; source .env; set +a`; delete the file; the line `mlflow.db` is in `.gitignore` |
| `uv run mlflow runs list` gives an empty list | The same cause as above | `source .env` and run again with `--experiment-id 1` |
| After `docker compose down -v` all the runs and artifacts are gone | The option `-v` deletes the volumes (SQLite and the SeaweedFS data) | To stop, use only `docker compose down`; for a fresh start after `down -v`, create the buckets again and run `dvc push` |
| `An error occurred (NoSuchBucket) ... The specified bucket does not exist` in `aws s3 ls s3://mlflow/` | The bucket `mlflow` was not created, or the volume was deleted | `uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 mb s3://mlflow` |
| `Could not connect to the endpoint URL` for `aws` or `dvc` | SeaweedFS is stopped, or `S3_ENDPOINT_URL` is not in the shell | `docker compose ps`, `source .env` |
| `ruff` or a test gives an `import mlflow` error | `uv add mlflow==3.17.2` was not run, or the environment is old | `uv add mlflow==3.17.2` and `uv sync` |
| `pytest` is very slow (30 seconds) | Logging the model (`log_model`) and creating the `conda.yaml`/`requirements.txt` files | This is normal |
| The warning `Hint: Inferred schema contains integer column(s)` | Integer columns in the signature; it is only an MLflow hint about missing values | Harmless; ignore it |
| `verify.sh s06` fails at the item "latest run has metrics.json and a model" | The latest run is not complete (for example it was interrupted), or the bucket `mlflow` was deleted | `uv run dvc repro --force --single-item evaluate` to create a fresh, complete run |

For the next session, keep the project healthy and on `main`, and do not delete the runs (do not run `docker compose down -v`).
