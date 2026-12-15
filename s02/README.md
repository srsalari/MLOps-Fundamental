# Session 2 Lab — Git for ML and Code Quality

In this lab you put the Session 1 project on a Git server (Gitea), work with branches and Pull Requests, write tests, and install guards that stop messy code and secrets from being committed.

Approximate time: 75 minutes.

## Before you start

1. You have completed the [Session 2 setup](SETUP.md) (Docker and tools).
2. Your Session 1 project works:

```bash
cd ~/work/churn-mlops && make train
```

Expected: `{'roc_auc': 0.802, 'f1': 0.5969}`

3. Update the course repo and keep the path of this folder in a variable:

```bash
git -C ~/mlops-lab pull
```

```bash
K=~/mlops-lab/s02
```

All later commands run in your project folder `~/work/churn-mlops`, unless stated otherwise. If you close the terminal and open it again, run the `K=...` line again.

Edit files with VS Code (`code .`) or `nano`, not TextEdit or Notepad.

## End result

- The `churn-mlops` repo on Gitea, with two merged Pull Requests and the version tag `v0.1.0`
- Four passing tests
- Hooks that reject env files and keys hard-coded in code

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `pyproject-snippet.toml` | End of `pyproject.toml` | ruff and pytest settings |
| `test_data.py` | `tests/` | Two tests for the data |
| `test_train.py` | `tests/` | One test for the model; you write the fourth test yourself |
| `.pre-commit-config.yaml` | Project root | Offline hooks (visible with `ls -a`) |

Line-by-line explanation of this session's code: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

The slides give the path of the ready-made files as `~/mlops-lab/starter/s02`; in this repo the same files are in `~/mlops-lab/s02`.

---

## Step 0 — Session 1 homework on a branch (10 min)

If you already did the homework and committed it, go to Step 1.

> **Check this first.** The files in the `s01` folder of the course repo already have the `eval` block. If you built your project by copying those files, there is nothing left to change in this step, and adding `eval:` again breaks the YAML file (duplicate key).
>
> ```bash
> grep -n "eval" configs/params.yaml
> ```
>
> If the output shows an `eval:` line:
>
> 1. Skip Step 0 completely. Just make sure everything is committed on `main` (the output of `git status --short` is empty).
> 2. In Step 1, do not run the push of the `feature/eval-threshold` branch; the push of `main` is enough.
> 3. In Step 2, skip the Pull Request part and only create the tag. You create your first Pull Request in Step 6.
>
> If the output was empty, do Step 0 as shown below.

```bash
git switch -c feature/eval-threshold
```

Add these two lines to the **end** of `configs/params.yaml` (the second line is indented with two spaces, not a Tab):

```yaml
eval:
  threshold: 0.5
```

In `src/churn/train.py`, change `proba > 0.5` to this:

```python
proba > p["eval"]["threshold"]
```

```bash
make train
```

Expected: the same numbers as before.

```bash
git status --short
```

```bash
git add configs/params.yaml src/churn/train.py
```

```bash
git commit -m "feat: read decision threshold from eval config"
```

```bash
git log --oneline --all
```

You should see **two** commits. If you see only one, the commit did not happen; read the output of `git commit`.

## Step 1 — Gitea and the first push (15 min)

Start Gitea:

```bash
cd ~/mlops-lab/compose && cp -n .env.example .env; docker compose up -d gitea
```

```bash
docker compose ps
```

The `gitea` service should be `Up`.

Create a user. Replace `YOUR_PASSWORD` with a password of your choice and remember it:

```bash
docker exec -u git gitea gitea admin user create --username student --password 'YOUR_PASSWORD' --email student@lab.local --admin --must-change-password=false
```

In your browser, go to `http://localhost:3000` and sign in as `student`. Click the + sign at the top right, then New Repository, name it `churn-mlops`, **leave every checkbox unticked** (no README and no gitignore), then Create Repository.

Connect the repo to the server and push:

```bash
cd ~/work/churn-mlops && git remote add origin http://localhost:3000/student/churn-mlops.git
```

```bash
git push -u origin main
```

It asks for the username `student` and your password. Nothing is shown on screen while you type the password; this is normal.

```bash
git push -u origin feature/eval-threshold
```

Refresh the repo page in your browser; you should see the files.

## Step 2 — The first Pull Request and tag (10 min)

In Gitea: open the Pull Requests tab, click New Pull Request, set the target to `main` and the source to `feature/eval-threshold`. Description:

```
Moves the decision threshold from code to configs/params.yaml (eval block).
Metrics unchanged: roc_auc 0.802, f1 0.5969.
```

Click Create Pull Request. Look at the Files Changed tab, then click Create merge commit and Delete Branch.

Sync your laptop:

```bash
git switch main && git pull
```

```bash
git branch -d feature/eval-threshold
```

Tag the version:

```bash
git tag -a v0.1.0 -m "Baseline: logistic regression, ROC-AUC 0.80"
```

```bash
git push origin v0.1.0
```

## Step 3 — Quality tools: ruff (10 min)

```bash
git switch -c feature/quality-gates
```

```bash
cd ~/work/churn-mlops && uv add --dev ruff pytest pre-commit
```

```bash
cat $K/pyproject-snippet.toml >> pyproject.toml
```

```bash
uv run ruff check .
```

```bash
uv run ruff format --check .
```

The second command lists files with messy formatting. Fix them and see what changed:

```bash
uv run ruff format .
```

```bash
git diff --stat
```

```bash
git add . && git commit -m "chore: add ruff and pytest config"
```

## Step 4 — Tests (15 min)

```bash
mkdir -p tests && cp $K/test_*.py tests/
```

```bash
uv run pytest -q
```

Expected: `3 passed`. The first run can take up to a minute.

**Write the fourth test yourself.** At the end of `tests/test_train.py` there is a TODO comment. The test must say: if a customer arrives with a contract type the model has never seen (for example `"weekly"`), `predict` must not crash.

Hints:
- Get the data with `X, y = _xy()`.
- Build and train the model the same way as in the test above.
- Create a customer with `X.head(1).assign(contract="weekly")`.
- Call `model.predict(...)` on that customer and check that the output has one element.

```bash
uv run pytest -q
```

Expected: `4 passed`.

```bash
uv run ruff check --fix . && uv run ruff format .
```

```bash
git add . && git commit -m "test: add data and model unit tests"
```

## Step 5 — pre-commit and two experiments (10 min)

```bash
cd ~/work/churn-mlops && cp $K/.pre-commit-config.yaml .
```

```bash
uv run pre-commit install --hook-type pre-commit --hook-type pre-push
```

**Experiment 1 — an env file.** Because `.env` is in `.gitignore`, we add it with `-f` for the experiment:

```bash
echo "DEBUG=1" > .env && git add -f .env
```

```bash
git commit -m "chore: add env"
```

Expected: the commit is rejected with `block .env files....Failed`. Clean up:

```bash
git restore --staged .env && rm .env
```

**Experiment 2 — a key inside the code:**

```bash
echo 'S3_SECRET_ACCESS_KEY = "abcd1234efgh5678ijkl"' > src/churn/settings.py
```

```bash
git add src/churn/settings.py && git commit -m "feat: s3 settings"
```

Expected: `block hard-coded secrets....Failed` with the file name and line number. Clean up:

```bash
git restore --staged src/churn/settings.py && rm src/churn/settings.py
```

Now commit the hooks config file (this time all hooks should say `Passed`):

```bash
git add .pre-commit-config.yaml && git commit -m "chore: add pre-commit hooks"
```

## Step 6 — The second Pull Request (5 min)

```bash
git push -u origin feature/quality-gates
```

Before the push, the pre-push hook runs the tests. In Gitea, create a Pull Request from `feature/quality-gates` to `main`, review it and merge it. Then:

```bash
git switch main && git pull
```

```bash
git branch -d feature/quality-gates
```

---

## Definition of Done

```bash
~/mlops-lab/scripts/verify.sh s02
```

Expected:

```
[PASS] remote origin -> Gitea, branch main is pushed
[PASS] ruff check + ruff format are clean
[PASS] pytest: at least 4 tests passed
[PASS] pre-commit hooks installed (pre-commit + pre-push) and config tracked
[PASS] tag v0.1.0 exists locally and on Gitea
s02: 5/5 checks passed
```

Send the output of this command to the instructor together with your homework. The homework is in [HOMEWORK.md](HOMEWORK.md).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `nothing to commit, working tree clean` | No file changed, or the file was not saved | Save the file; run `git status --short` |
| `found character '\t' that cannot start any token` | The YAML file contains a Tab character | Delete the line and type it again with spaces; `cat -et configs/params.yaml` shows hidden characters |
| `KeyError: 'eval'` or `KeyError: 'threshold'` | The `eval` section was not saved, or it was written with capital letters | It must be exactly `eval:` and `threshold:` in lowercase |
| `build_model() got an unexpected keyword argument 'threshold'` | `threshold` was put under the `train` section | Put it under the separate `eval` section |
| The change also shows on `main` | The change is not committed yet; an uncommitted change moves with you between branches | Commit on your own branch |
| `Authentication failed` during push | Wrong username or password | The username is `student`, not the email. To reset the password: `docker exec -u git gitea gitea admin user change-password --username student --password 'NEW' --must-change-password=false` |
| The push is rejected without asking for a password (Mac) | A wrong password is stored in the keychain | `printf "protocol=http\nhost=localhost:3000\n" \| git credential-osxkeychain erase` |
| `Push to create is not enabled for users` (403 error) | The repo has not been created on Gitea yet, or its name does not match the remote address | Create the `churn-mlops` repo in the browser (with no checkboxes ticked); compare `git remote -v` with the address of the repo page |
| `No such file or directory` when running `cd ~/mlops-lab/...` | You cloned the course repo somewhere else | Use the path of your own clone instead of `~/mlops-lab` |
| `no configuration file provided: not found` | `docker compose` was run outside the `compose` folder | First `cd` to the `compose` folder of the course repo |
| The push seems "stuck" | It is waiting for the password, or you pressed Ctrl+Z | Type the password and press Enter; to cancel, press Ctrl+C (not Ctrl+Z) |
| `src refspec ... does not match any` | There is no branch with this name on your laptop | Check `git branch`; create the branch and commit |
| `port is already allocated` for 3000 | Another program is using this port | Close that program |
| `error: No pyproject.toml found in current directory` | The command was run in the course folder (`~/mlops-lab/s02`), not in your project | First `cd ~/work/churn-mlops`; if a `pyproject.toml` was created in `~/mlops-lab/s02`, delete it together with `uv.lock` and `.venv` |
| `Failed to spawn: pre-commit` | `pre-commit` is not installed in this folder (wrong folder, or Step 3 was not done) | In `~/work/churn-mlops`, first run `uv add --dev ruff pytest pre-commit`, then `install` |
| `No .pre-commit-config.yaml file was found` | You are on a branch that does not have this file; the hooks are active on all branches | Run `git merge main` on that branch |
| ruff changed the file and the commit was rejected | This is normal; ruff fixed the file | Run `git add` and `git commit` again |
| `paths are ignored: .env` | `.env` is in gitignore | For the experiment: `git add -f .env` |
| `ModuleNotFoundError: make_dataset` in pytest | The `[tool.pytest.ini_options]` section was not added to `pyproject.toml` | See Step 3 again |

`git commit --no-verify` is not the fix for any of these; read the error message and fix the cause.
