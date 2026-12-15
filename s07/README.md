# Session 7 Lab — Model Registry and Promotion with an Evaluation Gate

In this lab you register the models you logged with MLflow in Session 6 in the **Model Registry** under the name `churn`, give the versions aliases (`@challenger` and `@champion`), and use an **evaluation gate** so that only a model that passes the metric thresholds becomes champion. At the end you load the champion model from your laptop with the address `models:/churn@champion`. The FastAPI service in Session 8 loads this same address.

Approximate time: 75 minutes.

## Before you start

1. Your Session 6 project must be healthy: `main` contains the tag `v0.4.0`, and the MLflow server has four runs in the `churn` experiment (you must not have run `docker compose down -v`).
2. Update the course repo and keep the path of this folder in a variable:

```bash
git -C ~/mlops-lab pull
```

```bash
K=~/mlops-lab/s07
```

3. Start the services:

```bash
cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow
```

```bash
curl -s http://localhost:5050/health
```

Expected: `OK`

All the following commands run in the `~/work/churn-mlops` folder unless said otherwise. If you close your terminal, run the `K=...` line and the `source` command from Step 1 again. Windows users run every command inside Ubuntu (WSL2), not PowerShell.

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| registered model | A "name" for a model in the Registry; we have one: `churn` |
| version | Each time you register a model, a new version (1, 2, 3, ...) is created; versions never change |
| alias | A movable label that points to **one** version, such as `@champion`; moving an alias means releasing |
| `@challenger` | The new version that wants to replace the champion |
| `@champion` | The version that services use |
| tag | A key/value label on a version (such as `roc_auc` or `gate=passed`) |
| description | The release note of the version |
| signature | The input and output contract of the model (names and types of columns), which was saved with the model in Session 6 |
| Stage | The old way (Staging/Production); it is "deprecated" in MLflow 3 and we do not use it |

This session's evaluation gate (in `params.yaml`):

| Rule | Value | Meaning |
| --- | --- | --- |
| `min_roc_auc` | 0.745 | The ranking quality of the model must not be lower than this |
| `min_f1` | 0.69 | The f1 at threshold 0.5 must not be lower than this |
| `max_roc_auc_drop` | 0.001 | The challenger may be worse than the current champion's roc_auc by at most this much |

## End result

- The `churn` model in the Registry with at least three versions
- One version that the gate rejected (`gate=failed`) and one version with `@champion` that passed the gate
- `models:/churn@champion` loaded from your laptop with `make predict`
- The code in Git with the release tag `v0.5.0`

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `churn/registry.py` | `src/churn/` | Model registration, aliases, evaluation gate and promotion |
| `scripts/predict_champion.py` | `scripts/` | Loads `models:/churn@champion` and predicts five rows |
| `scripts/shap_plot.py` | `scripts/` | Optional: a SHAP plot of the champion model, saved as an artifact |
| `tests/test_registry.py` | `tests/` | Four tests (gate and registration, no server needed) |
| `Makefile` | project root | New targets `register`, `promote`, `models` and `predict` |

Line-by-line explanation of this session's code: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — Starting state and the model signature (10 min)

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
git switch -c feature/model-registry
```

Add one line to the `.env` file so that the artifact download progress bar is not printed:

```bash
echo 'MLFLOW_ENABLE_ARTIFACTS_PROGRESS_BAR=false' >> .env
```

```bash
set -a; source .env; set +a
```

Check that the important variable from Session 6 is also there:

```bash
grep MLFLOW .env
```

Expected (four lines):

```
MLFLOW_TRACKING_URI=http://localhost:5050
MLFLOW_DISABLE_AGENT_HINT=1
MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false
MLFLOW_ENABLE_ARTIFACTS_PROGRESS_BAR=false
```

Look at the runs from Session 6:

```bash
make runs
```

Expected (the IDs are different on your machine, the numbers are not):

```
  run_id           name    C threshold  roc_auc     f1
e023cc9d   C=10 thr=0.5   10       0.5   0.7493 0.6987
3911915c    C=1 thr=0.5    1       0.5   0.7493 0.6991
2b4a0209 C=0.01 thr=0.5 0.01       0.5   0.7489 0.7033
cdd10d5f  C=0.1 thr=0.5  0.1       0.5   0.7493 0.7010
```

Write down the 8-character IDs of the `C=0.1` and `C=0.01` runs; you need them in the next steps.

Open `http://localhost:5050` in your browser, click **Model training**, then open the `churn` experiment and then the run `C=0.1 thr=0.5`. In the **Logged models** section click `model`, click the **Artifacts** tab and open the `MLmodel` file. Its `signature` section has six input columns with types (`double`, `string`, `long`) and one output. This is the signature that Session 8 uses to build the API contract. After you register the model in Step 2, you see the same thing as a table in the **Schema** section of the version page.

## Step 2 — First registration in the Registry (15 min)

Copy the ready-made files:

```bash
cp $K/churn/registry.py src/churn/ && cp $K/scripts/*.py scripts/ && cp $K/tests/test_registry.py tests/ && cp $K/Makefile .
```

> If you added another target to your own `Makefile`, add only the four new targets from the new file to it.

Add the gate rules to the end of `params.yaml`:

```bash
cat >> params.yaml <<'EOF'
gate:
  min_roc_auc: 0.745
  min_f1: 0.69
  max_roc_auc_drop: 0.001
EOF
```

No pipeline stage depends on the `gate` section:

```bash
uv run dvc status
```

Expected: `Data and pipelines are up to date.`

Code quality and tests:

```bash
uv run ruff check . && uv run ruff format --check .
```

```bash
uv run pytest -q
```

Expected: `10 passed` (in 25 to 45 seconds). Commit now. **Before every `dvc exp run`**, `params.yaml` must be in Git. Otherwise `git restore params.yaml` in Step 3 deletes the `gate` section:

```bash
git add src scripts tests params.yaml Makefile && git commit -m "feat: model registry with evaluation gate"
```

Now register the model from the `C=0.1` run (the same model as the `main` branch). Put your own ID in place of `cdd10d5f`:

```bash
make models
```

Expected: `no versions of 'churn' yet`

```bash
make register RUN=cdd10d5f
```

Expected (end of the output):

```
Successfully registered model 'churn'.
Created version '1' of model 'churn'.
registered churn version 1 from run cdd10d5f -> @challenger
version run           C roc_auc     f1 gate    aliases
      1 cdd10d5f    0.1  0.7493  0.701 -       @challenger
```

The line `Waiting up to 300 seconds for model version to finish creation` is only an information message.

In the UI go to `http://localhost:5050/#/models` (the **Registered Models** page). Click `churn`: the **Aliases** column shows `@ challenger` for version 1. Click **Version 1** and look at the **Description** (the automatic release note), the **Tags** and the **Schema**. Next to the version it says **Stage (deprecated): None**; Stages are the old way.

> The **Promote model** button on the version page does something else (it copies the version to another registered model). Do not click it; our promotion uses aliases.

## Step 3 — The evaluation gate: one fails, one passes (20 min)

### 3-1. The first champion

```bash
make promote
```

Expected:

```
challenger: version 1 roc_auc=0.7493 f1=0.701
champion:   none yet
gate passed: @champion -> version 1
version run           C roc_auc     f1 gate    aliases
      1 cdd10d5f    0.1  0.7493  0.701 passed  @challenger,@champion
```

There was no champion yet, so only the first two rules were checked. One version can have two aliases at the same time.

### 3-2. A weak model that looks good

Create an experiment with a very small `C`:

```bash
uv run dvc exp run -S train.C=0.0001
```

Expected in the middle of the output: `{'roc_auc': 0.7358, 'f1': 0.718}` and the line `mlflow: run ... logged`. Return the working folder to the committed state:

```bash
git restore params.yaml dvc.lock metrics.json && uv run dvc checkout
```

```bash
make runs
```

The first row is the new `C=0.0001` run. **Its f1 is the best of all** (0.7180). Write down its ID:

```bash
make register RUN=<run ID of C=0.0001>
```

Expected: `registered churn version 2 ... -> @challenger`. Now the gate:

```bash
make promote
```

Expected:

```
challenger: version 2 roc_auc=0.7358 f1=0.718
champion:   version 1 roc_auc=0.7493 f1=0.701
  FAIL roc_auc 0.7358 < min_roc_auc 0.745
  FAIL roc_auc 0.7358 < champion 0.7493 - max_roc_auc_drop 0.001
gate FAILED: @champion stays on version 1
make: *** [promote] Error 1
```

This error is **correct**: the gate worked. The `C=0.0001` model predicts "churn" for almost everyone. That is why f1 went up while roc_auc (the power to separate customers) went down. If the gate looked only at f1, this model would be released. Exit code 1 means that in the CI of Session 13 the pipeline also stops here.

### 3-3. A good model

Register the `C=0.01` run from Session 6 (use your own ID):

```bash
make register RUN=2b4a0209
```

```bash
make promote
```

Expected:

```
challenger: version 3 roc_auc=0.7489 f1=0.7033
champion:   version 1 roc_auc=0.7493 f1=0.701
gate passed: @champion -> version 3
version run           C roc_auc     f1 gate    aliases
      1 cdd10d5f    0.1  0.7493  0.701 passed  
      2 32f91ed4 0.0001  0.7358  0.718 failed  
      3 2b4a0209   0.01  0.7489 0.7033 passed  @challenger,@champion
```

The roc_auc drop is only 0.0004 (less than 0.001) and f1 got better. So `@champion` was removed from version 1 and moved to version 3. Refresh the `churn` page in the UI and look at the Tags and Aliases columns.

> Rollback is also just moving an alias: in the UI with the pencil icon next to the aliases, or in code with `set_registered_model_alias("churn", "champion", 1)`. Do not do this in this session.

## Step 4 — Load `models:/churn@champion` from your laptop (15 min)

```bash
make predict
```

Expected:

```
loaded models:/churn@champion (version 3, run 2b4a0209) in 1.8 s
signature inputs: ['tenure_months', 'monthly_charges', 'contract', 'internet_service', 'payment_method', 'support_calls']
churn probability: [0.4511, 0.599, 0.615, 0.4741, 0.6896]
```

The code has no version number; it knows only the alias. If version 4 becomes champion tomorrow, the same command loads the new model. The Session 8 service does exactly this.

Before loading, the script checks that the download variable is set correctly. See what happens without it (only in this terminal):

```bash
env -u MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD make predict
```

Expected:

```
MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false is not set: load_model would hang.
Fix: set -a; source .env; set +a
make: *** [predict] Error 1
```

Without this check, `load_model` hangs silently (the server returns an address like `http://seaweedfs:8333/...`, which only makes sense inside the Docker network).

### Optional — a SHAP plot (if you have time)

SHAP shows how much each feature pushes the prediction up or down. We do not add the `shap` package to the project; `uv` installs it just for this run (you need internet or an offline package):

```bash
uv run --with shap==0.54.1 python scripts/shap_plot.py
```

Expected (the first time it takes up to a minute, after that about 8 seconds):

```
shap_summary.png logged to run 2b4a0209 (version 3, @champion)
```

Open the `shap_summary.png` file and look at it in the UI on the **Artifacts** tab of the same run. The most important features are `monthly_charges` and `tenure_months`. Keep the file out of Git:

```bash
echo 'shap_summary.png' >> .gitignore
```

## Step 5 — Commit, Pull Request and review (15 min)

```bash
git status --short
```

Expected: empty (or only `.gitignore` if you did the optional part; commit it):

```bash
git add .gitignore && git commit -m "chore: ignore shap plot"
```

```bash
uv run dvc status
```

Expected: `Data and pipelines are up to date.` (There is nothing to `dvc push` in this session.)

```bash
git push -u origin feature/model-registry
```

Create a Pull Request in Gitea and write this in the description:

```
Model registry for churn with an evaluation gate (params.yaml: gate).
v1 C=0.1 passed, v2 C=0.0001 blocked (roc_auc 0.7358), v3 C=0.01 passed -> @champion.
models:/churn@champion loads from the laptop (make predict).
```

Review and merge it, then:

```bash
git switch main && git pull
```

```bash
git tag -a v0.5.0 -m "Session 7: model registry"
```

```bash
git push origin v0.5.0
```

---

## Definition of Done

```bash
~/mlops-lab/scripts/verify.sh s07
```

Expected:

```
[PASS] MLflow server answers at http://localhost:5050
[PASS] registered model 'churn' has at least 2 versions
       versions: 3
[PASS] alias @champion exists, passed the gate and has a release note
       @champion = version 3  roc_auc 0.7489  f1 0.7033
[PASS] the gate blocked at least one version (tag gate=failed)
[PASS] champion model files on the artifact store; .env has MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false
[PASS] registry.py, predict_champion.py, tests and params.yaml (gate) committed
[PASS] tag v0.5.0 exists locally and on Gitea
s07: 7/7 checks passed
```

Send the output to the instructor together with your homework. The homework is in [HOMEWORK.md](HOMEWORK.md).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `expected 1 run starting with 'cdd10d5f', found 0` | The run ID is wrong or was copied from another machine | Run `make runs` and use your own 8-character ID |
| `argument --run: expected one argument` | `make register` was run without `RUN=` | `make register RUN=<ID>` |
| `KeyError: 'gate'` in `make promote` | The `gate` section is not in `params.yaml` (usually deleted by `git restore params.yaml`) | Add the section again and commit it |
| `no @challenger yet` | No model has been registered yet | Run `make register RUN=...` first |
| `gate FAILED` and `make: *** [promote] Error 1` | The challenger was rejected by the gate | This is normal; the champion does not change. The reason is in the `FAIL` lines |
| `version 1 is already @champion` | The challenger is the same as the champion | Register a new version |
| `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false is not set` | `.env` is not loaded in this terminal or its line is missing | `set -a; source .env; set +a` |
| `load_model` hangs silently in your own code | The same variable as above is not set | Same fix; call the `check_download_setting()` check |
| `MLflow server not reachable at http://localhost:5050` | The server is down | `cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow` |
| `make runs` shows only a few runs, or the Registry is empty | `docker compose down -v` was run and the volume was deleted | `uv run dvc repro --force --single-item evaluate` and a few `dvc exp run` commands (Session 6 guide, Step 4) |
| `dvc exp run -S train.C=0.0001` did not create a new run (`is cached - skipping run`) | The same experiment was run before | Use the existing run from `make runs`, or add `--force` |
| The UI shows the GenAI page | Default view of MLflow 3.16 | Click **Model training**, or go directly to `http://localhost:5050/#/models` |
| The line `Waiting up to 300 seconds for model version to finish creation` | An information message from MLflow | Harmless |
| `pytest` takes 25 to 45 seconds | Registering models in the tests is slow | Normal |
| `uv run --with shap...` gives a download error | No internet or offline package | Skip the optional part |

Keep the Registry for the next session (do not run `docker compose down -v`). In Session 8 the FastAPI service loads the model `models:/churn@champion`.
