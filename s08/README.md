# Session 8 Lab — An Inference Service with FastAPI

In this lab you put the model `models:/churn@champion`, which you created in the Model Registry in Session 7, behind an **API**, so that any program (a browser, `curl`, another service) can get the churn probability of a customer with one HTTP request. You control the input with a **contract** (pydantic), return errors with the right codes (422 and 503), write structured logs (JSON), and build a `/metrics` page that Session 13 (Prometheus) reads.

Approximate time: 75 minutes.

## Before you start

1. Your Session 7 project must be healthy: `main` contains the tag `v0.5.0`, and the Registry has the model `churn` with `@champion` (you must not have run `docker compose down -v`).
2. Update the course repo and keep the path of this folder in a variable:

```bash
git -C ~/mlops-lab pull
```

```bash
K=~/mlops-lab/s08
```

3. Start the services:

```bash
cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow
```

```bash
curl -s http://localhost:5050/health
```

Expected: `OK`

In this session you need **two terminals**. Terminal 1 is for the main work, and terminal 2 only runs the API server (that terminal is busy as long as the server is running). Both work in the `~/work/churn-mlops` folder unless said otherwise. If you close a terminal, run the `K=...` line and the `source` command from Step 1 again. Windows users run every command inside Ubuntu (WSL2), not PowerShell.

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| API | The way programs talk to each other; here, a "door" on the network with the model behind it |
| REST | A simple style of API over HTTP: an address (`/predict`), a method (`GET` to read, `POST` to send data) and a JSON answer |
| endpoint | One specific address of the API, such as `/health` or `/predict` |
| FastAPI | A Python library for building APIs; it creates interactive documentation at `/docs` by itself |
| uvicorn | The program that runs the FastAPI code and listens on a port |
| pydantic | A library that checks the shape and type of the input; wrong input is rejected before it reaches the model |
| input contract | The `Customer` class in `api.py`; it must match the model signature (Session 7) |
| `422` | The HTTP code for "the request has the wrong shape"; the sender's fault |
| `503` | The HTTP code for "the service cannot answer right now"; here it means the model is not loaded |
| liveness (`/health`) | "Is the program alive?" It always returns `ok`, even if the model is not loaded |
| readiness (`/ready`) | "Is the program ready to work?" It returns `200` only when the model is loaded; in Session 11 Kubernetes uses it to route traffic |
| structured log | Each log line is a JSON object (`event`, `status`, `ms`, ...); it is easy to search and collect |
| `/metrics` | Counters and timings in the Prometheus format; Session 13 reads them |

One important point: the service turns the alias `@champion` into a version number **only once, when it starts**, and keeps the model in memory. So if `@champion` moves to another version later, a running service keeps showing the old model until it is started again. You see this in Step 4 and in the homework.

## End result

- An API on `http://localhost:8000` with the addresses `/health`, `/ready`, `/model-info`, `/predict`, `/metrics` and `/docs`
- Wrong input gets `422`, and when the model is not loaded the answer is `503`
- Eleven API tests that run without a server
- The code in Git with the release tag `v0.6.0`

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `churn/api.py` | `src/churn/` | The API itself: the `Customer` contract, model loading, endpoints, JSON logs and `/metrics` |
| `scripts/check_contract.py` | `scripts/` | Compares `Customer` with the signature of the `@champion` model |
| `tests/test_api.py` | `tests/` | Eleven tests (no server needed) |
| `examples/` | project root | Three example JSON inputs: `customer.json`, `loyal_customer.json`, `bad_customer.json` |
| `Makefile` | project root | New targets `contract` and `serve` |

Line-by-line explanation of this session's code: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — Starting state and dependencies (10 min)

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
git switch -c feature/inference-api
```

Load the `.env` variables in this terminal (the MLflow address and the model download setting are in it):

```bash
set -a; source .env; set +a
```

```bash
git describe --tags
```

Expected: `v0.5.0` (if you merged the Session 7 homework, you see something like `v0.5.0-2-g1a2b3c4`; that is fine)

Now add the libraries to the project:

```bash
uv add fastapi==0.143.2 uvicorn==0.54.0 prometheus-fastapi-instrumentator==8.1.0
```

Expected: `Installed 3 packages` (on your machine the number or order may be different).

`fastapi` and `uvicorn` were already installed, because MLflow itself depends on them. `uv add` only **pins** their version in `pyproject.toml` and `uv.lock`, so that your project does not depend on MLflow for them and all students have the same version. The only new library is `prometheus-fastapi-instrumentator` (and `prometheus-client`, which comes with it).

Add the test library as a development dependency:

```bash
uv add --dev httpx2==2.13.1
```

Why `httpx2` and not `httpx`? FastAPI tests with `TestClient` send requests without a real server, and this needs an HTTP library. The new version of Starlette asks for `httpx2` first. If only `httpx` is installed, the tests pass but print the warning `StarletteDeprecationWarning: Using httpx with starlette.testclient is deprecated; install httpx2 instead.`

Copy the ready-made files:

```bash
cp $K/churn/api.py src/churn/
```

```bash
cp $K/scripts/check_contract.py scripts/
```

```bash
cp $K/tests/test_api.py tests/
```

```bash
cp -r $K/examples .
```

```bash
cp $K/Makefile .
```

> If you added another target to your own `Makefile`, add only the two new targets (`contract` and `serve`) and the line `PORT ?= 8000` from the new file to it.

## Step 2 — The input contract (15 min)

Open the file `src/churn/api.py` in your editor and find the `Customer` class. Each field is one input column of the model and has its own limit:

| Field | Type | Limit |
| --- | --- | --- |
| `tenure_months` | number | between 0 and 120 |
| `monthly_charges` | number | greater than 0 and up to 500 |
| `contract` | one of several values | `month-to-month`, `one-year`, `two-year` |
| `internet_service` | one of several values | `dsl`, `fiber`, `none` |
| `payment_method` | one of several values | `card`, `bank_transfer`, `cash` |
| `support_calls` | integer | between 0 and 50 |

Two points: an extra field (such as `discount`) is rejected (`extra="forbid"`), and the allowed values are exactly the ones `make_dataset.py` generates; the model has never seen a category that is not allowed here.

The API contract must be the same as the model signature, otherwise the model receives an unknown column. Check this automatically:

```bash
make contract
```

Expected (about 6 seconds):

```
  tenure_months    double
  monthly_charges  double
  contract         string
  internet_service string
  payment_method   string
  support_calls    long
contract OK: Customer matches the signature of models:/churn@champion
```

The script reads the signature of the `@champion` model from the Registry and compares the name and type of every column with `Customer`. If there is a difference, it prints a message like `field 'support_calls' is int, signature says double` and ends with an error.

In your browser open `http://localhost:5050/#/models`, click `churn`, then click the version that has `@champion`, and compare the **Schema** section with the table above: the same six columns with the same types.

## Step 3 — Start the service (20 min)

### 3-1. Terminal 2: the server

Open a new terminal (in Windows, a new WSL Ubuntu tab) and run these:

```bash
cd ~/work/churn-mlops
```

```bash
set -a; source .env; set +a
```

```bash
make serve
```

Expected (wait 7 to 10 seconds; the process number, the `run_id` and the time are different on your machine):

```
uv run uvicorn churn.api:app --host 127.0.0.1 --port 8000 --no-access-log
INFO:     Started server process [65464]
INFO:     Waiting for application startup.
{"ts": "2026-10-16 21:29:06,066", "level": "INFO", "event": "model_loaded", "uri": "models:/churn@champion", "name": "churn", "version": "3", "run_id": "8767408e88244b22b8684704c464feea", "seconds": 1.58}
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

The JSON line with `"event": "model_loaded"` means the model was loaded from the Registry. Keep this terminal open; the log of every request is printed here.

### 3-2. Terminal 1: requests

Go back to terminal 1 (the one in `~/work/churn-mlops`). First two simple endpoints:

```bash
curl -s localhost:8000/health
```

Expected: `{"status":"ok"}`

```bash
curl -s localhost:8000/ready
```

Expected: `{"status":"ready","model_version":"3"}`

```bash
curl -s localhost:8000/model-info
```

Expected (the `run_id` is different on your machine):

```
{"uri":"models:/churn@champion","name":"churn","version":"3","run_id":"8767408e88244b22b8684704c464feea","threshold":0.5}
```

Now a prediction. The first customer is new, has a month-to-month contract and has called support many times:

```bash
curl -s -X POST localhost:8000/predict -H 'Content-Type: application/json' -d @examples/customer.json
```

Expected:

```
{"churn_probability":0.9032,"churn":true,"threshold":0.5,"model_version":"3"}
```

The second customer is loyal (a two-year contract, no calls):

```bash
curl -s -X POST localhost:8000/predict -H 'Content-Type: application/json' -d @examples/loyal_customer.json
```

Expected:

```
{"churn_probability":0.0142,"churn":false,"threshold":0.5,"model_version":"3"}
```

`churn` is `true` when the probability is greater than `threshold`; this is the same rule as in `evaluate.py`. If your numbers are slightly different, your `@champion` version is not the same as the instructor's sample; that is fine.

Look at terminal 2. For every request there is a `request` line (with `status` and the time in milliseconds), and for every prediction there is a `prediction` line. Example:

```
{"ts": "2026-10-16 21:29:07,260", "level": "INFO", "event": "prediction", "version": "3", "proba": 0.9032}
{"ts": "2026-10-16 21:29:07,261", "level": "INFO", "event": "request", "method": "POST", "path": "/predict", "status": 200, "ms": 161.6}
```

The first prediction is slower (about 160 milliseconds, a warm-up) and the next ones take about 3 milliseconds.

### 3-3. Interactive documentation

In your browser open `http://localhost:8000/docs`. FastAPI built this page (Swagger UI) from your `Customer` contract by itself. Click `POST /predict`, click **Try it out** (a sample customer is already filled in), change one or two values (for example set `contract` to `two-year`) and click **Execute**. Below it you see the answer and the code `200`. The **Schemas** section at the bottom of the page shows the list of allowed values for `contract`. Look at terminal 2 again: this request was logged too.

## Step 4 — Errors and observability (15 min)

### 4-1. Wrong input: 422

The file `examples/bad_customer.json` has two mistakes: `contract` is `weekly` and `support_calls` is `1.5` (a fraction). In terminal 1:

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST localhost:8000/predict -H 'Content-Type: application/json' -d @examples/bad_customer.json
```

Expected:

```
{"detail":[{"type":"literal_error","loc":["body","contract"],"msg":"Input should be 'month-to-month', 'one-year' or 'two-year'","input":"weekly","ctx":{"expected":"'month-to-month', 'one-year' or 'two-year'"}},{"type":"int_from_float","loc":["body","support_calls"],"msg":"Input should be a valid integer, got a number with a fractional part","input":1.5}]}
HTTP 422
```

The answer names both mistakes with their exact location (`loc`), and the model is not called at all. In terminal 2 look for the `request` line with `"status": 422`. The contract protects the model from meaningless data.

### 4-2. Counters: `/metrics`

```bash
curl -s localhost:8000/metrics | grep -E "^(churn_predictions_total|churn_predict_seconds_count|http_requests_total)"
```

Expected (the numbers depend on how many requests you sent; if you opened the `/docs` page, rows for `/docs` and `/openapi.json` also appear):

```
churn_predictions_total{churn="true"} 1.0
churn_predictions_total{churn="false"} 1.0
churn_predict_seconds_count 2.0
http_requests_total{handler="/ready",method="GET",status="2xx"} 1.0
http_requests_total{handler="/health",method="GET",status="2xx"} 1.0
http_requests_total{handler="/model-info",method="GET",status="2xx"} 1.0
http_requests_total{handler="/predict",method="POST",status="2xx"} 2.0
http_requests_total{handler="/predict",method="POST",status="4xx"} 1.0
```

We defined the counters `churn_predictions_total` and `churn_predict_seconds` ourselves; `http_requests_total` is created by the `prometheus-fastapi-instrumentator` library. In Session 13 this page is given to Prometheus so that we can build charts and alerts.

### 4-3. Readiness exercise: when the Registry is not available

First see what the running server does when MLflow is stopped:

```bash
cd ~/mlops-lab/compose && docker compose stop mlflow
```

```bash
cd ~/work/churn-mlops
```

```bash
curl -s localhost:8000/ready
```

Expected: still `{"status":"ready","model_version":"3"}`. The model is in the memory of the API, and the Registry was needed only when the server started.

Now start the server again: in terminal 2 press `Ctrl+C`, and then run again:

```bash
make serve
```

This time an error line appears in the log (but the server starts):

```
{"ts": "...", "level": "ERROR", "event": "model_load_failed", "uri": "models:/churn@champion", "error": "MLflow server not reachable at http://localhost:5050 (ConnectionError).\nStart it: cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow"}
INFO:     Application startup complete.
```

In terminal 1 try three endpoints:

```bash
curl -s -w '  HTTP %{http_code}\n' localhost:8000/health
```

Expected: `{"status":"ok"}  HTTP 200`

```bash
curl -s -w '  HTTP %{http_code}\n' localhost:8000/ready
```

Expected: `{"detail":"model not loaded"}  HTTP 503`

```bash
curl -s -w '  HTTP %{http_code}\n' -X POST localhost:8000/predict -H 'Content-Type: application/json' -d @examples/customer.json
```

Expected: `{"detail":"model not loaded"}  HTTP 503`

Meaning: the program is **alive** (`/health` answers) but not **ready** (`/ready` and `/predict` say "I have no model" with 503). In Kubernetes in Session 11 this difference matters: because `/health` is healthy, Kubernetes does not restart the program, but because `/ready` answers 503, Kubernetes keeps traffic away from the Pod that has no model.

Now start MLflow again:

```bash
cd ~/mlops-lab/compose && docker compose start mlflow
```

```bash
sleep 10 && curl -s http://localhost:5050/health
```

Expected: `OK`

```bash
cd ~/work/churn-mlops && curl -s -w '  HTTP %{http_code}\n' localhost:8000/ready
```

Expected: still `503`! The service loads the model only when it starts and does not retry by itself. In terminal 2 press `Ctrl+C` and run `make serve` again, wait 10 seconds, and then:

```bash
curl -s localhost:8000/ready
```

Expected: `{"status":"ready","model_version":"3"}`

> The same behavior applies when `@champion` moves. If a new version becomes champion, the running API still serves the previous version until it is restarted. The reason: the alias is turned into a version number once, and all requests get answers from one fixed model. If you want to serve a specific version (for example for a rollback), set the variable `MODEL_URI=models:/churn/1` before `make serve`.

## Step 5 — Tests, commit, Pull Request and tag (15 min)

In terminal 1 (leave the server running in terminal 2):

```bash
uv run ruff check . && uv run ruff format --check .
```

Expected: `All checks passed!` and `... files already formatted`

```bash
uv run pytest -q tests/test_api.py
```

Expected: `11 passed` (about 17 seconds; you may also see two `warnings` that come from the SQLite test of the Registry and are harmless).

These tests need no server: `TestClient` calls the app directly and replaces the model with a local model. The tests check these things: `/health` and `/ready`, a prediction, four kinds of wrong input (`422`), a missing field, no model (`/health` healthy and `/ready` and `/predict` with 503), the `/metrics` counter going up, the contract matching, and loading the model by alias and by version number.

Now commit:

```bash
git add src scripts tests examples pyproject.toml uv.lock Makefile && git commit -m "feat: inference API with FastAPI"
```

```bash
git status --short
```

Expected: empty.

```bash
git push -u origin feature/inference-api
```

In Gitea (`http://localhost:3000`) create a Pull Request for the branch `feature/inference-api` and write this in the description:

```
Inference API for models:/churn@champion (FastAPI + uvicorn).
Endpoints: /health, /ready, /model-info, /predict, /metrics. Input contract checked
against the model signature (make contract). Bad input -> 422, no model -> 503.
JSON logs; 11 tests that need no server.
```

Review and merge it, then:

```bash
git switch main && git pull
```

```bash
git tag -a v0.6.0 -m "Session 8: inference API"
```

```bash
git push origin v0.6.0
```

---

## Definition of Done

The API must still be running and ready in terminal 2 (`/ready` answers 200). Then, in terminal 1:

```bash
~/mlops-lab/scripts/verify.sh s08
```

Expected (the commit number and the numbers are different on your machine):

```
[PASS] fastapi, uvicorn, prometheus-fastapi-instrumentator and httpx2 pinned in pyproject.toml
[PASS] api.py, check_contract.py, test_api.py, examples and uv.lock committed
[PASS] API tests pass (uv run pytest tests/test_api.py, no server needed)
[PASS] API answers /health at http://localhost:8000
[PASS] /ready is 200 and serves the same version as @champion
       API version 3, @champion version 3
[PASS] /predict returns a probability; bad input gets HTTP 422
       {"churn_probability":0.9032,"churn":true,"threshold":0.5,"model_version":"3"}
[PASS] /metrics counts predictions (churn_predictions_total)
[PASS] tag v0.6.0 exists locally and on Gitea
s08: 8/8 checks passed
```

It takes about 20 seconds to run (it also runs the API tests). Send the output to the instructor together with your homework. The homework is in [HOMEWORK.md](HOMEWORK.md).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `[Errno 48] ... address already in use` (on Linux/WSL: `[Errno 98]`), even after `model_loaded` and `Application startup complete` | Port 8000 is taken by another program, or by an old `make serve` | Stop that server with `Ctrl+C`, or run `make serve PORT=8001` (and change the port in `curl` too) |
| `/ready` answers `503` and `{"detail":"model not loaded"}` | The model was not loaded at startup; the cause is in the `model_load_failed` line of the server log | Read the cause (the next two rows), fix it and restart the server |
| Log: `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false is not set` | `.env` was not loaded in the server terminal | In terminal 2 press `Ctrl+C`, then run `set -a; source .env; set +a` and `make serve` again |
| Log: `MLflow server not reachable at http://localhost:5050` | The MLflow server is down | `cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow`, then restart the API server |
| `/ready` is still `503` after MLflow was started | The model is loaded only when the service starts | `Ctrl+C` and `make serve` |
| `@champion` changed but `/model-info` shows the previous version | The alias is checked only once, at startup | `Ctrl+C` and `make serve`; until then `verify.sh s08` also reports `FAIL` |
| `curl` does not work in terminal 2, or the terminal looks "stuck" | Terminal 2 is busy with the server | Run `curl` and the other commands in terminal 1 |
| `curl: (7) Failed to connect to localhost port 8000` | The server has not started yet (7 to 10 seconds) or it has stopped | Look at terminal 2; wait for `Uvicorn running on ...` |
| `422` with `"loc":["body","contract"]` and `Field required` | A field is missing | Compare your JSON file with `examples/customer.json` |
| `422` with `extra_forbidden` | You sent a field that is not in `Customer` | Remove that field; `extra="forbid"` is on purpose |
| `MISMATCH field ...` in `make contract` | `Customer` differs from the model signature | Check the field or its type in `api.py`, or the model in the Registry |
| `make contract` or model loading says `@champion` was not found | The Registry is empty (for example after `down -v`) or has no alias | Repeat the Session 7 steps (`make register` and `make promote`) |
| `StarletteDeprecationWarning: Using httpx with starlette.testclient is deprecated` | `httpx` is installed, not `httpx2` | `uv add --dev httpx2==2.13.1` |
| `uv run dvc exp run -S train.C=...` does not create a new run in `make runs` | The same experiment was run before, and DVC took the result from the run-cache; the `evaluate` stage did not run | `uv run dvc exp run -f -S train.C=...` (`-f` means force) |
| `warning: build_system.requires = ["uv-build...` | The `uv` version differs from the older project | Harmless |
| `pytest` takes about 15 to 20 seconds | The Registry test creates a temporary database | Normal |
| `verify.sh s08` reports `FAIL` on the server check | The API is not running or runs on another port | Run `make serve` in terminal 2; for another port: `API_URL=http://localhost:8001 ~/mlops-lab/scripts/verify.sh s08` |
| The tag `v0.6.0` is on an old commit (it was created before the merge) | You created the tag before `git switch main && git pull` | `git tag -d v0.6.0 && git push origin :refs/tags/v0.6.0`, then tag again on the updated `main` and push |
| `verify.sh s08` reports `FAIL` on the tag or commit check | The commit or tag was not created, or the files changed after the commit | `git status`; finish Step 5 |

Keep the Registry and the project for the next session (do not run `docker compose down -v`). In Session 9 you put this same service in a **Docker image** and check its security.
