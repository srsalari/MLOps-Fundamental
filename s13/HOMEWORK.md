# Session 13 Homework

Deadline: before the start of Session 14 (wrap-up and Demo). All work must go into `main` through a Pull Request from a new branch. Parts 1 and 2 are required; part 3 is optional.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-13
```

Monitoring must be running (`make mon-up`) and `@champion` must exist in MLflow. General rule: every number you state must be proven by the output of a command or a screenshot of the Prometheus or Grafana page.

## 1. Define a simple alert (required)

In the session you saw a sample alert (`ChurnApiDown`: the service is down). Now you write a second alert that catches **service errors**, that is, when the service is running but returns bad responses (the state that `make api-break` created).

Open the file `monitoring/prometheus/alerts.yml`; at the end of the `rules:` list add a new rule. It must have:

- A **name** that says what it means.
- An `expr` that measures the ratio of 5xx requests to all requests over a short window and compares it with a threshold. Hint: look at the expression of the "5xx error ratio" panel in the dashboard (in `churn-api.json` or with Edit on the panel); leave the `/metrics` requests out of the count.
- A `for:` that reduces false alarms.
- A `labels.severity` and an `annotations.summary`.

Then:

```bash
curl -X POST http://localhost:9090/-/reload
```

and on `http://localhost:9090/alerts` check that your rule is there and green. Then really make it fire: `make api-break`, then `make load RPS=10 DURATION=90` in another terminal, and watch the alerts page until it becomes `Pending` and then `Firing`. At the end, run `make api-fix`.

In the `monitoring/` folder write the file `ALERTS.md` (at most one page):

1. What your alert asks, in simple words.
2. Why this threshold and this `for:`? What happens if you set the threshold too low or too high?
3. A screenshot or the text output showing it reached `Firing` (write the times: how many seconds after you broke it).
4. If this alert fires at midnight, what does the first on-call person look at? Three steps. (Hint: the Session 10 `RUNBOOK.md` and the commands `make models` and `docker logs`)

## 2. Prepare the Session 14 Demo (required)

In Session 14 each person shows their project for **5 minutes**. Write the file `DEMO.md` in the project root:

1. **Story** (3 to 5 sentences): what problem does it solve and for whom? (For example, "The sales team wants to know which customers are leaving.")
2. **Diagram** of the architecture, as an image or a text diagram: data, DVC, MLflow, API, Kubernetes, CI, monitoring and how they connect.
3. **Run script**: five to seven commands in the same order you will type them in the Demo, each with one sentence on "what it shows". Each command must have been run before while everything is up, and you write down its output.
4. **If it breaks**: for each command a quick fix or an alternative (for example a screenshot). A Demo without a plan B fails.
5. **Timing**: practice once with a clock and write the total time.

A tip: check which parts work without internet and on another laptop. In Session 14 we start from a clean clone.

## 3. Optional: a quality gate in CI

Choose one of these:

- Change the `ml-ci` workflow so that it turns **red** (not just a comment) if `roc_auc` drops below `main` by more than a chosen amount. Prove it with a PR that makes `C` very bad. Who decides how big the threshold should be?
- Build a new panel in the Grafana dashboard (for example the number of `churn=true` predictions as a share of all), with the Edit button, and then save its JSON in `churn-api.json` so it stays after `make mon-down && make mon-up`.
- Change the script `drift_report.py` so that it exits with code `1` if more than `30%` of the columns have drift, and say in which workflow you would put this.

For each one write: which file you changed, the commands, and what you saw.

## Submit

```bash
git add -A && git commit -m "docs: alert, ALERTS.md and DEMO.md (homework 13)" && git push -u origin feature/homework-13
```

Create a Pull Request. In the PR description write: the alert's name, the chosen threshold with a one-sentence reason, and the Demo practice time. After the Merge:

```bash
~/mlops-lab/scripts/verify.sh s13
```

Send the output to the instructor together with the PR link.
