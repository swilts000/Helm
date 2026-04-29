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
Vector was installed in the `logging` namespace:
```bash
helm install vector vector/vector --namespace logging -f values.yaml
```

> Note: A second install in `default` was attempted but blocked because the Vector `ClusterRole` is cluster-scoped and already owned by the `logging` release. Installing in a dedicated namespace (`logging`) is the recommended approach.

### 4. Upgrade Vector (to apply values.yaml changes)
```bash
helm upgrade vector vector/vector --namespace logging -f values.yaml
```

### 5. Create a PodMonitor for kube-prometheus-stack
`kube-prometheus-stack` uses CRDs (not static `prometheus.yml` scrape configs) to discover scrape targets.
A `PodMonitor` was created to tell Prometheus to scrape Vector's `prom-exporter` port (`9090`):

```bash
kubectl apply -f vector-podmonitor.yaml
```

The PodMonitor:
- Targets pods with label `app.kubernetes.io/name: vector` in the `logging` namespace
- Carries `release: kube-prometheus-stack` to match the Prometheus operator's `podMonitorSelector`
- The Prometheus CR uses `podMonitorNamespaceSelector: {}` so it watches all namespaces

### 6. Build a custom Grafana dashboard
The grafana.com dashboard ID `17247` no longer exists. Instead, Vector's live metrics were
discovered by port-forwarding directly to the DaemonSet:

```bash
kubectl port-forward -n logging daemonset/vector 9091:9090
curl http://localhost:9091/metrics
```

A custom dashboard JSON (`vector-dashboard.json`) was built from the actual metrics exposed,
covering 14 panels across CPU, memory, network, disk, and Vector internals.

---

## Accessing Grafana

```bash
kubectl port-forward deployment/kube-prometheus-stack-grafana 3000:3000 -n default
# Open http://localhost:3000
# Credentials: admin / <see below>
kubectl get secret kube-prometheus-stack-grafana -n default \
  -o jsonpath='{.data.admin-password}' | base64 -d
```

> Note: The Prometheus datasource is provisioned via ConfigMap and will show
> "This data source was added by config and cannot be modified using the UI." — this is expected and correct.

### Import the Vector dashboard
1. Go to **Dashboards → New → Import**
2. Click **"Upload dashboard JSON file"**
3. Select `vector-dashboard.json` from this folder
4. Map `DS_PROMETHEUS` to the **Prometheus** datasource → **Import**

### Dashboard panels
| Section | Panels |
|---|---|
| System | Uptime, CPU usage by mode, load average |
| Memory | Used/available/total, buffers/cache/free/shared, swap |
| Network | Receive and transmit bytes, packets, errors/drops |
| Disk | Read/write throughput, filesystem used % |
| Vector internals | Events received/sent per component, utilization, buffer size |

### Querying metrics manually
- Go to **Explore** → Prometheus datasource
- Useful metric prefixes: `host_`, `vector_`
- Example queries:
  - `rate(host_cpu_seconds_total[2m])` — CPU usage
  - `host_memory_used_bytes` — memory
  - `rate(vector_component_received_events_total[2m])` — Vector throughput

---

## Files

| File | Purpose |
|---|---|
| `values.yaml` | Vector Helm values — sets DaemonSet mode and pipeline config |
| `vector-podmonitor.yaml` | PodMonitor CRD — wires Vector into kube-prometheus-stack's Prometheus |
| `vector-dashboard.json` | Custom Grafana dashboard built from live Vector metrics |
| `prometheus.yml` | Reference scrape config (not used by kube-prometheus-stack directly) |
