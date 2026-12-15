# Session 4 Lab — Data Versioning with DVC (remote on SeaweedFS)

So far you have versioned your code with Git, but not the file `churn.csv`: if you create new data with the same name tomorrow, the old version is lost forever. In this lab you will "version" the data like code, using **DVC**. A small text file (the pointer) stays in Git, and the data file itself is stored in your S3 object storage (SeaweedFS). Then you create two versions of the data, go back to version 1, and see that exactly the same first metric comes back.

Approximate time: 75 minutes.

## Before you start

1. Your Session 3 project must be healthy: `~/work/churn-mlops` on branch `main`, a remote named `origin` on Gitea, a `.env` file with four variables (`S3_ENDPOINT_URL`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`), and a `make train` command that gives `0.802`.
2. Update the course repo:

```bash
git -C ~/mlops-lab pull
```

3. SeaweedFS must be running, and its STATUS column must say `healthy`:

```bash
cd ~/mlops-lab/compose && docker compose ps
```

> If `seaweedfs` is stopped, start only that one: `docker compose up -d seaweedfs`. If Docker gives an error, run `colima start` on a Mac.

4. Have a Gitea account and a browser open at `http://localhost:3000`.

This session has no ready-made file to copy: you already have all the code from earlier sessions (the `make_dataset.py` script from Session 1 has the `--rows` and `--drift` options). All commands below run in the folder `~/work/churn-mlops`. Windows students run all commands inside WSL Ubuntu, not PowerShell.

> On a Mac, use `md5 -q data/raw/churn.csv` to get the md5 of a file. On Linux and WSL, use `md5sum data/raw/churn.csv` instead (the first column is the md5).

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| DVC | A tool that works next to Git and versions big files (data, models) |
| pointer | The small file `churn.csv.dvc` that stores the md5 and size of the data file; this file goes into Git, not the data itself |
| md5 | A "fingerprint" of the file content; if one byte changes, it changes completely |
| cache | The folder `.dvc/cache` on your laptop; it keeps one copy of each file, named after its md5 |
| remote | The shared "storage" for data; here it is SeaweedFS, using the S3 protocol |
| `dvc add` | Computes the md5, puts the file in the cache, and creates the pointer |
| `dvc push` and `dvc pull` | Send data to the remote and get it back from the remote |
| `dvc checkout` | Changes the data file in your working folder to match the current Git pointer |
| tag | A label on a commit, like `data-v1`; without it you cannot tell later which commit was version 1 |
| `--local` | Writes the secret to `.dvc/config.local`, which Git does not see |

The two datasets of this session (the numbers you should see exactly):

|  | Version 1 | Version 2 |
| --- | --- | --- |
| rows | 5000 | 8000 |
| churn rate | 36.1% | 52.4% |
| size | 201202 bytes | 320763 bytes |
| md5 | `79921313c42d311a4e6cbd6c828c4839` | `e0be77bd53ec0f8feda77f6e779c4a3d` |
| roc_auc | 0.802 | 0.7493 |
| f1 | 0.5969 | 0.6991 |

## End result

- DVC version `3.67.1` is installed, and the data pointer (not the data itself) is in Git
- A remote named `storage` is set to `s3://dvc/store`, and the secret is only in `.dvc/config.local`
- Two versions of the data with the tags `data-v1` and `data-v2`, both in the bucket named `dvc`
- You can go back to version 1 with the same md5 and the same metric, and restore the data after deleting it with `dvc pull`
- A merged Pull Request in Gitea and the release tag `v0.2.0`

---

## Step 1 — Check SeaweedFS and install DVC (10 min)

We work on a new branch so that everything enters `main` through a Pull Request:

```bash
cd ~/work/churn-mlops && git switch main && git switch -c feature/dvc-data
```

Load the `.env` variables into this terminal and list the buckets:

```bash
set -a; source .env; set +a
```

```bash
uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 ls
```

Expected: at least these two lines (the dates will be different):

```
2026-10-17 12:58:59 dvc
2026-10-17 12:59:01 mlflow
```

> If `dvc` is missing: `uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 mb s3://dvc`

We install DVC only as a dev dependency (you do not need it to build the model, but you need it to manage data), and we write the exact version so everyone sees the same behavior:

```bash
uv add --dev "dvc[s3]==3.67.1"
```

```bash
uv run dvc --version
```

Expected:

```
3.67.1
```

Set up DVC in the project and turn off anonymous usage statistics:

```bash
uv run dvc init
```

```bash
uv run dvc config core.analytics false
```

```bash
git status --short
```

Expected (five lines):

```
A  .dvc/.gitignore
AM .dvc/config
A  .dvcignore
 M pyproject.toml
 M uv.lock
```

> `AM` is not an error. It means `dvc init` staged the config file, and then the analytics setting changed it again. The `git add` below stages it again.

```bash
git add .dvc .dvcignore pyproject.toml uv.lock
```

```bash
git commit -m "chore: init DVC"
```

The commit hooks run; each one is Passed or Skipped, and none is `Failed`.

## Step 2 — Track data with `dvc add` (12 min)

`dvc add` does three things: it computes the md5 of the file, puts one copy of the file in `.dvc/cache`, and creates the small file `churn.csv.dvc`. This small file is what goes into Git.

Create the data and run DVC on it:

```bash
make data
```

Expected:

```
uv run python scripts/make_dataset.py
wrote 5000 rows to data/raw/churn.csv (churn rate 36.1%)
```

```bash
uv run dvc add data/raw/churn.csv
```

**You should get one error, and it is normal.** Expected:

```
ERROR: bad DVC file name 'data/raw/churn.csv.dvc' is git-ignored.
```

This error does not come from DVC. In Session 1, to keep the data out of Git, you put a rule in `.gitignore` that also ignores the pointer file. See where the rule comes from:

```bash
git check-ignore -v data/raw/churn.csv.dvc
```

Expected:

```
.gitignore:1:data/	data/raw/churn.csv.dvc
```

The number `1` is the line number of the rule in `.gitignore`. Now that the pointer must be in Git, the line `data/` has to go. Open the `.gitignore` file with VS Code or nano and delete that line, or use this command (it works on Mac, Linux and WSL):

```bash
sed -i.bak '/^data\/$/d' .gitignore && rm .gitignore.bak
```

```bash
cat .gitignore
```

Expected (the line `data/` is gone):

```
models/
metrics.json
.env
.venv/
__pycache__/
```

> If you still get the error, there is another line like `data/raw` in `.gitignore`. The command `git check-ignore -v` tells you the line number.

Run it again:

```bash
uv run dvc add data/raw/churn.csv
```

At the end, DVC prints two suggestions (`git add ...` and `core.autostage`). Do not follow them for now.

```bash
git status --short
```

Expected:

```
 M .gitignore
?? data/
```

`churn.csv` itself is not in the list: DVC ignored it in a small `.gitignore` next to the file. Now look at the three files:

```bash
cat data/raw/churn.csv.dvc
```

Expected:

```
outs:
- md5: 79921313c42d311a4e6cbd6c828c4839
  size: 201202
  hash: md5
  path: churn.csv
```

```bash
cat data/raw/.gitignore
```

Expected:

```
/churn.csv
```

```bash
find .dvc/cache -type f
```

Expected: the same md5, with its first two characters as the folder name:

```
.dvc/cache/files/md5/79/921313c42d311a4e6cbd6c828c4839
```

This means the cache is "content-addressed": the file name is the fingerprint of the content. Now put the pointer in Git (three files):

```bash
git add .gitignore data/raw/.gitignore data/raw/churn.csv.dvc
```

```bash
git commit -m "feat: track churn dataset with DVC"
```

```bash
git ls-files data
```

Expected: only the pointer and the small gitignore, not the csv:

```
data/raw/.gitignore
data/raw/churn.csv.dvc
```

> Do not run `git add data/raw/churn.csv` by mistake. Do not touch the data file; add the pointer.

## Step 3 — Remote with a local secret, and push (13 min)

So far the data bytes exist only on your laptop. A remote is the shared storage. The address `s3://dvc/store` means: in the bucket named `dvc`, under the folder `store`.

The remote name and the server address go into `.dvc/config` and are committed to Git, because they are not secret. If you closed your terminal, first run this again:

```bash
set -a; source .env; set +a
```

```bash
uv run dvc remote add -d storage s3://dvc/store
```

```bash
uv run dvc remote modify storage endpointurl "$S3_ENDPOINT_URL"
```

Passwords and keys must never go into Git. The option `--local` writes them to `.dvc/config.local`, which is already ignored. We do not even type the secret; we read it from the `.env` variables:

```bash
uv run dvc remote modify --local storage access_key_id "$AWS_ACCESS_KEY_ID"
```

```bash
uv run dvc remote modify --local storage secret_access_key "$AWS_SECRET_ACCESS_KEY"
```

```bash
git status --short
```

Expected: only one line; `config.local` must not appear:

```
 M .dvc/config
```

```bash
cat .dvc/config
```

Expected (the port on your system is the port in `S3_ENDPOINT_URL`; there is no secret in the file):

```
[core]
    analytics = false
    remote = storage
['remote "storage"']
    url = s3://dvc/store
    endpointurl = http://localhost:8333
```

> The line `['remote "storage"']` is written like that, with brackets and quotes; this is normal. Do not print `.dvc/config.local` with `cat` (the secret is there).

Before the push, look at the state of the cache and the remote, then push:

```bash
uv run dvc status -c
```

Expected:

```
	new:                data/raw/churn.csv
```

```bash
uv run dvc push
```

Expected:

```
1 file pushed
```

```bash
uv run dvc status -c
```

Expected:

```
Cache and remote 'storage' are in sync.
```

Now look at the object in the bucket itself (do not forget `--recursive`, or you only see the top level):

```bash
uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 ls s3://dvc/ --recursive
```

Expected (the date is different; the size and key are the same):

```
2026-10-17 13:00:01     201202 store/files/md5/79/921313c42d311a4e6cbd6c828c4839
```

```bash
git add .dvc/config
```

```bash
git commit -m "chore: add DVC remote on SeaweedFS"
```

The hook named `block hard-coded secrets` must say `Passed`.

**If you wrote the secret without `--local`:** this hook rejects the commit and tells you the line number (for example `.dvc/config:7`). Delete the secret from the config file and set it again, only with `--local`:

```bash
uv run dvc remote modify storage --unset secret_access_key
```

## Step 4 — Data version 2 and comparing metrics (16 min)

First we train the model on version 1 and write down the number:

```bash
make train
```

Expected:

```
{'roc_auc': 0.802, 'f1': 0.5969}
```

Now, before you create version 2, mark this commit. This is the most important move of the step: without a tag you cannot tell later which commit was version 1.

```bash
git tag -a data-v1 -m "dataset v1 (5000 rows)"
```

```bash
git tag -n1
```

Expected: the new tag and `v0.1.0` from Session 2 (if you made other tags, they are there too):

```
data-v1         dataset v1 (5000 rows)
v0.1.0          ...
```

You create version 2 with the same script, but with 8000 rows and the `--drift` option (newer customers, more expensive plans, less loyal). The file is overwritten with the same name and path:

```bash
uv run python scripts/make_dataset.py --rows 8000 --drift
```

Expected:

```
wrote 8000 rows to data/raw/churn.csv (churn rate 52.4%)
```

```bash
uv run dvc status
```

Expected: DVC says the file does not match the pointer:

```
data/raw/churn.csv.dvc:
	changed outs:
		modified:           data/raw/churn.csv
```

```bash
uv run dvc add data/raw/churn.csv
```

```bash
git diff data/raw/churn.csv.dvc
```

Expected: only the two lines md5 and size changed:

```
-- md5: 79921313c42d311a4e6cbd6c828c4839
-  size: 201202
+- md5: e0be77bd53ec0f8feda77f6e779c4a3d
+  size: 320763
```

(In the real output, before each `-` or `+` line there is also a line with `@@` and a few unchanged lines.) Push the new data and look at the difference:

```bash
uv run dvc push
```

Expected: only the new object is sent:

```
1 file pushed
```

```bash
uv run dvc diff --show-hash
```

Expected:

```
Modified:
    79921313..e0be77bd  data/raw/churn.csv

files summary: 1 modified
```

`dvc diff` does not tell you which rows changed; it only tells you which file changed and what the md5 was before and after. Analyzing rows is the job of pandas. Now train the model on the new data:

```bash
make train
```

Expected:

```
{'roc_auc': 0.7493, 'f1': 0.6991}
```

AUC went down but f1 went up. The reason is that the churn rate went from 36.1% to 52.4%, and f1 is sensitive to how common the positive class is. Do not compare two models on two different distributions with a single number.

Commit and tag the new pointer:

```bash
git add data/raw/churn.csv.dvc
```

```bash
git commit -m "feat: dataset v2 (8000 rows, drifted)"
```

```bash
git tag -a data-v2 -m "dataset v2 (8000 rows, drift)"
```

```bash
git tag -n1
```

Expected: the tag `data-v2` is added too. In the bucket there must be two objects with two different sizes:

```bash
uv run aws --endpoint-url "$S3_ENDPOINT_URL" s3 ls s3://dvc/ --recursive
```

Expected (the dates are different):

```
2026-10-17 13:00:01     201202 store/files/md5/79/921313c42d311a4e6cbd6c828c4839
2026-10-17 13:00:29     320763 store/files/md5/e0/be77bd53ec0f8feda77f6e779c4a3d
```

> If you created version 2 but forgot the version 1 tag: use `git log --oneline` to find the hash of the commit `chore: add DVC remote on SeaweedFS` and put the tag on it: `git tag -a data-v1 -m "dataset v1 (5000 rows)" <hash>`.

## Step 5 — Time travel, recovery and Pull Request (17 min)

### a) Go back to version 1

Time travel has two moves: Git moves the pointer to the old commit, then DVC changes the data file to match the pointer of that commit. If you skip the second move, the data file is still version 2.

```bash
git checkout data-v1
```

(Git prints a long `detached HEAD` message; this is normal.)

```bash
uv run dvc checkout
```

Expected:

```
M       data/raw/churn.csv
```

```bash
md5 -q data/raw/churn.csv
```

Expected: the md5 of version 1 is back (on Linux and WSL use `md5sum data/raw/churn.csv`):

```
79921313c42d311a4e6cbd6c828c4839
```

```bash
make train
```

Expected: the same metric as in Step 4 for version 1. This is reproducibility: the same code, the same data, the same number.

```
{'roc_auc': 0.802, 'f1': 0.5969}
```

Go back to the latest version:

```bash
git checkout feature/dvc-data
```

```bash
uv run dvc checkout
```

```bash
md5 -q data/raw/churn.csv
```

Expected:

```
e0be77bd53ec0f8feda77f6e779c4a3d
```

### b) Recovery after a "disaster"

Now we delete the data file and the cache. Because you pushed earlier, `dvc pull` brings everything back. **Warning:** `rm` is dangerous. Delete only these two paths, never with a star, and read the path again before you press Enter.

```bash
rm data/raw/churn.csv
```

```bash
rm -r .dvc/cache
```

```bash
make train
```

Expected: an error, because the data is gone:

```
FileNotFoundError: [Errno 2] No such file or directory: 'data/raw/churn.csv'
make: *** [train] Error 1
```

```bash
uv run dvc status
```

Expected:

```
data/raw/churn.csv.dvc:
	changed outs:
		not in cache:       data/raw/churn.csv
```

```bash
uv run dvc pull
```

Expected:

```
A       data/raw/churn.csv
1 file fetched and 1 file added
```

```bash
make train
```

Expected:

```
{'roc_auc': 0.7493, 'f1': 0.6991}
```

> The deleted cache fetched only version 2 again. If you go back to `data-v1` later and `dvc checkout` gives an error, run `uv run dvc pull`.

### c) Pull Request and tag

```bash
git push -u origin feature/dvc-data
```

Before the push, the pre-push hook runs the tests (`pytest ... Passed`). In Gitea, create a Pull Request from `feature/dvc-data` to `main`. In the description, write what you did and why (DVC, two data versions, the remote on SeaweedFS, the metric of each version). You will see this session's four commits on the page. Then click **Create merge commit**.

```bash
git switch main && git pull
```

```bash
git tag -a v0.2.0 -m "Session 4: DVC"
```

Data tags go to Gitea only with `--tags`:

```bash
git push origin --tags
```

Expected: three `[new tag]` lines for `data-v1`, `data-v2` and `v0.2.0`.

In Gitea, open the Releases/Tags section and look inside `data/raw`: there is only `.gitignore` and `churn.csv.dvc`, and no csv file. The data is only in SeaweedFS.

---

## Definition of Done

```bash
~/mlops-lab/scripts/verify.sh s04
```

Expected:

```
[PASS] data/raw/churn.csv.dvc and data/raw/.gitignore are committed; churn.csv itself is NOT in Git
[PASS] dvc[s3]==3.67.1 pinned in pyproject.toml; .dvc/config and uv.lock committed
[PASS] .dvc/config (committed): default remote 'storage' -> s3://dvc/..., with endpointurl
[PASS] keys only in .dvc/config.local (ignored); no secret in tracked files or in Git history
[PASS] tags data-v1 and data-v2 exist, point to different data, and are on Gitea
       data-v1 md5 79921313c42d311a4e6cbd6c828c4839
       data-v2 md5 e0be77bd53ec0f8feda77f6e779c4a3d
[PASS] both data versions (data-v1 and data-v2) exist in the remote 'storage'
[PASS] dvc status: data matches the pointer; dvc status -c: cache and remote are in sync
[PASS] Gitea 'main' contains the pointer of data-v2 and the remote config (PR merged)
[PASS] tag v0.2.0 exists locally and on Gitea
s04: 9/9 checks passed
```

Manual checks (if you want to see for yourself):

```bash
git ls-files data
```

```bash
git check-ignore -v data/raw/churn.csv
```

```bash
git grep -n "mlops-lab-secret" || echo "no secret in tracked files"
```

```bash
git tag -n1
```

Send the output of `verify.sh` to the instructor together with your homework. The homework is in [HOMEWORK.md](HOMEWORK.md).

### If you are behind

- If you are behind after Step 2: run the two `dvc remote modify --local` commands and `dvc push` from Step 3, and continue from Step 4.
- If you are behind after Step 4: start Step 5 from `git checkout data-v1`.

### A new teammate (fresh clone)

In a fresh clone there is only the pointer. To get the data, you must set the local secret (the `.env` file is not in Git, so you must create it yourself):

```bash
git clone http://localhost:3000/<your-username>/churn-mlops.git ~/work/churn-clone && cd ~/work/churn-clone
```

```bash
uv sync
```

```bash
set -a; source .env; set +a
```

```bash
uv run dvc remote modify --local storage access_key_id "$AWS_ACCESS_KEY_ID"
```

```bash
uv run dvc remote modify --local storage secret_access_key "$AWS_SECRET_ACCESS_KEY"
```

```bash
uv run dvc pull
```

Without the two `--local` commands you get a `403 Forbidden` error.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `ERROR: bad DVC file name ... is git-ignored` | The `data/` rule in the Session 1 `.gitignore` | `git check-ignore -v data/raw/churn.csv.dvc`, then delete that line (Step 2) |
| `ERROR: failed to initiate DVC ... is not tracked by any supported SCM tool` | You are not inside a Git repository | `cd ~/work/churn-mlops` |
| `ERROR: failed to initiate DVC - '.dvc' exists. Use -f to force` | You ran `dvc init` again | No problem; continue |
| `docker compose ps` gives an error | Docker is not running | On a Mac run `colima start`, then `docker compose up -d seaweedfs` |
| `uv add` gives an error | No internet, or the offline package is missing | Write exactly this version: `dvc[s3]==3.67.1` |
| `Forbidden: An error occurred (403) when calling the HeadObject operation` | The key or secret is missing or wrong in `.dvc/config.local` | Run `set -a; source .env; set +a` and the two `dvc remote modify --local` commands again |
| `Could not connect to the endpoint URL` | The port or address of `endpointurl` is wrong, or SeaweedFS is stopped | The address is in the message; run `uv run dvc remote modify storage endpointurl "$S3_ENDPOINT_URL"` (without `--local`) |
| `no remote specified ... Create a default remote with dvc remote add -d` | The remote was not created, or you forgot `-d` | `uv run dvc remote add -d storage s3://dvc/store` |
| Hook `block hard-coded secrets` shows `Failed` and `.dvc/config:7` | You wrote the secret without `--local` | `uv run dvc remote modify storage --unset secret_access_key`, run `git add .dvc/config` again, then set the secret with `--local` |
| Nothing in the bucket after the push | `s3 ls` without `--recursive` shows only the top level | `s3 ls s3://dvc/ --recursive` |
| `churn.csv` appears in `git status` | You forgot to add `data/raw/.gitignore` | `git add data/raw/.gitignore` and commit |
| `The following paths are ignored` when running `git add` | You ran `git add data/raw/churn.csv` | Do not add the data file; add the pointer |
| `dvc status` shows no change after `make data` | You ran `make data` again instead of the version 2 command (it creates version 1 with the same md5) | `uv run python scripts/make_dataset.py --rows 8000 --drift` |
| Empty commit after creating version 2 | You forgot `dvc add` | `uv run dvc add data/raw/churn.csv`, then `git diff` |
| Later, `dvc pull` for version 2 gives a missing file error | You did not run `dvc push` | `uv run dvc push` (there must be two objects in the bucket) |
| Your number is different from the table | You changed the command arguments (`rows`, `seed`) | Compare your own md5 in two places, not the number in the table |
| `git checkout` complains about uncommitted changes | Your files are not committed | Commit first, or use `git stash` |
| After `git checkout data-v1` the metric is still `0.7493` | You did not run `dvc checkout` | `uv run dvc checkout` |
| `dvc checkout` gives the error `Can't remove the following unsaved files` | You changed the data file by hand and did not add it | If it has no value: `uv run dvc checkout --force` |
| After deleting the cache, `dvc checkout` for `data-v1` gives an error | The cache fetched only version 2 again | `uv run dvc pull` |
| The push is rejected because pytest failed in the hook | The tests are not green | Read the output and fix it; `--no-verify` is not a fix |
| `v0.2.0` landed on the wrong commit | You did not run `git pull` after the merge | Delete the tag (`git tag -d v0.2.0`), run `git pull`, tag again |
| `verify.sh s04`: the tag is not on Gitea | The tags were not pushed | `git push origin --tags` |
| You committed changes on a detached HEAD | You worked after `git checkout data-v1` | To keep them: `git switch -c <branch-name>`; otherwise leave them |

The next session builds on this same data and this same remote: do not stop SeaweedFS, and do not run `docker compose down -v`.
