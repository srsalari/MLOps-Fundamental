# Demo: churn-mlops (5 minutes)

This file is the text of your Demo. Put it in the project root with the name `DEMO.md` and replace every placeholder (a "less than" sign, the capital word FILL, a colon and a hint) with your own numbers and sentences. `scripts/readiness_check.sh` (item X3) does not accept this item while a placeholder is left in the file. Also delete this paragraph at the end.

The golden rule: **every claim has a command or a chart.** Do not say a number you cannot see on the screen. The full storytelling guide, the résumé sentences and the defense questions are in `~/mlops-lab/s14/STORYTELLING.md`.

## Before you start (10 minutes before the Demo)

```bash
cd ~/work/churn-clean && make demo-check
```

Prepare three terminals or three tabs: (1) commands, (2) a browser with Grafana (`http://localhost:3001`) and the drift report, (3) a fixed tab with the "break it" command, not run yet. Make the terminal font big. Do the `cd` into the project folder beforehand.

```bash
set -a; source .env; set +a
```

## 0:00 to 0:30 — Problem and result

Say: <FILL: one sentence, for example "predicting customer churn, from versioned data to a monitored API on Kubernetes">.
Show the architecture diagram in `README.md` and say the main number: <FILL: roc_auc and f1 from `dvc metrics show`>.

## 0:30 to 1:15 — Data and a reproducible pipeline

```bash
git describe --tags && uv run dvc dag
```

```bash
uv run dvc metrics show
```

Say: <FILL: why do these numbers come out the same on every machine? (data by md5 in DVC, parameters in params.yaml, code in Git)>.

## 1:15 to 2:00 — The model life cycle

```bash
make models
```

Show the `gate` column and the `@champion` alias. Say: <FILL: why is promotion to champion not automatic?>.

## 2:00 to 3:00 — The live service and monitoring

```bash
curl -s http://churn.localhost:8080/ready
```

```bash
curl -s -X POST http://churn.localhost:8080/predict -H 'Content-Type: application/json' -d @examples/customer.json
```

Open Grafana in the second tab and create traffic in the terminal (20 seconds):

```bash
make load API_URL=http://localhost:8003 RPS=10 DURATION=20 BAD=0.1
```

Point at the three charts: Rate, Errors, Duration. Say: <FILL: how many milliseconds is your p95 latency and where did you see it?>.

## 3:00 to 4:00 — Failure and rollback

In the third tab run this command (it waits about 30 seconds and fails; talk during that time):

```bash
make helm-deploy STAGE=dev HELM_ARGS="--set config.modelUri=models:/churn/99 --timeout 30s"
```

In the first terminal show that the new pod is `0/1` but the service still answers:

```bash
kubectl --context kind-mlops -n churn get pods
```

```bash
curl -s http://churn.localhost:8080/ready
```

Now the rollback (read the good revision number from `make helm-status`):

```bash
make helm-status
```

```bash
make helm-rollback REV=<FILL: good revision number>
```

Say: <FILL: why did the user not see the failure? (readiness probe)>.

## 4:00 to 4:40 — Drift and the readiness score

Show the report `reports/drift-v1-v2.html` in the browser: the columns with drift are <FILL: column names>.

```bash
QUICK=1 scripts/readiness_check.sh | tail -8
```

Your score: <FILL: score>/100. One item that is incomplete and that you plan to fix: <FILL: item>.

## 4:40 to 5:00 — Wrap-up

Three sentences: what you built, what you learned, what the next step is (<FILL: for example canary or GitOps>). Then: "Questions?"

## If something breaks (plan B)

- The chart was empty: run `make load DURATION=30` again and set the Grafana range to `Last 5 minutes`.
- `churn.localhost` did not answer: run `curl -H 'Host: churn.localhost' http://localhost:8080/ready` instead.
- The rollback got stuck: show `make helm-status` and say what you would do; defending the process is worth more than a perfect Demo.
- You are running out of time: drop the drift part, not the failure and rollback part.
