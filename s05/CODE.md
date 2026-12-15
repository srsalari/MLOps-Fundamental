# Session 5 Code Walkthrough

In this session, the Session 1 code becomes a three-stage pipeline that DVC runs. The files are: `churn/preprocess.py`, `churn/train.py`, `churn/evaluate.py`, `tests/test_pipeline.py`, `dvc.yaml`, `params.yaml` and `Makefile`. The comments inside the files are short; this file explains everything in more detail.

How this fits with other sessions: in Session 1 all the work was inside one `train.py`. Now there are three separate stages, so DVC can cache each stage on its own and run again only the stages that changed. You versioned the raw data with DVC in Session 4. In Session 6, `evaluate.py` is replaced by a version that also logs the result to MLflow.

Data flow: the file `data/raw/churn.csv` goes into the preprocess stage, its outputs (`train.csv` and `test.csv`) go into train and evaluate, and at the end `metrics.json` is created.

## File `src/churn/preprocess.py`

**What the file does:** The first stage. It reads the raw data and splits it into a training part (train) and a test part (test).

**How to run it:**

```bash
uv run python -m churn.preprocess
```

Usually the whole pipeline runs this stage for you with `make train`.

**Input and output:** The input is `params.yaml` (the keys `data.raw_path`, `data.test_size`, `data.seed`) and `data/raw/churn.csv`. The output is `data/processed/train.csv` and `data/processed/test.csv`.

### The constants `TARGET` and `OUT_DIR`

```python
TARGET = "churn"
OUT_DIR = pathlib.Path("data/processed")
```

The name of the target column and the output folder of this stage. The train and evaluate stages also import these constants from here, so they are defined in only one place. The folder name `data/processed` also appears in `dvc.yaml` (in the `outs` of the preprocess stage).

### The function `split`

```python
return train_test_split(df, test_size=test_size, random_state=seed, stratify=df[TARGET])
```

A random but repeatable split. The option `stratify` keeps the ratio of churned and retained customers the same in train and test. The option `random_state=seed` makes the split repeatable; without it every run would create different files, and DVC would think the data changed. Because `split` is written separately from `main`, the tests can call it directly without reading or writing files. The index of the original rows is kept.

### The function `main`

```python
OUT_DIR.mkdir(parents=True, exist_ok=True)
train.to_csv(OUT_DIR / "train.csv", index=False)
test.to_csv(OUT_DIR / "test.csv", index=False)
```

The option `parents=True` also creates the parent folder if it is missing, and `exist_ok=True` does not raise an error if the folder already exists. The option `index=False` does not write the row-number column into the file, so that no extra column reaches the model. Also, `yaml.safe_load` turns the YAML file into a dictionary; so `p["data"]["seed"]` means the key `seed` inside the section `data`.

## File `src/churn/train.py`

**What the file does:** The second stage. It trains the logistic regression model only on `data/processed/train.csv` and saves it in `models/model.joblib`.

**How to run it:**

```bash
uv run python -m churn.train
```

**Input and output:** The input is `train.csv` (the output of preprocess) and the `train` section of `params.yaml`. The output is `models/model.joblib`.

### The function `build_model`

```python
return Pipeline([("pre", pre), ("clf", LogisticRegression(C=C, max_iter=max_iter))])
```

This is the same function as in Session 1, unchanged. The model is a two-step Pipeline: the first step standardizes the numeric columns and one-hot encodes the text columns, and the second step is the classifier. Because the preprocessing is inside the model itself, in Session 8 the same transformations are applied automatically to the input at prediction time. The option `handle_unknown="ignore"` means a category that was not seen in training does not cause an error.

### The function `main`

```python
model = build_model(X, **p["train"]).fit(X, y)
```

The expression `**p["train"]` unpacks the dictionary `{"C": ..., "max_iter": ...}` into named arguments. The same section is also listed in `dvc.yaml` as the `params` of the train stage; so changing `C` runs only this stage and the next one again. Note that this stage sees only `train.csv` and never reads test.

## File `src/churn/evaluate.py`

**What the file does:** The third stage. It scores the saved model on `test.csv`, which the model has never seen, and writes `metrics.json`.

**How to run it:**

```bash
uv run python -m churn.evaluate
```

**Input and output:** The input is `models/model.joblib`, `data/processed/test.csv` and the key `eval.threshold` from `params.yaml`. The output is `metrics.json`.

### The function `score`

```python
proba = model.predict_proba(X)[:, 1]
return {
    "roc_auc": round(roc_auc_score(y, proba), 4),
    "f1": round(f1_score(y, proba > threshold), 4),
}
```

We report two metrics because each one tells something different. `roc_auc` works with the probabilities themselves and shows how well the model separates churned customers from retained ones. `f1` needs a hard 0/1 prediction, so the probability is compared with the threshold. The expression `[:, 1]` means only the second column, that is, the probability of class 1 (the customer churns). In Session 6 this same function stays unchanged in the new version of `evaluate.py`.

### The function `main`

```python
pathlib.Path("metrics.json").write_text(json.dumps(metrics, indent=2))
```

The value `indent=2` makes the JSON file readable, so its diff in git is easy to understand. This file is defined in `dvc.yaml` with `cache: false`, so it stays directly in git.

## File `tests/test_pipeline.py`

**What the file does:** It checks the logic of the three stages without running DVC and without reading or writing files, using only a small synthetic dataset in memory.

**How to run it:**

```bash
make test
```

### Test `test_split_sizes_and_no_overlap`

```python
train, test = split(df, test_size=0.2, seed=42)
assert len(train) == 400
assert len(test) == 100
assert set(train.index).isdisjoint(test.index)
```

If one row is in both train and test (data leakage), the model is tested on something it has already seen, and the evaluation number is optimistic and false. The function `isdisjoint` means the two sets have no common member. Because `split` keeps the index of the original rows, comparing the indexes finds any overlap.

### Test `test_split_is_reproducible`

```python
a, _ = split(df, 0.2, 42)
b, _ = split(df, 0.2, 42)
assert a.index.tolist() == b.index.tolist()
```

If the split is not repeatable, every `dvc repro` creates different files and the results cannot be compared. The sign `_` means we do not need the test part.

### Test `test_evaluate_returns_metric_keys`

```python
metrics = score(model, test, threshold=0.5)
assert set(metrics) == {"roc_auc", "f1"}
assert 0 <= metrics["roc_auc"] <= 1
```

This test runs the whole small training and evaluation path. If someone changes the name of a metric key, `dvc metrics show` and MLflow (Session 6) break; this test shows it early. The expression `0 <= x <= 1` in Python means both `0 <= x` and `x <= 1`.

## File `dvc.yaml`

**What the file does:** It defines the graph of the stages. Each stage has a command, inputs (`deps` and `params`) and outputs (`outs`). The command `dvc repro` runs only the stages whose inputs changed compared with `dvc.lock`.

```yaml
preprocess:
  cmd: uv run python -m churn.preprocess
  deps:
    - data/raw/churn.csv
    - src/churn/preprocess.py
  params:
    - data.test_size
    - data.seed
  outs:
    - data/processed
```

The `cmd` section is the command that DVC runs. The `deps` section lists files that make the stage run again if their content (hash) changes. The `params` section follows only these keys of `params.yaml`; so changing `C` does not run this stage. The `outs` section lists outputs that DVC caches and keeps out of git (they are added to `.gitignore`).

```yaml
train:
  cmd: uv run python -m churn.train
  deps:
    - data/processed/train.csv
    - src/churn/train.py
  params:
    - train
```

The output `train.csv` of the previous stage is the input of this stage; for this reason DVC works out the run order by itself. The section name without a key (`train`) means follow the whole section, both `C` and `max_iter`.

```yaml
metrics:
  - metrics.json:
      cache: false
```

The `metrics` section is the file of evaluation numbers, which you can view with `dvc metrics show` and `dvc metrics diff`. The option `cache: false` means DVC does not cache it and it stays directly in git, because the file is small and text-based, and we want to see its diff in git.

## File `params.yaml`

```yaml
train:
  # inverse regularization strength: smaller C = simpler, more careful model
  C: 1.0
```

All the parameters are in one place, with the same structure as in Session 1 but now in the project root (not in `configs/`). The `data` section contains the data path, the test share and the seed; the `train` section contains `C` and `max_iter`; and the `eval` section contains `threshold`. DVC reads the keys of the stages from this file.

## File `Makefile`

```makefile
train:
	uv run dvc repro
```

The `train` target is now handed over to DVC. Only the stages whose inputs changed run again, and the rest come from the cache. The `lint` target first runs `ruff check` (errors and style) and then `ruff format --check` (consistent formatting), and the `test` target runs the tests with pytest. Reminder: recipe lines must start with a TAB.

## Questions to think about

- If you change only `threshold` in `params.yaml`, which stages run again, and why?
- Why are `OUT_DIR` and `TARGET` defined in `preprocess.py`, and the other stages import them?
- If we remove `random_state` from `split`, how does DVC behave?
