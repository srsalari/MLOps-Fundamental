# Session 11 Lab — Deploying to Kubernetes with kind

In Session 10 you put the service on a VM and systemd kept it alive. In this session you run the same churn service on **Kubernetes**. Kubernetes does the watching for you: it keeps two copies of the app running all the time, creates a new one if one dies, replaces the old version step by step, and sends traffic only to the copies that are really ready. You will run a real Kubernetes **cluster**, but a small one, on your own laptop, using a tool called **kind** ("Kubernetes in Docker": the node of this cluster is a container).

Most of this session is reading and writing YAML files ("manifests") and watching how the cluster reacts. You will also make a few deliberate mistakes (an image that does not exist, a model that is switched off) to see how Kubernetes protects users.

Estimated time: 75 minutes.

## Before you start

1. Your Session 10 project is in good shape: `main` has the tag `v0.8.0`.
2. The Session 9 image (`churn-api:0.7.0`) is on your laptop and is also pushed to the local registry (`localhost:5001`, a container named `kind-registry`). If you are not sure, you will check this in Step 1 and fix it if needed (`make image` and `make push`).
3. The services from earlier sessions are still there (you did not run `docker compose down -v`).
4. **Docker has at least 8 GB of memory.** Our node with two pods takes about 1.1 GB, but Docker itself and the other services need room too. In Docker Desktop: Settings, then Resources.
5. kind and kubectl are installed on your laptop (they are in the course offline bundle). Run the readiness check:

```bash
~/mlops-lab/s11/preflight.sh
```

If it reports an error, its message tells you the fix. Then update the course repo and keep the path of this folder in a variable:

```bash
git -C ~/mlops-lab pull
```

```bash
K=~/mlops-lab/s11
```

In this session you need **two terminals**: Terminal 1 for the main work, and Terminal 2 only for `port-forward` (from Step 3). If you close a terminal, run the `K=...` line again. Windows users run every command inside WSL Ubuntu, not PowerShell. macOS users: Docker Desktop (or Colima) must be running.

### Important warning about multiple clusters

The `kubectl` tool sends every command to the "current context". When kind creates a cluster, it **changes the current context** and sets it to `kind-mlops`. If your `~/.kube/config` also contains another cluster (for example a work or cloud cluster), a wrong command could reach it. We have two defenses:

- The Makefile of this session always passes `--context kind-mlops` to kubectl.
- For manual commands we use an `alias k` that has the same option built in (you create it in Step 1).

So in this session you always type `k` instead of `kubectl`. And before any important action, check the context:

```bash
kubectl config current-context
```

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| Kubernetes (K8s) | A system that runs and manages containers on several machines: it creates them, keeps them alive, and replaces them |
| kind | A tool that builds a complete Kubernetes cluster out of Docker containers on your laptop; made for practice and testing |
| cluster and node | A cluster is a group of machines; each machine is a node. Our cluster has one node: `mlops-control-plane` |
| context | Which cluster kubectl is connected to right now (`kind-mlops`) |
| namespace | A separate "room" inside the cluster. All our things live in the namespace called `churn` |
| Pod | The smallest unit that runs: one (or more) containers that run together. You can kill and replace a pod at any moment |
| ReplicaSet | A guard that says "always keep N copies of this pod alive". If a pod dies, it creates a new one |
| Deployment | The manager one level up: it creates a ReplicaSet and handles rolling updates and rollbacks. We only write Deployments |
| Service | A fixed name and address in front of the pods. It sends traffic only to pods that are ready |
| label and selector | The labels `app: churn-api` on the pods; a Service and a Deployment find their pods with a selector |
| ConfigMap | Non-secret settings (such as the MLflow address) that we keep separate from the image |
| Secret | Like a ConfigMap but for secret things (passwords, keys). It is not used in this lab; it is explained below |
| readinessProbe | A check that asks "are you ready to take traffic?". If it fails, the pod stays out of the Service, but it is not restarted |
| livenessProbe | A check that asks "are you alive?". If it fails several times in a row, the container is restarted |
| requests and limits | requests: the minimum reserved for the pod. limits: the ceiling it must not pass. Going over the memory ceiling means `OOMKilled` |
| rolling update | Replacing old pods with new ones, one by one, with no downtime |
| rollout undo | Returning a Deployment to its previous version |
| port-forward | A temporary tunnel from your laptop to a Service inside the cluster (for testing) |
| events | Short reports from the cluster ("pod created", "image pulled", "probe failed"). The first place to look when troubleshooting |

### Secret at a glance (concept only)

A **Secret** is like a ConfigMap, but for confidential information such as a database password. A pod receives it as an environment variable, just like a ConfigMap. Two important points:

- The value in a Secret is stored only as base64. base64 is **not encryption**, and anyone who can read the Secret can read the value. Real protection comes from access control (RBAC) and secret-management tools.
- Never commit a YAML file that contains a secret to Git.

This is how you create a Secret (only to show the syntax of the command; it is **not run in this lab**, and `db-pass` and `CHANGE_ME` are examples):

```text
k -n churn create secret generic db-pass --from-literal=password=CHANGE_ME
```

**Why does our API not need a Secret?** Because the pod never connects to SeaweedFS (S3) and does not need an S3 key. The MLflow server fetches the model files from S3 itself and sends them to the pod (this is called proxied artifacts). The only thing the pod knows is the MLflow address (`http://mlflow:5000`), and an address is not secret, so a ConfigMap is enough. If one day an app connects directly to S3 or to a database, its keys would go into a Secret.

## End result

- A cluster named `mlops` (context named `kind-mlops`) with one node, and the local registry `localhost:5001`
- The namespace `churn` with a Deployment named `churn-api` and **two ready pods** (`2/2`)
- A stable Service `churn-api` and access from your laptop with port-forward on `http://localhost:8002`
- You have seen and understood: rolling update, rollout undo, self-healing, readiness in action, and the difference between a ConfigMap change and a rollout
- A new `k8s/` folder and a new Makefile in your project, with the version tag `v0.9.0`

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `k8s/namespace.yaml` | the `k8s/` folder in the project | Creates the namespace called `churn` |
| `k8s/configmap.yaml` | the `k8s/` folder in the project | API settings: MLflow address, model, threshold |
| `k8s/deployment.yaml` | the `k8s/` folder in the project | Two pods from the image, with probes and requests and limits |
| `k8s/service.yaml` | the `k8s/` folder in the project | A fixed address in front of the pods |
| `Makefile` | project root (replaces the Session 10 Makefile) | The new targets `k8s-up`, `k8s-deploy`, `k8s-status`, `k8s-forward` |
| `preflight.sh` | run from this folder | Readiness check before class |

You only run two files from the course repo and do not copy them: `~/mlops-lab/scripts/kind-up.sh` (creates the registry and the cluster) and `~/mlops-lab/k8s/kind-config.yaml` (the cluster configuration). Line-by-line explanation of all the files: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — Cluster and registry (10 min)

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
git describe --tags
```

Expected: `v0.8.0` (if you merged the Session 10 homework, you see something like `v0.8.0-2-g1a2b3c4`; that is fine)

```bash
git switch -c feature/k8s
```

Start the services from earlier sessions. The pods must be able to reach MLflow through the Docker network called `mlops-lab`, so this network must exist:

```bash
cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow
```

```bash
curl -s http://localhost:5050/health
```

Expected: `OK`

```bash
cd ~/work/churn-mlops
```

Replace the Session 10 Makefile with the Makefile of this session (it contains all the old targets):

```bash
cp $K/Makefile .
```

Now create the cluster. This target does two things: it runs the course script (`kind-up.sh`) that creates the registry and the cluster, and then it connects the node to the `mlops-lab` network so the pods can reach `http://mlflow:5000`:

```bash
make k8s-up
```

Expected: **about 1 minute** (the first time, the node image is downloaded too; in class it is usually ready already). Cluster creation messages appear, and at the end something like this:

```
 ✓ Waiting ≤ 2m0s for control-plane = Ready ⏳
 • Ready after 16s 💚
Set kubectl context to "kind-mlops"

You can now use your cluster with:

kubectl cluster-info --context kind-mlops

Have a nice day! 👋
configmap/local-registry-hosting created
NAME                  STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE                       KERNEL-VERSION            CONTAINER-RUNTIME
mlops-control-plane   Ready    control-plane   20s   v1.36.4   172.25.0.2    <none>        Debian GNU/Linux 13 (trixie)   7.0.14-linuxkit (arm64)   containerd://2.3.4
Cluster 'mlops' ready. Registry: localhost:5001  Ingress: http://localhost:8080
```

(Numbers such as the IP, the times, and the `arm64` or `amd64` architecture are different on your system.) The line `Set kubectl context to "kind-mlops"` is exactly what we warned about above. Connecting to the `mlops-lab` network is silent and prints nothing.

If you run `make k8s-up` again, it finishes without errors, because every step first checks whether it was already done.

Check the context:

```bash
kubectl config current-context
```

Expected: `kind-mlops`

If you see something else, look at the troubleshooting table. Now create the `alias` so that from now on you type `k` instead of `kubectl`:

```bash
alias k='kubectl --context kind-mlops'
```

This alias lives only in this terminal. Every time you open a new terminal (including Terminal 2), run this line again. On Windows, only inside WSL.

```bash
k get nodes
```

Expected: one node named `mlops-control-plane` with the status `Ready` (the `ROLES` column shows `control-plane`).

Now look at the Docker containers that kind created:

```bash
docker ps --filter name=mlops-control-plane --filter name=kind-registry --format '{{.Names}}\t{{.Status}}'
```

Expected: two rows, `mlops-control-plane` and `kind-registry`, both `Up`. **Our node is itself a container**; this is why it is called "Kubernetes in Docker".

The app image must be in the registry. From Session 9 you should have `churn-api:0.7.0`:

```bash
docker images churn-api:0.7.0
```

If there is no row, run `make image` first (about 1 minute). Then, in both cases, push the image to the registry (if you already pushed it before, it finishes quickly and that is fine):

```bash
make push
```

Expected: it finishes without errors in about two seconds (layers that are already in the registry from Session 9 are not sent again).

## Step 2 — Manifests and the first deployment (20 min)

Copy the `k8s/` folder into the project:

```bash
cp -r $K/k8s .
```

```bash
ls k8s
```

Expected: four files: `configmap.yaml`, `deployment.yaml`, `namespace.yaml`, `service.yaml`

Open and read each file. The full line-by-line explanation is in [CODE.md](CODE.md); here we only give the idea of each one.

**1. namespace** — a separate room for all our things:

```bash
cat k8s/namespace.yaml
```

Expected: `kind: Namespace` with the name `churn`. Every other file also has `namespace: churn`.

**2. ConfigMap** — the app settings (only three lines of data):

```bash
cat k8s/configmap.yaml
```

Expected: three keys: `MLFLOW_TRACKING_URI` (the address `http://mlflow:5000`), `MODEL_URI` (equal to `models:/churn@champion`) and `PREDICT_THRESHOLD`. These are the same environment variables we gave the app in Sessions 8 to 10.

**3. Deployment** — the most important file:

```bash
cat k8s/deployment.yaml
```

Find these parts:

| Part | Meaning |
| --- | --- |
| `replicas: 2` | Always two pods |
| `strategy` with `maxUnavailable: 0` and `maxSurge: 1` | During an update, first one new pod is added (3 in total), and only when it is ready is one old pod removed. We never have fewer than two ready pods |
| `securityContext` with `runAsUser: 10001` | The app runs as a normal user, not root |
| `image: localhost:5001/churn-api:0.7.0` | The image from the local registry |
| `envFrom` | All keys of the ConfigMap become environment variables |
| `readinessProbe` on `/ready` | When the model is loaded the answer is 200, otherwise 503; until then the pod gets no traffic |
| `livenessProbe` on `/health` | It only asks whether the app answers; three failures in a row mean a restart |
| `resources` | requests: `100m` CPU and `256Mi` memory. limits: `500m` and `512Mi` |

(`100m` means one tenth of a CPU core; `Mi` means mebibytes, the binary megabyte.)

**4. Service**:

```bash
cat k8s/service.yaml
```

Expected: no `type` is written (the default is ClusterIP: an address only inside the cluster), and port 80 goes to `targetPort: http`, which is the port named `http` in the Deployment (8000). The Service finds the pods with `selector: app: churn-api`.

Now deploy. The `k8s-deploy` target first creates the namespace, then applies the whole folder, and waits until all pods are ready:

```bash
make k8s-deploy
```

Expected: **about 11 seconds** (the first time, if the node does not have the image yet, a few seconds more for the download). The output looks something like this:

```
kubectl --context kind-mlops apply -f k8s/namespace.yaml
namespace/churn created
kubectl --context kind-mlops apply -f k8s/
configmap/churn-api-config created
deployment.apps/churn-api created
namespace/churn unchanged
service/churn-api created
kubectl --context kind-mlops -n churn rollout status deployment/churn-api --timeout=180s
Waiting for deployment "churn-api" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "churn-api" rollout to finish: 1 of 2 updated replicas are available...
deployment "churn-api" successfully rolled out
```

Why do we apply the namespace separately first? Because with `apply -f k8s/` the files are read in alphabetical order, and `configmap.yaml` comes before `namespace.yaml`; without a ready namespace, the ConfigMap would fail with `namespace "churn" not found`.

Look at the status:

```bash
make k8s-status
```

Expected: four tables one after another, and at the end the rollout history:

- `deployment.apps/churn-api` with `READY 2/2`
- one `replicaset.apps/churn-api-<number-and-letters>` with `DESIRED 2` and `READY 2`
- two `pod/churn-api-<...>`, both `1/1` and `Running`
- `service/churn-api` of type `ClusterIP` with port `80/TCP`
- a `REVISION` / `CHANGE-CAUSE` table with one row (revision number `1`)

**See the chain:** the Deployment created a ReplicaSet, and the ReplicaSet created two Pods. The pod name starts with the ReplicaSet name (`churn-api-79dd5596d8-...`); this is how you can tell from a pod's name which version of the Deployment it belongs to. (The letters in the middle of the name are different on your system.)

Look at the pods in detail:

```bash
k -n churn get pods -o wide
```

Expected: two pods with `READY 1/1`, `STATUS Running`, `RESTARTS 0`, each with an internal IP like `10.244.0.7` and `NODE` equal to `mlops-control-plane`. Both are on the same node because our cluster has one node.

Look at the other resources of the namespace too:

```bash
k -n churn get deploy,rs,svc,cm
```

Expected: the Deployment with `2/2`, one ReplicaSet, a Service of type `ClusterIP`, and two ConfigMaps: `churn-api-config` (with `DATA 3`, ours) and `kube-root-ca.crt` (created automatically; ignore it).

## Step 3 — Access, logs and events (15 min)

A ClusterIP Service is visible only inside the cluster. To test from your laptop, we create a temporary tunnel.

**Open Terminal 2** (or a new tab) and in it run:

```bash
cd ~/work/churn-mlops
```

```bash
make k8s-forward
```

Expected: two lines, and the terminal stays busy (**do not close it and do not press Ctrl+C**):

```
Forwarding from 127.0.0.1:8002 -> 8000
Forwarding from [::1]:8002 -> 8000
```

(`8002` is the laptop port; port 8001 belonged to the Session 9 container and 8090 to the Session 10 VM.) `make k8s-forward` passes the context name itself from the Makefile, so it does not need the alias.

**Go back to Terminal 1** (and make sure the alias is set):

```bash
curl -s localhost:8002/ready
```

Expected (the version number is the version of your `@champion`): `{"status":"ready","model_version":"2"}`

```bash
curl -s -X POST localhost:8002/predict -H 'Content-Type: application/json' -d @examples/customer.json
```

Expected:

```
{"churn_probability":0.9032,"churn":true,"threshold":0.5,"model_version":"2"}
```

It is the same 0.9032 as in Sessions 8 to 10: the app is the same, only what runs it has changed.

### Logs

```bash
k -n churn logs deploy/churn-api --tail=5
```

Expected: first a line `Found 2 pods, using pod/churn-api-...` (because the Deployment has two pods, kubectl picked one), and then five JSON lines: the `/ready` and `/health` requests that Kubernetes itself sends for the probes, and at the end `prediction` and `request POST /predict` with `"status": 200`. The app log (the structured JSON from Session 8) is right here and does not go to a file: the app writes to stdout and Kubernetes collects it.

### events

```bash
k -n churn get events --sort-by=.lastTimestamp
```

Expected: in time order, the creation events: `Scheduled` (the pod reached the node), `SuccessfulCreate` (the ReplicaSet created two pods), `Pulled` (the image is ready; for example `... in 19ms` because it was already on the node), `Created`, `Started`. **You also see one `Warning` line for each pod; do not be afraid of it:**

```
Warning  Unhealthy  ...  Readiness probe failed: Get "http://10.244.0.6:8000/ready": dial tcp 10.244.0.6:8000: connect: connection refused
```

It means the first readiness check arrived five seconds after the start and uvicorn was not up yet (`connection refused`). This is **normal**: the pod stayed `0/1` only until then and then became ready. You should only worry if this warning keeps repeating and the pod never becomes ready.

### describe

```bash
k -n churn describe pod -l app=churn-api | grep -E "^Name:|Limits|Requests|cpu|memory|Liveness|Readiness|Environment Variables from|churn-api-config"
```

Expected: for each pod, several lines including:

```
    Limits:
      cpu:     500m
      memory:  512Mi
    Requests:
      cpu:      100m
      memory:   256Mi
    Liveness:   http-get http://:http/health delay=10s timeout=1s period=10s successThreshold=1 failureThreshold=3
    Readiness:  http-get http://:http/ready delay=5s timeout=1s period=5s ...
    Environment Variables from:
      churn-api-config  ConfigMap  Optional: false
```

What you wrote in the YAML is confirmed here in the cluster's own words. (If you want to read the complete `describe`, run it without `grep`; its `Events:` section at the end is useful too.)

### Self-healing

First look at the pod names:

```bash
k -n churn get pods
```

Copy the name of one of them and put it in place of `NAME` (you must type the real name yourself; it looks like `churn-api-79dd5596d8-t9k5m`):

```bash
k -n churn delete pod NAME
```

Expected: `pod "churn-api-..." deleted from churn namespace`. Immediately list the pods again:

```bash
k -n churn get pods
```

Expected: there are again **two pods**, but one is new (`AGE` a few seconds), and in the first seconds it is `0/1 Running`. Run it again after about 12 seconds and both are `1/1`. The ReplicaSet saw that 2 are needed and only 1 existed, so it created one by itself. You did nothing. This is the difference between Kubernetes and "a container you started by hand". (Unlike the systemd of Session 10, this time the machine does not even have to be healthy; the new pod may start on another node.)

If Terminal 2 suddenly shows `lost connection to pod` or a similar error: port-forward connects to one specific pod, and you killed that pod. In Terminal 2 run `make k8s-forward` again. Do the same in the following steps whenever the pods change.

## Step 4 — Rollout and rollout undo (15 min)

### A broken update

Scenario: someone put a new tag in the Deployment that does not exist. We never built image `0.7.1`:

```bash
k -n churn set image deployment/churn-api api=localhost:5001/churn-api:0.7.1
```

Expected: `deployment.apps/churn-api image updated`

```bash
k -n churn rollout status deployment/churn-api --timeout=45s
```

Expected: after 45 seconds:

```
Waiting for deployment "churn-api" rollout to finish: 1 out of 2 new replicas have been updated...
error: timed out waiting for the condition
```

This message means "something did not go right; **read the events**". Look at the pods:

```bash
k -n churn get pods
```

Expected: three pods. Two old pods `1/1 Running` and one new pod with `0/1` and the status `ErrImagePull` or `ImagePullBackOff`:

```
churn-api-79dd5596d8-t9k5m   1/1   Running            0   76s
churn-api-79dd5596d8-xzg47   1/1   Running            0   76s
churn-api-b4f9664df-hdrhp    0/1   ImagePullBackOff   0   45s
```

(`BackOff` means "the download failed and I will try again after a while, each time with a longer gap".) Read the cause from the events:

```bash
k -n churn get events --sort-by=.lastTimestamp
```

Expected: a line like the one below (shortened):

```
Failed to pull image "localhost:5001/churn-api:0.7.1": rpc error: code = NotFound desc = failed to pull and unpack image ... localhost:5001/churn-api:0.7.1: not found
```

After it, `Error: ErrImagePull` and `Error: ImagePullBackOff` also appear in `Events`. The cause is clear: `not found` means that tag is not in the registry.

**The main point:** even though the rollout got stuck, users saw no problem. The two old pods are still `1/1` and the Service sends traffic only to them. This is the result of `maxUnavailable: 0`: until the new pod is ready, the old ones are not removed. If the port-forward is still alive, try:

```bash
curl -s localhost:8002/ready
```

Expected: still `{"status":"ready","model_version":"2"}`

The Deployment history:

```bash
k -n churn rollout history deployment/churn-api
```

Expected:

```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

Revision 2 is this broken version. The `CHANGE-CAUSE` column is empty; we will fill it in later. Now go back to the previous version:

```bash
k -n churn rollout undo deployment/churn-api
```

Expected: two lines. First a `Warning` and then the result itself:

```
Warning: resource deployments/churn-api was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/churn-api rolled back
```

**Understand the warning:** `kubectl apply` puts a note (an annotation) on the Deployment saying "the last file applied was this one". `rollout undo` does not change that note. This means your `deployment.yaml` file and the reality in the cluster are briefly a little different. Here this is fine because our file still has the correct image (`0.7.0`). In real teams, the source of truth is the files in Git, and a permanent rollback means fixing the file in Git and running `apply` again.

```bash
k -n churn rollout status deployment/churn-api
```

Expected: `deployment "churn-api" successfully rolled out`

```bash
k -n churn rollout history deployment/churn-api
```

Expected: two rows, `2` and `3` (not `1` and `2`). The undo created a new revision (3) with the same content as revision 1 and removed 1. The number only goes up.

To make the history readable for people, record the reason for the change on the Deployment:

```bash
k -n churn annotate deployment/churn-api kubernetes.io/change-cause="serve @champion again" --overwrite
```

```bash
k -n churn rollout history deployment/churn-api
```

Expected: the last row (the current revision) now has the text `serve @champion again` in the `CHANGE-CAUSE` column.

### Changing the model with a ConfigMap

Now another change: instead of changing the image, we change the **model version**. Change the ConfigMap with the `patch` command so that the model becomes version 1 (instead of `@champion`):

```bash
k -n churn patch configmap churn-api-config -p '{"data":{"MODEL_URI":"models:/churn/1"}}'
```

Expected: `configmap/churn-api-config patched`

Check the pods. To be sure, we ask directly from inside a pod (with port-forward you might reach a different pod):

```bash
k -n churn exec deploy/churn-api -- python -c "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:8000/ready').read().decode())"
```

Expected: still `{"status":"ready","model_version":"2"}`. **The ConfigMap changed but the pods did not.** The reason: environment variables are read only when a pod starts. The pods must be created again, and the simplest way is a rolling restart:

```bash
k -n churn rollout restart deployment/churn-api
```

```bash
k -n churn rollout status deployment/churn-api
```

Expected: several `Waiting for deployment...` lines and at the end `successfully rolled out`.

```bash
k -n churn exec deploy/churn-api -- python -c "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:8000/ready').read().decode())"
```

Expected: `{"status":"ready","model_version":"1"}`. Now the model is version 1.

Suppose that was a mistake. Do we go back with `rollout undo`?

```bash
k -n churn rollout undo deployment/churn-api
```

```bash
k -n churn rollout status deployment/churn-api
```

Expected: `successfully rolled out`. Now ask for the version:

```bash
k -n churn exec deploy/churn-api -- python -c "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:8000/ready').read().decode())"
```

Expected: **still** `{"status":"ready","model_version":"1"}`!

Why? `rollout undo` restores only the **pod template** (image, probes, resources...). The ConfigMap is not part of the Deployment history and lives on its own. The new pods read the current ConfigMap (which has `models:/churn/1`). This is a real trap: **undo does not roll back everything.**

The right way: put the file back to its correct state (which is in Git and in the `k8s/` folder), apply it again, and restart the pods:

```bash
k apply -f k8s/configmap.yaml
```

Expected: `configmap/churn-api-config configured`

```bash
k -n churn rollout restart deployment/churn-api
```

```bash
k -n churn rollout status deployment/churn-api
```

```bash
k -n churn exec deploy/churn-api -- python -c "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:8000/ready').read().decode())"
```

Expected: `{"status":"ready","model_version":"2"}`, which means `@champion` again. The lesson: **the files in `k8s/` in Git are the source of truth.** After testing, move every manual change (`patch`, `set image`) into the file, or wipe it out by running `apply` from the file.

If the port-forward in Terminal 2 has dropped, run `make k8s-forward` again there (the pods it was connected to have changed).

## Step 5 — Readiness in action and wrap-up (15 min)

The last experiment: let's see what the readiness probe does in a real failure. Scenario: MLflow is switched off, and at that exact moment a rollout starts (for example a normal deploy).

First, in Terminal 2, check that the port-forward is alive. If it has dropped, run `make k8s-forward` again. Then in Terminal 1, switch off MLflow:

```bash
cd ~/mlops-lab/compose && docker compose stop mlflow
```

```bash
cd ~/work/churn-mlops
```

Now start a rollout:

```bash
k -n churn rollout restart deployment/churn-api
```

```bash
k -n churn rollout status deployment/churn-api --timeout=40s
```

Expected: after 40 seconds `error: timed out waiting for the condition`. Look at the pods:

```bash
k -n churn get pods
```

Expected: one new pod with `0/1 Running` (and `RESTARTS 0`) and two old pods `1/1`. The new one is **neither dead nor restarted; it is just not ready.** See the cause in the log of that pod (use the name of the pod with `0/1`):

```bash
k -n churn logs NAME | grep model_load_failed
```

(`--tail` alone is not enough: this line is printed once when the pod starts, and the probes write new lines every few seconds.) Expected: one line with `"event": "model_load_failed"` and `"uri": "models:/churn@champion"` and a message like `MLflow server not reachable at http://mlflow:5000 (ConnectionError)`. And in the events:

```bash
k -n churn get events --sort-by=.lastTimestamp
```

Expected: a line like `Readiness probe failed: HTTP probe failed with statuscode: 503`. The app itself returns 503 because it could not load the model.

Now the most important point: **what do users see?** Send several requests in a row:

```bash
for i in 1 2 3 4; do curl -s localhost:8002/ready; echo; done
```

Expected: four times `{"status":"ready","model_version":"2"}`. There are no errors, because the Service sends traffic only to the two old (ready) pods and leaves out the pod that is not ready. This is what readiness does.

And **what did liveness do?** Nothing. `RESTARTS` stayed zero, because `/health` still returned 200 (the app was alive, it just did not have a model). A restart would not have helped either; the problem was MLflow, not the app. Remember the difference between the two:

| Probe | Question | Failure means |
| --- | --- | --- |
| readiness | Are you ready for traffic? | Stay out of the Service (no restart) |
| liveness | Are you alive? | Restart the container |

Switch MLflow back on:

```bash
cd ~/mlops-lab/compose && docker compose start mlflow
```

```bash
curl -s http://localhost:5050/health
```

Expected: `OK` (if it gives an error in the first few seconds, wait a little and try again)

```bash
cd ~/work/churn-mlops
```

```bash
k -n churn get pods
```

Expected: **the not-ready pod is still `0/1`** and does not fix itself. Why? The app loads the model only at startup; after that it does not try again. The fix: delete that pod so that its replacement loads the model (use the name of the pod with `0/1`):

```bash
k -n churn delete pod NAME
```

```bash
k -n churn rollout status deployment/churn-api --timeout=120s
```

Expected: `successfully rolled out`. The rollout that was stuck is finished. Final check:

```bash
k -n churn get pods
```

Expected: two pods, both `1/1 Running`.

This behavior ("staying not ready until someone steps in") is a weak point, and you will think about it in the homework.

### Commit and tag

Git status:

```bash
git status --short
```

Expected: `Makefile` with `M` and `k8s/` with `??`.

```bash
git add k8s Makefile && git commit -m "feat: deploy the API to Kubernetes (kind)"
```

Expected: five files changed (`Makefile` was updated and the four files inside `k8s/` are new).

```bash
git status --short
```

Expected: empty.

```bash
git push -u origin feature/k8s
```

In Gitea (`http://localhost:3000`) create a Pull Request for the branch `feature/k8s` and write this in the description:

```
Deploy the inference API to Kubernetes (kind cluster "mlops").
k8s/: namespace churn, ConfigMap, Deployment (2 replicas, rolling update with maxUnavailable 0,
readiness /ready + liveness /health, requests/limits), ClusterIP Service.
Makefile: k8s-up, k8s-deploy, k8s-status, k8s-forward (every kubectl call uses --context kind-mlops).
No Secret needed: MLflow proxies the artifacts.
```

Review and merge it, then:

```bash
git switch main && git pull
```

```bash
git tag -a v0.9.0 -m "Session 11: Kubernetes deploy on kind"
```

```bash
git push origin v0.9.0
```

---

## Final check

The cluster and the pods must be running (`k -n churn get pods` shows two `1/1` pods), and MLflow must be running too. Then:

```bash
~/mlops-lab/scripts/verify.sh s11
```

Expected: every line is `[PASS]`. If a line says `[FAIL]`, its text tells you what is missing; look at the troubleshooting table. Send the output to the instructor together with your homework.

## Definition of Done

- [ ] The branch `feature/k8s` was created and merged into `main` with a Pull Request
- [ ] `make k8s-up` ran and `kubectl config current-context` is `kind-mlops`
- [ ] You created `alias k` and you know why you should not work without `--context`
- [ ] `make k8s-deploy` finished and `k -n churn get pods` shows two pods with `1/1`
- [ ] From your laptop, through port-forward on 8002, you got the answers of `/ready` and `/predict` (`churn_probability` equal to 0.9032)
- [ ] You deleted a pod and saw it recreated by itself
- [ ] You set an image with a tag that does not exist, the two old pods kept serving, and you went back with `rollout undo`
- [ ] You can explain why `rollout undo` did not revert the ConfigMap change and what the right way was
- [ ] You saw that with MLflow off, the new pod stayed `0/1` and users still got answers
- [ ] You can explain the difference between readinessProbe and livenessProbe with an example
- [ ] You can say why this API does not need a Secret
- [ ] The tag `v0.9.0` is on `main` and pushed
- [ ] `~/mlops-lab/scripts/verify.sh s11` passed all checks with `PASS`

## Troubleshooting

General rule: when something does not work, **read the events first**: `k -n churn get events --sort-by=.lastTimestamp`, then `k -n churn describe pod NAME`, then `k -n churn logs NAME`.

| Symptom | Cause | Fix |
| --- | --- | --- |
| A pod with the status `ErrImagePull` or `ImagePullBackOff` | The tag is not in the registry (a typo, or you have not run `make push` yet), or the registry is off | Run `k -n churn describe pod NAME` and read the `Events` section. Check that `docker ps --filter name=kind-registry` shows `Up`, and run `make push`. In `deployment.yaml`, compare the name and tag carefully (`localhost:5001/churn-api:0.7.0`) |
| Pods stay `0/1 Running` and the events say `Readiness probe failed: HTTP probe failed with statuscode: 503` | The app did not load the model: MLflow is off, or the node is not connected to the `mlops-lab` network | `curl -s http://localhost:5050/health` must print `OK`. Then run `docker network connect mlops-lab mlops-control-plane` (if it says it is already connected, that is fine). See the cause in `k -n churn logs NAME` (`model_load_failed`). Then delete the not-ready pods so they are recreated |
| `CrashLoopBackOff` and `describe` shows `OOMKilled` with `Exit Code: 137` | Memory use went over `limits.memory` and the kernel killed the app. The ceiling is too small | In `k -n churn describe pod NAME` look at the `Last State` section. In `deployment.yaml` raise the limits value (in normal work each of our pods uses about 180Mi, so the ceiling must be somewhat above that) and run `apply`. If you broke it with `set resources`: `k -n churn rollout undo deployment/churn-api` |
| `curl: (7) Failed to connect to localhost port 8002` or `connection refused` | port-forward is not running, or it dropped (the pod it was connected to was replaced) | In Terminal 2 run `make k8s-forward` again. You should see `Forwarding from 127.0.0.1:8002` |
| `make k8s-forward`: `unable to listen on port 8002` / `address already in use` | Another program (or an old port-forward) is using port 8002 | Close it, or give another port: `make k8s-forward FORWARD_PORT=8003` and use the same number in `curl` |
| `kubectl config current-context` shows something other than `kind-mlops` | The current context points to another cluster (for example a work one) | Continue with `k` (which has `--context kind-mlops`) and with `make`, and **never run commands on another cluster without a context**. To set it: `kubectl config use-context kind-mlops`. See all contexts with `kubectl config get-contexts` |
| `k: command not found` | The alias is not defined in this terminal | Run `alias k='kubectl --context kind-mlops'` again (for every new terminal) |
| `kind: command not found` or `kubectl: command not found` | The tool is not installed | Install it from the course offline bundle (`~/mlops-lab/scripts/install-from-bundle.sh`) or ask the instructor; then run `~/mlops-lab/s11/preflight.sh` again |
| Cluster creation fails, or `Waiting ≤ 2m0s for control-plane` never finishes | Docker memory is low, or Docker is not running, or a half-built cluster was left behind | Raise Docker memory to 8 GB or more. If it was built halfway: `kind delete cluster --name mlops` and then `make k8s-up` again (this deletes only your own cluster with this name) |
| `Error from server (NotFound): namespaces "churn" not found` | You applied the files before the namespace was created (`apply -f k8s/` alone) | First `k apply -f k8s/namespace.yaml` and then `k apply -f k8s/`. Or more simply: `make k8s-deploy`, which keeps the right order |
| `error: timed out waiting for the condition` in `rollout status` | The rollout did not finish before the deadline; this message itself is not the cause | Always read the events: `k -n churn get events --sort-by=.lastTimestamp` and `k -n churn get pods` |
| `The connection to the server ... was refused` / `Unable to connect to the server` | The cluster is off (Docker restarted) or the context is wrong | Look at `docker ps --filter name=mlops-control-plane`. If it is missing or `Exited`, run `docker start mlops-control-plane` or `make k8s-up` again (use the full container name) |
| `make: *** No rule to make target 'k8s-up'` | The Session 10 Makefile has not been replaced yet | In Step 1 run `cp $K/Makefile .` |
| `make k8s-up`: `kind-up.sh: No such file or directory` | The course repo is not up to date | `git -C ~/mlops-lab pull` |
| `Cannot connect to the Docker daemon` | Docker is not running | macOS: start Docker Desktop (or `colima start`). Ubuntu and WSL: `sudo systemctl start docker` |
| Windows: commands give strange errors | You are using PowerShell | Run every command inside WSL Ubuntu |
| `verify.sh s11` gives `FAIL` on one of the checks | The cluster or pods are off, or a commit or tag is missing | Read the text of that line; check `k -n churn get pods` and `git describe --tags`, and complete the matching step |
| The tag `v0.9.0` is on an old commit (it was created before the merge) | You created the tag before `git switch main && git pull` | `git tag -d v0.9.0 && git push origin :refs/tags/v0.9.0`, then on the updated `main` tag and push again |

**Keep the cluster.** In Sessions 12 and 13 (ingress, Helm, monitoring) we work on this same cluster. Delete the cluster only when the instructor says so (at the end of the course):

```text
kind delete cluster --name mlops
```

Keep the lab services (SeaweedFS, MLflow, the local registry) too, and do not run `docker compose down -v`. The homework is in [HOMEWORK.md](HOMEWORK.md).
