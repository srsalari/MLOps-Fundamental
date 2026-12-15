# Session 6 Homework

Deadline: before Session 7 starts. All the work goes into `main` on one new branch with one Pull Request.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-6
```

```bash
set -a; source .env; set +a
```

The MLflow server must be running (`curl -s http://localhost:5050/health` answers `OK`).

## 1. Log two new metrics

Add the metrics `precision` and `recall` to the function `score` in `src/churn/evaluate.py` (from `sklearn.metrics`). Requirements:

- Both must be written to `metrics.json` and logged as metrics in MLflow (you do not need to change `log_run`; see why).
- They must be computed with the threshold `eval.threshold`, like `f1`.
- Update the test `test_evaluate_returns_metric_keys` in `tests/test_pipeline.py` with the new keys.
- `ruff` and `pytest` must stay green.

```bash
uv run ruff check . && uv run ruff format --check . && uv run pytest -q
```

Before you run, run `uv run dvc status` once and see which stage is `changed`.

```bash
uv run dvc repro
```

## 2. Create three comparable runs

Choose the parameter that you **added in the Session 5 homework** (like `train.class_weight` or `train.solver`), or `eval.threshold` if you do not have one. With `dvc exp run -S`, run at least three different values of it; between experiments, go back to the committed state (the go-back command is in Step 4 of the lab guide). The base value must also have a run.

```bash
make runs
```

In the UI (**Model training** mode, experiment `churn`), look at these three runs and the base run side by side with **Compare**.

## 3. Read the logged model from MLflow

Write a small script `scripts/predict_from_mlflow.py` that:

1. Loads the model of your best run (by `f1`) from MLflow. Hint: in the UI, on the run page, in the **Logged models** section, find the ID that starts with `m-`; and use the function `mlflow.sklearn.load_model` with the address `models:/<model-id>`;
2. Gives it the first five rows of `data/processed/test.csv` (without the column `churn`) and prints the probabilities.

If the run hangs without an error, read the Troubleshooting section of the lab guide and write the cause in your report.

## 4. A report in the project README

Add a section named `MLflow` to the project `README.md`:

| run (name in MLflow) | parameter value | roc_auc | f1 | precision | recall |
| --- | --- | --- | --- | --- | --- |
| (base) |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

Below the table, write three or four sentences: which run you think is better and why (do not rely on only one metric); and which files are stored on `s3://mlflow` for each run.

## 5. Commit and push

Bring the best experiment into the working folder with `dvc exp apply`.

```bash
git add . && git commit -m "feat: log precision/recall and compare runs in MLflow"
```

```bash
git push -u origin feature/homework-6
```

Create a Pull Request in Gitea and merge it, then run:

```bash
git switch main && git pull && uv run dvc checkout
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s06
```

2. The output of `make runs`
3. The table of the `MLflow` section and the sentences below it
4. The output of the script `predict_from_mlflow.py`
5. One sentence: why did some `dvc repro` or `dvc exp run` executions not create a new run in MLflow?
