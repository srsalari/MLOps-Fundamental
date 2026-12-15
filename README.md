# MLOps Fundamentals On-Prem — Student Repository

This is the English edition (branch `main`). The Persian edition is on the `persian` branch.

Lab files and resources for the **MLOps Fundamentals On-Prem** course (14 sessions, 3 hours each) — Anisa / Iran Linux House

Instructor: Saeed Reza Salari

## Get and update the repo

The first time:

```bash
git clone https://github.com/srsalari/MLOps-Fundamental.git ~/mlops-lab
```

Before every session:

```bash
git -C ~/mlops-lab pull
```

Windows users run all commands inside Ubuntu (WSL2), not PowerShell. The installation guide is in `s01/README.md`.

## Repository layout

| Path | Contents |
| --- | --- |
| `s01/`, `s02/`, … | Ready-made files and the lab guide for each session. Each folder has a `preflight.sh` that checks your readiness before class (your laptop and the state of your project at the end of the previous session), for example `~/mlops-lab/s05/preflight.sh` |
| `compose/` | Lab services with Docker Compose: Gitea (and its runner), SeaweedFS, MLflow |
| `scripts/` | `verify.sh` (checks the end result of each session), `preflight.sh` (checks that your laptop is ready; for example `preflight.sh s03` checks only the needs of Session 3 and the sessions before it), `kind-up.sh`, `install-from-bundle.sh` |
| `k8s/` | Kubernetes configuration (kind, Traefik, monitoring) for Sessions 11 to 13 |
| `compose/README.md`, `k8s/README.md` | Guides to the config files: [lab services](compose/README.md) and [Kubernetes configuration](k8s/README.md) |
| `versions.env`, `requirements.txt` | Exact versions of the course tools and libraries |

## Where is your project?

This repo is only the **source of files**. You build your own project separately in `~/work/churn-mlops` and copy each session's files into it, following that session's guide. Do not edit anything inside `~/mlops-lab`, so that `git pull` always works without problems.

## Sessions

| Session | Topic | Folder |
| --- | --- | --- |
| 1 | Course start and MLOps basics; first churn model | [`s01/`](s01/README.md) · [Homework](s01/HOMEWORK.md) |
| 2 | Git for ML and code quality | [`s02/`](s02/README.md) · [Setup](s02/SETUP.md) |
| 3 | Docker basics and object storage (SeaweedFS) | [`s03/`](s03/README.md) · [Homework](s03/HOMEWORK.md) |
| 4 | Data versioning with DVC | [`s04/`](s04/README.md) · [Homework](s04/HOMEWORK.md) |
| 5 | DVC pipeline (preprocess/train/evaluate) and reproducibility | [`s05/`](s05/README.md) · [Homework](s05/HOMEWORK.md) |
| 6 | MLflow Tracking and connecting it to the project | [`s06/`](s06/README.md) · [Homework](s06/HOMEWORK.md) |
| 7 | Model Registry and promotion with an evaluation gate | [`s07/`](s07/README.md) · [Homework](s07/HOMEWORK.md) |
| 8 | Inference service with FastAPI | [`s08/`](s08/README.md) · [Homework](s08/HOMEWORK.md) |
| 9 | Containerization and image security (Docker, Trivy, local registry) | [`s09/`](s09/README.md) · [Homework](s09/HOMEWORK.md) |
| 10 | Deployment to a VM with Ansible (systemd, Nginx, Runbook, rollback) | [`s10/`](s10/README.md) · [Homework](s10/HOMEWORK.md) |
| 11 | Deployment to Kubernetes with kind (Deployment, Service, probes, rollout) | [`s11/`](s11/README.md) · [Homework](s11/HOMEWORK.md) |
| 12 | Ingress with Traefik and packaging with Helm (host-based routing, chart, values, upgrade and rollback) | [`s12/`](s12/README.md) · [Homework](s12/HOMEWORK.md) |
| 13 | Smart CI on Gitea Actions, monitoring with Prometheus and Grafana, drift report with Evidently | [`s13/`](s13/README.md) · [Homework](s13/HOMEWORK.md) |
| 14 | End-to-end run from a clean clone, scored readiness checklist, Runbook, Demo and the v1.0.0 release | [`s14/`](s14/README.md) · [Homework](s14/HOMEWORK.md) |

## About the keys inside `compose/`

The keys in `compose/.env.example` and `compose/seaweedfs/s3.json` are only for the local lab services on your own laptop. Never use them outside the class.
