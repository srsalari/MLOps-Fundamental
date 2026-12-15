# Session 12 Homework

Deadline: before Session 13 starts. All the work goes into `main` through one Pull Request on a new branch. Part 1 is optional, but parts 2 and 3 are required.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-12
```

The cluster must be running, and Traefik and the release named `churn-api` in the namespace named `churn` must work (`make helm-status`). In every new terminal, run the aliases again and check the context (never send commands to the cluster without `--context kind-mlops` or `--kube-context kind-mlops`):

```bash
alias k='kubectl --context kind-mlops'
```

```bash
alias h='helm --kube-context kind-mlops'
```

```bash
kubectl config current-context
```

MLflow must be running too. If the release breaks, `h history churn-api -n churn` and `h rollback churn-api REV -n churn` are the ways back.

General rule of the homework: **write every change in the `chart/` files and apply it with `helm upgrade` (or `make helm-deploy`)**, not with `kubectl edit` or `kubectl set`, so Git and Helm both stay the source of truth. Every number you state must be proven by the output of a real command.

## 1. Optional: a second Ingress

Choose one of these two:

- Add a second host to the Ingress for the prod environment (for example `api.prod.churn.localhost` in addition to `prod.churn.localhost`) and try both with `curl`. This means `ingress.host` must become a list of hosts; what changes in the template (hint: `range`)?
- With the `h template` command, prove that with `ingress.enabled=false` no `Ingress` object is created, and run this for a test release in another namespace.

For each one write: which file you changed, the commands, and what you saw.

## 2. Add a configurable value to the chart and document it (required)

Goal: do what a platform engineer does every day: turn a hard-coded behavior into a **configurable value**, set it for each environment, and write it down for teammates.

### a) Choosing the value

Choose a value that is **fixed in the current chart** and for which a change makes sense. A few suggestions (choose one, or another item with the instructor's approval):

- The timing of the probes (for example `readinessProbe.initialDelaySeconds` or `periodSeconds`)
- `strategy.maxSurge` and `maxUnavailable`
- The Ingress annotations (`ingress.annotations`) or extra labels on all objects
- `nodeSelector` or the pod's `terminationGracePeriodSeconds`
- Turning a part on or off (like `ingress.enabled`, which already exists; another object such as a simple `PodDisruptionBudget`)

Rules:

- The value must have a clear name and get a **default value** and a **comment** (in English, one line) in `values.yaml`.
- The default must give the same behavior as before: with `values.yaml` alone, the `helm template` output **must not differ** from before the change (except for what you intended). Prove this with a command.
- The value must be set **differently** in `values-dev.yaml` or `values-prod.yaml` (or both), with a reason.

### b) Working with the chart

1. Add the value to `values.yaml` and use it in the right template (`templates/...`). If `Chart.yaml` needs a change (for example the chart `version` number), change it and give the reason.

2. Run `make helm-lint` for dev and prod (`make helm-lint STAGE=prod`).

3. Prove the difference in output with `helm template`. Take two outputs (before the change, using `git stash` or the previous commit, and after the change) and compare them with `diff`. Write the commands and only the lines that differ.

4. Update the dev release with `helm upgrade` and prove in the **cluster** that the value was applied. With a command like `k ... get ... -o jsonpath=...` or `k describe`, read the value from the object itself (not from the file).

5. Change the value once with `--set` as well, look at `h history` and `h get values`, and go back to the previous revision with `h rollback`. Write what `h get values churn-api -n churn` showed before and after the rollback, and why.

### c) Documentation

Create a file named `chart/churn-api/README.md` (or, if you prefer, `chart/README.md`). It must have:

- A table of **all** the values of the chart (not only yours): name, default, meaning, example. Your new value must be in it.
- Two example commands: installing dev and installing prod, with `make` or `helm`.
- A section "How to make a safe change": in what order would you use `helm lint`, `helm template` and `helm upgrade --wait`, and why.

Write this file for someone who has never seen the chart and must be able to create a release using only that file.

## 3. Two paragraphs (required)

The text must be your own.

**First paragraph** (four to six sentences): write the difference between `kubectl apply -f k8s/` and `helm install`, with an example from this session. What does Helm keep for you that kubectl did not? Why did `helm install` give an error on objects that kubectl had created?

**Second paragraph** (four to six sentences): in the prod release we pinned the model to a fixed version (`models:/churn/2`), but in dev to `@champion`. Explain the reason for this decision and write in which situation each one suits the team better. Then write what happens in each of the two environments if tomorrow `@champion` moves to version 3, and what work is needed.

## 4. Commit and push

```bash
git add chart && git commit -m "feat: add a configurable chart value and document the chart (homework 12)"
```

If you wrote your notes in a file such as `NOTES-S12.md`, add its name to `git add` too.

```bash
git push -u origin feature/homework-12
```

Create a Pull Request in Gitea and merge it, then:

```bash
git switch main && git pull
```

Apply the release once more with the merged version so the cluster and Git match:

```bash
make helm-deploy
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s12
```

2. The name of the value you chose, the reason for the choice, and the diff of the `chart/` files (the output of `git diff main~1 -- chart` or the PR link)
3. The output of `diff` between the two `helm template` runs (before and after the change) and the command and output that read the value from the cluster
4. The output of `h history churn-api -n churn` and `h get values churn-api -n churn` after the `--set` and rollback experiment, with an explanation
5. The file `chart/churn-api/README.md`
6. The two paragraphs of part 3
7. If you did part 1: the explanation and the outputs

## Grading guide

| Part | What is looked for |
| --- | --- |
| 2a (required) | A value with a clear name, a default and a comment in `values.yaml`; the default does not change the old behavior (proven with a diff); set differently in dev or prod with a reason |
| 2b (required) | `helm lint` green for dev and prod; a diff before and after the change; the value read from the cluster itself; the `--set` and rollback experiment with a correct explanation of `get values` |
| 2c (required) | A README in `chart/`: a complete table of the values (not only the new one), two example commands, and a safe-change section; usable by someone who has not seen the chart |
| 3 (required) | Both paragraphs answered; the difference between kubectl and Helm with an example; a correct analysis of `@champion` versus a fixed version; personal text, not copied |
| 1 (optional) | A change in the file (not by hand), the command and the observed result |
| Overall | `verify.sh s12` green; the PR merged into `main`; the release `deployed` and healthy at the end; no secret or key in a commit; no kubectl or helm command run without a context |
