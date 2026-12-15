# Session 2 Homework

Deadline: before Session 3 starts. All the work goes into `main` from a new branch, through one Pull Request.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-2
```

## 1. Write one more test

Add a fifth test to `tests/test_data.py`. Choose one of these two:

- **Churn rate in the allowed range:** the mean of the `churn` column in the generated data is a number between 0 and 1, and neither of the values 0 and 1 is missing.
- **Allowed values of a column:** the `tenure_months` column has no negative value.

```bash
uv run pytest -q
```

Expected: `5 passed`.

Reminder: do not write a test like "ROC-AUC must be above 0.85". That is model evaluation, not a unit test.

## 2. Add the `lint` and `test` targets to the Makefile

Add these two targets to the `Makefile` and also add their names to the `.PHONY` line. The command lines must start with a **TAB**, not spaces:

```makefile
lint:
	uv run ruff check .
	uv run ruff format --check .

test:
	uv run pytest -q
```

```bash
make lint && make test
```

If you get a `missing separator` error, a command line starts with spaces.

## 3. Add a Contributing section to the README

In the project's `README.md`, write a section named `Contributing` that states the team's conventions, in four to six lines:

- Branch naming (`feature/...`, `fix/...`, `docs/...`)
- Commit message format (Conventional Commits, with one example)
- Pull Request checklist (tests green, metrics before and after in the description, no data, models or secrets)
- Commands to run before pushing (`make lint` and `make test`)

## 4. Pull Request and submission

```bash
git add . && git commit -m "test: add data test, lint/test targets and contributing guide"
```

```bash
git push -u origin feature/homework-2
```

In Gitea, create a Pull Request and merge it, then:

```bash
git switch main && git pull
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s02
```

2. The output of `git log --oneline | head -8`
3. One sentence: which hook blocked your commits the most, and why?

## For Session 3

Keep Docker and Gitea running; Session 3 starts with Docker and explains what was happening behind the command `docker compose up -d gitea`.

### Download the three Session 3 images now

The Session 3 class has no internet, so download these three images **before class, while you have internet** (an image is like an installer file: you download it once, and then it runs without internet). Installing and starting SeaweedFS is part of Session 3 itself; here you only download.

| Image | What it is for in Session 3 |
| --- | --- |
| `chrislusf/seaweedfs:4.45` | S3-compatible object storage |
| `nginx:1.28-alpine` | Container and port exercise |
| `python:3.12-slim-bookworm` | Volume exercise and running Python inside a container |

Run each command separately (Windows users: inside Ubuntu in WSL, not PowerShell):

```bash
docker pull chrislusf/seaweedfs:4.45
```

```bash
docker pull nginx:1.28-alpine
```

```bash
docker pull python:3.12-slim-bookworm
```

Expected: each command ends with a line that starts with `Status:`; either `Downloaded newer image for ...` (the first time, about 250 MB in total) or `Image is up to date for ...` (if you already had it). Both are fine.

If your internet is slow or Docker Hub is not reachable, use the course offline pack (the instructor gives you the link):

```bash
~/mlops-lab/scripts/install-session-pack.sh s03
```

Check that the four images (including `gitea` from Session 2) are on your laptop:

```bash
docker images | grep -E "nginx|python|seaweedfs|gitea"
```

Expected: four rows with `chrislusf/seaweedfs:4.45`, `gitea/gitea:1.27.3`, `nginx:1.28-alpine` and `python:3.12-slim-bookworm`.

```bash
~/mlops-lab/scripts/preflight.sh s03
```

Expected: four `PASS` lines in the `[Lab images loaded]` section and `READY for session 3` on the last line (with the number of warnings; the `[Later sessions]` section is for information only). If a line says `FAIL`, the fix is written under that line (after `->`).

| Symptom | Fix |
| --- | --- |
| `Cannot connect to the Docker daemon` | macOS: open Docker Desktop or run `colima start`; Ubuntu and WSL: `sudo systemctl start docker` |
| `toomanyrequests` or the download is interrupted | Try again in a few minutes, or use the offline pack |
| `no space left on device` | Use `docker system df` to see what takes the space, and delete only your own old images |

Nothing is needed for DVC today; it is installed inside the project itself in Session 4.
