# Session 14 Homework (optional): a 3-minute Demo video for your résumé

Deadline: one week after the session. This homework is **optional**, but it is the most valuable homework of the course for your résumé: one link that an interviewer can watch for three minutes and see that you really built it.

## What to do

A video of your terminal and browser screen, **at most 3 minutes**, with your own voice, of the project `~/work/churn-clean` at `v1.0.0`.

Suggested content (the times are approximate):

| Part | Time | What should be visible |
| --- | --- | --- |
| Problem and result | 20 seconds | One sentence + the main number (`dvc metrics show`) |
| Live service | 60 seconds | `curl` to `churn.localhost`, the Grafana dashboard under traffic |
| Failure and rollback | 60 seconds | A failed upgrade, the service still returns 200, `helm rollback` |
| Score and ending | 40 seconds | `scripts/readiness_check.sh` and one sentence about the next step |

Shorten the text from your own `DEMO.md` and read the guide `STORYTELLING.md` (parts 1 and 2).

## Technical tips

- Screen recording: macOS with `Cmd+Shift+5`, Windows with `Win+G`, Linux with OBS. Use a big terminal font and a clean browser window.
- Run `make demo-check` before recording and rehearse the whole text once without recording.
- No password, key or internal address may be visible in the video (`cat .env` is forbidden).
- Put the video somewhere that gives you a link and send the link to the instructor. If you want to put it on your résumé, claim only what you showed on the screen.

## What to hand in

1. The video link.
2. Your final `DEMO.md` file.
3. Three résumé sentences (bullets) built only from your own real numbers and outputs (templates are in `STORYTELLING.md`).
4. A short paragraph: if your readiness score is below 100, which items you did not fix and why, and which one you would fix first if you had time.

> The answers are personal and there is no sample answer.
