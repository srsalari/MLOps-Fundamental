# Session 12 Lab — Ingress with Traefik and Packaging with Helm

In Session 11 you put the churn service on Kubernetes, but to see it you used `port-forward`: a temporary tunnel, only for you, that also broke whenever a pod was replaced. In this session you solve two problems.

First, **real access**: with an **Ingress** and an **Ingress controller** called **Traefik**, the service becomes reachable from your laptop with a name (`churn.localhost`) and a fixed address. Traefik looks at the address (host) of the request and sends it to the right Service (**host-based routing**).

Second, **repeatability and rollback**: in Session 11 you applied four YAML files by hand, and going back from a bad change (like a ConfigMap change) was hard. With **Helm** you turn those same four files into one **chart** (a configurable package). Then for each environment you only write one values file (`values-dev.yaml` and `values-prod.yaml`), update with one command, and go back to the previous version with one command (`helm rollback`), **this time including the ConfigMap**.

Estimated time: 75 minutes.

## Before you start

1. Your Session 11 project is in good shape: `main` has the tag `v0.9.0`.
2. The cluster named `mlops` from Session 11 is running and has two pods named `churn-api` in the namespace called `churn`. If you deleted the cluster, you will build it again in Step 1.
3. The services from earlier sessions are still there (you did not run `docker compose down -v`) and the local registry (`localhost:5001`) has the image `churn-api:0.7.0`.
4. **Docker has at least 8 GB of memory.** In this session a few more pods are added (Traefik and the prod version); our node takes about 2.2 GB at its peak.
5. **Laptop ports 8080 and 8443 are free.** In Session 11 these two ports were connected to the node (the file `k8s/kind-config.yaml` of the course repo). If another program uses 8080, preflight warns you.
6. kind, kubectl and **helm** are installed (they are in the course offline bundle). Run the readiness check:

```bash
~/mlops-lab/s12/preflight.sh
```

If it reports an error, its message tells you the fix. Then update the course repo and keep the path of this folder in a variable:

```bash
git -C ~/mlops-lab pull
```

```bash
S=~/mlops-lab/s12
```

In this session **one terminal** is enough (we no longer have `port-forward`). If you close the terminal, run the `S=...` line again. Windows users run every command inside WSL Ubuntu, not PowerShell. macOS users: Docker Desktop (or Colima) must be running.

### The context rule (same as Session 11)

Both kubectl and helm send every command to the "current context". If your `~/.kube/config` also has another cluster, a command without a context could reach it. So always give the context explicitly: the Makefile does this, and for manual commands we use two aliases (you create them in Step 1): `k` for kubectl and `h` for helm.

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| Ingress | A Kubernetes object that writes a routing rule: "requests for this host and this path go to this Service". It does not move traffic itself; it is only a rule |
| Ingress controller | The program that reads the Ingress rules and really routes the traffic. We use **Traefik** (ingress-nginx has been retired) |
| IngressClass | A name that says which controller should pick up an Ingress. We have `traefik`, and it is the default |
| host-based routing | Choosing the destination from the host name in the request (`churn.localhost` or `prod.churn.localhost`). Several services behind one entry point (one port) |
| NodePort | A way to open a Service on a fixed port of the node (here 30080). kind connects it to laptop port 8080 |
| `*.localhost` | Any name that ends in `.localhost` automatically reaches your own laptop (`127.0.0.1`); you do not need to edit `/etc/hosts` |
| Gateway API | The new generation of Ingress (preview only): GatewayClass, Gateway and HTTPRoute. It separates the role of the "platform team" from the "app team" |
| Helm | The Kubernetes "package manager": it fills template YAML files with values and records the installation |
| chart | A Helm package: a folder with `Chart.yaml`, `values.yaml` and `templates/` |
| values | The configurable values of a chart. `values.yaml` holds the defaults; `-f` and `--set` change them for each environment |
| template | A YAML file with blanks like `{{ .Values.replicaCount }}` that Helm fills in |
| release | One specific installation of a chart in a namespace (for example the release named `churn-api`). Helm keeps a history for each release |
| revision | The number of each change in the history of a release. `helm rollback` also creates a new revision |
| `helm lint` and `helm template` | Check a chart and see the final YAML, without touching the cluster |
| `helm upgrade` and `helm rollback` | Update a release with new values, and go back to an earlier revision |

### Gateway API at a glance (concept only)

An Ingress has one simple rule (host and path), and each controller gets extra features through its own special annotations. **Gateway API** splits this into three objects: `GatewayClass` (which controller), `Gateway` (ports and entry points; owned by the platform team) and `HTTPRoute` (the host and path rule; owned by the app team). Our route in this standard would look like this:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: churn-api
  namespace: churn
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
  hostnames: ["gw.churn.localhost"]
  rules:
    - matches:
        - path: {type: PathPrefix, value: /}
      backendRefs:
        - name: churn-api
          port: 80
```

We do not run this in the lab (the Gateway API CRDs are installed separately and need an internet download). Traefik in our `traefik-values.yaml` has this feature switched off on purpose. The instructor only demonstrates it in class.

## End result

- Traefik in the namespace named `traefik` (as a Helm release) and access from your laptop on `http://churn.localhost:8080`
- An Ingress with host-based routing: `churn.localhost` reaches the API and any unknown host gets `404`
- A chart named `chart/churn-api/` in the project (Deployment, Service, ConfigMap, Ingress, `values-dev.yaml`, `values-prod.yaml`)
- A release named `churn-api` in the namespace `churn` (dev) and another release of the same chart in the namespace `churn-prod` (prod)
- You have seen and understood: `helm lint`, `helm template`, `helm upgrade`, a bad upgrade, `helm history`, `helm rollback`, and how it differs from `kubectl rollout undo`
- A new `chart/` folder, the file `k8s/ingress.yaml` and a new Makefile in the project, with the version tag `v0.10.0`

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `k8s/ingress.yaml` | the `k8s/` folder in the project | A simple Ingress for `churn.localhost` (Step 2) |
| `chart/churn-api/` | the `chart/` folder in the project | The complete chart: `Chart.yaml`, `values*.yaml`, and `templates/` |
| `Makefile` | project root (replaces the Session 11 Makefile) | The new targets `ingress-up`, `ingress-apply`, `helm-lint`, `helm-template`, `helm-deploy`, `helm-status`, `helm-rollback`, `helm-uninstall` |
| `preflight.sh` | run from this folder | Readiness check before class |

Files from the course repo that you only use and do not copy: the ready-made Traefik chart (`~/mlops-lab/charts/traefik-41.5.0.tgz`) and its values (`~/mlops-lab/k8s/traefik-values.yaml`). Line-by-line explanation of all the files: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — Preparation and installing Traefik (10 min)

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
git describe --tags
```

Expected: `v0.9.0` (if you merged the Session 11 homework, you see something like `v0.9.0-2-g1a2b3c4`; that is fine)

```bash
git switch -c feature/ingress-helm
```

Start the services from earlier sessions (MLflow and the `mlops-lab` network):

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

Replace the Session 11 Makefile with the Makefile of this session (it contains all the old targets):

```bash
cp $S/Makefile .
```

Create the two aliases (they live only in this terminal; run them again for a new terminal):

```bash
alias k='kubectl --context kind-mlops'
```

```bash
alias h='helm --kube-context kind-mlops'
```

Check the cluster:

```bash
k get nodes
```

Expected: one node named `mlops-control-plane` with the status `Ready`. If you get a connection error or the cluster was deleted, build it with `make k8s-up` (about 1 minute), then run `make push` and `make k8s-deploy` to reach the end state of Session 11.

Now make sure the node has connected the two Traefik ports to your laptop:

```bash
docker port mlops-control-plane
```

Expected: lines like these (the first port, `6443`, can be any number):

```
6443/tcp -> 127.0.0.1:65358
30080/tcp -> 127.0.0.1:8080
30443/tcp -> 127.0.0.1:8443
```

The two lines `30080` and `30443` matter: "port 30080 inside the node is laptop port 8080". If they are missing, see the troubleshooting table.

The Session 11 pods should still be alive:

```bash
k -n churn get pods
```

Expected: two pods named `churn-api-...` with `1/1 Running`. (If the pods are missing: `make k8s-deploy`.)

Look at the helm tool:

```bash
helm version --short
```

Expected: something like `v4.2.4+g...` (the exact version on your system may differ a little; that is fine).

### Installing Traefik

We install Traefik with Helm; its ready-made chart is in the course repo (it works offline) and our values are in `traefik-values.yaml`: two fixed ports 30080 and 30443, one replica, and Traefik as the default IngressClass. Read it once:

```bash
cat ~/mlops-lab/k8s/traefik-values.yaml
```

```bash
make ingress-up
```

Expected: about **20 to 30 seconds** (the first time, the Traefik image of about 50 MB is downloaded; if you built the cluster with the offline bundle, it is already there). Output:

```
Release "traefik" does not exist. Installing it now.
NAME: traefik
LAST DEPLOYED: Thu Oct 29 08:28:22 2026
NAMESPACE: traefik
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
traefik with docker.io/traefik:v3.7.13 has been deployed successfully on traefik namespace!
```

(Your date and time are different.) This one command is your first meeting with Helm: `helm upgrade --install` means "install if it is not there, update if it is", and `--wait` means "do not return until the pods are ready".

See what was installed:

```bash
k -n traefik get pods,svc
```

Expected:

```
NAME                          READY   STATUS    RESTARTS   AGE
pod/traefik-d9f457cfb-w69fq   1/1     Running   0          40s

NAME              TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)                      AGE
service/traefik   NodePort   10.96.105.41   <none>        80:30080/TCP,443:30443/TCP   40s
```

Notice: `TYPE` is `NodePort`, and `80:30080` means "port 80 of the service is open on port 30080 of the node"; the same port that kind connected to laptop port 8080.

```bash
k get ingressclass
```

Expected: one row `traefik (default)` with `CONTROLLER` equal to `traefik.io/ingress-controller`.

```bash
h list -A
```

Expected: one release named `traefik` in the namespace named `traefik`, with `STATUS` equal to `deployed` and `CHART` equal to `traefik-41.5.0`.

Now send a request to Traefik from your laptop. We still have no Ingress:

```bash
curl -i http://localhost:8080/
```

Expected:

```
HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=utf-8
X-Content-Type-Options: nosniff
Date: Thu, 29 Oct 2026 08:44:10 GMT
Content-Length: 19

404 page not found
```

This `404` is **good news**: the request went from your laptop, through port 8080, through the node, to Traefik, and Traefik said "I have no rule for this address". The network path works completely; we only need a rule (an Ingress).

## Step 2 — Ingress and host-based routing (15 min)

Copy the Ingress file into the project:

```bash
cp $S/k8s/ingress.yaml k8s/
```

```bash
cat k8s/ingress.yaml
```

This file writes one rule: **if the host is `churn.localhost`, all paths (`/`) go to the Service named `churn-api` on port 80.** `ingressClassName: traefik` says which controller should pick up this rule. The line-by-line explanation is in [CODE.md](CODE.md). Apply it:

```bash
make ingress-apply
```

Expected: `ingress.networking.k8s.io/churn-api created`

```bash
k -n churn get ingress
```

Expected:

```
NAME        CLASS     HOSTS             ADDRESS   PORTS   AGE
churn-api   traefik   churn.localhost             80      5s
```

(The `ADDRESS` column stays **empty** in kind, because we have no cloud load balancer. That is fine.) Now call the API by name, without `port-forward`:

```bash
curl -i http://churn.localhost:8080/ready
```

Expected:

```
HTTP/1.1 200 OK
Content-Length: 38
Content-Type: application/json
Date: Thu, 29 Oct 2026 08:30:05 GMT
Server: uvicorn

{"status":"ready","model_version":"2"}
```

(The `Date` header and sometimes a few other lines differ.) The name `churn.localhost` reaches your laptop with no setup, and Traefik used this name to give the request to the Service. Also get a prediction:

```bash
curl -s -X POST http://churn.localhost:8080/predict -H 'Content-Type: application/json' -d @examples/customer.json
```

Expected: `{"churn_probability":0.9032,"churn":true,"threshold":0.5,"model_version":"2"}` (the same number you got with port-forward in Session 11).

### What does host-based routing mean?

Now try with a different name:

```bash
curl -i http://other.localhost:8080/ready
```

Expected: `HTTP/1.1 404 Not Found` and `404 page not found`. Both names reach the same laptop and the same port 8080; **only the host name is different**, and Traefik decides from it. We wrote no rule for `other.localhost`, so `404`.

When you type an address, a browser sends the host name in the `Host` header. You can see this with `curl` too, even without relying on the `.localhost` naming:

```bash
curl -s -H 'Host: churn.localhost' http://localhost:8080/ready
```

Expected: the same `{"status":"ready","model_version":"2"}`. So routing is based on the `Host` header, not on the IP address itself. In Step 4 a second host (`prod.churn.localhost`) is added in the same way: **one entry point, several services.**

If you have a browser, open `http://churn.localhost:8080/docs`; you see the Swagger page of the same API.

An important note: an Ingress rule is an object in the cluster. If you delete it (`k -n churn delete ingress churn-api`), the API still works (the pods and the Service are still there); only the way in from outside is closed. You do not need to do this; do not run it now, because in the next step it is deleted automatically.

## Step 3 — Chart: packaging with Helm (20 min)

So far you applied every YAML with `kubectl apply`. If you wanted to create this same service in a second environment with a different number of pods or a different model, you would have to copy the files and edit them by hand. Helm solves this: **one template, many values.**

Copy the chart into the project:

```bash
cp -r $S/chart .
```

```bash
find chart -type f | sort
```

Expected:

```
chart/churn-api/.helmignore
chart/churn-api/Chart.yaml
chart/churn-api/templates/NOTES.txt
chart/churn-api/templates/_helpers.tpl
chart/churn-api/templates/configmap.yaml
chart/churn-api/templates/deployment.yaml
chart/churn-api/templates/ingress.yaml
chart/churn-api/templates/service.yaml
chart/churn-api/values-dev.yaml
chart/churn-api/values-prod.yaml
chart/churn-api/values.yaml
```

Get to know this structure:

- `Chart.yaml`: the name and version of the chart.
- `values.yaml`: the default values. `values-dev.yaml` and `values-prod.yaml` only write the things that are different.
- `templates/`: the same YAML files as Session 11 (Deployment, Service, ConfigMap) plus the Ingress, but the numbers and names have become `{{ .Values.... }}`. The file `_helpers.tpl` creates no object; it only holds shared pieces (such as the name and labels). `NOTES.txt` is a message printed after the install.

Look at the values (the heart of the chart):

```bash
cat chart/churn-api/values.yaml
```

```bash
cat chart/churn-api/values-dev.yaml chart/churn-api/values-prod.yaml
```

dev: one pod, the model `@champion`. prod: three pods, **a fixed version** of the model (`models:/churn/2`) so that a new `@champion` does not suddenly change production, and its own host.

### lint and template

First check the chart:

```bash
make helm-lint
```

Expected:

```
==> Linting chart/churn-api
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

The line `[INFO] ... icon is recommended` is normal (it is only a suggestion). A real error starts with `[ERROR]`. Now see what YAML Helm builds with the dev values, **without touching the cluster**:

```bash
make helm-template | head -50
```

Expected: four objects one after another (`ConfigMap`, `Service`, `Deployment`, `Ingress`), each starting with `# Source: churn-api/templates/...`. This is exactly like the Session 11 files, with the name `churn-api` and the labels `app.kubernetes.io/...`. Count the objects:

```bash
make helm-template | grep -c '^kind:'
```

Expected: `4`

Now build the same with the prod values and see the differences (number of replicas, model and host):

```bash
make helm-template STAGE=prod | grep -E '^  replicas:|MODEL_URI|- host:'
```

Expected:

```
  MODEL_URI: "models:/churn/2"
  replicas: 3
    - host: "prod.churn.localhost"
```

### Delete the Session 11 objects

If you run `helm install` now, you get an error. Try it (it does no harm):

```bash
h install churn-api chart/churn-api -n churn -f chart/churn-api/values-dev.yaml
```

Expected: an error (one long line):

```
Error: INSTALLATION FAILED: unable to continue with install: ConfigMap "churn-api-config" in namespace "churn" exists and cannot be imported into the current release: invalid ownership metadata; label validation error: missing key "app.kubernetes.io/managed-by": must be set to "Helm"; ...
```

The cause: objects with the same names were already created by **kubectl**, and Helm manages only its own objects (each Helm object has a label called `managed-by: Helm`). So first we delete the Session 11 objects. This command deletes all the files of `k8s/`, **including the namespace named `churn`** and everything inside it (Deployment, Service, ConfigMap and Ingress):

```bash
k delete -f k8s/
```

Expected: five `... deleted` lines (ConfigMap, Deployment, Ingress, Namespace, Service). It takes about 10 seconds. From this moment the API is off; in a few minutes it comes back with Helm.

### Installing with Helm

A note: we need the new image version in Step 4; let us create it right now so we do not wait later. This is the same Session 9 image with a new name (tag), like when "version 0.7.1 has been released":

```bash
docker tag churn-api:0.7.0 churn-api:0.7.1
```

```bash
make push TAG=0.7.1
```

Expected: several `Layer already exists` lines and finally `0.7.1: digest: sha256:... size: 856` (about 2 seconds).

Now install the release. `make helm-deploy` uses `values-dev.yaml`, creates the namespace, and waits until the pod is ready:

```bash
make helm-deploy
```

Expected (about 10 seconds):

```
Release "churn-api" does not exist. Installing it now.
NAME: churn-api
LAST DEPLOYED: Thu Oct 29 08:30:31 2026
NAMESPACE: churn
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
Release churn-api (revision 1) of churn-api-0.1.0 is installed in namespace churn.
Model:    models:/churn@champion
Image:    localhost:5001/churn-api:0.7.0
Replicas: 1

Try it (the host name resolves to your laptop; 8080 is the Traefik port):
  curl http://churn.localhost:8080/ready

Watch the rollout:
  kubectl --context <your-context> -n churn rollout status deployment/churn-api
```

The `NOTES` text comes from the file `templates/NOTES.txt` (the `Model`, `Image` and `Replicas` parts are filled in from your values). Check:

```bash
make helm-status
```

Expected: three parts. First `helm list` with one row (`churn-api`, `REVISION` equal to 1, `deployed`, `CHART` equal to `churn-api-0.1.0`, `APP VERSION` equal to `0.7.0`). Second `helm history` with one revision called `Install complete`. Third `kubectl get`:

```
NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/churn-api   1/1     1            1           6s

NAME                             READY   STATUS    RESTARTS   AGE
pod/churn-api-6b7bb96668-jmbg2   1/1     Running   0          6s

NAME                TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/churn-api   ClusterIP   10.96.118.143   <none>        80/TCP    6s

NAME                                  CLASS     HOSTS             ADDRESS   PORTS   AGE
ingress.networking.k8s.io/churn-api   traefik   churn.localhost             80      6s
```

(Your pod name and IP are different.) There is only **one** pod, because `values-dev.yaml` asked for that. And:

```bash
curl -s http://churn.localhost:8080/ready
```

Expected: `{"status":"ready","model_version":"2"}`. The service is back with Helm. So "from the user's point of view nothing changed, but from our point of view every object now belongs to a release".

Look at the values Helm recorded:

```bash
h get values churn-api -n churn
```

Expected: `USER-SUPPLIED VALUES:` and the content of your `values-dev.yaml` (that is `replicaCount: 1`, `config.modelUri`, `ingress.host` and `resources`).

## Step 4 — Upgrade, rollback and the prod environment (20 min)

### A good upgrade

Scenario: "version 0.7.1 is ready and traffic has grown". We change the tag and the number of replicas with `--set`. `--set` is only for this experiment; in real work you write the values in a file and keep it in Git. Be sure to give `-f values-dev.yaml` too (the reason is in the troubleshooting section):

```bash
h upgrade churn-api chart/churn-api -n churn -f chart/churn-api/values-dev.yaml --set replicaCount=3 --set image.tag=0.7.1 --wait --timeout 120s
```

Expected (about 20 seconds, because the pods are replaced one by one):

```
Release "churn-api" has been upgraded. Happy Helming!
NAME: churn-api
LAST DEPLOYED: Thu Oct 29 08:31:35 2026
NAMESPACE: churn
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
...
```

```bash
k -n churn get pods
```

Expected: three pods with `1/1 Running`; for a few seconds the old pod may also be visible as `Terminating`.

```bash
k -n churn get deployment churn-api -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

Expected: `localhost:5001/churn-api:0.7.1`

### A bad upgrade

Now someone mistakenly sets the tag to `0.7.9`, which does not exist. We wait with `--timeout 45s`:

```bash
h upgrade churn-api chart/churn-api -n churn -f chart/churn-api/values-dev.yaml --set replicaCount=3 --set image.tag=0.7.9 --wait --timeout 45s
```

Expected: after 45 seconds the command ends with an error:

```
level=WARN msg="upgrade failed" name=churn-api error="resource Deployment/churn/churn-api not ready. status: InProgress, message: Updated: 1/3\ncontext deadline exceeded"
Error: UPGRADE FAILED: resource Deployment/churn/churn-api not ready. status: InProgress, message: Updated: 1/3
context deadline exceeded
```

(The `level=WARN` line appears only in Helm version 4.) Remember from Session 11: a "timed out" error is not the cause; it only tells you to go look for the cause. Look at the pods:

```bash
k -n churn get pods
```

Expected: three old pods `1/1 Running` and one new pod with `0/1` and the status `ErrImagePull` or `ImagePullBackOff`:

```
NAME                         READY   STATUS             RESTARTS   AGE
churn-api-5d9f655889-qkhks   1/1     Running            0          52s
churn-api-5d9f655889-qrjt2   1/1     Running            0          58s
churn-api-5d9f655889-vxfks   1/1     Running            0          64s
churn-api-5ddc8bcd7c-d557n   0/1     ImagePullBackOff   0          45s
```

Users saw no problem (`maxUnavailable: 0`, the lesson of Session 11):

```bash
curl -s http://churn.localhost:8080/ready
```

Expected: still `{"status":"ready","model_version":"2"}`. Look at the release history:

```bash
h history churn-api -n churn
```

Expected (the last column is shortened):

```
REVISION  UPDATED                   STATUS      CHART            APP VERSION  DESCRIPTION
1         Thu Oct 29 08:31:29 2026  superseded  churn-api-0.1.0  0.7.0        Install complete
2         Thu Oct 29 08:31:35 2026  deployed    churn-api-0.1.0  0.7.0        Upgrade complete
3         Thu Oct 29 08:31:53 2026  failed      churn-api-0.1.0  0.7.0        Upgrade "churn-api" failed: resource Deployment/churn/churn-api not ready. ...
```

Three points: revision 2 is still the last healthy version; revision 3 was recorded as `failed`; and the `APP VERSION` column is still `0.7.0`, because that is only the default value inside `Chart.yaml` and has nothing to do with the real image tag (we changed the tag with `--set`).

### rollback

Go back to the healthy revision 2:

```bash
h rollback churn-api 2 -n churn --wait --timeout 60s
```

Expected: `Rollback was a success! Happy Helming!` (in a few seconds at most; the three healthy pods had never gone away).

```bash
h history churn-api -n churn
```

Expected: a **new** revision with the number 4 and `Rollback to 2`, and revision 2 is now `superseded`:

```
2   ...  superseded  churn-api-0.1.0  0.7.0  Upgrade complete
3   ...  failed      churn-api-0.1.0  0.7.0  Upgrade "churn-api" failed: ...
4   ...  deployed    churn-api-0.1.0  0.7.0  Rollback to 2
```

A rollback does not erase the history; it takes a new step forward whose content is the same as the old revision. The broken pod went away by itself too:

```bash
k -n churn get pods
```

Expected: three pods with `1/1 Running` (and maybe one `Terminating` for a few seconds).

### Helm versions the ConfigMap too

In Session 11 you saw that `kubectl rollout undo` does not revert a ConfigMap change. Now the same experiment with Helm. We move the model to version 1 (a change you can see, because `model_version` changes). Note that `checksum/config` in the Deployment template makes the pods change **by themselves** when the ConfigMap changes, with no `rollout restart`:

```bash
h upgrade churn-api chart/churn-api -n churn -f chart/churn-api/values-dev.yaml --set replicaCount=3 --set image.tag=0.7.1 --set config.modelUri=models:/churn/1 --wait --timeout 90s
```

Expected: `REVISION: 5` and `Upgrade complete` (about 20 seconds).

```bash
curl -s http://churn.localhost:8080/ready
```

Expected: `{"status":"ready","model_version":"1"}`

```bash
k -n churn get configmap churn-api-config -o jsonpath='{.data.MODEL_URI}{"\n"}'
```

Expected: `models:/churn/1`

Now one Helm command to go back to revision 4:

```bash
h rollback churn-api 4 -n churn --wait --timeout 90s
```

Expected: `Rollback was a success! Happy Helming!`

```bash
k -n churn get configmap churn-api-config -o jsonpath='{.data.MODEL_URI}{"\n"}'
```

Expected: `models:/churn@champion`. **The ConfigMap went back too.** Wait a few seconds for the pods to change, then:

```bash
curl -s http://churn.localhost:8080/ready
```

Expected: `{"status":"ready","model_version":"2"}`. (If you still see `1`, try again 5 to 10 seconds later.) In Session 11, for this same return you had to fix the file by hand and run `rollout restart`. With Helm, everything that was in the release (ConfigMap, image, number of replicas, Ingress) is kept together under one revision number.

**Important warning:** do not change a release that Helm manages with `kubectl` (`set image`, `edit`, `rollout undo`). Helm does not know about these changes, and later it either wipes them out or creates a state that matches neither Git nor Helm (for example the ConfigMap says one thing and the pods say another). For every change: change the value and run `helm upgrade`.

### The prod environment: same chart, different values

We create a second release from the **same chart** in another namespace, only with the prod values file:

```bash
make helm-deploy STAGE=prod NS=churn-prod
```

Expected (about 10 seconds): `STATUS: deployed`, `REVISION: 1`, and in `NOTES`: `Model: models:/churn/2`, `Replicas: 3`, and the line `curl http://prod.churn.localhost:8080/ready`.

```bash
h list -A
```

Expected: three releases, `churn-api` in `churn`, `churn-api` in `churn-prod`, and `traefik`:

```
NAME      	NAMESPACE 	REVISION	UPDATED                             	STATUS  	CHART          	APP VERSION
churn-api 	churn    	6       	...	deployed	churn-api-0.1.0	0.7.0
churn-api 	churn-prod	1       	...	deployed	churn-api-0.1.0	0.7.0
traefik   	traefik  	1       	...	deployed	traefik-41.5.0 	v3.7.13
```

(The order of the rows and the `REVISION` number may differ.) The second release has the same name because it is in a different namespace. Now compare the two hosts:

```bash
curl -s http://prod.churn.localhost:8080/ready
```

```bash
curl -s http://churn.localhost:8080/ready
```

Expected: both `{"status":"ready","model_version":"2"}`, but from two different places: `churn.localhost` from the dev release (a moving `@champion` model) and `prod.churn.localhost` from the prod release (the fixed model `models:/churn/2`). See the number of pods:

```bash
k -n churn-prod get deploy
```

Expected: `churn-api   3/3   3   3`. This is the **host-based routing** you saw in Step 2, this time with two real services behind one entry point.

At the end, return the dev release to what the file says (no `--set`, one replica):

```bash
make helm-deploy
```

Expected: the next `REVISION`, `Upgrade complete`. (Because you did not give `--set`, the number of replicas goes back to 1 and Helm removes pods.)

## Step 5 — Commit, tag and final check (10 min)

Git status:

```bash
git status --short
```

Expected: `Makefile` with `M`; and `chart/` and the file `k8s/ingress.yaml` with `??` (the Session 11 files in `k8s/` are untouched).

```bash
git add chart k8s Makefile && git commit -m "feat: Ingress (Traefik) and a Helm chart for the API"
```

Expected: several files changed (eleven files in `chart/`, `k8s/ingress.yaml` and `Makefile`).

```bash
git status --short
```

Expected: empty.

```bash
git push -u origin feature/ingress-helm
```

In Gitea (`http://localhost:3000`) create a Pull Request for the branch `feature/ingress-helm` and write this in the description:

```
Expose the API with Traefik and package it as a Helm chart.
k8s/ingress.yaml: host-based routing for churn.localhost (ingressClassName traefik).
chart/churn-api: Deployment, Service, ConfigMap, Ingress as templates; values.yaml +
values-dev.yaml + values-prod.yaml; checksum/config annotation rolls the pods when settings change.
Makefile: ingress-up, helm-lint, helm-template, helm-deploy, helm-status, helm-rollback (every
helm and kubectl call uses --kube-context / --context kind-mlops).
```

Review and merge it, then:

```bash
git switch main && git pull
```

```bash
git tag -a v0.10.0 -m "Session 12: Ingress with Traefik and a Helm chart"
```

```bash
git push origin v0.10.0
```

A note: the Session 11 files in `k8s/` stay in Git (they are history and a reference), but from now on the **source of truth** for deployment is the chart. Do not run `make k8s-deploy` again, because it would grab the Helm objects out from under Helm.

---

## Final check

Traefik, the release `churn-api` in `churn` and the release in `churn-prod` must be running, and MLflow too. Then:

```bash
~/mlops-lab/scripts/verify.sh s12
```

Expected: every line is `[PASS]` (9 checks). If a line says `[FAIL]`, its text tells you what is missing; look at the troubleshooting table. Send the output to the instructor together with your homework.

## Definition of Done

- [ ] The branch `feature/ingress-helm` was created and merged into `main` with a Pull Request
- [ ] `make ingress-up` ran and `k -n traefik get pods` shows one `1/1` pod
- [ ] `curl http://localhost:8080/` gave `404` before the Ingress and you know why this was good news
- [ ] `curl http://churn.localhost:8080/ready` returned the `model_version` answer and `other.localhost` got `404`
- [ ] You can say in one sentence the difference between an Ingress and an Ingress controller
- [ ] You ran `helm lint` and `helm template` and saw the difference between the dev and prod output
- [ ] You deleted the Session 11 objects and you know why `helm install` gave an error on them
- [ ] You installed the release `churn-api` in `churn` and changed the number of replicas and the tag with `helm upgrade`
- [ ] You saw the bad upgrade (`0.7.9`), understood its cause from `ImagePullBackOff`, and went back with `helm rollback`
- [ ] `helm history` shows a `failed` revision and a `Rollback to` revision (Helm keeps only the last 10 revisions; older revisions are removed automatically)
- [ ] You saw that `helm rollback` also reverts the ConfigMap and you can explain how it differs from `kubectl rollout undo`
- [ ] The prod release in `churn-prod` answers on `prod.churn.localhost`
- [ ] The tag `v0.10.0` is on `main` and pushed
- [ ] `~/mlops-lab/scripts/verify.sh s12` passed all checks with `PASS`

## Troubleshooting

General rule: for Kubernetes, as in Session 11, **events first** (`k -n churn get events --sort-by=.lastTimestamp`); for Helm: `h status churn-api -n churn`, `h history churn-api -n churn` and `make helm-template` (see what YAML Helm built).

| Symptom | Cause | Fix |
| --- | --- | --- |
| `curl http://churn.localhost:8080/...` says `404 page not found` | Traefik works but there is no Ingress for this host, or the name is wrong | Look at `k get ingress -A`. The `HOSTS` column must be exactly `churn.localhost` and `CLASS` must be `traefik`. In Step 2 run `make ingress-apply` |
| `curl: (7) Failed to connect to ... port 8080` or `Connection refused` | Node port 30080 is not connected to laptop port 8080, or Traefik is not installed | `docker port mlops-control-plane` must have the line `30080/tcp -> 127.0.0.1:8080`. If it does not, the cluster was built with the old config: `kind delete cluster --name mlops`, then `make k8s-up`, `make push`, `make k8s-deploy` and Step 1 again. If it does: look at `k -n traefik get pods` |
| `curl: (6) Could not resolve host: churn.localhost` | Your system does not resolve `.localhost` names automatically (an old curl or DNS) | `curl --resolve churn.localhost:8080:127.0.0.1 http://churn.localhost:8080/ready` or `curl -H 'Host: churn.localhost' http://localhost:8080/ready` |
| `make ingress-up`: `no such file or directory ... traefik-41.5.0.tgz` | The chart file was not installed from the offline bundle | With internet: `helm repo add traefik https://traefik.github.io/charts`, then `helm pull traefik/traefik --version 41.5.0 -d ~/mlops-lab/charts`. Without internet: ask the instructor. Note: in Helm version 4 the command `helm pull traefik --repo ...` does not work; always run `repo add` first |
| The Traefik pod is `ImagePullBackOff` | The image `traefik:v3.7.13` is not in the cluster and there is no internet | With internet it downloads by itself (50 MB). Offline: the image must be given to the cluster with the course bundle (`scripts/kind-up.sh` did this in Session 11). Ask the instructor |
| `make ingress-up`: `Error: INSTALLATION FAILED: ... cannot reuse a name that is still in use` | The release `traefik` already exists and was left in a bad state | Look at `h list -A` (Helm version 4 shows all states). `h uninstall traefik -n traefik` and `make ingress-up` again |
| The `EXTERNAL-IP` of the Traefik service is `<pending>` | The file `traefik-values.yaml` is old (it had an unknown `service.type`) | `git -C ~/mlops-lab pull` and `make ingress-up` again. Even with `<pending>`, the NodePort ports worked |
| `helm install` says `exists and cannot be imported into the current release: invalid ownership metadata` | The Session 11 objects (created by kubectl) are still there | `k delete -f k8s/` and then `make helm-deploy` again (Step 3) |
| `Error: INSTALLATION FAILED: ... cannot reuse a name that is still in use` for `churn-api` | A release with this name already exists (for example a half-finished install) | `h list -n churn`. If it is `failed`: `h uninstall churn-api -n churn` and `make helm-deploy` again |
| `make helm-lint` gives `[ERROR] templates/...: nil pointer evaluating interface {}.xyz` | A typo in the name of a value (`.Values.ingres.host`) or a value that is not in `values.yaml` | The line number and name are in the message. Compare the name with `values.yaml`. `make helm-template` shows the same error |
| `Error: YAML parse error ... did not find expected key` or `mapping values are not allowed` | Broken indentation in a template (usually `nindent` with the wrong number) | `h template churn-api chart/churn-api --debug` prints the broken YAML; look near the error line. `toYaml ... \| nindent N` must use for N the indentation of that line |
| After `helm upgrade` the number of replicas or the host went back to the default | You did not give `-f values-dev.yaml`. Helm does **not keep** the values of the previous upgrade by default | Always give `-f` (or use `make helm-deploy`). To keep the previous values: `--reuse-values`. See what was recorded: `h get values churn-api -n churn` |
| `helm upgrade --wait` gives `context deadline exceeded` | The new pod does not become ready (the image is missing, the probe fails, MLflow is off) | `k -n churn get pods` and `k -n churn describe pod NAME` (Events). Then `h rollback churn-api REV -n churn` (REV from `h history`) |
| After `helm rollback` the old/wrong model still answers | You changed the release with `kubectl rollout undo` or `set image` | Do not change a Helm release with kubectl. To fix it: `make helm-deploy` (the right value from the file) and if the pods did not change `k -n churn rollout restart deployment/churn-api` |
| `h rollback`: `Error: release has no 2` (or similar) | The revision number is wrong | `h history churn-api -n churn` and give the number of a `superseded` or `deployed` revision |
| `make helm-deploy STAGE=prod NS=churn-prod` says `Error: INSTALLATION FAILED: ... namespaces "churn-prod" not found` | You used a manual command without `--create-namespace` | Use `make helm-deploy` (which has `--create-namespace`) |
| `Error: ... no such file or directory: chart/churn-api` | You are not in the project folder, or the chart was not copied | `cd ~/work/churn-mlops` and `cp -r $S/chart .` (and `S=~/mlops-lab/s12`) |
| `h: command not found` or `k: command not found` | The alias is not defined in this terminal | Run the two `alias` lines from Step 1 again |
| `helm: command not found` | helm is not installed | Install it from the course offline bundle (`~/mlops-lab/scripts/install-from-bundle.sh`) or ask the instructor; then `~/mlops-lab/s12/preflight.sh` |
| `kubectl config current-context` shows something other than `kind-mlops` | The current context points to another cluster | Continue with `k`, `h` and `make`, and do not run commands on another cluster without a context. `kubectl config get-contexts` |
| `Cannot connect to the Docker daemon` / `Unable to connect to the server` | Docker or the cluster is not running | Start Docker. `docker ps --filter name=mlops-control-plane`; if it is `Exited`: `docker start mlops-control-plane` or `make k8s-up` |
| Another program is using laptop port 8080 (preflight warned) | Another service or container on 8080 | Switch it off for now (`docker ps --filter publish=8080`). The cluster was built with `kind-config.yaml` and the port is fixed |
| Windows: commands give strange errors | You are using PowerShell | Run every command inside WSL Ubuntu |
| `verify.sh s12` gives `FAIL` on one of the checks | A release or Traefik is missing, or a commit or tag is missing | Read the text of that line; check `h list -A` and `git describe --tags`, and complete the matching step |
| The tag `v0.10.0` is on an old commit (it was created before the merge) | You created the tag before `git switch main && git pull` | `git tag -d v0.10.0 && git push origin :refs/tags/v0.10.0`, then on the updated `main` tag and push again |

**Keep the cluster.** In Session 13 (monitoring) we work on this same cluster; Traefik and the releases must stay. Delete the cluster only when the instructor says so (at the end of the course):

```text
kind delete cluster --name mlops
```

Keep the lab services (SeaweedFS, MLflow, the local registry) too, and do not run `docker compose down -v`. The homework is in [HOMEWORK.md](HOMEWORK.md).
