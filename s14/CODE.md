# Session 14 Code Walkthrough

In this session the model and API code does not change. The new files fall into three groups: the scoring script, the documents (Runbook, README, Demo) and two Makefile targets.

Files of this session:

- `scripts/readiness_check.sh`: the scoring script (Step 4).
- `PRODUCTION-READINESS.md`: the list of 34 items with points and the manual check command (read only).
- `RUNBOOK.md`, `README.project.md` (becomes the project's `README.md`) and `DEMO.md`: the document templates (Step 5).
- `STORYTELLING.md`: the Demo and résumé guide (read only).
- `Makefile`: the targets `demo-check` and `readiness` are added to the end of the Session 13 Makefile.
- `preflight.sh`: the readiness check before class (it is not teaching code).

The comments inside the files are short; this file explains everything in more detail.

---

## `scripts/readiness_check.sh`

A bash script that measures the project with a checklist. It only reads and changes nothing. It has three parts:

1. **Settings** at the start: the service addresses come from environment variables and the defaults are the class values (for example `SERVICE_URL`, `KCTX`, `TAG`). That is why it works unchanged on every student's laptop.

2. **Check functions** whose names start with `c_`. Each function measures one item and answers with its return code:

| Return code | Meaning |
|---|---|
| `0` | It holds (PASS) |
| `1` | It does not hold (FAIL) |
| `77` | Not measured (SKIP): for example you did not give the Gitea password or you set `QUICK=1` |

A simple example:

```bash
c_dockerfile() { [ "$(grep -c '^FROM ' Dockerfile)" -ge 2 ] && grep -q '^USER ' Dockerfile && grep -q '^HEALTHCHECK' Dockerfile; }
```

It means: the Dockerfile has at least two `FROM` lines (two stages), one `USER` and one `HEALTHCHECK`. The `&&` operator means all three must be true.

3. **The engine** and the list of items: the function `item` takes these: the item code, the points, the sessions, the function name, the description and "how to fix it". It runs the function, prints the result and adds up the points:

```bash
item S3 3 9 c_dockerfile "Dockerfile: 2 stages, non-root USER, HEALTHCHECK" "s09/README.md step 2"
```

At the end it prints the total score, the points that were not measured, the red items and a "verdict", and the last line is `SCORE=97/100` (so `verify.sh` can read it by machine). Exit code `0` means a score of 80 or more.

A few technical points worth knowing:

| Part of the code | Why it is this way |
|---|---|
| `git grep -F -e "$sec"` in item R2 | It searches for the S3 secret in all tracked files and in the whole Git history. The secret is never printed |
| `helm template ... \| grep readinessProbe` in D2 | It turns the chart into YAML without a cluster and checks that the probe and resources are in the output |
| `curl -u "$GU:$GP"` in O2 | The Gitea Actions runs API asks for a password even for a public repository (Session 13) |
| `local` in functions | The variable stays inside the function and does not affect the rest |
| `set -uo pipefail` | An undefined variable becomes an error and an error in the middle of a pipe is not lost. We deliberately left out `-e`: the checks must be allowed to fail and the script must go on |

## `Makefile` (two new targets)

```make
demo-check:
	@curl -fsS --max-time 5 $(SERVICE_URL)/ready ...
	@QUICK=1 scripts/readiness_check.sh | tail -8
```

`demo-check` asks three addresses (the service, Prometheus, Grafana) with `curl` and shows a quick score (`QUICK=1` means skip pytest and Trivy; about 10 seconds). The `@` at the start of a line means the command itself is not printed, only its output. The target `readiness` gives the full score.

## The documents

`RUNBOOK.md` is the "run it without thinking" file: each section (Start, Health check, Stop, Restart, Logs, Rollback) has only the real commands of this project. The placeholders (a "less than" sign, the word FILL, a colon and a hint) are the places only you know (the owner, the SLO, your own incident). `README.project.md` is the first page of the repository; `DEMO.md` is the timed text of the Demo. The script `readiness_check.sh` checks that the required sections exist and that no placeholder is left.
