# Session 8 Homework

Deadline: before Session 9 starts. Do all the work on a new branch and merge it into `main` with one Pull Request. Part 1 is optional, but parts 2 and 3 are required.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-8
```

```bash
set -a; source .env; set +a
```

The MLflow server must be running (`curl -s http://localhost:5050/health` must answer `OK`). For part 1, if you choose the API approach, keep `make serve` running in another terminal.

## 1. Optional: the batch inference pattern

An API is good for "one customer per request". Sometimes you must score a big file of customers at once (for example every night). Write the file `scripts/batch_predict.py` so that it:

- reads a CSV file of customers (for example `data/processed/test.csv` without the `churn` column)
- calculates the churn probability for every row
- writes the result to a new CSV (the input columns plus `churn_probability` and `churn`)

You have two ways; choose one:

| Way | Meaning |
| --- | --- |
| Load the model once | Like the API, the script loads the `@champion` model once and predicts all rows together |
| Call the API | The script sends a request to `/predict` for each row (or a group of rows) |

In three or four sentences, write which one you chose and why. Think about **latency** (the time to answer one request) and **throughput** (the number of rows per second), and write how many rows you scored and in how much time.

## 2. A test of your own

Add a new test to `tests/test_api.py`. Examples: a boundary value that must be accepted and a value just outside the boundary that must get `422` (for example the boundary of `tenure_months` or `support_calls`), or an invalid value for `internet_service`. Requirements:

- The test must run without a server (like the existing tests), and you must understand it.
- `ruff` and `pytest` must stay green.

```bash
uv run ruff check . && uv run ruff format --check . && uv run pytest -q tests/test_api.py
```

## 3. One paragraph

In one short paragraph (five to eight sentences), write:

- When `@champion` moves to a new version, what does the running API do, and what should happen instead?
- How do you think Kubernetes in Session 11 (for example with readiness and rollout) helps with this problem?

For your answer you may look again at the experiment in Step 4, but the text must be your own.

## 4. Commit and push

```bash
git add . && git commit -m "test: extra API test and homework 8"
```

```bash
git push -u origin feature/homework-8
```

Create a Pull Request in Gitea and merge it, then:

```bash
git switch main && git pull
```

## Send to the instructor

1. The output of this command (the API must be running):

```bash
~/mlops-lab/scripts/verify.sh s08
```

2. The result of `uv run pytest -q tests/test_api.py`
3. The text of the test you wrote and one sentence about what it checks
4. The paragraph from part 3
5. If you did part 1: the file `scripts/batch_predict.py`, the first few rows of the output CSV, and an explanation of your choice
