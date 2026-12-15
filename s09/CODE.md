# Session 9 Code Walkthrough

In Session 8 the API service ran on your laptop. In this session we put it inside a **Docker image**: a package that contains Python, the libraries and the code together, and runs the same everywhere. The Python code does not change; this session only has "packaging" files.

The files of this session:

- The `Dockerfile` file: the recipe that builds the image in two stages. It is the most important file of this session.
- The `dockerignore` file (named `.dockerignore` in the project): things that never go into the image.
- The `Makefile` file: four new targets (`image`, `scan`, `run-image`, `push`) and a few variables.
- The `Dockerfile.naive` file: the naive version, for comparison only.
- The `preflight.sh` file: a readiness check before class (it is not teaching code and is not explained here).

How it connects to other sessions: the image runs the same `churn.api:app` from Session 8. The model is not in the image; it is downloaded from MLflow (Session 7) when the container starts. In Session 11 we take this same image to Kubernetes.

The comments inside the files are short; this file explains everything in more detail.

---

## Basic idea: layers and cache

Every `RUN` and `COPY` instruction in a Dockerfile creates a **layer**. Docker goes from top to bottom when it builds; if a layer and all its inputs have not changed, it takes the previous result from the cache. But if one layer changes, **all the layers after it** are rebuilt. This is why we put things that change rarely (libraries) at the top, and things that change often (our own code) at the bottom.

```text
build stage (thrown away after the build)         runtime stage (the final image)
  python + uv                                        python (fresh)
  -> install libraries into /app/.venv  --- COPY ---->   /app/.venv
  -> install our code into the same .venv            user app, HEALTHCHECK, CMD
```

---

## The `Dockerfile` file

**What the file does:** It has two stages. The first stage (`build`) creates the `.venv` folder with the `uv` tool. The second stage (`runtime`) takes only that folder. The result: the build tool (`uv`) is not in the final image, so the image is smaller and the vulnerabilities of `uv` do not come into it.

**Run it:**

```bash
make image
```

The command `make image` is the same as `docker build -t churn-api:0.7.0 .`.

### The first line

The Dockerfile starts with an explanatory comment. We deliberately left out the special `syntax` line: that line makes Docker download a frontend from Docker Hub on every build, and the build fails without internet. This Dockerfile does not need any of its features.

### Stage 1: `build`

```dockerfile
FROM python:3.12-slim-bookworm AS build
```

This starts the first stage. The base image is `python:3.12-slim-bookworm`: Python 3.12 on Debian 12 (codename `bookworm`). The `slim` version does not have the extra tools (compiler and so on), so it is smaller. `AS build` gives this stage a name, so the next stage can copy something from it.

```dockerfile
COPY --from=ghcr.io/astral-sh/uv:0.12.15 /uv /usr/local/bin/uv
```

We copy the `uv` tool from the official `uv` image (fixed version `0.12.15`), only one file: we put `/uv` at `/usr/local/bin/uv`. With `COPY --from=` you can take a file from another image. We pin the version so that builds are reproducible.

```dockerfile
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
```

Three settings for `uv`:

- `UV_COMPILE_BYTECODE=1`: turns Python files into bytecode (`.pyc`) in advance. The image gets a little bigger, but startup is faster.
- `UV_LINK_MODE=copy`: copies the files instead of making hard links. This is needed because in the next stage we copy the folder to another place, and links would break.
- `UV_PYTHON_DOWNLOADS=never`: `uv` does not download a separate Python; it uses the Python of this image.

```dockerfile
WORKDIR /app
```

The working folder inside the image. It is created if it does not exist, and the next instructions run in it.

```dockerfile
# Dependencies first: this layer is reused while pyproject.toml/uv.lock do not change.
COPY pyproject.toml uv.lock README.md ./
```

First we copy only the dependency files. As long as these three files do not change, the next layer (installing the libraries, which is the slowest job) comes from the cache. The `README.md` file is needed too, because your project's `pyproject.toml` has `readme = "README.md"`, and installing the project fails without it.

```dockerfile
RUN uv sync --frozen --no-dev --no-install-project
```

This installs the libraries into `/app/.venv`. The options:

- `--frozen`: install exactly the versions in `uv.lock`, do not change the lock, and fail if it does not match `pyproject.toml`.
- `--no-dev`: do not install the development libraries (`pytest`, `ruff`, `dvc`, ...). They are not needed in a production image and they make the attack surface bigger.
- `--no-install-project`: do not install the project itself (`churn`) yet, only its dependencies, because the code has not been copied yet.

```dockerfile
# Then our own code.
COPY src ./src
```

Now we copy our own code. This layer changes with every code change, but the libraries layer is above it and stays untouched.

```dockerfile
RUN uv sync --frozen --no-dev --no-editable
```

This time the project itself is installed. `--no-editable` means the code is really copied into `.venv` (not just a pointer to the `src` folder). This is why the final image does not need the `src` folder.

### Stage 2: `runtime`

```dockerfile
FROM python:3.12-slim-bookworm AS runtime
```

This starts the second stage, again from the same base image but **fresh**. Everything that was in the first stage (`uv`, caches, temporary files) is not here, unless we copy it ourselves. The final image is this stage.

```dockerfile
RUN useradd --create-home --uid 10001 app
```

This creates a normal user named `app` with ID 10001. The large, fixed ID is on purpose: in Kubernetes (Session 11) you can enforce "run only as a non-root user", and for that a numeric ID is needed. `--create-home` creates a home folder, because some libraries (like MLflow) write cache files in it.

```dockerfile
WORKDIR /app
```

The working folder of the second stage.

```dockerfile
COPY --from=build --chown=app:app /app/.venv /app/.venv
```

The most important line: it takes only the `.venv` folder from the `build` stage. `--chown=app:app` makes the user `app` the owner of the files (otherwise root would own them). The result: inside `/app` there is only `.venv`.

```dockerfile
ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false \
    MLFLOW_ENABLE_ARTIFACTS_PROGRESS_BAR=false \
    MLFLOW_DISABLE_AGENT_HINT=1
```

The environment variables of the image. The `\` at the end of a line means the instruction continues on the next line.

- `PATH=...`: search the `bin` folder inside `.venv` first. This way `uvicorn` and `python` are found without writing the full path (and without `uv run`).
- `PYTHONUNBUFFERED=1`: Python output is printed immediately, not held back in a buffer. It is needed to see the log with `docker logs`.
- `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false`: the same setting from Sessions 7 and 8 that `.env` provided. In the image it must be inside the image itself, because `.env` does not go into the image. The code in `registry.py` checks that it is set.
- `MLFLOW_ENABLE_ARTIFACTS_PROGRESS_BAR=false`: no download progress bar in the log.
- `MLFLOW_DISABLE_AGENT_HINT=1`: MLflow does not print extra hint messages in the log.

```dockerfile
USER app
```

From this line on (and when the container runs), the user is `app`, not root. If someone breaks into the program through a bug, their access is limited to this user.

```dockerfile
EXPOSE 8000
```

Documentation: the program listens on port 8000. It does not open the port by itself; opening it is done with `-p` in `docker run`.

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
```

Docker runs this command every 10 seconds. If it ends without an error, the container is healthy (`healthy`). The options:

- `--interval=10s`: once every 10 seconds.
- `--timeout=3s`: if the command takes more than 3 seconds, it counts as a failure.
- `--start-period=20s`: failures in the first 20 seconds are not counted (the program has time to load the model).
- `--retries=3`: after 3 failures in a row, the status becomes `unhealthy`.

The command itself is one line of Python that calls the `/health` address and raises an exception if the answer is an error. Why not `curl`? Because the `slim` image has no `curl` at all, and installing it adds an extra package (and possibly an extra vulnerability). Each run leaves one `GET /health` line in the API log.

One note: `/health` only checks that the program is alive, not that the model is loaded (liveness versus readiness from Session 8). So a container without MLflow is still `healthy`, but `/ready` answers `503`.

```dockerfile
CMD ["uvicorn", "churn.api:app", "--host", "0.0.0.0", "--port", "8000", "--no-access-log"]
```

The command that runs when the container starts. The array form (`["..."]`) means no shell, direct execution; as a result, the shutdown signal from Docker reaches uvicorn itself. The difference from `make serve` in Session 8: `--host 0.0.0.0` instead of `127.0.0.1`. Inside a container, if we listen on `127.0.0.1`, nothing from outside the container can reach us; `0.0.0.0` means all addresses inside the container. Limiting access from outside is done with `-p 127.0.0.1:8001:8000` in `docker run`.

---

## The `dockerignore` file (in the project: `.dockerignore`)

**What the file does:** Before a build, Docker reads the project folder (called the "build context"). Anything written here is removed from the context, so it does not slow things down and does not reach the image. The most important job: keeping `.env` (the keys) out of the image.

In the course folder the file name has no dot, so that you can see it; when you copy it, save it as `.dockerignore`:

```bash
cp $K/dockerignore .dockerignore
```

```text
# Keep the build context small and never send secrets to the image.
```

A comment: lines that start with `#`.

```text
.git
```

The Git history; it is big, and old commits may contain sensitive things.

```text
.venv
```

The virtual environment of your laptop. The image creates its own fresh `.venv`; this folder belongs to your laptop (it may be built for another operating system) and is very big.

```text
.env
.env.*
!.env.example
```

The `.env` file (the lab keys) and any `.env.something` file are removed. The `!` means an exception: the `.env.example` file, which is only an example and has no secrets, is allowed. **These are the most important lines in the file.** In the instructor's test, Trivy found no secrets even in an image that contained `.env`; so a scanner does not replace these lines.

```text
.dvc/cache
.dvc/tmp
.dvc/config.local
```

The DVC cache, its temporary files and the local settings (`config.local` may contain keys).

```text
data/
models/
mlruns/
mlflow.db
```

The data, the saved models, the local MLflow output and the SQLite database. Data comes from DVC and models come from the MLflow Registry; they must not be packed into the image.

```text
__pycache__/
*.pyc
.pytest_cache/
.ruff_cache/
```

Python and tool caches; they are useless in the image.

```text
Dockerfile*
```

The Dockerfiles themselves (`Dockerfile` and `Dockerfile.naive`) do not need to go into the image either. (Docker reads the Dockerfile separately and does not depend on this list.)

---

## The `Makefile` file

**What the file does:** It is the same Makefile as in Session 8 (the targets from `data` to `serve`) plus four new targets. Only the new part is explained.

```makefile
.PHONY: data train lint test runs register promote models predict contract serve image scan push run-image
```

The list of targets that are not file names; four new names were added to it.

```makefile
IMAGE ?= churn-api
TAG ?= 0.7.0
REGISTRY ?= localhost:5001
NETWORK ?= mlops-lab
MLFLOW_IN_DOCKER ?= http://mlflow:5000
```

Five variables. The `?=` sign means "only if no value was given from outside" (for example `make image TAG=0.7.1`).

| Variable | Meaning |
|---|---|
| `IMAGE` | The image name |
| `TAG` | The image version; it has the same name as the Git tag (`v0.7.0`) |
| `REGISTRY` | The address of the local registry |
| `NETWORK` | The Docker network where MLflow is (from the course `compose`) |
| `MLFLOW_IN_DOCKER` | The MLflow address **from inside the container**: the service name and the internal port, not `localhost:5050` |

```makefile
export TRIVY_CACHE_DIR ?= $(HOME)/.cache/trivy
```

The location of the Trivy database. The word `export` also passes the variable to the programs that make runs (here `trivy`). The default value is `~/.cache/trivy`, which is where `install-from-bundle.sh` puts the database. Without this line, Trivy on macOS looks in `~/Library/Caches/trivy`.

```makefile
image:
	docker build -t $(IMAGE):$(TAG) .
```

The `image` target: builds the image from the `Dockerfile` in the current folder. `-t` gives the name and tag, and the final dot means the build context is this folder.

```makefile
scan:
	trivy image --skip-db-update --offline-scan --skip-version-check --scanners vuln \
	  --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 $(IMAGE):$(TAG)
```

The `scan` target: scans the image. The options:

- `--skip-db-update --offline-scan`: no internet, use the database on disk.
- `--skip-version-check`: do not do the "is there a new Trivy version" check, which connects to the internet.
- `--scanners vuln`: only package vulnerabilities (no secrets and no misconfiguration).
- `--severity HIGH,CRITICAL`: only the serious findings.
- `--ignore-unfixed`: do not show findings that have no fixed version, because nothing can be done about them.
- `--exit-code 1`: if any finding is left, end with exit code 1. make shows it as `Error 1`, and it means "the gate was rejected".

The `\` at the end of a line means the command continues on the next line.

```makefile
run-image:
	docker run -d --name churn-api --network $(NETWORK) -p 127.0.0.1:8001:8000 \
	  -e MLFLOW_TRACKING_URI=$(MLFLOW_IN_DOCKER) $(IMAGE):$(TAG)
```

The `run-image` target: runs the container in the background (`-d`) with the name `churn-api` on the `mlops-lab` network. `-p 127.0.0.1:8001:8000` opens port 8000 inside the container only on `localhost:8001` of your laptop (we leave port 8000 free for `make serve` from Session 8). The `-e` option gives the MLflow address to the container as an environment variable.

```makefile
push:
	docker tag $(IMAGE):$(TAG) $(REGISTRY)/$(IMAGE):$(TAG)
	docker push $(REGISTRY)/$(IMAGE):$(TAG)
```

The `push` target: first `docker tag` gives the same image a second name that includes the registry address (`localhost:5001/churn-api:0.7.0`), then `docker push` sends it. One image can have several names, and the data is not duplicated.

The command lines must start with a TAB, not spaces.

---

## The `Dockerfile.naive` file

**What the file does:** It is the "first attempt" that works but has several problems. It is for comparison only and is not built in the main lab. Its size was 2.16GB (against 1.29GB for the main image).

```dockerfile
FROM python:3.12-slim-bookworm
WORKDIR /app
COPY . .
RUN pip install uv==0.12.15 && uv sync --frozen
CMD ["uv", "run", "uvicorn", "churn.api:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Line | Problem |
|---|---|
| `FROM` (only one stage) | Every build tool stays in the final image |
| `COPY . .` | The whole project folder (with `.env`, `.git`, the data and the `.venv` of your laptop) goes into the image; without a `.dockerignore` the keys go too. Also, any small change in any file breaks the library-install cache, because the libraries and the code are mixed in one copy layer |
| `pip install uv ... && uv sync --frozen` | `uv` stays in the final image (a CRITICAL vulnerability was found in it), the development libraries (`dvc`, `pytest`, `ruff`) are installed too (there is no `--no-dev`), and the `.venv` became about 740MB |
| No `USER` | The program runs as root (`uid=0`) |
| No `HEALTHCHECK` | Docker cannot tell whether the program is healthy |
| `CMD ["uv", "run", ...]` | The program runs through `uv`, so `uv` must stay in the image, and every start puts an extra layer of tooling into the run path |
| No `ENV` for MLflow | The MLflow settings come only from the `.env` file inside the image; so the program depends on the very secret file that must not be in the image |

The lesson of this comparison: the naive image works, but it is bigger, has more privileges, and contains vulnerabilities and secrets. Every line of the main Dockerfile is an answer to one of these problems.

---

## Questions to think about

1. If we merge the two lines `COPY pyproject.toml ...` and `COPY src` in the Dockerfile (copy everything at once and then run `uv sync`), what happens to the build time when you change one line in `api.py`? Why?
2. Why is the `HEALTHCHECK` connected to `/health` and not `/ready`? If it were connected to `/ready` and MLflow went down, what would Docker (or later Kubernetes) do, and would restarting the container help?
3. If we change `--host 0.0.0.0` to `127.0.0.1`, does `curl localhost:8001/ready` from your laptop still answer? Why?
4. Suppose you delete the `.dockerignore` file. What reaches the image, and which of these is the most dangerous? (Only think about it; do not put a real key in an image.)
5. With `--ignore-unfixed` in `make scan`, what risk do we accept? When is this choice wrong?
