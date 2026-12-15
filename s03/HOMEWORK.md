# Session 3 Homework

Deadline: before Session 4 starts. All the work goes into `main` from a new branch, through one Pull Request.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-3
```

SeaweedFS must be running (in `~/mlops-lab/compose`, the command `docker compose ps` should show `healthy`).

## 1. The "Local storage" section in the README

In the project's `README.md`, add a section titled `Local storage` that lets a new teammate:

- start SeaweedFS,
- create the `.env` file from the example,
- create the two buckets `dvc` and `mlflow`.

Write the commands in the same order as the lab, and next to each command say in one sentence what it does. Also write one sentence about why `.env` is not in Git.

## 2. The `s3-ls` target in the Makefile

Add a target named `s3-ls` to the project's `Makefile` that prints the list of buckets. Hints:

- It must read the keys from `.env` (like `source` in the lab) and use `uv run aws` with `--endpoint-url`.
- In a Makefile every command starts with a Tab character, not spaces.
- A shell variable inside a Makefile is written with two dollar signs.
- Also add the target name to the `.PHONY` line.

Then check it:

```bash
make s3-ls
```

Expected: the same two buckets are printed.

## 3. Deliberate failure

Goal: learn to read the error message. Do not break your real `.env` file; set the variable only for that one command. First load `.env`:

```bash
set -a; source .env; set +a
```

Once with a wrong secret:

```bash
AWS_SECRET_ACCESS_KEY=wrong uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 ls
```

Once with a wrong port:

```bash
uv run aws --endpoint-url http://localhost:8334 s3 ls
```

In `README.md`, add a small table with three columns: command, error message, cause and fix. Write at least these two messages: `SignatureDoesNotMatch` and `Could not connect to the endpoint URL`. If you like, also add the Docker port-in-use error (`Bind for ... failed`).

## 4. Keep the environment healthy

Keep Docker and SeaweedFS healthy until Session 4. Session 4 uses the `dvc` bucket. Only `dvc` and `mlflow` should exist as buckets; if you created an extra bucket (for example with a wrong name), delete it.

```bash
set -a; source .env; set +a
```

```bash
uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 ls
```

## 5. Commit and push

```bash
git add README.md Makefile && git commit -m "docs: local storage section, s3-ls target, error table"
```

```bash
git push -u origin feature/homework-3
```

In Gitea, create a Pull Request and merge it, then:

```bash
git switch main && git pull
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s03
```

2. The output of `make s3-ls`
3. The text of the `Local storage` section and the error table from `README.md`
4. One sentence: after `docker compose down`, why is `churn.csv` still there, and what would have happened with `-v`?
5. One sentence: which part was less clear today, Docker or S3?
