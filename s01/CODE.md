# Session 1 Code Walkthrough

This session has four code and configuration files: `make_dataset.py` (generates synthetic data), `train.py` (trains the baseline model), `params.yaml` (settings) and `Makefile` (short commands). The comments inside the files are short; this file explains everything in more detail.

Connection to other sessions: in Session 4 the output of `make_dataset.py` is versioned with DVC. In Session 5 this same `train.py` is split into three stages. The `build_model` function does not change until Session 8.

## File `scripts/make_dataset.py`

**What the file does:** It builds a synthetic table of customers of an internet company. The target column is `churn`: 1 means the customer left, 0 means the customer stayed. Synthetic data has three advantages: it has no privacy problem, with a fixed seed all students see exactly the same numbers, and we can create drift on purpose.

**How to run it** (from the project root):

```bash
make data
uv run python scripts/make_dataset.py --rows 8000 --seed 42 --out data/raw/churn.csv
```

**Input and output:** The only input is the command-line arguments. The output is a CSV file (default `data/raw/churn.csv`).

### Function `make`

```python
def make(rows: int, seed: int, drift: bool = False) -> pd.DataFrame:
    rng = np.random.default_rng(seed)
```

This function builds the data only in memory and does not write a file, so tests can call it quickly. `rng` is the random number generator. With a fixed seed it always produces the same sequence of numbers. So two runs, or two students, get identical data (reproducible).

```python
contract = rng.choice(["month-to-month", "one-year", "two-year"], rows, p=[0.55, 0.25, 0.20])
tenure = rng.gamma(2.0, 12.0, rows).clip(1, 72).round()
charges = rng.normal(70, 20, rows).clip(18, 120).round(2)
```

One contract type is chosen for each customer; `p` is the probability of each option, and they add up to 1. The membership length (in months) comes from a gamma distribution, because it is always positive and skewed to the right (we have many new customers). `clip(1, 72)` keeps the value between 1 and 72, and `round()` turns it into a whole number. The monthly charge comes from a normal distribution with mean 70 and standard deviation 20.

```python
if drift:  # newer, more expensive, less loyal customers
    tenure = (tenure * 0.6).clip(1, 72).round()
    charges = (charges + 15).clip(18, 140).round(2)
```

If we pass `--drift`, the customer population changes: membership is 40% shorter and the charge is 15 units higher. In later sessions we use this to show data drift.

```python
logit = (
    -1.0
    - 0.05 * df.tenure_months
    + 0.03 * (df.monthly_charges - 70)
    + 1.2 * (df.contract == "month-to-month")
    + 0.35 * df.support_calls
    + 0.4 * (df.internet_service == "fiber")
)
df["churn"] = (rng.random(rows) < 1 / (1 + np.exp(-logit))).astype(int)
```

This is the heart of the file. `logit` is a "raw churn score", and each line is a business rule: longer membership lowers the risk, a charge above 70 raises the risk, and a month-to-month contract, support calls and fiber internet also raise the risk. The expression `(df.contract == "...")` is a True/False column that behaves like 1 or 0 when multiplied.

The sigmoid function `1 / (1 + exp(-logit))` turns any number into a probability between 0 and 1. Then we draw a random number between 0 and 1; if it is smaller than the probability, the customer churned. `astype(int)` turns True/False into 1/0.

### Block `if __name__ == "__main__"`

```python
ap.add_argument("--drift", action="store_true")
```

This block runs only when the file is run directly with python, not when tests import it. `action="store_true"` means the option takes no value; just writing `--drift` sets it to True. At the end, `to_csv(..., index=False)` writes the file without a row-number column.

## File `src/churn/train.py`

**What the file does:** It trains the first model of the project: a Logistic Regression that predicts the probability that a customer leaves. We call it the baseline model, meaning the simplest reasonable model that later models are compared with.

**How to run it:**

```bash
make train
```

**Input and output:** The inputs are the file `configs/params.yaml` and the data `data/raw/churn.csv`. The outputs are `models/model.joblib` (the whole pipeline, including preprocessing), `metrics.json` (the two numbers roc_auc and f1) and the metrics printed on screen.

### Constant `TARGET`

```python
TARGET = "churn"
```

The name of the target column is defined once here so that it is the same everywhere. Later files (tests and pipeline stages) import it.

### Function `build_model`

```python
num = X.select_dtypes("number").columns.tolist()
cat = [c for c in X.columns if c not in num]
pre = ColumnTransformer(
    [
        ("num", StandardScaler(), num),
        ("cat", OneHotEncoder(handle_unknown="ignore"), cat),
    ]
)
return Pipeline([("pre", pre), ("clf", LogisticRegression(C=C, max_iter=max_iter))])
```

This function only builds the model; training (`fit`) happens outside the function. Numeric columns are found from the dtype, and all the others count as categorical. `ColumnTransformer` gives each group its own transformation: `StandardScaler` makes the mean 0 and the standard deviation 1, and `OneHotEncoder` turns each category into a 0/1 column, because the model understands only numbers.

The option `handle_unknown="ignore"` means that if a category appears at prediction time that was not in training, it does not raise an error and sets all the columns of that group to zero (the Session 2 test checks exactly this).

The advantage of `Pipeline` is that the preprocessing is saved together with the model. When serving, exactly the same transformations run on new data, so "train/serve skew" errors do not happen. The parameter `C` is the inverse of the regularization strength: a smaller C means a simpler, more careful model. `max_iter` is the maximum number of iterations of the optimizer.

### Function `main`

```python
X_tr, X_te, y_tr, y_te = train_test_split(
    X, y, test_size=p["data"]["test_size"], random_state=p["data"]["seed"], stratify=y
)
```

We set aside part of the data (the test set), because a model must never be evaluated on data it was trained on. `random_state` makes the split reproducible. `stratify=y` keeps the ratio of 0s and 1s in both parts about equal to the whole data; without it, the test set might by chance contain too few or too many "churned" customers and the evaluation number would be skewed.

```python
model = build_model(X_tr, **p["train"]).fit(X_tr, y_tr)
proba = model.predict_proba(X_te)[:, 1]
```

The `**p["train"]` syntax unpacks the dictionary `{"C": 1.0, "max_iter": 500}` into named arguments. `fit` is called only on the training data. `predict_proba` gives two columns for each row (the probability of 0 and the probability of 1); we want the second column, the probability of churn.

```python
"roc_auc": round(roc_auc_score(y_te, proba), 4),
"f1": round(f1_score(y_te, proba > p["eval"]["threshold"]), 4),
```

We have two metrics because each one tells something different. ROC-AUC works with the probabilities themselves (no threshold) and shows how well the model separates churned from stayed customers. F1 needs a hard 0/1 prediction, so we compare the probability with a threshold. The threshold comes from `params.yaml`.

```python
joblib.dump(model, "models/model.joblib")
pathlib.Path("metrics.json").write_text(json.dumps(metrics, indent=2))
```

The `joblib` library saves the model on disk so it can be loaded later without training again. `indent=2` writes the JSON file in a readable way.

## File `configs/params.yaml`

```yaml
train:
  # inverse regularization strength: smaller C = simpler, more careful model
  C: 1.0
```

All adjustable numbers are here and the code reads them. This way, to try a different C you do not edit Python. The `data` section has the data path, `test_size` (the share of the test data) and `seed`. The `train` section contains `C` and `max_iter`, and the `eval` section contains `threshold` (the cutoff that turns a probability into a 0/1 prediction).

## File `Makefile`

```makefile
.PHONY: data train
```

`data` and `train` are names of tasks, not file names; `.PHONY` tells make to always run them. Every command line (recipe) must start with a TAB character, not spaces. `make data` runs the data-generation script, and `make train` runs the command `uv run python -m churn.train --config configs/params.yaml`.

## Questions to think about

- If we change the `seed` in `make`, what changes in the output and what does not?
- Why is evaluating the model on the same data it was trained on misleading?
- If we write `OneHotEncoder` without `handle_unknown="ignore"` and a new contract type appears, what happens?
