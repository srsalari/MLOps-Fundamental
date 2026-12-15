# Kubernetes Configuration Guide

This folder has three configuration files for Sessions 11 to 13: the small **kind** cluster, the ingress controller **Traefik**, and the **Prometheus and Grafana** monitoring stack. Each line is also explained in comments inside the files themselves.

| File | Purpose | Session |
| --- | --- | --- |
| `kind-config.yaml` | Creates a single-node cluster and opens ports on the laptop | 11 |
| `traefik-values.yaml` | Helm settings for Traefik | 12 |
| `monitoring-values.yaml` | Helm settings for kube-prometheus-stack | 13 |

Note: the `*-values.yaml` files are for **Helm** (values that configure a chart), but we give `kind-config.yaml` to `kind`. You usually create the cluster with the `scripts/kind-up.sh` script, which reads the node image version from `versions.env`.

## The `kind-config.yaml` file (Session 11)

The kind tool runs each Kubernetes node inside a Docker container. For a 16 GB laptop one node is enough.

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: mlops
nodes:
  - role: control-plane
    labels:
      ingress-ready: "true"
```

- The value `name: mlops` is the cluster name; the kubectl context becomes `kind-mlops`.
- A single node with the `control-plane` role is both manager and worker.
- Traefik asks for the label `ingress-ready: "true"` in its `nodeSelector` so that it runs on this node.

```yaml
extraPortMappings:
  - containerPort: 30080
    hostPort: 8080
    listenAddress: "127.0.0.1"
  - containerPort: 30443
    hostPort: 8443
    listenAddress: "127.0.0.1"
```

The node is itself a container, so to reach it from the laptop we must publish ports. The NodePort ports `30080` and `30443`, which Traefik takes, appear on ports `8080` and `8443` of the laptop. The `listenAddress` value allows connections only from this laptop. So your services are reachable in the browser at `http://localhost:8080`.

## The `traefik-values.yaml` file (Session 12)

Traefik forwards incoming requests to the services inside the cluster, based on Ingress objects. It replaces ingress-nginx, which is no longer maintained.

```yaml
deployment:
  replicas: 1
service:
  type: NodePort
ports:
  web:
    nodePort: 30080
  websecure:
    nodePort: 30443
```

- The value `replicas: 1` means one copy is enough for the lab.
- The value `type: NodePort` is needed because kind has no cloud load balancer; a fixed port is opened on the node.
- The values `30080` (HTTP) and `30443` (HTTPS) are exactly the ones that `kind-config.yaml` connects to the laptop. If you change one, you must change the other too.

```yaml
ingressClass:
  enabled: true
  isDefaultClass: true
providers:
  kubernetesIngress:
    enabled: true
  kubernetesGateway:
    enabled: false
nodeSelector:
  ingress-ready: "true"
```

- The option `isDefaultClass: true` means Ingresses that do not specify a class also go to Traefik.
- The option `kubernetesIngress` reads normal Ingress objects.
- The option `kubernetesGateway`, which is switched off, means the Gateway API is only seen in class as a preview.
- The `nodeSelector` section matches the label of the kind node.
- The `resources` section keeps memory use small (at most 256 MB).

## The `monitoring-values.yaml` file (Session 13)

This file slims down the chart named kube-prometheus-stack so that the whole monitoring stack uses about 1 GB of RAM.

> **Note:** The Session 13 lab does **not** use this file. There, Prometheus and Grafana run with Docker Compose (the `monitoring/` folder in `s13/`) next to the API, because it is lighter (about 0.4 to 0.8 GB and no cluster needed). This file is for those who want to try the same thing on Kubernetes with `scripts/kind-up.sh --monitoring`; it has not been tested in class.

```yaml
alertmanager:
  enabled: false
nodeExporter:
  enabled: false
defaultRules:
  create: false
kubeEtcd: {enabled: false}
kubeScheduler: {enabled: false}
kubeControllerManager: {enabled: false}
kubeProxy: {enabled: false}
```

The parts that are not needed in this course are switched off: Alertmanager, node-exporter, the default alert rules, and the monitors of control plane components, which cannot be read in the usual way in kind.

```yaml
prometheus:
  prometheusSpec:
    retention: 2d
    scrapeInterval: 15s
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
```

- The value `retention: 2d` keeps metrics for only two days.
- The value `scrapeInterval: 15s` means Prometheus reads the metrics every 15 seconds.
- The three `...SelectorNilUsesHelmValues: false` options make the ServiceMonitors, PodMonitors and rules that students create in any namespace visible without a special label. Without them, the monitor of your inference service would be ignored.

```yaml
grafana:
  adminPassword: mlops-lab   # LAB-ONLY
  defaultDashboardsEnabled: false
  sidecar:
    dashboards:
      enabled: true
      searchNamespace: ALL
```

- The `adminPassword` password is for the lab only and must not be used in a real environment.
- The option `defaultDashboardsEnabled: false` switches off the ready-made dashboards; students build their own dashboard.
- The sidecar component reads dashboards from ConfigMaps that have the label `grafana_dashboard=1` in all namespaces (`ALL`).

The `resources` sections in each component (prometheusOperator, prometheus, grafana and kube-state-metrics) keep the memory `requests` and `limits` small so that everything fits on the laptop together.

## Questions to think about

1. Why does port `30080` appear in both `kind-config.yaml` and `traefik-values.yaml`?
2. If we set `serviceMonitorSelectorNilUsesHelmValues` to `true`, what happens to the monitor of your service?
3. Why do we need `type: NodePort` in kind, and why does `LoadBalancer` not work?

