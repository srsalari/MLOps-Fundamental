# Session 6 Code Walkthrough

In this session, four files are added to the project or replaced: `churn/evaluate.py` (replaces the Session 5 version), `scripts/list_runs.py`, `tests/test_tracking.py` and `Makefile`. The comments inside the files are short; this file explains everything in more detail.

How this fits with other sessions: the old job of `evaluate` (computing roc_auc and f1 and writing `metrics.json`) is the same, but now every execution is also "logged" to MLflow: the parameters, the metrics, the files and the model itself. We call this record a run, and all the runs of the project are collected in one experiment named `churn`. In Session 7, these same runs are the basis for registering a model in the Registry and for the alias named `champion`.

## File `src/churn/evaluate.py`

**What the file does:** The third stage of the pipeline, now with logging to MLflow.

**How to run it:**

```bash
make train
```

To try another `C` (each experiment creates one run):

```bash
uv run dvc exp run -S train.C=0.1
```

To repeat an experiment that already ran, you need the option `-f`, or DVC uses the cache:

```bash
uv run dvc exp run -f -S train.C=0.1
```

**Input and output:** The inputs are `models/model.joblib`, `data/processed/test.csv`, `params.yaml` and (optionally) `data/raw/churn.csv.dvc` to read the md5 of the data. The outputs are `metrics.json` and one run on the MLflow server. The server must be running (`docker compose up -d seaweedfs mlflow`). The MLflow server itself stores the files of the run in the bucket named `mlflow` in SeaweedFS (S3); the client does not talk to S3 directly.

### The constants `DEFAULT_URI` and `EXPERIMENT`

```python
DEFAULT_URI = "http://localhost:5050"
EXPERIMENT = "churn"
```

The default address of the MLflow server on this same laptop (port 5050 in compose). The experiment name is like a logical folder in which all the runs of this project are collected.

### The function `score`

```python
proba = model.predict_proba(X)[:, 1]
return {
    "roc_auc": round(roc_auc_score(y, proba), 4),
    "f1": round(f1_score(y, proba > threshold), 4),
}
```

This function has not changed since Session 5. `roc_auc` is computed from the probabilities themselves (without a threshold). `f1` needs a hard prediction, and we get it by comparing the probability with `threshold`.

### The function `flatten`

```python
for key, value in d.items():
    name = f"{prefix}{key}"
    if isinstance(value, dict):
        out.update(flatten(value, f"{name}."))
    else:
        out[name] = value
```

The MLflow server accepts parameters only in a flat "name: value" form, but `params.yaml` is nested (the `train` section contains `C` and `max_iter`). This function joins the nested sections with a dot; for example `{'train': {'C': 0.1}}` becomes `{'train.C': 0.1}`. The function is recursive, that is, it calls itself again for inner dictionaries, so it works at any depth. If `flatten` breaks, the parameter names change in the UI.

### The function `data_md5`

```python
dvc_file = pathlib.Path(raw_path + ".dvc")
if not dvc_file.exists():
    return "unknown"
return yaml.safe_load(dvc_file.read_text())["outs"][0]["md5"]
```

DVC records a fingerprint (md5) for each version of the data in the file `churn.csv.dvc`. We put it in the run as a tag, so that later we know which data version this model was built with; that is, data, code and parameters are tracked together. The `.dvc` file is a YAML whose `outs` is a list, and its first element is our data. If the file is missing (for example in a test), the value `"unknown"` is returned and there is no error.

### The function `tracking_uri`

```python
return os.environ.get("MLFLOW_TRACKING_URI", DEFAULT_URI)
```

We read the server address from an environment variable (the `.env` file), so that you can connect to another server without changing the code. For example, the tests set it to a temporary SQLite file.

### The function `check_server`

```python
try:
    requests.get(f"{uri}/health", timeout=3).raise_for_status()
except requests.RequestException as e:
    raise SystemExit(
        f"MLflow server not reachable at {uri} ({type(e).__name__}).\n"
        "Start it: cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow"
    ) from e
```

If the MLflow server is stopped, MLflow itself retries for several minutes, and the student sees only one long and confusing error. Before that, this function tests the server with a simple request to `/health` (at most 3 seconds) and, if there is a problem, stops with a clear message.

The more important reason: if we silently skipped logging, `dvc repro` would succeed but the run would be lost; and because DVC sees no change the next time, `evaluate` would not run again. So an error is better. `SystemExit` with a string stops the program with exactly that message and without a long traceback, and `from e` attaches the original cause to the new exception. If the address does not start with `http` (for example `sqlite:///...` in the tests), there is no HTTP server and the check is skipped.

### The function `log_run`

```python
mlflow.set_tracking_uri(uri)
mlflow.set_experiment(EXPERIMENT)
run_name = f"C={p['train']['C']} thr={p['eval']['threshold']}"
with mlflow.start_run(run_name=run_name) as run:
    mlflow.log_params(flatten(p))
    mlflow.log_metrics(metrics)
    mlflow.set_tag("data_md5", data_md5(p["data"]["raw_path"]))
    mlflow.log_artifact("metrics.json")
    mlflow.log_artifact(config)
```

This function is the core of the session. First we tell the client where to write and we choose the experiment (it is created if it does not exist). Then we log inside a run: the `params` are the settings (C, threshold, seed, ...) so that we know which settings produced the result, the `metrics` are the evaluation numbers, the tag named `data_md5` is the data version, and the `artifacts` are the files `metrics.json` and `params.yaml`. The `with` block guarantees that the run is closed correctly at the end, even with an error (FINISHED or FAILED). MLflow itself logs the git commit, and we only add the data version. All the parameters are stored as strings in MLflow.

```python
mlflow.sklearn.log_model(
    model,
    name="model",
    signature=infer_signature(X, model.predict_proba(X)[:, 1]),
    input_example=X.head(5),
)
```

This part saves the model itself in the MLflow format. `name="model"` is the name of the logged model. The `signature` is the type and name of the input and output columns, guessed from the sample data (our output is the churn probability); later a service can use it to detect a wrong input. The `input_example` is five sample input rows stored next to the model. At the end, the function returns the run ID.

### The function `main`

```python
pathlib.Path("metrics.json").write_text(json.dumps(metrics, indent=2))
print(metrics)
run_id = log_run(model, df, p, metrics, config)
```

The order matters: first `metrics.json` is written, because `log_run` reads it as an artifact. In the final message, `run_id[:8]` prints only the first eight characters of the ID.

## File `scripts/list_runs.py`

**What the file does:** Without opening the browser, it shows the runs of the experiment named `churn` in the terminal as a small table: the run name, the value of C, threshold, roc_auc and f1, with the newest run at the top.

**How to run it** (the MLflow server must be running):

```bash
make runs
```

**Input and output:** The input is the runs logged in MLflow. The output is only printed on the screen, and nothing is written. It uses functions from `churn.evaluate`, so the same server health check is also here.

```python
runs = mlflow.search_runs(experiment_names=[EXPERIMENT], order_by=["start_time DESC"])
```

The function `search_runs` returns a DataFrame in which each row is a run. The columns have long names: `params.*` are the parameters, `metrics.*` are the numbers and `tags.*` are the tags. The option `order_by` does the sorting on the server side, and `start_time DESC` means newest first.

```python
names = {
    "run_id": "run_id",
    "tags.mlflow.runName": "name",
    "params.train.C": "C",
    "params.eval.threshold": "threshold",
    "metrics.roc_auc": "roc_auc",
    "metrics.f1": "f1",
}
```

This is the map from "column name in MLflow" to "short display name".

```python
if runs.empty:
    print(f"no runs in experiment '{EXPERIMENT}' yet: run the pipeline first (make train)")
else:
    table = runs.reindex(columns=list(names)).rename(columns=names)
    table["run_id"] = table["run_id"].str[:8]
    print(table.to_string(index=False))
```

If there is no run yet, a clear message is printed instead of a `KeyError`. Otherwise `list(names)` gives the keys of the dictionary and only these columns are kept. Using `reindex` instead of brackets is important: if a column is not yet in any run (for example a run that failed before logging the parameters), that column is shown empty (NaN) and the program does not break. The run ID has 32 characters, and the first eight are enough for display. The option `index=False` does not print the row number.

## File `tests/test_tracking.py`

**What the file does:** It checks the MLflow logging code. The important point is that these tests need no MLflow server and no Docker. Instead of a server, a temporary SQLite database is created in the temporary folder of pytest; so they run anywhere, even without internet and without compose.

**How to run it:**

```bash
make test
```

The `log_run` test is slower (about 20 seconds), because saving the model in MLflow is heavy work.

### Test `test_flatten_nested_params`

```python
assert flatten({"train": {"C": 0.1, "max_iter": 500}, "seed": 1}) == {
    "train.C": 0.1,
    "train.max_iter": 500,
    "seed": 1,
}
```

If `flatten` breaks, the parameter names change in the UI (for example `train.C` is no longer there), and `list_runs.py` cannot find the C column.

### Test `test_check_server_fails_fast_when_server_is_down`

```python
with pytest.raises(SystemExit, match="not reachable"):
    check_server("http://127.0.0.1:1")
```

No service listens on port 1, so the connection is refused immediately. We expect a `SystemExit` with a text that contains `not reachable`; the option `match` checks the message text with a regex. What matters to the student is to see a clear message instead of waiting for minutes.

### Test `test_log_run_writes_params_metrics_and_artifacts`

```python
monkeypatch.chdir(tmp_path)
monkeypatch.setenv("MLFLOW_TRACKING_URI", f"sqlite:///{tmp_path}/mlflow.db")
```

This test really runs the whole logging path, but on a temporary SQLite database. It uses two pytest fixtures: `tmp_path` gives a unique temporary folder for this test, and `monkeypatch` changes the environment (the current folder and an environment variable) temporarily and restores it automatically after the test. So it does not touch the student's real project and `.env`. Changing the current folder keeps the files `metrics.json` and `mlruns` from being created in the real project.

```python
client = mlflow.MlflowClient()
run = client.get_run(run_id)
assert run.data.params["train.C"] == "0.5"
assert run.data.tags["data_md5"] == "unknown"
```

The class `MlflowClient` is for reading what was logged, and it takes the address from the same environment variable. MLflow stores all the parameters as strings, so the value is `"0.5"`, not the number `0.5`. The file `churn.csv.dvc` is not in the temporary folder, so the md5 is `"unknown"`.

```python
logged = client.search_logged_models(experiment_ids=[run.info.experiment_id])
assert [m.source_run_id for m in logged] == [run_id]
```

In MLflow 3 the model is not in the artifacts of the run; it is logged separately as a "logged model". There must be exactly one model, and its source is this run.

## File `Makefile`

```makefile
runs:
	uv run python scripts/list_runs.py
```

In this session the new target `runs` is added, which prints the table of runs. The `train` target is still `uv run dvc repro`, but now the evaluate stage also logs one run to MLflow every time, so the MLflow server must be running. The `test` target does not need the server. Reminder: recipe lines must start with a TAB.

## Questions to think about

- If `check_server` did not exist and the server was stopped, what would happen to `dvc repro` and to the result of the experiment?
- Why is `flatten` written recursively, and what would happen if the sections of `params.yaml` were nested three levels deep?
- What is the difference between the tests using a temporary SQLite database and using the real server on port 5050?
