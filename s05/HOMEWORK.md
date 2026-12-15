# Session 5 Homework

Deadline: before Session 6 starts. All the work goes into `main` on one new branch with one Pull Request.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-5
```

## 1. Add a new parameter

Choose one of the three options (or a parameter of your own, with the instructor's approval):

- **`train.class_weight`:** the value `balanced` or `null` for `LogisticRegression`. This parameter must reach `build_model`.
- **`train.solver`:** the optimization algorithm of `LogisticRegression` (for example `lbfgs` or `liblinear`).
- **A preprocessing parameter in the `data` section:** for example `data.drop_columns` (a list of columns removed from the features) or rounding `monthly_charges`, in `preprocess.py`.

Requirements:

- Put the parameter in `params.yaml` in the **right section**. Remember that `build_model(**p["train"])` sends every key under `train:` as an argument.
- Change the code so that the default value keeps the old behavior; that is, with the default value the metrics stay `roc_auc 0.7493` and `f1 0.701`.
- Check whether `dvc.yaml` needs a change for your parameter, and write the reason in your report. Hint: read `dvc.yaml` and see exactly which keys each stage has in `params`.
- After you change `params.yaml` and before `dvc repro`, run `uv run dvc status` once and see which stage is `changed`.

```bash
uv run dvc repro
```

```bash
uv run pytest -q && uv run ruff check . && uv run ruff format --check .
```

## 2. Run at least two experiments

With `dvc exp run -S ...`, try at least two different values of your new parameter. Between experiments, go back to the committed state (the go-back command is in Step 4 of the lab guide).

```bash
uv run dvc exp show --no-pager --only-changed --md --drop '^data/|^models/|^src/|Created'
```

## 3. Record the effect in the project README

Add a section named `Experiments` to the project `README.md` with a short table, one row for each value (including the base value), and a few sentences:

| Parameter and value | Stages that ran again | roc_auc | f1 |
| --- | --- | --- | --- |
| (base value) | — |  |  |
|  |  |  |  |
|  |  |  |  |

Below the table, write two or three sentences: which value you kept and why. Think about which metric was sensitive to this parameter, and whether comparing the numbers is fair (the test data must not have changed).

## 4. Keep one value, commit and push

Bring the best experiment into the working folder with `dvc exp apply`.

```bash
git add . && git commit -m "feat: add <parameter-name> to the pipeline"
```

```bash
uv run dvc push && git push -u origin feature/homework-5
```

Create a Pull Request in Gitea and merge it, then run:

```bash
git switch main && git pull && uv run dvc checkout
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s05
```

2. The output of `uv run dvc params diff v0.3.0` and `uv run dvc metrics diff v0.3.0`
3. The table of the `Experiments` section and the sentences below it
4. One sentence: after you changed your parameter, which stages ran again, and why?

## For Session 6

Keep the project healthy and on `main`; the next session continues from this same pipeline.
