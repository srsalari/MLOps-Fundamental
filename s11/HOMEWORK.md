# Session 11 Homework

Deadline: before Session 12 starts. All the work goes into `main` through one Pull Request on a new branch. Part 1 is optional, but parts 2 and 3 are required.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-11
```

The cluster must be running and `make k8s-deploy` must work in it. In every new terminal, run the alias again and check the context (never send commands to the cluster without `--context kind-mlops`):

```bash
alias k='kubectl --context kind-mlops'
```

```bash
kubectl config current-context
```

MLflow must be running too. If you break the pods, `k apply -f k8s/` and `k -n churn rollout undo deployment/churn-api` are the ways back.

General rule of the homework: **write every change you make in the `k8s/` files and apply it with `apply`** (not with manual `set` or `edit`), so Git stays the source of truth. Every number you state must be proven by the output of a real command.

## 1. Optional: four replicas and one more change

Choose one of these two:

- Raise `replicas` to 4. How many pods do you have? How many seconds until all are ready? Does the cluster (one node) have room? (Look at `describe node` and the `Allocated resources` section.)
- Create a second ConfigMap for `PREDICT_THRESHOLD` and change the Deployment so the threshold is read from it. Then compare the prediction for the same customer with 0.90 and 0.50.

For each one write: which file you changed, the commands, and what you saw.

## 2. Tune resources and probes (required)

Goal: find a **documented and measured setting** for the API. Instead of "guessing", numbers from commands.

### a) Find the right memory

1. Measure the real memory use of one pod when it is idle and after a few dozen `/predict` requests. Write the command and the output. (Hint: if `k top pod` does not work in the cluster, read the usage from inside the container; try the files `/sys/fs/cgroup/memory.current` or `/sys/fs/cgroup/memory/memory.usage_in_bytes` with `k exec`. Explain the method that worked.)

2. Lower `limits.memory` in `deployment.yaml` to several different values, run `apply` each time, and wait until the result is clear. Find the smallest value at which the pod still starts without `OOMKilled` and without a high `RESTARTS`. For each value write:

| Limit value | Did the pod become ready? | `RESTARTS` | `Last State` in `describe` |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

3. After finding that limit, choose a **safe limit** (why not the limit itself?) and put it in the file. Set `requests.memory` too, with a reason. Write why you made requests and limits equal or different.

Note: clean up each failed experiment with `rollout undo` or by applying the correct file again. At the end the cluster must be healthy at `2/2`.

### b) startupProbe

The app loads the model only at startup; if MLflow is slow, the start takes long. Add a **startupProbe** to `deployment.yaml` that:

- uses `/ready`,
- gives the app about 60 seconds to start,
- and, until the startupProbe has succeeded, liveness and readiness do not run (this is Kubernetes behavior itself; read the reason in the documentation and write it in one sentence).

Then test it: switch MLflow off, run `rollout restart` and watch the behavior of the new pod; switch MLflow on again and see what happens **without deleting the pod by hand**. Choose the values of `failureThreshold` and `periodSeconds` so that their product gives what you intend. Write:

- Before the startupProbe, with MLflow off, what was the state of the pod (Step 5 of the lab)? And what is it now?
- Why does this change solve, or not solve, the problem of "the pod staying not ready forever"? Be honest.

### c) Watch a rollout

Make a harmless change in the Deployment (for example `periodSeconds` in readiness, or a new label on the pod template) and apply it with `apply`. At the same time, in another terminal, run this:

```bash
k -n churn get pods -w
```

(Stop it with Ctrl+C.) From the output, explain:

- During the rollout, what was the maximum number of pods at the same time, and why? (Relate it to `maxSurge` and `maxUnavailable`.)
- What happened to the old ReplicaSet? Was it deleted? Look with `k -n churn get rs` and say why this matters for rollback.
- With `k -n churn rollout history`, how many revisions do you have? Record a `change-cause` for your own change.

## 3. Two paragraphs (required)

The text must be your own.

**First paragraph** (four to six sentences): write the difference between a pod, a ReplicaSet, a Deployment and a Service, with an example from this session. If we delete a pod by hand, who creates it again, and what happens if we delete the Deployment?

**Second paragraph** (four to six sentences): explain why this API does not need a Secret. Then write under what conditions a Secret would be needed, what you would put in it, and why base64 is not protection.

## 4. Commit and push

```bash
git add k8s && git commit -m "feat: tune k8s resources and probes (homework 11)"
```

If you wrote your notes in a file such as `NOTES-S11.md`, add its name to `git add` too.

```bash
git push -u origin feature/homework-11
```

Create a Pull Request in Gitea and merge it, then:

```bash
git switch main && git pull
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s11
```

2. The table of part 2a with real numbers, and the commands you used to measure memory
3. The final `k8s/deployment.yaml` file (with the `startupProbe`) and an explanation of how you chose the numbers
4. The output of `k -n churn describe pod` (the `Limits`, `Requests`, `Startup`, `Liveness`, `Readiness` sections)
5. The summary of your observation in part 2c and the answers to its questions
6. The two paragraphs of part 3
7. If you did part 1: the explanation and the outputs

## Grading guide

| Part | What is looked for |
| --- | --- |
| 2a (required) | A real measurement of usage; a table with several values and the observed result; a safe limit with a reason; a clear difference between requests and limits |
| 2b (required) | A correct `startupProbe` in the file; a test with MLflow off; an honest explanation of what was solved and what was not |
| 2c (required) | Observation of the rollout with a correct link to `maxSurge` and `maxUnavailable`; the role of the old ReplicaSet; a recorded `change-cause` |
| 3 (required) | Both paragraphs answered; concepts with examples; personal text, not copied |
| 1 (optional) | A change in the file (not by hand), the command and the observed result |
| Overall | `verify.sh s11` green; the PR merged into `main`; the cluster healthy at `2/2` at the end; no secret or key in a commit; no kubectl command run without a context |
