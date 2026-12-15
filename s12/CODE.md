# Session 12 Code Walkthrough

In Session 11 we put the service on Kubernetes with four YAML files. In this session we do two things: a new YAML file for an **Ingress** (the way in from outside), and **packaging** all the files as a chart for Helm. The Python code of the app and the Session 9 image do not change.

Files in this session:

- File `k8s/ingress.yaml`: the routing rule from `churn.localhost` to the Service (Step 2).
- Folder `chart/churn-api/`: the chart itself.
  - File `Chart.yaml`: the name and version of the package.
  - Files `values.yaml`, `values-dev.yaml`, `values-prod.yaml`: the values.
  - Files inside `templates/`: `_helpers.tpl`, `configmap.yaml`, `deployment.yaml`, `service.yaml`, `ingress.yaml`, `NOTES.txt`.
  - File `.helmignore`: files that do not go into the package.
- File `Makefile`: new variables and targets for Traefik and Helm.
- Course repo files that you only use: `charts/traefik-41.5.0.tgz` and `k8s/traefik-values.yaml`.
- File `preflight.sh`: readiness check before class (it is not teaching code and is not explained here).

The comments inside the files are short; this file explains everything in more detail.

---

## Basic concept: Ingress and controller

An Ingress is a **rule**, not a program. It is like a guide sheet that says "whoever comes for this name, take them to that room". The one that reads the sheet and really guides the people is the **Ingress controller** (here Traefik). If there is no controller, the sheet has no effect; if there is no sheet, the controller does not know where to take the request (this is the `404` of Step 1).

The path of a request in this session:

```text
curl http://churn.localhost:8080/ready
   |  (churn.localhost = 127.0.0.1, laptop port 8080)
   v
laptop port 8080  ->  port 30080 inside the node (kind extraPortMappings)
   v
Service named traefik (NodePort 30080)  ->  pod named traefik
   |  Traefik reads the Host header and looks at the Ingresses
   v
Service named churn-api (port 80)  ->  one of the churn-api pods (port 8000)
```

---

## File `k8s/ingress.yaml`

**What the file does:** it tells Traefik to give requests whose host equals `churn.localhost` to the Service named `churn-api`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: churn-api
  namespace: churn
```

- `apiVersion: networking.k8s.io/v1` and `kind: Ingress`: the resource type.
- `namespace: churn`: an Ingress must be in the same namespace as its Service; the rule can point only to a Service in the same namespace.

```yaml
spec:
  ingressClassName: traefik
```

`ingressClassName` says which controller should pick up this rule. We only have Traefik and it is the default in `traefik-values.yaml`, but writing it explicitly is better: if you ever have two controllers, there is no mistake.

```yaml
  rules:
    - host: churn.localhost
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: churn-api
                port:
                  number: 80
```

- `host: churn.localhost`: the first condition. Only requests whose `Host` header has this name. This is what creates host-based routing. For two services, you write two `rules` with two `host` values.
- `path: /` and `pathType: Prefix`: the second condition. Any path that starts with `/` (that is, everything). With `path: /api`, only addresses under `/api` would match.
- `backend.service`: the destination. The Service name (`churn-api`, from Session 11) and the **Service** port (80, not 8000 which is the container port).

---

## Basic concept: Helm and templates

Helm is a **template engine**. You write YAML files with blanks, and Helm fills them in with values:

```text
templates/*.yaml  +  values (values.yaml + -f FILE + --set)   ->   final YAML   ->   cluster
```

The blanks are inside `{{ ... }}`. A few important pieces of this language (the Go template language):

| Piece | Meaning |
|---|---|
| `{{ .Values.replicaCount }}` | The value of `replicaCount` from the values files |
| `{{ .Release.Name }}` | The release name (what you write after `helm install`) |
| `{{ .Chart.Name }}`, `{{ .Chart.AppVersion }}` | Values from `Chart.yaml` |
| `{{ ... \| quote }}` | Put the value inside quotes (necessary for strings in YAML) |
| `{{ .Values.image.tag \| default .Chart.AppVersion }}` | If the value is empty, use the default |
| `{{ include "NAME" . }}` | Put a named piece (from `_helpers.tpl`) right here |
| `\| nindent 4` | Write the output with a new line and 4 spaces (for correct YAML indentation) |
| `{{ toYaml .Values.resources }}` | Turn a structure into YAML |
| `{{- if ... }} ... {{- end }}` | Write only if the condition is true |
| `{{- ` and ` -}}` | Do not keep the blank space around (the `-` sign removes whitespace) |

A thinking exercise: if you do not know what a template builds, run `make helm-template` and look at the output. This is the safest way to learn, because it does not touch the cluster.

---

## File `chart/churn-api/Chart.yaml`

```yaml
apiVersion: v2
name: churn-api
description: Churn prediction API (FastAPI) - Deployment, Service, ConfigMap and Ingress
type: application
version: 0.1.0
appVersion: "0.7.0"
```

- `apiVersion: v2`: the chart format version (for Helm versions 3 and 4).
- `name`: the chart name; it must match the folder name.
- `type: application`: the chart installs something (the other type is `library`).
- `version`: the version of the **package**. Raise it whenever you change a template (`0.1.1`, `0.2.0`).
- `appVersion`: the version of the **app inside** the chart. We use it as the default image tag. Note that this is only an informational number: when you change the tag with `--set image.tag=0.7.1`, the `APP VERSION` column in `helm list` stays `0.7.0`.

---

## File `chart/churn-api/values.yaml`

**What the file does:** everything that can be configured, with default values. Each environment writes only its differences.

```yaml
replicaCount: 2

image:
  repository: localhost:5001/churn-api
  tag: ""
  pullPolicy: IfNotPresent
```

- `replicaCount`: the number of pods. The same as `replicas` in Session 11.
- `image.repository`: the full image address without a tag. Writing repository and tag separately lets you change only the tag.
- `image.tag: ""`: empty means "use `appVersion`" (`0.7.0`).
- `pullPolicy: IfNotPresent`: if the image is already on the node, do not download it again.

```yaml
config:
  mlflowTrackingUri: http://mlflow:5000
  modelUri: models:/churn@champion
  predictThreshold: "0.5"
```

The three ConfigMap values of Session 11 with camelCase names (the Helm convention). `predictThreshold` is a string (in quotes) on purpose, because in a ConfigMap everything is a string.

```yaml
service:
  port: 80

ingress:
  enabled: true
  className: traefik
  host: churn.localhost
  path: /
```

- `service.port`: the Service port (and the port the Ingress points to). We write it once here and it is used in two templates; this means the two places can never get out of sync.
- `ingress.enabled`: a switch to turn the Ingress on or off; it is read with an `if` in `templates/ingress.yaml`.
- `ingress.host`: the same `churn.localhost`.

```yaml
resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

The same numbers as Session 11. The whole structure is placed in the Deployment with `toYaml`, so any key inside it (for example `ephemeral-storage`) works without changing the template.

---

## Files `values-dev.yaml` and `values-prod.yaml`

```yaml
# values-dev.yaml
replicaCount: 1
config:
  modelUri: models:/churn@champion
ingress:
  host: churn.localhost
resources:
  requests: {cpu: 50m, memory: 192Mi}
  limits: {cpu: 500m, memory: 512Mi}
```

```yaml
# values-prod.yaml
replicaCount: 3
config:
  modelUri: models:/churn/2
ingress:
  host: prod.churn.localhost
```

They write only the **differences**; whatever they leave out comes from `values.yaml`. Helm merges the files: first `values.yaml`, then `-f`, then `--set` (the later one is stronger). Two important decisions:

- dev follows the model by alias (`@champion`), so the team always sees the newest model.
- prod takes a numbered version (`models:/churn/2`), so a change of the alias in MLflow does not suddenly change production; to change the prod model you must run a deliberate (and reviewed) `helm upgrade`.

Note: merging on **maps** works key by key (for example `config.modelUri` changes only that one key and `mlflowTrackingUri` stays from the default), but **lists** are replaced completely.

---

## File `chart/churn-api/templates/_helpers.tpl`

A file that starts with `_` creates no Kubernetes object; it only defines named pieces that other files call with `include`.

```text
{{- define "churn-api.name" -}}
{{- .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}
```

`churn-api.name`: the chart name (at most 63 characters, the Kubernetes limit for names).

```text
{{- define "churn-api.fullname" -}}
{{- if contains .Chart.Name .Release.Name -}}
{{- .Release.Name | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- end -}}
```

`churn-api.fullname`: the name of every object. If the release name contains the chart name (like `churn-api`), it uses that; otherwise `RELEASE-CHART`. The result: with a release named `churn-api`, all names are the ones we had in Session 11 (`churn-api`, `churn-api-config`). If you name the release `prod`, the names become `prod-churn-api`. This is why we created two releases with the same name (`churn-api`) in two separate namespaces.

```text
{{- define "churn-api.selectorLabels" -}}
app.kubernetes.io/name: {{ include "churn-api.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end -}}
```

`selectorLabels`: the two labels that the Deployment and the Service use to find the pods (instead of `app: churn-api` from Session 11; these names are the Kubernetes standard). `instance` keeps two releases of the same chart in one namespace from getting mixed up. **Do not change these labels after the first install**: the `selector` of a Deployment cannot be changed.

```text
{{- define "churn-api.labels" -}}
{{ include "churn-api.selectorLabels" . }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version }}
{{- end -}}
```

`labels`: the labels on all objects. `managed-by: Helm` is what stopped `helm install` on the kubectl objects (Step 3): Helm manages only objects that have this label.

---

## File `chart/churn-api/templates/configmap.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "churn-api.fullname" . }}-config
  labels:
    {{- include "churn-api.labels" . | nindent 4 }}
data:
  MLFLOW_TRACKING_URI: {{ .Values.config.mlflowTrackingUri | quote }}
  MODEL_URI: {{ .Values.config.modelUri | quote }}
  PREDICT_THRESHOLD: {{ .Values.config.predictThreshold | quote }}
```

- The name: `churn-api-config` (the same as Session 11).
- `namespace` is not written: Helm creates the object in the namespace of the command (`-n`). This is why one chart can be installed in both `churn` and `churn-prod`.
- `| quote`: puts the value inside quotes, so `0.5` is not read as a number.

---

## File `chart/churn-api/templates/deployment.yaml`

The structure is the same as the Session 11 Deployment; only these parts have become `{{ }}`:

```yaml
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "churn-api.selectorLabels" . | nindent 6 }}
```

The number of pods comes from values, and the selector from the shared labels.

```yaml
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```

**The most important line of the chart.** `include (print $.Template.BasePath "/configmap.yaml") .` builds the final text of the ConfigMap file, and `sha256sum` takes a fingerprint of it. If the ConfigMap changes (for example you change the model), the fingerprint changes, so **the pod template changes** and Kubernetes does a rolling update by itself. In Session 11 you had to do this by hand (`rollout restart`). `$` means "the root of everything" (inside nested blocks, `.` may have changed).

```yaml
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
```

The image address is built from two values. When `tag` is empty, `default` uses `appVersion` (`0.7.0`).

```yaml
          envFrom:
            - configMapRef:
                name: {{ include "churn-api.fullname" . }}-config
```

The ConfigMap name is built with the same name function, so it can never get out of sync with the file `configmap.yaml`.

```yaml
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

The whole `resources` section comes from values. The number `12` is the indentation: it must equal the indentation of the line `resources:` plus 2. This is the usual place for a `YAML parse error`.

The rest of the file (probes, `securityContext`, `strategy`) is **the same as Session 11** and has stayed fixed; these are not configurable values yet (part 2 of the homework asks you to make one of them configurable). Each of them is explained in the [Session 11 CODE.md](../s11/CODE.md).

---

## File `chart/churn-api/templates/service.yaml`

```yaml
spec:
  selector:
    {{- include "churn-api.selectorLabels" . | nindent 4 }}
  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: http
```

The same Service as Session 11. The `selector` comes from the shared labels and `port` from values. `targetPort: http` points to the **name** of the container port (in the Deployment, `name: http`).

---

## File `chart/churn-api/templates/ingress.yaml`

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
...
{{- end }}
```

The whole file is inside an `if`: with `ingress.enabled: false` no object is created. The rest is the same as `k8s/ingress.yaml`, except that `host`, `path`, `className` and `port` come from values and the Service name comes from `fullname`. This way the Ingress is part of the release too, and with `helm rollback` or `helm uninstall` it is restored or deleted together with the others. This is why we deleted `k8s/ingress.yaml` before installing the chart.

---

## File `chart/churn-api/templates/NOTES.txt`

The text that is printed **after `helm install` and `helm upgrade`**. You can write `{{ }}` in it (for example `.Release.Revision`, `.Values.ingress.host`). For a package that others install, it is a good place for "now run this command". This file creates no Kubernetes object.

---

## File `chart/churn-api/.helmignore`

A list of file patterns that `helm package` does not put into the package (such as `.git/`, `.swp` and `.bak` files). It is the `.gitignore` of a chart.

---

## File `Makefile`

All the old targets (Sessions 1 to 11) are still there. The new ones:

```make
HELM = helm --kube-context $(KCTX)
TRAEFIK_CHART ?= $(LAB_DIR)/charts/traefik-41.5.0.tgz
TRAEFIK_VALUES ?= $(LAB_DIR)/k8s/traefik-values.yaml
CHART ?= chart/churn-api
RELEASE ?= churn-api
STAGE ?= dev
NS ?= churn
HELM_ARGS ?=
```

- `HELM`: like `KUBECTL` in Session 11, it always passes `--kube-context kind-mlops`, so it never reaches another cluster.
- `STAGE`: which values file (`dev` or `prod`). `NS`: the namespace of the release. `HELM_ARGS`: extra options, such as `HELM_ARGS="--set replicaCount=3"`.
- `?=` means "only if not given from outside": `make helm-deploy STAGE=prod NS=churn-prod`.

| Target | What it does |
|---|---|
| `ingress-up` | `helm upgrade --install traefik` from the offline chart file, with `traefik-values.yaml` (`--wait`, at most 120 seconds) |
| `ingress-apply` | `kubectl apply -f k8s/ingress.yaml` (Step 2) |
| `helm-lint` | `helm lint` with the values file of `STAGE` |
| `helm-template` | `helm template`: prints the final YAML, does not touch the cluster |
| `helm-deploy` | `helm upgrade --install` with `--create-namespace`, the values file of `STAGE`, and `--wait` |
| `helm-status` | `helm list`, `helm history` and `kubectl get` for the namespace |
| `helm-rollback` | `helm rollback RELEASE REV`: `make helm-rollback REV=2` |
| `helm-uninstall` | `helm uninstall` (the namespace stays) |

`helm upgrade --install` works for both installing and updating; this is why one target, `helm-deploy`, is enough. `--wait` waits until the pods are ready (or until `--timeout` ends), so if something is broken, the command ends with an error and you know right away.

---

## File `k8s/traefik-values.yaml` (from the course repo)

The values of the official Traefik chart for our cluster. The most important ones:

- `service.spec.type: NodePort` with `ports.web.nodePort: 30080` and `ports.websecure.nodePort: 30443`: because kind has no load balancer, Traefik opens on two fixed node ports, and `kind-config.yaml` connected those two to laptop ports 8080 and 8443. (In version 41 of the chart the Service type is under `service.spec`; writing `service.type` is ignored and the Service stays of type `LoadBalancer` with an endless `<pending>` `EXTERNAL-IP`.)
- `ingressClass.isDefaultClass: true`: Ingresses without an `ingressClassName` also go to Traefik.
- `providers.kubernetesGateway.enabled: false`: Gateway API is off (preview only).
- `nodeSelector` with `ingress-ready: "true"`: the pod goes to the node that got this label in `kind-config.yaml` and has the ports.
- `resources`: Traefik uses about 50 MB of memory; we set a ceiling of 256 MB.

---

## The Helm commands you run in this session

| Command | What it does |
|---|---|
| `helm lint CHART` | Check the chart (template and structure errors) |
| `helm template RELEASE CHART -f ...` | Print the final YAML; does not touch the cluster |
| `helm install RELEASE CHART -n NS --create-namespace -f ...` | A new install |
| `helm upgrade --install RELEASE CHART ...` | Update if it exists, install if it does not |
| `--set KEY=VALUE` | Override one value on top of the files (for experiments) |
| `--wait --timeout 120s` | Wait until the resources are ready; otherwise an error |
| `helm list -A` | All releases in all namespaces |
| `helm status RELEASE -n NS` | The status of one release |
| `helm history RELEASE -n NS` | The revision history (with the statuses `failed`, `superseded` and `deployed`) |
| `helm get values RELEASE -n NS` | The recorded values (`-a`: all values, `--revision N`: one revision) |
| `helm get manifest RELEASE -n NS` | The YAML that was applied last |
| `helm rollback RELEASE REV -n NS` | Go back to a revision (creates a new revision) |
| `helm uninstall RELEASE -n NS` | Delete the release (the namespace stays) |
| `helm package CHART` | Turn the chart into a `.tgz` file (for sharing) |

Three important differences from kubectl: Helm keeps a **name and a history** (`history`); its rollback restores **all objects of the release** (the ConfigMap too); and it manages only the objects it created itself (the label `managed-by: Helm`). This is why you should not use `kubectl set image` and `kubectl edit` on a Helm release.

---

## Questions to think about

1. In an Ingress, which addresses does `pathType: Prefix` with `path: /api` match? What about `/apiary`? Why is `Exact` sometimes better?
2. If you create two Ingresses with the same host and the same path in two namespaces, what does Traefik do? Why does the rule "the Ingress is in the same namespace as the Service" give safety?
3. Why does the value `ingress.host` differ between `values-dev.yaml` and `values-prod.yaml`, while we wrote `service.port` in neither? What must be true for a value to go "in the environment file" and not "in the default"?
4. If you delete the line `checksum/config` from `deployment.yaml` and change the model with `helm upgrade --set config.modelUri=models:/churn/1`, what happens? What does `helm history` say and what do the users see? (Hint: think about Session 11, the ConfigMap section.)
5. `helm rollback` creates a new revision. Why does it do this instead of "turning the counter back"? What benefit does this have for tracking?
6. If you go back once with `kubectl rollout undo` on a Helm release and then run `helm rollback`, why might the pods not change? (Hint: Helm compares the new template with the *current* template.)
7. What is the difference between `helm template` and `helm install --dry-run=server`? When do you use each?
8. Why did we pin the model to a numbered version in prod? What does it cost (who must change that number, and when)?
