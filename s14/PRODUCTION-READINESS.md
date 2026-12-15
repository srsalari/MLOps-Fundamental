# Production Readiness Checklist (100 points)

This checklist tells you how close your Churn project is to "a service you can rely on". It has 34 items, each item is tied to a session of the course, and each item can be measured with **one command**. The script `scripts/readiness_check.sh` runs these same commands automatically and gives a score:

```bash
cd ~/work/churn-clean && scripts/readiness_check.sh
```

## Scoring rules

| Result | Meaning |
|---|---|
| `PASS` | The item fully holds; you get all its points |
| `FAIL` | It does not hold; zero points. Under it a "how to fix it" line is printed |
| `SKIP` | Not measured (for example you did not give the Gitea password or you set `QUICK=1`). It gives no points and appears separately at the end of the report |

The total score and what it means:

| Score | Status |
|---|---|
| 90 to 100 | Ready as a small (mini) production |
| 80 to 89 | Ready for the Demo; fix the remaining items when you can |
| 60 to 79 | Almost; fix the red items before the Demo |
| Below 60 | Not yet; start with the high-point items |

The script never changes anything (it only reads) and never asks questions. It takes the addresses from environment variables (the defaults are the class values): `SERVICE_URL`, `PROM_URL`, `GRAFANA_URL`, `REGISTRY_URL`, `KCTX`, `NS`, `RELEASE`, `IMAGE`, `TAG`. For the CI item give the Gitea user name and password with `GITEA_USER` and `GITEA_PASSWORD`; without them that item is `SKIP`ped. With `QUICK=1` the two slow items (pytest and Trivy) are skipped.

## A. Reproducibility (20 points)

| Code | Points | Session | What must hold | Manual check |
|---|---|---|---|---|
| R1 | 3 | 1 and 2 | `uv.lock` is in Git and all dependencies are pinned with `==` | `grep -c '==' pyproject.toml` |
| R2 | 3 | 3 | `.env` is not in Git, `.env.example` is, and the S3 secret is in no file or commit | `git ls-files .env .env.example` |
| R3 | 2 | 2 | `ruff check` and `ruff format --check` are clean | `make lint` |
| R4 | 4 | 2, 5 and 8 | pytest: at least 20 green tests and no failures | `make test` |
| R5 | 3 | 4 | The data is only a DVC pointer, the remote is of type S3, and the tags `data-v1` and `data-v2` exist | `uv run dvc remote list && git tag -l 'data-v*'` |
| R6 | 3 | 5 | `dvc.yaml` has three stages, `dvc.lock` is in Git, and `dvc status` is clean | `uv run dvc status` |
| R7 | 2 | 2 | At least 5 version tags (`v0.x.0`) and all of them on origin | `git ls-remote --tags origin 'v*'` |

## B. Model life cycle (12 points)

| Code | Points | Session | What must hold | Manual check |
|---|---|---|---|---|
| M1 | 4 | 6 | MLflow answers and experiment number 1 has at least one run | `curl -s $MLFLOW_TRACKING_URI/health && make runs` |
| M2 | 4 | 7 | The registered model `churn` has an alias named `@champion` | `make models` |
| M3 | 4 | 7 | The champion version has the tags `gate=passed` and `data_md5` (it passed the gate and its data is known) | `make models` (the gate column) |

## C. Service and image (18 points)

| Code | Points | Session | What must hold | Manual check |
|---|---|---|---|---|
| S1 | 4 | 8 | The service: `/ready` answers, a valid `/predict` answers, and bad input gets `422` | `curl -i http://churn.localhost:8080/ready` |
| S2 | 2 | 8 and 13 | `/metrics` shows the counter `http_requests_total` | `curl -s http://churn.localhost:8080/metrics \| grep http_requests_total` |
| S3 | 3 | 9 | Dockerfile: two stages, a non-root `USER`, a `HEALTHCHECK` | `grep -E '^(FROM\|USER\|HEALTHCHECK)' Dockerfile` |
| S4 | 1 | 9 | `.dockerignore` leaves out the `.env` file and the `.git` folder | `cat .dockerignore` |
| S5 | 4 | 9 | Trivy: no fixable HIGH or CRITICAL vulnerability in the image | `make scan TAG=1.0.0` |
| S6 | 2 | 9 | The local registry has a tag | `curl -s localhost:5001/v2/churn-api/tags/list` |
| S7 | 2 | 8 | `tests/test_api.py` has at least 3 tests | `grep -c '^def test_' tests/test_api.py` |

## D. Deployment (20 points)

| Code | Points | Session | What must hold | Manual check |
|---|---|---|---|---|
| D1 | 2 | 10 | The Ansible playbook and inventory are in Git and pass `--syntax-check` | `cd deploy && uv run ansible-playbook --syntax-check deploy.yml` |
| D2 | 4 | 11 and 12 | The chart (for dev and prod) produces: `readinessProbe`, `livenessProbe`, `resources` with requests and limits | `helm template x chart/churn-api -f chart/churn-api/values-prod.yaml \| grep -E 'Probe\|limits\|requests'` |
| D3 | 1 | 12 | `helm lint` passes with values-dev and values-prod | `helm lint chart/churn-api -f chart/churn-api/values-prod.yaml` |
| D4 | 2 | 12 | `values-prod.yaml`: at least 2 replicas and a **pinned** model (`models:/churn/N`, not `@champion`) | `grep -E 'replicaCount\|modelUri' chart/churn-api/values-prod.yaml` |
| D5 | 4 | 11 and 12 | The Helm release in the target namespace is `deployed` and all replicas are ready | `make helm-status` |
| D6 | 4 | 12 | Traefik routes by host: `churn.localhost` gives 200 and `other.localhost` gives 404 | `curl -s -o /dev/null -w '%{http_code}\n' http://other.localhost:8080/ready` |
| D7 | 3 | 10 and 12 | The Makefile has rollback targets (`rollback`, `helm-rollback`) | `grep -E '^(rollback\|helm-rollback):' Makefile` |

## E. Automation and monitoring (14 points)

| Code | Points | Session | What must hold | Manual check |
|---|---|---|---|---|
| O1 | 3 | 13 | Three workflows (`ci`, `ml-ci`, `retrain`); `ci` has the three stages lint, test and scan; there is no `uses:` | `ls .gitea/workflows && grep -c 'uses:' .gitea/workflows/*.yaml` |
| O2 | 3 | 13 | In Gitea, a `ci` run on `main` succeeded | Gitea, Actions |
| O3 | 3 | 13 | Prometheus scrapes the service (target is `up`) and the rule named `ChurnApiDown` is loaded | `make mon-status` |
| O4 | 2 | 13 | The dashboard "Churn API: RED metrics" exists in Grafana | `http://localhost:3001` |
| O5 | 3 | 13 | Evidently is pinned and `reports/drift-v1-v2.html` was created | `make drift` |

## F. Documentation and delivery (16 points)

| Code | Points | Session | What must hold | Manual check |
|---|---|---|---|---|
| X1 | 4 | 14 | `README.md`: at least 20 lines, a Quick start section and an Architecture section, no `TODO` and no `<FILL` | `grep -n 'FILL' README.md` |
| X2 | 5 | 14 | `RUNBOOK.md`: the sections Start, Stop, Restart, Logs, Rollback and Health, with commands, no `<FILL` | `grep -n '^## ' RUNBOOK.md` |
| X3 | 3 | 14 | `DEMO.md`: at least 5 timed sections (like `0:30`), no `<FILL` | `grep -n '^## ' DEMO.md` |
| X4 | 2 | 14 | You are on `main` and no tracked file has changed | `git status` |
| X5 | 2 | 14 | The tag `v1.0.0` both local and on origin | `git ls-remote --tags origin v1.0.0` |

## How to use it

1. First run the script and read the **red items in order of points**.
2. The document items (X1 to X3) give the fastest points: 12 points with three files.
3. Every time you fix something, run the script again (`make readiness`). Write the final score in `README.md` and `DEMO.md`.
4. Be honest: do not raise the score by deleting an item. If an item has no meaning for your project, say why in the Demo and leave the score as it is.

A reminder: 100 points means "ready as a mini production", not "ready for real production". The lack of Alertmanager, autoscaling, canary, backup and network security is deliberately not in this checklist; they are the subject of the second course.
