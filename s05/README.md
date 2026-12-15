# Session 5 Lab — DVC Pipelines and Reproducibility

In this lab you split the training code into three separate stages (`preprocess`, `train`, `evaluate`), connect them in `dvc.yaml`, and see that DVC re-runs only the stages whose inputs changed. Then you run and compare several experiments with different parameters.

Approximate time: 75 minutes.

## Before you start

1. Your Session 4 project must be healthy: the version 2 data is tracked with DVC, `main` contains the tag `v0.2.0`, and SeaweedFS is running.
2. Update the course repo and remember the path of this folder:

```bash
git -C ~/mlops-lab pull
```

```bash
K=~/mlops-lab/s05
```

3. Check that the project is healthy:

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
uv run dvc status
```

Expected: `Data and pipelines are up to date.`

```bash
uv run python -m churn.train --config configs/params.yaml
```

Expected: `{'roc_auc': 0.7493, 'f1': 0.6991}` (the number for data version 2).

All commands below run in the folder `~/work/churn-mlops`. If you closed your terminal, run the `K=...` line again.

Edit files with VS Code (`code .`) or `nano`.

## End result

- The three stages `preprocess`, `train` and `evaluate` in `dvc.yaml`, and the file `dvc.lock`, in Git
- `dvc repro` runs no stage when nothing changed
- Five experiments with `dvc exp run` and a comparison table
- The repo on Gitea with a merged Pull Request and the release tag `v0.3.0`, and the outputs on the remote

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `churn/preprocess.py` | `src/churn/` | Reads the raw data and splits it into train and test |
| `churn/train.py` | `src/churn/` | Trains the model on train (replaces the old file) |
| `churn/evaluate.py` | `src/churn/` | Scores test and writes `metrics.json` |
| `params.yaml` | project root | All the parameters (replaces `configs/params.yaml`) |
| `dvc.yaml` | project root | Defines the three stages and their dependencies |
| `Makefile` | project root | `make train` now runs `dvc repro` |
| `tests/test_pipeline.py` | `tests/` | Three tests for the data split and the metric |

Line-by-line explanation of this session's code: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — Branch and code refactor (15 min)

```bash
git switch -c feature/dvc-pipeline
```

The parameters file moves from `configs/` to the project root, because DVC reads the root `params.yaml` by default:

```bash
git rm -q configs/params.yaml && cp $K/params.yaml .
```

```bash
cp $K/churn/*.py src/churn/ && cp $K/dvc.yaml $K/Makefile . && cp $K/tests/test_pipeline.py tests/
```

> If you added the `lint` and `test` targets to the `Makefile` in the Session 2 homework, the new file already has them.

Open the `.gitignore` file and **delete** the line `metrics.json`. From now on `metrics.json` is the output of a DVC stage and must be in Git, so that you can compare the metrics of different commits. Keep the lines `models/`, `.env`, `.venv/` and `__pycache__/`.

Read the three files `src/churn/preprocess.py`, `train.py` and `evaluate.py`. Each one does one job, and reads only from `params.yaml` and from the files of the previous stage.

```bash
uv run ruff check . && uv run ruff format --check .
```

Expected: `All checks passed!` and `files already formatted`.

```bash
uv run pytest -q
```

Expected: all tests green; three more tests than in Session 2 (for example `7 passed`). The first run may take a few seconds.

```bash
git add .gitignore Makefile params.yaml src tests
```

```bash
git commit -m "refactor: split training into preprocess/train/evaluate modules"
```

You add `dvc.yaml` to Git in the next step.

## Step 2 — `dvc.yaml` and the first `dvc repro` (15 min)

Open the `dvc.yaml` file that you copied in Step 1. Each stage has four parts:

| Key | Meaning |
| --- | --- |
| `cmd` | The command that runs the stage |
| `deps` | Files that make the stage run again if they change |
| `params` | Keys of `params.yaml` that this stage reads (only these are counted) |
| `outs` / `metrics` | Outputs that DVC stores and tracks; `cache: false` means the file itself stays in Git |

Now look at the graph of the stages:

```bash
uv run dvc dag
```

Expected:

```
  +------------------------+ 
  | data/raw/churn.csv.dvc | 
  +------------------------+ 
               *             
               *             
               *             
        +------------+       
        | preprocess |       
        +------------+       
         **        **        
       **            **      
      *                **    
+-------+                *   
| train |              **    
+-------+            **      
         **        **        
           **    **          
             *  *            
         +----------+        
         | evaluate |        
         +----------+        
```

The raw data is the same `.dvc` file from Session 4, and now it is the root of the graph. The first run of the whole pipeline:

```bash
uv run dvc repro
```

Expected (summary):

```
'data/raw/churn.csv.dvc' didn't change, skipping
Running stage 'preprocess':
> uv run python -m churn.preprocess
preprocess: 6400 train rows, 1600 test rows
Generating lock file 'dvc.lock'
Updating lock file 'dvc.lock'

Running stage 'train':
> uv run python -m churn.train
train: fitted on 6400 rows with {'C': 1.0, 'max_iter': 500}
Updating lock file 'dvc.lock'

Running stage 'evaluate':
> uv run python -m churn.evaluate
{'roc_auc': 0.7493, 'f1': 0.6991}
Updating lock file 'dvc.lock'
```

The metric numbers must be the same as the output before you started: the pipeline did not change the result. `dvc.lock` was created; take a look at its beginning (the md5 of the files and the values of the parameters are recorded there):

```bash
head -22 dvc.lock
```

```bash
git status --short
```

Expected: `dvc.yaml`, `dvc.lock`, `metrics.json` and `data/.gitignore` are new files. The folders `data/processed` and `models` are **not** in this list.

```bash
git add dvc.yaml dvc.lock metrics.json data/.gitignore
```

```bash
git commit -m "feat: dvc pipeline preprocess/train/evaluate"
```

```bash
git tag s05-pipeline
```

This lightweight tag is used later to compare metrics.

## Step 3 — Smart runs (15 min)

**Experiment 1 — no change.**

```bash
uv run dvc repro
```

Expected:

```
'data/raw/churn.csv.dvc' didn't change, skipping
Stage 'preprocess' didn't change, skipping
Stage 'train' didn't change, skipping
Stage 'evaluate' didn't change, skipping
Data and pipelines are up to date.
```

**Experiment 2 — only the threshold.** In `params.yaml`, change the value of `threshold` from `0.5` to `0.35` and save. Before you run, ask what DVC sees:

```bash
uv run dvc status
```

```
evaluate:
	changed deps:
		params.yaml:
			modified:           eval.threshold
```

```bash
uv run dvc params diff
```

```
Path         Param           HEAD    workspace
params.yaml  eval.threshold  0.5     0.35
```

```bash
uv run dvc repro
```

Expected: the first two stages say `didn't change, skipping`, and only `evaluate` runs, with `{'roc_auc': 0.7493, 'f1': 0.7376}`.

```bash
uv run dvc metrics diff --all
```

```
Path          Metric    HEAD    workspace    Change
metrics.json  f1        0.6991  0.7376       0.0385
metrics.json  roc_auc   0.7493  0.7493       0.0
```

`roc_auc` did not move (it does not depend on the threshold), and `f1` went up. Without `--all` you see only the rows that changed.

Now go back to the committed state:

```bash
git restore params.yaml dvc.lock metrics.json
```

```bash
uv run dvc status
```

Expected: `Data and pipelines are up to date.`

**Experiment 3 — delete the outputs.** DVC brings back missing outputs from the cache without running the stage again:

```bash
rm -rf data/processed models
```

```bash
uv run dvc repro
```

Expected:

```
'data/raw/churn.csv.dvc' didn't change, skipping
Stage 'preprocess' is cached - skipping run, checking out outputs

Stage 'train' is cached - skipping run, checking out outputs

Stage 'evaluate' didn't change, skipping
```

Look at the phrase `cached - skipping run`: no code ran, the files came back from the cache.

| Change | Stages that run again |
| --- | --- |
| None | None |
| `eval.threshold` | `evaluate` |
| `train.C` | `train` and `evaluate` |
| `data.test_size` | All three |
| Editing `src/churn/train.py` | `train` and `evaluate` |

## Step 4 — Experiments (20 min)

`dvc exp run` changes a parameter temporarily, runs the pipeline, and records the result without a commit.

> **Important trap:** the result of each experiment is applied to your working folder, and the next experiment starts from **that state**, not from the commit. If you do not go back to the committed state after each experiment, the parameters pile up on top of each other. After each experiment, run this command:

```bash
git restore params.yaml dvc.lock metrics.json && uv run dvc checkout
```

The first experiment:

```bash
uv run dvc exp run -S train.C=0.1
```

Expected (summary; the experiment name in your run is different):

```
Reproducing experiment 'blown-pith'
'data/raw/churn.csv.dvc' didn't change, skipping
Stage 'preprocess' didn't change, skipping
Running stage 'train':
train: fitted on 6400 rows with {'C': 0.1, 'max_iter': 500}
Running stage 'evaluate':
{'roc_auc': 0.7493, 'f1': 0.701}

Ran experiment(s): blown-pith
Experiment results have been applied to your workspace.
```

`preprocess` was skipped, because it has nothing to do with `train.C`. Go back to the starting state:

```bash
git restore params.yaml dvc.lock metrics.json && uv run dvc checkout
```

Four more experiments, each one after the go-back command:

```bash
uv run dvc exp run -S train.C=0.01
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

```bash
uv run dvc exp run -S eval.threshold=0.4
```

```bash
git restore params.yaml dvc.lock metrics.json && uv run dvc checkout
```

The last experiment changes the test data, so all three stages run again:

```bash
uv run dvc exp run -S data.test_size=0.3
```

```bash
git restore params.yaml dvc.lock metrics.json && uv run dvc checkout
```

The comparison table:

```bash
uv run dvc exp show --no-pager --only-changed --md --drop '^data/|^models/|^src/|Created'
```

Expected (the experiment names and hashes in your run are different, the numbers are not):

```
| Experiment               | roc_auc   | f1     | data.test_size   | train.C   | eval.threshold   |
|--------------------------|-----------|--------|------------------|-----------|------------------|
| workspace                | 0.7493    | 0.6991 | 0.2              | 1         | 0.5              |
| s05-pipeline             | 0.7493    | 0.6991 | 0.2              | 1         | 0.5              |
| ├── 33e9092 [coxal-aril] | 0.7373    | 0.6917 | 0.3              | 1         | 0.5              |
| ├── 61f2d6e [aural-size] | 0.7493    | 0.7319 | 0.2              | 1         | 0.4              |
| ├── d414572 [compo-sand] | 0.7493    | 0.6987 | 0.2              | 10        | 0.5              |
| ├── b95c605 [lying-darg] | 0.7489    | 0.7033 | 0.2              | 0.01      | 0.5              |
| └── 57879fe [muggy-coof] | 0.7493    | 0.701  | 0.2              | 0.1       | 0.5              |
```

Without `--md` the table has more colors, but if your terminal window is narrow, the columns are cut off with `…`.

Read three things from the table:

- `train.C` from 0.01 to 10 hardly changed `roc_auc` (0.7489 to 0.7493). The model is not sensitive to this parameter.
- `f1` went from 0.6991 to 0.7319 with the threshold 0.4, but `roc_auc` stayed the same. The threshold did not make the model better; it only moved the operating point.
- The experiment `data.test_size=0.3` has a lower `roc_auc` (0.7373), but it is **not comparable** with the others: the test data changed.

Bring one of the experiments into the working folder. Take the experiment name for `train.C=0.1` from the Experiment column of your own table (use it in place of `NAME`):

```bash
uv run dvc exp apply NAME
```

```bash
uv run dvc params diff
```

```
Path         Param    HEAD    workspace
params.yaml  train.C  1.0     0.1
```

```bash
uv run dvc metrics diff
```

```
Path          Metric    HEAD    workspace    Change
metrics.json  f1        0.6991  0.701        0.0019
```

## Step 5 — Commit, push and check (10 min)

```bash
git add params.yaml dvc.lock metrics.json
```

```bash
git commit -m "feat: tune train.C to 0.1 (f1 0.6991 -> 0.701)"
```

Send the outputs of the stages (`data/processed` and `models/model.joblib`) to the remote:

```bash
uv run dvc push
```

Expected: `4 files pushed` (the two files train and test, the listing of the `data/processed` folder, and the model). You pushed the raw data in Session 4.

```bash
uv run dvc status --cloud
```

Expected: `Cache and remote 'storage' are in sync.`

```bash
git push -u origin feature/dvc-pipeline
```

In Gitea, create a Pull Request. In the description, put the before and after metric table:

```
Split train.py into preprocess/train/evaluate stages (dvc.yaml).
train.C 1.0 -> 0.1: roc_auc 0.7493 -> 0.7493, f1 0.6991 -> 0.701.
```

Review and merge it, then run:

```bash
git switch main && git pull
```

```bash
uv run dvc checkout
```

```bash
git tag -a v0.3.0 -m "Session 5: DVC pipeline"
```

```bash
git push origin v0.3.0
```

```bash
uv run dvc repro
```

Expected: all stages say `didn't change, skipping`.

---

## Definition of Done

```bash
~/mlops-lab/scripts/verify.sh s05
```

Expected:

```
[PASS] dvc.yaml has the stages preprocess, train and evaluate
[PASS] dvc.yaml, dvc.lock and params.yaml are committed in Git
[PASS] dvc status: pipeline is up to date (nothing to re-run)
[PASS] metrics.json is tracked, has roc_auc and f1, dvc metrics/params work
[PASS] dvc push done: local cache and remote 'storage' are in sync
[PASS] tag v0.3.0 exists locally and on Gitea
s05: 6/6 checks passed
```

Send the output of this command to the instructor together with your homework. The homework is in [HOMEWORK.md](HOMEWORK.md).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `ERROR: failed to reproduce 'train': failed to run: uv run python -m churn.train, exited with 1` | The stage command itself failed; the cause is in the Traceback **above** this line | Read the Traceback, fix the code or the parameter, then run `uv run dvc repro` again |
| `TypeError: build_model() got an unexpected keyword argument 'max_itr'` | A typo in a key under `train:` in `params.yaml` | The keys must be exactly `C` and `max_iter` |
| `ModuleNotFoundError: No module named 'joblibb'` or `No module named churn.evaluate` | A typo in an import, or the stage file was not copied to `src/churn/` | Look at `ls src/churn`; redo Step 1 |
| `ERROR: failed to reproduce 'preprocess': output 'data/processed' is already tracked by SCM (e.g. Git)` | The files in `data/processed` went into Git (for example with `git add -f`) | `git rm -r --cached data/processed` and commit; then `uv run dvc repro` |
| `'./dvc.yaml' validation failed: ... extra keys not allowed, in stages -> preprocess -> dep` | A wrong key in `dvc.yaml` (it must be `deps`) or wrong indentation | Look at the line number in the message; use spaces, not Tab |
| `DVC failed to load some metrics for following revisions: 'HEAD'` | `metrics.json` is not in Git, because it is still in `.gitignore` | Delete the `metrics.json` line from `.gitignore` and run `git add metrics.json` |
| `The following paths are ignored by one of your .gitignore files: metrics.json` | The same cause as above, shown during `git add` | Delete the `metrics.json` line from `.gitignore` |
| After a clone or switch, `dvc status` or `dvc repro` runs all the stages again; verify says "not committed" | The file `dvc.lock` or `params.yaml` is not committed | `git add dvc.lock params.yaml && git commit`; look at `git status --short` |
| `changed outs: deleted: models/model.joblib` in `dvc status` | The output file was deleted | `uv run dvc checkout` (or `dvc repro`) brings it back from the cache |
| `Could not override 'train.CC'. ... Key 'CC' is not in struct` | The key in `-S` is wrong | Compare the key name with `params.yaml`: `train.C` |
| The next experiment gives a strange number; `params.yaml` has the parameter of the previous experiment | The result of the previous experiment stayed in the working folder | `git restore params.yaml dvc.lock metrics.json && uv run dvc checkout` |
| `missing data 'source': data/raw/churn.csv` | The raw data is not in this folder (fresh clone, or deleted) | `uv run dvc pull` |
| `Stage 'x' didn't change` but you changed a file | That file is not in `deps` or `params` of that stage | Add it to `dvc.yaml` |
| `Could not connect to the endpoint URL` or `Forbidden (403)` during `dvc push` | SeaweedFS is stopped, or the keys are missing in `.dvc/config.local` | The same fixes as in the Session 4 troubleshooting |
| `ruff format --check` rejects the files | The format of the copied file differs from your settings | `uv run ruff format .` |

`dvc repro --force` runs all the stages unconditionally. Use it only for debugging; it does not replace fixing `deps`.
