# Session 2 Code Walkthrough

In this session four files are added to the project: `test_data.py` and `test_train.py` (automated tests with pytest), `pyproject-snippet.toml` (ruff and pytest settings) and `.pre-commit-config.yaml` (hooks that run before commit and push). The comments inside the files are short; this file explains everything in more detail.

Connection to other sessions: the tests work on the code you wrote in Session 1 (`make` and `build_model`). In Session 5 pipeline tests are added next to these, and in Session 6 tracking tests.

## File `tests/test_data.py`

**What the file does:** It automatically checks two important properties of the data: the table structure (schema) is correct, and the data generation is reproducible.

**How to run it:**

```bash
uv run pytest -q
```

(You add a `make test` shortcut for this command in the homework.)

This command is equivalent to `uv run pytest -q`. The same tests also run later in pre-commit (at push time) and in CI. If someone breaks the `make` function, it is found before the code is merged.

### Import of `make_dataset`

```python
from make_dataset import make
```

This import works because we have the setting `pythonpath = ["scripts"]` in `pyproject.toml`, and pytest adds the `scripts` folder to the import path.

### Constant `EXPECTED_COLUMNS`

```python
EXPECTED_COLUMNS = {
    "tenure_months",
    "monthly_charges",
    "contract",
    "internet_service",
    "payment_method",
    "support_calls",
    "churn",
}
```

The set of columns we expect. A `set` has no order, so the order of the columns does not matter.

### Test `test_dataset_schema`

```python
df = make(rows=200, seed=1)
assert set(df.columns) == EXPECTED_COLUMNS
assert len(df) == 200
assert set(df["churn"].unique()) <= {0, 1}
```

If someone removes a column or renames it, the model and later services that expect these names will break. This test warns you earlier. The `<=` sign between two sets means "is a subset of"; the target column can contain only 0 and 1.

### Test `test_dataset_is_reproducible`

```python
pd.testing.assert_frame_equal(make(200, seed=42), make(200, seed=42))
```

If the seed is the same, the data must be exactly the same. Without this property two students or two runs get different numbers, and comparing models becomes meaningless. The function `assert_frame_equal` compares two tables cell by cell and gives a precise message if there is a difference. The `==` operator on a DataFrame returns a table, not a single True/False.

## File `tests/test_train.py`

**What the file does:** It tests the model. It has one ready-made test, and you write the fourth test of the project (unknown category) yourself in the lab.

**How to run it:**

```bash
uv run pytest -q
```

### Helper function `_xy`

```python
def _xy(rows=400, seed=1):
    df = make(rows, seed)
    return df.drop(columns=[TARGET]), df[TARGET]
```

A helper function that builds a small dataset and returns `(X, y)`. pytest runs only functions whose names start with `test_`; so this function (with an underscore at the start of its name) is not run as a test.

### Test `test_model_trains_and_predicts_probabilities`

```python
model = build_model(X, C=1.0, max_iter=200).fit(X, y)
proba = model.predict_proba(X)[:, 1]
assert len(proba) == len(X)
assert ((proba >= 0) & (proba <= 1)).all()
```

The minimum we expect from the model is that it trains without errors and gives one probability for each row. The second column of `predict_proba` is the probability of churn. The condition is checked on each element of the array separately, and `.all()` asks "are all of them True?". If a probability is outside the range 0 to 1, something in the pipeline is broken.

### The TODO task

```python
# TODO (Lab 2, step 3): write the 4th test yourself.
```

In the lab you write a test named `test_unseen_category_does_not_crash`: a customer with a contract type that the model did not see in training (for example `"weekly"`) must not make `predict()` crash. The reason is `handle_unknown="ignore"` in `build_model` from Session 1.

## File `pyproject-snippet.toml`

**What the file does:** You add this snippet to the end of your project's `pyproject.toml`. The `pyproject.toml` file holds the central settings of a Python project, and the tools (ruff and pytest) read their settings from it.

```toml
[tool.ruff]
line-length = 100
src = ["src", "scripts", "tests"]
```

The maximum length of each line is 100 characters (rule E501 and `ruff format` both use this number). The `src` list holds the folders that contain our own code; ruff uses it to know which imports come from our project (first-party) and sorts them separately from external libraries.

```toml
[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP"]
```

The enabled rule groups: `E` pycodestyle style (such as line length), `F` pyflakes errors (such as an unused import), `I` sorted imports, `B` suspicious patterns from flake8-bugbear, and `UP` old-style Python syntax that should be modernized.

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["scripts"]
```

pytest looks for `test_*.py` files only in the `tests` folder. The `scripts` folder is added to the import path so that tests can write `from make_dataset import make`.

## File `.pre-commit-config.yaml`

**What the file does:** It defines the hooks: small programs that pre-commit runs automatically before `git commit` (and for pytest, before `git push`). If one fails, the commit does not happen. Usually hooks are downloaded from online repositories; here they are all `repo: local`, which means they use tools we installed with uv, so no internet is needed.

**How to run it:** After installation it runs automatically on `git commit`. To run it manually on all files, use this command:

```bash
uv run pre-commit run --all-files
```

### Hooks 1 and 2: ruff

```yaml
- id: ruff-check
  name: ruff (lint)
  entry: uv run ruff check --fix
  language: system
  types: [python]
```

This hook checks code quality with ruff. The `--fix` option fixes simple errors (such as an extra import) by itself; in that case the commit is rejected so that you `git add` the fixed file again. `language: system` means run the command directly from the uv environment and do not install anything separately. `types: [python]` means run only on staged Python files. The second hook (`ruff-format`) makes the code format consistent.

### Hook 3: forbid `.env` files

```yaml
- id: no-env-files
  name: block .env files
  entry: ".env files must never be committed"
  language: fail
  files: '(^|/)\.env$'
```

A `.env` file holds keys and passwords and must never be committed. `language: fail` always fails, and `entry` is the message it prints. So any file that matches the `files` pattern (any file named `.env`) makes the commit fail.

### Hook 4: find secrets in code

```yaml
- id: no-secrets
  name: block hard-coded secrets
  language: pygrep
  types: [text]
```

`language: pygrep` means `entry` is a Python regex, and if it matches in any text file, the hook fails. This regex looks for a name such as secret, password, token or access_key followed by `=` or `:` and a value of at least 12 characters. `(?i)` means upper and lower case do not matter. The file `uv.lock` (it has long hashes) and this config file itself are excluded from the check.

### Hook 5: pytest at push time

```yaml
- id: pytest
  name: pytest (unit tests)
  entry: uv run pytest -q
  language: system
  pass_filenames: false
  stages: [pre-push]
```

The tests run only at the `pre-push` stage, not on every commit, because they are slower. `pass_filenames: false` means the file names are not passed to pytest, so all tests run.

## Questions to think about

- If the `make` function did not use `seed`, which test in `test_data.py` would sometimes or always fail?
- Why is the pytest hook on `pre-push` and not on `pre-commit`?
- Write one example of text that the `no-secrets` hook would catch and one that it would not.
