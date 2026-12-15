# Session 11 Code Walkthrough

In Session 10 we deployed the service on a VM with Ansible. In this session we run the same service on **Kubernetes**. The Python code of the app and the Session 9 image do not change; this session has "desired state description" files that we give to the cluster.

Files in this session:

- File `k8s/namespace.yaml`: a separate "room" called `churn`.
- File `k8s/configmap.yaml`: the app settings (non-secret).
- File `k8s/deployment.yaml`: two pods from the image, with probes and resources. This is the most important file of the session.
- File `k8s/service.yaml`: a fixed address in front of the pods.
- File `Makefile`: new variables and targets for the cluster.
- Course repo files that you only run: `scripts/kind-up.sh` and `k8s/kind-config.yaml`.
- File `preflight.sh`: readiness check before class (it is not teaching code and is not explained here).

The comments inside the files are short; this file explains everything in more detail.

---

## Basic concept: desired state and the control loop

A YAML file in Kubernetes does not say "run these commands". It says "I want **this**". For example, `replicas: 2` means "two pods". Kubernetes keeps comparing the real state with the desired state and corrects any difference. This loop is called a "controller". This is why, when you deleted a pod, it was created again by itself: the real state (1 pod) differed from the desired state (2 pods).

Every YAML file has the same four top parts:

| Field | Meaning |
|---|---|
| `apiVersion` | The API version of this resource type (`v1` for basic things, `apps/v1` for Deployment) |
| `kind` | The resource type (`Namespace`, `ConfigMap`, `Deployment`, `Service`) |
| `metadata` | The name and identifying properties (name, namespace, labels) |
| `spec` or `data` | The content itself: what we want |

YAML works with indentation, two spaces per level, and **never with TAB**. Lines that start with `- ` are members of a list.

---

## File `k8s/namespace.yaml`

**What the file does:** it creates a namespace called `churn`. All the resources of our service go inside it, so they are separate from other resources (for example later sessions: ingress, monitoring) and can all be deleted with one command.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: churn
```

- `apiVersion: v1` and `kind: Namespace`: the resource type.
- `metadata.name: churn`: the name of the namespace. No `spec` is needed.

Note: a Namespace is not itself inside any namespace (it is a "cluster-wide" resource), so it has no `namespace:` field.

---

## File `k8s/configmap.yaml`

**What the file does:** it keeps the app settings separate from the image. The image is built once, but each environment needs different settings.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: churn-api-config
  namespace: churn
```

- `kind: ConfigMap`: a set of key and value pairs.
- `name: churn-api-config`: the name that the Deployment points to (in `configMapRef`).
- `namespace: churn`: it must be the same namespace as the Deployment; a ConfigMap is visible only in its own namespace.

```yaml
data:
  MLFLOW_TRACKING_URI: http://mlflow:5000
  MODEL_URI: models:/churn@champion
  PREDICT_THRESHOLD: "0.5"
```

Three key and value pairs:

| Key | Meaning |
|---|---|
| `MLFLOW_TRACKING_URI` | The MLflow address inside the Docker network called `mlops-lab`. The name `mlflow` works only if the node is connected to that network (which `make k8s-up` does) |
| `MODEL_URI` | Which model to serve. `models:/churn@champion` means the version that has the alias `champion`. To pin a version: `models:/churn/1` |
| `PREDICT_THRESHOLD` | The decision threshold (a probability above it means `churn: true`) |

The value `"0.5"` is in quotes on purpose. In a ConfigMap all values must be **strings**; without the quotes, YAML reads it as a number and gives an error.

There is also a fourth variable that is not here: `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false` is already set inside the Session 9 image, so we did not need to write it again.

**Why do we have no Secret?** None of these three values is secret. And the app has no key that it would put in a Secret: the MLflow server fetches the model from S3 itself and sends it to the app (proxied artifacts), so the pod needs no direct access to SeaweedFS and no key.

One important property: **changing a ConfigMap does not change running pods.** Environment variables are read only when the pod is created. After changing a ConfigMap you must run `rollout restart`. And `rollout undo` does not revert a ConfigMap change, because a ConfigMap is not part of the Deployment history.

---

## File `k8s/deployment.yaml`

**What the file does:** it says "run two copies of this image, with these health checks and this resource ceiling, and whenever something changes, change it step by step".

### Header

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: churn-api
  namespace: churn
  labels:
    app: churn-api
```

- `apiVersion: apps/v1`: Deployment belongs to the `apps` group.
- `name: churn-api`: the name of the Deployment (in commands: `deployment/churn-api`).
- `labels: app: churn-api`: a label on the Deployment itself; for us it is only convenient for searching (you can filter with `-l app=churn-api`). The more important label is on the **pods**, which comes below.

### replicas and selector

```yaml
spec:
  replicas: 2
  selector:
    matchLabels:
      app: churn-api
```

- `replicas: 2`: always two pods. This number is the desired state. With `k -n churn scale deployment/churn-api --replicas=3` you can change it temporarily, but the file is the source of truth.
- `selector.matchLabels`: how does the Deployment know which pods are its own? The pods that have the label `app: churn-api`. **This must be exactly the same as the label in `template.metadata.labels`**, otherwise Kubernetes rejects the file. (After the Deployment is created, the selector cannot be changed.)

### strategy

```yaml
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
```

- `type: RollingUpdate`: a step-by-step update (the default). The other option is `Recreate`, which kills everything and then creates it again, so it has downtime.
- `maxUnavailable: 0`: never let the number of **ready** pods fall below `replicas`. That is, remove an old pod only when its replacement is ready.
- `maxSurge: 1`: during the work, one **extra** pod is allowed (so up to 3 pods).

The result: an update goes like this: one new pod is created (3 pods), we wait until it is ready, one old pod is removed (2 pods), and it repeats. If the new pod never becomes ready (like a missing image), the old ones stay untouched and the user notices nothing. This is exactly what you saw in the lab.

### template: the pod template

```yaml
  template:
    metadata:
      labels:
        app: churn-api
    spec:
```

`template` is the shape of every pod. The ReplicaSet creates pods from it. `labels: app: churn-api` is the same label that the `selector` (in both the Deployment and the Service) looks for. **Changing anything inside `template` creates a new rollout (and a new ReplicaSet)**; changing `replicas` does not.

### securityContext

```yaml
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
```

- `runAsNonRoot: true`: if the container wants to run as root, Kubernetes does not start it.
- `runAsUser: 10001`: run as the user with number 10001.

Why both? In the Session 9 `Dockerfile` we wrote `USER app`, which is a user by **name**. To check `runAsNonRoot`, Kubernetes needs a **number** and cannot turn a name into a number. Without `runAsUser`, the pod start would be rejected with an error (Kubernetes cannot prove that the user `app` is not root). The number 10001 is the uid of the user `app` in the image.

### container

```yaml
      containers:
        - name: api
          image: localhost:5001/churn-api:0.7.0
          ports:
            - name: http
              containerPort: 8000
```

- `containers:` the list of containers in the pod; we have one. The line `- name: api` is the first member of the list.
- `name: api`: the container name (the same name appears in the command `set image ... api=...`).
- `image: localhost:5001/churn-api:0.7.0`: the image from the local registry. An important point: we write a **fixed**, specific tag, not `latest`. With `latest` you cannot tell exactly which version is running, and rollback makes no sense. The node maps the name `localhost:5001` to the real registry (`kind-registry`), which `kind-up.sh` sets up.
- `ports`: the port the app listens on. `name: http` is a **name** for the port and `containerPort: 8000` is its number. The Service and the probes point to it by this name, so if the app port ever changes, only this one line changes. (This field is only documentation and naming; it does not open the port.)

### envFrom

```yaml
          envFrom:
            - configMapRef:
                name: churn-api-config
```

Turn all the keys of the ConfigMap named `churn-api-config` into environment variables of this container: `MLFLOW_TRACKING_URI`, `MODEL_URI`, `PREDICT_THRESHOLD`. The app reads them from the environment, just as in Sessions 8 and 9. If no ConfigMap with this name exists, the pod does not start and you see an error in `describe` (`Optional: false` in the `describe` output means exactly this: the ConfigMap must exist).

### readinessProbe

```yaml
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 3
```

The question of this probe: "Is this pod ready to receive traffic?"

- `httpGet` with `path: /ready`: Kubernetes sends a `GET /ready`. An answer from 200 to 399 means success. In our app, `/ready` returns 503 until the model is loaded.
- `port: http`: the port with the name `http` (that is 8000). We defined the name above.
- `initialDelaySeconds: 5`: the first check comes 5 seconds after the container starts. (This is why you see a `connection refused` warning in the events: uvicorn is not up yet.)
- `periodSeconds: 5`: repeat every 5 seconds.
- `failureThreshold: 3`: three failures in a row are needed before the pod is declared "not ready".

When readiness fails, **the pod leaves the Service (it gets no traffic), but it is not restarted.** And during a rollout, a not-ready pod does not count as "ready", so `maxUnavailable: 0` does not remove the old one.

### livenessProbe

```yaml
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
            failureThreshold: 3
```

The question of this probe: "Is the app alive, or is it stuck?"

- The path `/health` only asks whether the process answers; it does not care about MLflow or the model.
- `initialDelaySeconds: 10`: longer than for readiness, so the app has time to start.
- `periodSeconds: 10` and `failureThreshold: 3`: after 3 failures in a row (about 30 seconds) the container is **restarted**.

Why did we keep `/health` and `/ready` separate? If liveness used `/ready`, then when MLflow went down and the model did not load, Kubernetes would restart the pod again and again, uselessly (because the problem is MLflow), and each restart would make the outage worse. The rule: liveness should only ask "am I stuck?"; external dependencies are checked by readiness.

### resources

```yaml
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

| Field | Meaning |
|---|---|
| `requests.cpu: 100m` | At least one tenth of a CPU core is reserved (`m` = a thousandth of a core). The scheduler uses this number to place the pod on a node |
| `requests.memory: 256Mi` | At least 256 mebibytes (binary megabytes) of memory is reserved |
| `limits.cpu: 500m` | The CPU ceiling. Above it, the container is **slowed down** (throttled), not killed |
| `limits.memory: 512Mi` | The memory ceiling. Above it, the container is killed with **`OOMKilled`** (exit code 137) |

In our measurement each pod used about 180 MB of memory, so 512 MB leaves enough room. If you set the ceiling very small (for example 128 MB), the pod becomes `OOMKilled` and `CrashLoopBackOff` all the time; you practice this in the homework. The difference between CPU and memory is important: CPU is "compressible" (it gets slower), but memory is not (it gets killed).

---

## File `k8s/service.yaml`

**What the file does:** pods die and come back with a different IP. A Service is a **fixed** name and address in front of them, and it spreads traffic among the ready pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: churn-api
  namespace: churn
```

`name: churn-api`: inside the cluster and in the same namespace you can reach it with the address `churn-api` (or `churn-api.churn`).

```yaml
spec:
  selector:
    app: churn-api
```

`selector`: the Service targets the pods that have the label `app: churn-api`, which are the pods the Deployment created. This is the **only** relationship between the Service and the Deployment; there is no direct reference to the Deployment name. Among these pods, only the ones whose readiness succeeds receive traffic.

```yaml
  ports:
    - name: http
      port: 80
      targetPort: http
```

- `port: 80`: the port the Service listens on.
- `targetPort: http`: it sends traffic to the port **with the name** `http` in the pod, which is the `containerPort: 8000` that got the name `http` in the Deployment. This is why the Service does not know the number 8000.
- The Service type is not written, so it is the default `ClusterIP`: an address only inside the cluster. To see it from your laptop we use `port-forward` (in Session 12 we use an Ingress, with no port-forward).

### The chain connecting all the files

```text
ConfigMap churn-api-config  <-- envFrom (by name) -- Deployment churn-api
                                                     |
                                    template.labels: app=churn-api
                                                     |   (the ReplicaSet creates two Pods)
Service churn-api -- selector: app=churn-api --> the Pods (only the ready ones)
   port 80 --> targetPort "http" --> containerPort 8000 (named http)
```

Remember three connections: the **ConfigMap name** (in `envFrom`), the **label `app: churn-api`** (in the Deployment selector, the pod template and the Service selector), and the **port name `http`** (in the Deployment, the probes and the Service). A typo in any of them is usually a silent error: for example a Service with no endpoints and a connection that gets no answer.

---

## File `Makefile`

**What the file does:** it is the same Makefile as Session 10 (the targets `data` to `rollback`) plus new variables and four new targets. Only the new part is explained.

```makefile
.PHONY: ... k8s-up k8s-deploy k8s-status k8s-forward
```

Four new names are added to the list of targets that are not file names.

```makefile
CLUSTER ?= mlops
KCTX ?= kind-$(CLUSTER)
KUBECTL = kubectl --context $(KCTX)
LAB_DIR ?= $(HOME)/mlops-lab
FORWARD_PORT ?= 8002
```

| Variable | Meaning |
|---|---|
| `CLUSTER` | The name of the kind cluster (`mlops`) |
| `KCTX` | The context name that kind creates: always `kind-` and the cluster name. It is built with `$(CLUSTER)`, so if you change the cluster it follows by itself |
| `KUBECTL` | The full command `kubectl --context kind-mlops`. It is written with `=` (without `?`) because it is not meant to be changed from outside, but since it is built from `KCTX`, it picks up a change of `KCTX` |
| `LAB_DIR` | The course repo, where `kind-up.sh` lives |
| `FORWARD_PORT` | The laptop port for port-forward (`8002`; 8001 belonged to Session 9 and 8090 to Session 10) |

The sign `?=` means "only if no value was given from outside" (for example `make k8s-forward FORWARD_PORT=8003`). The main reason for `KUBECTL`: every kubectl command in the Makefile states the context explicitly, so if your current context is another cluster, the Makefile never reaches it.

```makefile
k8s-up:
	$(LAB_DIR)/scripts/kind-up.sh
	docker network connect $(NETWORK) $(CLUSTER)-control-plane 2>/dev/null || true
```

The target `k8s-up` has two commands:

1. `kind-up.sh`: the course script, explained in the next section (registry and cluster).
2. `docker network connect`: it connects the node container (its name is always `<cluster>-control-plane`, so `mlops-control-plane`) to the `mlops-lab` network. `$(NETWORK)` comes from the old Makefile (`mlops-lab`). The reason: by default kind puts the node only on the Docker network called `kind`, and the name `mlflow` is not known there. After the connection, the pods can find `http://mlflow:5000`. The part `2>/dev/null || true`: if it was already connected, Docker gives an error; we hide the error and continue, so running it again causes no problem.

```makefile
k8s-deploy:
	$(KUBECTL) apply -f k8s/namespace.yaml
	$(KUBECTL) apply -f k8s/
	$(KUBECTL) -n churn rollout status deployment/churn-api --timeout=180s
```

The target `k8s-deploy` has three commands:

1. It creates the namespace first (because files are applied in alphabetical order and `configmap.yaml` comes before `namespace.yaml`).
2. It applies the whole `k8s/` folder. `apply` means "take the desired state from this file". If the resource does not exist, it creates it (`created`); if it differs, it changes it (`configured`); and if it is the same, it does nothing (`unchanged`). So it is safe to repeat.
3. `rollout status` waits until the Deployment is fully ready (at most 180 seconds). If it is not, it ends with an error and `make` fails too.

```makefile
k8s-status:
	$(KUBECTL) -n churn get deploy,rs,pods,svc
	$(KUBECTL) -n churn rollout history deployment/churn-api
```

The target `k8s-status`: it shows four resource types with one `get` (a comma-separated list, with no spaces) and then the revision history. `-n churn` means "in the namespace churn"; without it, kubectl looks at the namespace `default` and sees nothing.

```makefile
k8s-forward:
	$(KUBECTL) -n churn port-forward svc/churn-api $(FORWARD_PORT):80
```

The target `k8s-forward`: a tunnel from port `8002` on your laptop to port 80 of the Service. While it runs, it keeps the terminal busy (stop it with Ctrl+C). One note: when you port-forward to a Service, it picks one specific pod and stays connected to it, so if that pod is replaced, the tunnel drops and you must run it again. This is a **testing** tool, not the way users reach the service.

The command lines must start with a TAB, not spaces.

---

## Script `scripts/kind-up.sh` (from the course repo)

You do not copy this script; `make k8s-up` runs it from `~/mlops-lab/scripts`. Its purpose is to create the registry and the cluster. A few features worth knowing: it starts with `set -euo pipefail` (stop at the first error), and each step first checks that it has not already been done, so running it again is safe.

**Step 1: the local registry.** If a container named `kind-registry` is not running, it creates it with the registry image from `versions.env`: laptop port `5001` (only on `127.0.0.1`) to 5000 inside the container, with `--restart=always` so it comes back after a Docker restart. All the images you send with `make push` are stored here.

**Step 2: the cluster.** If `kind get clusters` does not list a name equal to `mlops`, it runs `kind create cluster` with a specific node image (the Kubernetes version pinned in `versions.env`) and the file `k8s/kind-config.yaml`, and `--wait 120s` so the node is ready. This is the step where your kubeconfig changes and the current context becomes `kind-mlops`.

**Step 3: connecting the registry to the node.** For each node, two things:

- Inside the node a `hosts.toml` file is created that tells containerd to fetch the address `localhost:5001` from `http://kind-registry:5000` instead. (Inside the node, `localhost` is the node itself, not your laptop, so without this mapping the pull would fail.)
- The registry container is connected to the `kind` network (if it was not) so the node can find the name `kind-registry`.

Then a ConfigMap named `local-registry-hosting` is created in the namespace `kube-public`. This is a standard convention that tools use to learn where the local registry is; it is the same line you saw in the output as `configmap/local-registry-hosting created`.

**Step 4: offline images.** If the file `images/kind-preload.tar.gz` exists (in the class offline bundle), the images that the add-ons need are loaded into the node without internet.

**Step 5: optional add-ons.** For Session 11 we pass no arguments and this step does not run. The option `--ingress` (Session 12) installs Traefik, and `--monitoring` (Session 13) installs Prometheus and Grafana with Helm.

At the end, `kubectl get nodes -o wide` and a final message are printed.

### File `k8s/kind-config.yaml` (from the course repo)

A cluster with one node that is both the control-plane and does the running work (enough for 16 GB laptops). `name: mlops` sets the cluster name, and the context name (`kind-mlops`) and the node container name (`mlops-control-plane`) come from it. The label `ingress-ready: "true"` and `extraPortMappings` (laptop ports 8080 and 8443) are prepared for Session 12; they are not used in this session. The option `listenAddress: "127.0.0.1"` means only the laptop itself can connect to them.

---

## The kubectl commands you run in this session

| Command | What it does |
|---|---|
| `apply -f FILE` | Apply the desired state from the file (create or change) |
| `get TYPE` | List resources. Options: `-o wide` more columns, `-w` live watch, `-l app=churn-api` filter by label |
| `describe TYPE NAME` | Details of one resource and, at the end, its `Events` |
| `logs NAME` | The log (stdout) of a pod. `deploy/churn-api` means one of the pods of that Deployment |
| `get events --sort-by=.lastTimestamp` | The namespace events in time order |
| `delete pod NAME` | Delete the pod (the ReplicaSet creates it again) |
| `set image deployment/X api=IMAGE` | Change the image of a container (creates a rollout) |
| `rollout status` / `history` / `undo` / `restart` | See progress, see history, go back, and recreate all the pods |
| `annotate ... kubernetes.io/change-cause=...` | Record the reason for a change in the history |
| `patch configmap NAME -p JSON` | Change one part of a resource directly |
| `exec deploy/X -- COMMAND` | Run a command inside the container |
| `port-forward svc/X LAPTOP_PORT:SERVICE_PORT` | A temporary tunnel from the laptop |

The difference between two ways of working: **declarative** (`apply -f` from a file; the file is the source of truth) and **imperative** (`set image`, `patch`; quick for experiments but not recorded in Git). Teams always make lasting changes through files.

---

## Questions to think about

1. If we change the label `app: churn-api` to `app: churn` only in the pod template (and leave the selector alone), what happens? How do the Deployment and the Service each react?
2. With `maxUnavailable: 0`, `maxSurge: 1` and two replicas, if the node has room for only 2 pods, does the rollout get stuck? What is the difference from `maxUnavailable: 1` and `maxSurge: 0`?
3. Why did we not put the `livenessProbe` on `/ready`? If we had, and MLflow was off for ten minutes, what would happen?
4. Why does `rollout undo` not revert a ConfigMap change? What way do you know to make a ConfigMap change create a rollout automatically too? (Hint: instead of the ConfigMap being separate, think about a part of the pod template that changes when the content changes.)
5. What is the difference between `requests` and `limits` for the scheduler? If the sum of the `requests` of all pods is more than the node capacity, what status does a new pod get?
6. Why is writing `image: churn-api:latest` bad for rollback?
