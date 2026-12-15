# Session 4 Homework

Deadline: before Session 5 starts. This homework has four tasks, plus a final commit and Pull Request step. Tasks 1, 3 and 4 go into `main` on one branch with one Pull Request. Task 2 (data version 3) stays on its own branch and is **not merged**, because Session 5 starts exactly from the version 2 data on `main` (metrics `0.7493` and `0.6991`).

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-4
```

```bash
set -a; source .env; set +a
```

SeaweedFS must be running (`docker compose ps` in the folder `~/mlops-lab/compose`). Edit files with VS Code or `nano`. Windows students run all commands inside WSL Ubuntu.

## 1. A "Data versioning" section in the README

In the project's `README.md`, write a section titled "Data versioning" that tells a new teammate:

- how to clone the project
- where and with which command to set the two secret values, only locally
- how to get the data and how to check that the data is correct (which command shows the md5, and which number to compare it with)

Write the commands in code blocks, and do not put the real secret in the text. To be sure it works, run these steps once in a fresh clone (for example in `~/work/churn-clone`) and check that they work.

## 2. Data version 3 (on a separate branch)

```bash
git switch main && git switch -c feature/data-v3
```

Create version 3 with a different seed (`make_dataset.py` has a `--seed` option; for example the value 7 and 5000 rows). Then, as in Step 4 of the lab: `dvc add`, `git add` on the pointer, commit, `dvc push`, `make train`, and a tag named `data-v3`. Push the branch and the tag, but do not create a Pull Request:

```bash
git push -u origin feature/data-v3 && git push origin data-v3
```

Write a three-row table in the README (versions 1, 2 and 3) with these columns: tag, number of rows, churn rate, shortened md5 (the first eight characters), roc_auc and f1. Get the numbers for version 3 by running it yourself. Write one sentence on why these three numbers should not be compared fairly with each other.

At the end, go back to your homework branch (it has data version 2) and run `dvc checkout`, then make sure `verify.sh s04` is still green:

```bash
git switch feature/homework-4 && uv run dvc checkout
```

> Write the README table on the branch `feature/homework-4` (not `feature/data-v3`).

## 3. Two new targets in the Makefile

Add two targets to the `Makefile` and also add their names to the `.PHONY` line (command lines start with a **TAB**, not spaces):

| Target | Purpose |
| --- | --- |
| `data-pull` | Gets the data from the remote (the command `dvc pull`) |
| `data-status` | Shows the state of the cache against the remote (the command `dvc status` with the cloud option) |

```bash
make data-status
```

Expected: a line that says `Cache and remote 'storage' are in sync.`

## 4. Deliberate failure

Create two errors on purpose and write the exact message of each in a table in the README (columns: What I did, Error message, What it means, Fix):

1. Break the port of `endpointurl` (for example, use a wrong number) and run `uv run dvc push`. Then fix it.
2. Delete one of the two `--local` values from `.dvc/config.local` (with `dvc remote modify --local storage --unset ...`) and run `uv run dvc pull`. Then set it again from `.env`.

If `dvc push` or `dvc pull` had nothing to do, run `rm -r .dvc/cache` once, only in this project, so that you can see the error. Be careful with the path.

## 5. Commit, push and Pull Request

```bash
git add README.md Makefile && git commit -m "docs: data versioning section, make targets, failure table"
```

```bash
git push -u origin feature/homework-4
```

Create a Pull Request in Gitea, merge it, and then run:

```bash
git switch main && git pull
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s04
```

2. The text of the "Data versioning" section and the two README tables
3. The output of `git tag -n1`
4. The link to the `feature/data-v3` branch in Gitea
5. One sentence: if `churn.csv.dvc` is in Git but you never ran `dvc push`, what does your teammate see after cloning and running `dvc pull`, and why?
