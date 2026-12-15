# Session 7 Homework

Deadline: before Session 8 starts. Do all the work on a new branch and merge it into `main` with one Pull Request.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-7
```

```bash
set -a; source .env; set +a
```

The MLflow server must be running (`curl -s http://localhost:5050/health` must answer `OK`).

## 1. A challenger from your own experiment

Look again at the parameter you used for the three runs in the Session 6 homework (`make runs`). Register your best run (best in your own judgment, not just by one metric) and run the gate:

```bash
make register RUN=<run ID>
```

```bash
make promote
```

Keep the result, whatever it was (pass or fail). If it fails, do **not** change the champion by hand.

## 2. Improve a gate rule

Change one of the rules in the `gate` section of `params.yaml`, or add a new rule to the `gate` function in `src/churn/registry.py` (for example a rule for `f1` compared with the champion, or, if you added `precision`/`recall` in the Session 6 homework, a rule for one of them). Requirements:

- For the new rule, write a test in `tests/test_registry.py` that checks one passing case and one failing case.
- `ruff` and `pytest` must stay green.

```bash
uv run ruff check . && uv run ruff format --check . && uv run pytest -q
```

In two or three sentences, write why this rule is needed and which model it keeps out that the current rules would not.

## 3. Release Note

Create a `RELEASE_NOTES.md` file in the project root with one section for the current champion. It must have at least these items:

| Item | Where to find it |
| --- | --- |
| Name and version (such as `churn` version 3) and the aliases | `make models` or the UI |
| What changed compared with the previous champion (parameters) | The version tags, the run page |
| The metrics and how they changed compared with the previous champion | The tags |
| The data (md5) and the code commit | The version Description, the `data_md5` tag |
| The gate result and the rules that were checked | The output of `make promote` |
| Known limitations (at least one) | Your own opinion |
| How to roll back if something goes wrong | Lab Step 3 |

Also write a shortened version of this note in the **Description** of the same version in the UI (the **Edit** button).

## 4. Commit and push

```bash
git add . && git commit -m "docs: release note and stricter evaluation gate"
```

```bash
git push -u origin feature/homework-7
```

Create a Pull Request in Gitea and merge it, then:

```bash
git switch main && git pull
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s07
```

2. The output of `make models`
3. The output of `make promote` from part 1
4. The text of `RELEASE_NOTES.md` and your sentences from part 2
5. One sentence: why does the Session 8 service load the model with `models:/churn@champion` and not with a version number?
