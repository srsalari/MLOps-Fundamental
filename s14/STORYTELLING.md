# Demo, Storytelling and Résumé Guide

This guide helps you prepare the five-minute Demo and your résumé sentences. Your own Demo file is `DEMO.md` (its template is in this same folder). This guide has one rule: **write and say only what a command or a chart proves.**

## 1. The structure of a good Demo (problem, solution, evidence)

Your listener is an interviewer or a teammate and has no time. Keep this order:

| Part | Time | What you say | Evidence on the screen |
|---|---|---|---|
| Problem | 30 seconds | What you predict and why building a "service" is needed, not a notebook | The architecture diagram in `README.md` |
| Reproduction | 45 seconds | The same result is reproduced on any machine | `dvc dag`, `dvc metrics show` |
| Model | 45 seconds | The model is promoted by a gate, not by a guess | `make models` |
| Service | 60 seconds | The service is alive and we can see it | `curl`, the Grafana dashboard |
| Failure | 60 seconds | When something broke the user did not notice and we rolled back | A failed `helm upgrade`, `helm rollback` |
| Ending | 60 seconds | Drift, the readiness score, the next step | The drift report, `readiness_check.sh` |

Tips:

- **Show a failure on purpose.** A Demo that never breaks is not believable. A fast rollback shows you understand operations.
- Run everything completely once before the Demo and take the time. Five minutes means five minutes.
- Run `make demo-check` before you start so you do not find a stopped service in the middle of the Demo.
- Have a backup plan: a screenshot of the dashboard, or the three-minute video (the optional homework).
- The sentence "I chose ... because ..." is stronger than "We used ...". Know the reason for your decisions (for example why an alias instead of a stage, why Helm, why `@champion` is not automatic).

## 2. Résumé sentences (bullets) — with no invented claims

The résumé is in English. Each bullet has this shape: **a strong verb + what you built + with which tools + a measurable result**. Take numbers only from your own real outputs.

Templates (fill the `<...>` parts from your own output):

- Built an end-to-end, reproducible ML service for churn prediction (DVC, MLflow, FastAPI, Docker, Kubernetes/Helm, Prometheus/Grafana), reproducing identical metrics (ROC-AUC <number from `dvc metrics show`>) from a clean clone.
- Implemented a model promotion gate in the MLflow registry (aliases `@challenger` and `@champion`) so that a model is released only when ROC-AUC and F1 pass thresholds stored in version control.
- Containerized the inference API (multi-stage, non-root, health checks) and added Trivy scanning to CI; <the number of fixable HIGH/CRITICAL vulnerabilities, which you do not have>.
- Deployed the service on Kubernetes with a Helm chart (dev/prod values) behind a Traefik Ingress; rolled back a failed release in <the time you measured> without user-visible downtime.
- Added monitoring (RED metrics dashboard, alert rule) and a data-drift report with Evidently; wrote a Runbook and a production-readiness checklist scored automatically (<score>/100).
- Automated CI on Gitea Actions: lint, tests, image build, vulnerability scan, and a metrics-diff comment on pull requests.

Honesty rules:

| Say | Do not say |
|---|---|
| "On a laptop with kind" | "production cluster" or "millions of requests" |
| "The API was tested at 10 requests per second" | "scalable" without a measurement |
| "Synthetic data" | "real customer data" |
| "A training course, a capstone project" | "at company X" if it was not |

If someone asks "did you build this yourself?", you must be able to explain every line of the project. Do not put on your résumé anything you do not understand.

## 3. Defense questions (write the answers for yourself)

An interviewer usually asks these:

1. Why an alias and not a stage in MLflow?
2. What happens if `dvc pull` runs without `.env`, and why are the keys not in Git?
3. Why did `dvc repro` run nothing after `dvc pull`?
4. What is the difference between liveness and readiness? In the Demo failure, which one saved you?
5. Why is `kubectl rollout undo` dangerous on a release that Helm manages?
6. Trivy turned red in CI; what do you do? Why is upgrading the library better than an exception?
7. Explain "drift" without the jargon. Why did 3 drifted columns out of 7 not count as "dataset drift"?
8. If traffic grows 100 times, which part breaks first? (An honest answer: what have you not measured?)
9. When should this model be retrained? Who decides?
10. How would you move this project to the cloud? (The On-Prem to Cloud mapping table in the session slides)

## 4. The 3-minute video (optional homework)

From the same `DEMO.md` text but shorter: the problem (20 seconds), the live service and the dashboard (60 seconds), failure and rollback (60 seconds), the readiness score and the ending (40 seconds). Details are in `HOMEWORK.md`.
