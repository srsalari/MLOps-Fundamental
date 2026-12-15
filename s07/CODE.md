# Session 7 Code Walkthrough

In Session 6 every model training created a run in MLflow. In this session we decide which model is the "official" one that is used in production. For this we use the **Model Registry** and two **aliases**.

The files of this session:

- `churn/registry.py`: model registration, aliases, the evaluation gate and promotion. This is the most important file of the session.
- `scripts/predict_champion.py`: loads `models:/churn@champion` and predicts five rows.
- `scripts/shap_plot.py`: optional, a SHAP plot to explain the model.
- `tests/test_registry.py`: four tests (three gate tests and one full register-and-promote test).
- `Makefile`: the new targets `register`, `promote`, `models` and `predict`.

How it connects to other sessions: `registry.py` uses `churn/evaluate.py` (Session 6). In Session 8, `churn/api.py` reuses the same `connect` and `check_download_setting` and loads the `@champion` model from this same Registry.

The comments inside the files are short; this file explains everything in more detail.

---

## The big picture: challenger, gate, champion

Keep this picture in mind before you read the code:

```text
run (Session 6)  --register-->  version N of churn  +  @challenger
                                      |
                                   promote
                                      |
                              gate (rules in params.yaml)
                               /                 \
                          passed                failed
                  @champion moves to          @champion stays where it is
                      version N               (tag: gate=failed)
```

- An `alias` is a movable label on one version, like the `latest` label in Docker.
- The `@challenger` label means "a new model, not tested yet".
- The `@champion` label means "the model that is officially used".
- Promotion is only moving a label. No file is copied.
- We never write a version number in the code; we write only the alias name. So when the champion changes, other people's code (such as the API) does not need to change.

---

## File `churn/registry.py`

**What the file does:** It has three main jobs: `register` (register the model of a run and put `@challenger` on it), `promote` (check with the gate and move `@champion`) and `show` (print the table of versions).

**How to run** (from the project root):

```bash
make register RUN=1a2b3c4d
make promote
make models
```

The `RUN` value is the first 8 characters of the run ID that `make runs` prints.

**Input and output:** The input is the MLflow server and the `gate` section in `params.yaml`. The output is the model versions, tags and aliases in the Registry (inside the SQLite database of the MLflow server). The model files stay in `s3://mlflow/`.

### Constants

```python
MODEL_NAME = "churn"
# Alias names are plain strings; the code never hard-codes a version number.
CHALLENGER = "challenger"
CHAMPION = "champion"
```

A registered model has only one name (`churn`) and several versions (1, 2, 3, ...). Alias names are plain strings. The code never hard-codes a version number.

### Function `connect`

```python
def connect() -> MlflowClient:
    uri = tracking_uri()
    check_server(uri)  # fails early with a clear message if the server is down
    # Global setting: after this, mlflow.register_model / load_model use this server.
    mlflow.set_tracking_uri(uri)
    return MlflowClient()
```

This function first checks that the MLflow server is really up. If it is not, the program ends with a clear message and you do not see a long traceback. Then it sets the server address for all the `mlflow.*` functions. At the end it returns an `MlflowClient`, the object that works with the Registry (versions, aliases and tags).

### Function `check_download_setting` and the hang problem

```python
def check_download_setting() -> None:
    # .lower() so "False", "FALSE" and "false" are all accepted; missing -> "" -> error
    if os.environ.get("MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD", "").lower() != "false":
        # SystemExit (not Exception): in a script it stops the program and prints the message
        # without a long traceback, which is friendlier for a student.
        raise SystemExit(
            "MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false is not set: load_model would hang.\n"
            "Fix: set -a; source .env; set +a"
        )
```

This function is one of the most important lessons of the session. Here is the story:

1. When `mlflow.sklearn.load_model` downloads the model file from S3, the MLflow server gives the program a signed link (a presigned URL).
2. This link has the address `http://seaweedfs...`. This name is known only inside the Docker network.
3. From your laptop this address is not reachable, so the download **hangs forever without any error**. You only see the bar `Downloading artifacts: 0%`.
4. With `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false` the model is downloaded through the MLflow server itself (a proxy), and the problem is solved.

This hang was really seen while preparing the session: without the variable, the command showed only `0/7` after 60 seconds and was killed by a timeout.

We call this function **before every load_model**. The result is that instead of a hang you get a clear message. The variable is in the `.env` file and you load it into the terminal with this command:

```bash
set -a; source .env; set +a
```

Why `SystemExit` and not a normal `Exception`? In a script, `SystemExit` ends the program with that message and without a traceback. (In Session 8 you see that this choice has a subtle point in an API.)

### Function `find_run`

```python
    exp = client.get_experiment_by_name(EXPERIMENT)
    if exp is None:
        raise SystemExit(f"experiment '{EXPERIMENT}' not found: run the pipeline first")
    # List comprehension with a filter: keep only runs whose id starts with the prefix.
    # MLflow cannot search by "id starts with", so we fetch (up to 1000) and filter in Python.
    runs = [
        r
        for r in client.search_runs([exp.experiment_id], max_results=1000)
        if r.info.run_id.startswith(prefix)
    ]
    if len(runs) != 1:  # 0 = typo, 2+ = prefix too short: both are unsafe to guess
        raise SystemExit(f"expected 1 run starting with '{prefix}', found {len(runs)}")
    return runs[0]
```

The full run ID is 32 characters and hard to type. `make runs` shows only the first 8 characters, and we accept the same. MLflow has no "starts with" search, so we fetch up to a thousand runs and filter in Python.

If no run is found (a typo) or more than one is found (the prefix is too short), we do not guess; we stop with a clear message. Guessing is dangerous when registering models.

### Function `get_alias`

```python
    try:
        return client.get_model_version_by_alias(MODEL_NAME, alias)
    except MlflowException:
        return None
```

When the alias has not been created yet (for example the first time, when there is no `@champion`), MLflow raises a `MlflowException`. We turn it into `None` so that the rest of the code can say "we have no champion yet" with a simple `if`.

### Function `release_note`

```python
    m, p, t = run.data.metrics, run.data.params, run.data.tags
    # [:7] = short git hash; "unknown" is the fallback if MLflow could not read git
    commit = t.get("mlflow.source.git.commit", "unknown")[:7]
    return (
        f"LogisticRegression C={p.get('train.C')} threshold={p.get('eval.threshold')}. "
        f"roc_auc={m['roc_auc']} f1={m['f1']}. "
        f"data md5 {t.get('data_md5', 'unknown')[:8]}, git commit {commit}, "
        f"run {run.info.run_id[:8]}."
    )
```

This text is written as the description of the model version and is visible in the UI. Anyone can later see which hyperparameter, which metrics, which data (md5) and which Git commit this version was built with. This is full traceability: model, run, data, code.

### Function `register`

```python
    run = find_run(client, prefix)
    # MLflow 3 logs each trained model as a "logged model" with its own id; the run keeps
    # a list of its outputs, and the first one is our sklearn pipeline.
    model_id = run.outputs.model_outputs[0].model_id
    # Creates version N of 'churn' from that logged model (no re-upload of the files).
    mv = mlflow.register_model(f"models:/{model_id}", MODEL_NAME)
    client.update_model_version(MODEL_NAME, mv.version, description=release_note(run))
```

The registration steps:

1. First we find the run.
2. We take the model logged by that run. In MLflow 3 every trained model is a "logged model" with its own ID.
3. The `register_model` function creates the new version of `churn`. The numbers are automatically 1, 2, 3, ... and the files are not uploaded again.
4. We write the description on the version.

```python
    for key in ("roc_auc", "f1"):
        client.set_model_version_tag(MODEL_NAME, mv.version, key, run.data.metrics[key])
    client.set_model_version_tag(MODEL_NAME, mv.version, "train.C", run.data.params["train.C"])
    client.set_model_version_tag(MODEL_NAME, mv.version, "data_md5", run.data.tags["data_md5"])
    # If @challenger already pointed to an older version, it simply moves to this one.
    client.set_registered_model_alias(MODEL_NAME, CHALLENGER, mv.version)
```

Tags are searchable key/value strings on a version. We copy the numbers here too, so that `show` and `promote` can print them without opening the run. At the end `@challenger` goes to this version. If it was on an older version before, it simply moves.

Important point: `register` **never** changes `@champion`. Promotion is only the job of `promote`, and only after the gate.

### Function `gate`

```python
def gate(challenger: dict, champion: dict | None, rules: dict) -> list[str]:
    failed = []
    if challenger["roc_auc"] < rules["min_roc_auc"]:
        failed.append(f"roc_auc {challenger['roc_auc']} < min_roc_auc {rules['min_roc_auc']}")
    if challenger["f1"] < rules["min_f1"]:
        failed.append(f"f1 {challenger['f1']} < min_f1 {rules['min_f1']}")
    if champion is not None:  # the "no regression" rule only makes sense if a champion exists
        # round(..., 4): avoids float noise such as 0.7482999999 in the comparison
        floor = round(champion["roc_auc"] - rules["max_roc_auc_drop"], 4)
        if challenger["roc_auc"] < floor:
            failed.append(
                f"roc_auc {challenger['roc_auc']} < champion {champion['roc_auc']}"
                f" - max_roc_auc_drop {rules['max_roc_auc_drop']}"
            )
    return failed
```

This is the "quality gate". Its most important feature is that it **has no connection to MLflow**: it only compares a few numbers with the rules (a "pure function"). For this reason it is very easy to test without a server.

It has three rules, whose values are in the `gate` section of `params.yaml`:

1. Rule `min_roc_auc`: an absolute floor for roc_auc.
2. Rule `min_f1`: an absolute floor for f1.
3. Rule `max_roc_auc_drop`: if we have a champion, the roc_auc of the new model must not be lower than the champion's by more than this value. A small drop is acceptable, a big drop is not.

The output is a list of failure messages. An empty list means "passed". The gate checks every rule separately and returns **all** the errors, not only the first. The reason is that f1 may get better while roc_auc gets worse, and you need to know exactly what is broken.

The `round(..., 4)` is there so that floating-point error (such as `0.7482999999`) does not spoil the comparison.

### Functions `metrics_of` and `promote`

```python
def metrics_of(client: MlflowClient, mv) -> dict:
    return client.get_run(mv.run_id).data.metrics
```

We read the metric values from the run itself, not from the tag, because the run is the original source of truth.

```python
    chal = get_alias(client, CHALLENGER)
    if chal is None:
        raise SystemExit(f"no @{CHALLENGER} yet: make register RUN=<run id>")
    champ = get_alias(client, CHAMPION)  # None the first time
    # str(...) on both sides: versions can be int or str depending on the MLflow call
    if champ is not None and str(champ.version) == str(chal.version):
        print(f"version {chal.version} is already @{CHAMPION}")
        return True
```

The steps of `promote`:

1. We read the challenger version. If there is none, we give a clear error.
2. If this version is already the champion, we do nothing.
3. We print the metric values of the challenger and the current champion.
4. We run the `gate` function.
5. Only if it passed, we move `@champion`.

The reason for `str(...)` on both sides: in SQLite the version number is sometimes returned as `int` and sometimes as `str`. This was a real bug found while writing the test.

```python
    failed = gate(c_metrics, old, rules)
    # The verdict is stored on the version, so it is visible later in `make models` and the UI
    client.set_model_version_tag(MODEL_NAME, chal.version, "gate", "failed" if failed else "passed")
    if failed:
        for reason in failed:
            print(f"  FAIL {reason}")
        # a failed gate does NOT touch @champion: production keeps the old model
        print(f"gate FAILED: @{CHAMPION} stays on version {champ.version if champ else '-'}")
        return False
    # The actual promotion is just moving an alias: no files are copied.
    client.set_registered_model_alias(MODEL_NAME, CHAMPION, chal.version)
    print(f"gate passed: @{CHAMPION} -> version {chal.version}")
    return True
```

The gate result (`passed` or `failed`) is written as a tag on the version, so it is visible later in `make models` and the UI. When the gate rejects, `@champion` stays untouched and production keeps the previous model. The real promotion is only one line: moving the alias.

The return value is `True` or `False`. The `main` function turns `False` into exit code 1, so that `make promote` shows an error and CI can also detect a gate failure.

### Function `show`

```python
    # dict like {"champion": "2", "challenger": "3"}: alias name -> version number
    aliases = client.get_registered_model(MODEL_NAME).aliases
    # Format spec: >7 right-align in 7 chars, 8 = pad to 8 chars (left-aligned for strings)
    print(f"{'version':>7} {'run':8} {'C':>6} {'roc_auc':>7} {'f1':>6} {'gate':6}  aliases")
    # key=int(...): sort numerically (so version 10 comes after 9, not after 1)
    for mv in sorted(versions, key=lambda v: int(v.version)):
```

This is the output of `make models`: each row is one version, and the last column has the aliases of that version (for example `@champion`). The sorting uses `int(...)`, so it is numeric: version 10 comes after 9, not after 1.

### Function `main`

```python
    ap = argparse.ArgumentParser()
    # dest="cmd": the chosen sub-command name is saved in args.cmd; required=True: no default
    sub = ap.add_subparsers(dest="cmd", required=True)
    reg = sub.add_parser("register")
    reg.add_argument("--run", required=True, help="run id or its first 8 characters")
    pro = sub.add_parser("promote")
    pro.add_argument("--config", default="params.yaml")
    sub.add_parser("show")
```

It uses `argparse` with sub-commands (subparsers), like `git commit` and `git push`, which each have their own options. `promote` reads the `params.yaml` file with `yaml.safe_load` (without running arbitrary code) and takes the `["gate"]` section. If this section is not in `params.yaml`, you get the error `KeyError: 'gate'`. This happened when, after an experiment, `git restore params.yaml` deleted the uncommitted section. The fix: add the `gate` section and commit it **before** `dvc exp run`.

At the end of every run (even `show`) the table of versions is printed.

---

## File `scripts/predict_champion.py`

**What the file does:** It proves that the model registered with the alias `@champion` can be loaded by name only, without knowing the run ID or the version number, and can predict on real data.

**How to run** (after `make register` and `make promote`):

```bash
make predict
```

**Input and output:** The input is the MLflow server and the file `data/processed/test.csv`. The output is only printed on the screen (the model version, the load time, the names of the signature columns and the churn probability for 5 rows). No file is created.

```python
# Stop early with a clear message if the env variable that prevents the download hang is missing.
check_download_setting()
client = connect()
mv = client.get_model_version_by_alias(MODEL_NAME, CHAMPION)
uri = f"models:/{MODEL_NAME}@{CHAMPION}"  # e.g. models:/churn@champion
```

First we call the same hang guard, then we connect. The address `models:/churn@champion` means "the model `churn` with the alias named `champion`". We ask for the version only to print it.

```python
model = mlflow.sklearn.load_model(uri)
```

This line downloads the model files from S3 (through the MLflow server) and rebuilds the whole Pipeline. Because the preprocessing is inside this Pipeline, we can give it the raw columns directly.

```python
info = mlflow.models.get_model_info(uri)
print("signature inputs:", [c.name for c in info.signature.inputs])
```

The signature is the "input contract" of the model: the names and types of the columns the model was trained with. In Session 8 this same signature is used to build the API contract.

```python
X = pd.read_csv(OUT_DIR / "test.csv").drop(columns=[TARGET]).head(5)
# predict_proba returns [P(stay), P(churn)] per row; [:, 1] keeps the churn column.
print("churn probability:", model.predict_proba(X)[:, 1].round(4).tolist())
```

We remove the answer column (`churn`), because the model must not see the answer. `predict_proba` returns two numbers for each row, and `[:, 1]` keeps the churn probability column.

In Session 8 the API service does the same thing, except that it loads the model only once, when the server starts.

---

## File `scripts/shap_plot.py` (optional)

**What the file does:** It shows "explainability": which features have the most effect on the prediction? For every row and every feature, SHAP gives a number that shows how much that feature pushed the churn probability up or down. The beeswarm plot shows all these numbers in one picture.

**How to run:** This script needs the `shap` package, which is not one of the project's dependencies. Run it without changing `pyproject.toml`:

```bash
uv run --with shap==0.54.1 python scripts/shap_plot.py
```

**Input and output:** The input is the `@champion` model and `data/processed/test.csv`. The output is the file `shap_summary.png` in the current folder, and the same file is uploaded as an artifact to the run that trained the champion model (in the UI, the Artifacts tab).

```python
import matplotlib

# "Agg" = draw into files only, never open a window. Must be set BEFORE importing pyplot,
# which is why the imports below carry "noqa: E402" (ruff: import not at top of file).
matplotlib.use("Agg")
import matplotlib.pyplot as plt  # noqa: E402
```

The backend named `Agg` means "draw only into a file, do not open a window". It must be set before importing `pyplot`. That is why the later imports have `noqa: E402`, so that ruff does not complain.

```python
pre, clf = model.named_steps["pre"], model.named_steps["clf"]
Xt = pre.transform(X)  # raw columns -> numbers (scaled + one-hot), exactly what clf saw
names = pre.get_feature_names_out()  # readable names such as "num__tenure_months"
# LinearExplainer is the exact and fast SHAP method for linear models like LogisticRegression.
explainer = shap.LinearExplainer(clf, Xt)
values = explainer(Xt)  # one SHAP value per row and per feature
```

The model is a Pipeline with two named steps: `pre` (preprocessing) and `clf` (the LogisticRegression classifier). SHAP wants the numeric matrix and the classifier separately, so we open the Pipeline. `LinearExplainer` is the exact and fast SHAP method for linear models.

```python
shap.plots.beeswarm(values, show=False, max_display=12)
plt.tight_layout()  # avoid cut-off labels
plt.savefig("shap_summary.png", dpi=120)
# Attach the picture to the run that trained the champion model (it shows up in the MLflow UI).
client.log_artifact(mv.run_id, "shap_summary.png")
```

The option `show=False` means do not display, we save it ourselves. `max_display=12` shows only the twelve most important features. `log_artifact` adds the picture to the old run that built the model; this works on a finished run too.

---

## File `tests/test_registry.py`

**What the file does:** Four tests for `registry.py`. They run with `make test` and need no real MLflow server or Docker, so they also run in CI.

**How to run:**

```bash
make test
```

### Test rules

```python
# The same three rules as the `gate` section of params.yaml (values for the tests).
RULES = {"min_roc_auc": 0.745, "min_f1": 0.69, "max_roc_auc_drop": 0.001}
```

The same three rules as in `params.yaml`, here as a constant dict. Because `gate` is a pure function, testing it needs only numbers and rules.

### Three gate tests

```python
def test_gate_passes_first_model_above_the_floors():
    assert gate({"roc_auc": 0.7493, "f1": 0.701}, None, RULES) == []
```

The first model (with no champion) passes if it is above both floors (an empty list).

```python
def test_gate_blocks_low_roc_auc_even_if_f1_is_higher():
    failed = gate({"roc_auc": 0.7358, "f1": 0.718}, {"roc_auc": 0.7493, "f1": 0.701}, RULES)
    assert len(failed) == 2
    assert failed[0].startswith("roc_auc 0.7358 < min_roc_auc")
```

The main lesson of the gate: do not look at only one metric. This model has a better f1 but a weaker roc_auc. Two rules break (the roc_auc floor and the drop compared with the champion), so two messages are returned.

```python
    champion = {"roc_auc": 0.7493, "f1": 0.701}
    # 0.7493 - 0.001 = 0.7483 is the floor: 0.7489 is above it, 0.7480 is below it
    assert gate({"roc_auc": 0.7489, "f1": 0.7033}, champion, RULES) == []
    assert gate({"roc_auc": 0.7480, "f1": 0.7033}, champion, RULES) != []
```

A very small drop up to `max_roc_auc_drop` is acceptable, and a bigger drop is not. This test checks the exact boundary.

### Fixture `one_run`

```python
@pytest.fixture
def one_run(tmp_path, monkeypatch):
    # a throw-away SQLite tracking store + registry in tmp_path: no server needed
    monkeypatch.chdir(tmp_path)  # log_run reads/writes relative files (metrics.json...)
    monkeypatch.setenv("MLFLOW_TRACKING_URI", f"sqlite:///{tmp_path}/mlflow.db")
```

A fixture is code that prepares things before a test. `tmp_path` is a temporary folder that pytest creates and then deletes. `monkeypatch` lets us change the current folder and an environment variable only for this test, and they are restored automatically. The result: the tests do not touch your real data and MLflow, and they have a temporary Registry (SQLite) in the tmp folder.

```python
    # 600 synthetic rows (seed=1) are enough for a quick, deterministic model
    train, test = split(make(rows=600, seed=1), 0.25, 42)
    X = train.drop(columns=["churn"])
    model = build_model(X, **p["train"]).fit(X, train["churn"])  # **dict -> C=..., max_iter=...
```

With 600 synthetic rows we build a small, fast and repeatable model. The `**` sign turns a dict into named arguments.

### The full register and promote test

```python
    run_id, metrics = one_run
    client = MlflowClient()  # uses MLFLOW_TRACKING_URI set by the fixture (the temp SQLite)
    mv = register(client, run_id[:8])  # the same 8-character prefix a student types in `make`
    assert int(mv.version) == 1  # first registration in a fresh registry
    assert client.get_model_version_by_alias(MODEL_NAME, CHALLENGER).run_id == run_id

    # Rules that everything passes, so this test checks the alias move, not the numbers.
    easy = {"min_roc_auc": 0.0, "min_f1": 0.0, "max_roc_auc_drop": 0.001}
    assert promote(client, easy) is True
```

This test covers the whole path of the session: run, model version, challenger, gate, champion. We deliberately made the rules easy so that only the moving of the aliases is tested, not the numbers. At the end it also checks that the `gate` and `roc_auc` tags were written on the version. Because tags are always strings, they are compared with `str(metrics["roc_auc"])`.

---

## File `Makefile`

**What the file does:** Shortcuts for the project commands. In this session four new targets are added. (It replaces the Makefile of the previous session.)

```makefile
register:
	uv run python -m churn.registry register --run $(RUN)
```

Target `register`: registers the model of a run and puts `@challenger` on it. You give the `RUN` value when you run it: `make register RUN=1a2b3c4d`. If `RUN` is empty, `argparse` gives the error `expected one argument`.

```makefile
promote:
	uv run python -m churn.registry promote
```

Target `promote`: runs the gate on the challenger and, if it passes, moves `@champion`. If the gate rejects, the exit code is 1 and `make` shows an error.

```makefile
models:
	uv run python -m churn.registry show
```

Target `models`: prints the table of `churn` versions with metrics, the gate result and aliases.

```makefile
predict:
	uv run python scripts/predict_champion.py
```

Target `predict`: loads the `@champion` model and predicts 5 test rows.

The `.PHONY` line tells `make` that these names are not files and must always run. Note: the command lines inside each target must start with one TAB character, not spaces.

---

## Questions to think about

1. Why does `register` put only `@challenger`, and leave the job of putting `@champion` to `promote`? What would be the danger if one function did both?
2. Why is the `gate` function deliberately not connected to MLflow? What is the benefit of this choice for testing?
3. If `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD` is not set and the `check_download_setting` guard did not exist, what would a student see, and how long would it take them to understand the problem?
