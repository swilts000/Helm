# Vector DaemonSet Setup

## Overview

Vector is deployed as a DaemonSet in the `logging` namespace. It collects host and internal metrics from every node and exposes them on port `9090` for Prometheus to scrape. Grafana (via `kube-prometheus-stack`) visualizes those metrics.

---

## Prerequisites

- A running Kubernetes cluster
- `helm` and `kubectl` configured
- `kube-prometheus-stack` already installed in the `default` namespace (includes Prometheus + Grafana)

---

## Steps Taken

### 1. Add the Vector Helm repo
```bash
helm repo add vector https://helm.vector.dev
helm repo update
```

### 2. Configure values.yaml
`values.yaml` sets `role: Agent` which tells the Vector Helm chart to deploy as a DaemonSet.
It defines two sources and one sink:

- **Sources:** `internal_metrics` (Vector self-metrics), `host_metrics` (CPU, memory, etc.)
- **Sink:** `prometheus_exporter` on `0.0.0.0:9090` — exposes a `/metrics` endpoint for Prometheus to scrape

### 3. Install Vector
Vector was initially installed in the `logging` namespace:
```bash
helm install vector vector/vector --namespace logging -f values.yaml
```

> Note: A second install in `default` was attempted but blocked because the Vector `ClusterRole` is cluster-scoped and already owned by the `logging` release.

### 4. Upgrade Vector (to apply values.yaml changes)
```bash
helm upgrade vector vector/vector --namespace logging -f values.yaml
```

### 5. Create a PodMonitor for kube-prometheus-stack
`kube-prometheus-stack` uses CRDs (not static `prometheus.yml` scrape configs) to discover targets.
A `PodMonitor` was created to tell Prometheus to scrape Vector's `prom-exporter` port (`9090`):

```bash
kubectl apply -f vector-podmonitor.yaml
```

The PodMonitor targets pods with label `app.kubernetes.io/name: vector` in the `logging` namespace
and carries `release: kube-prometheus-stack` so the Prometheus operator picks it up.

---

## Accessing Grafana

```bash
kubectl port-forward deployment/kube-prometheus-stack-grafana 3000:3000 -n default
# Open http://localhost:3000
# Default credentials: admin / prom-operator
```

### Viewing Vector metrics
- Go to **Explore** → Prometheus datasource
- Query metrics prefixed with `vector_` or `host_` (e.g., `host_cpu_seconds_total`, `host_memory_used_bytes`)

### Import prebuilt dashboard
- **Dashboards → New → Import** → enter ID `17247`

---

## Files

| File | Purpose |
|---|---|
| `values.yaml` | Vector Helm values — sets DaemonSet mode and pipeline config |
| `vector-podmonitor.yaml` | PodMonitor CRD — wires Vector into kube-prometheus-stack's Prometheus |
| `prometheus.yml` | Reference scrape config (not used by kube-prometheus-stack directly) |
