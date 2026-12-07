---
layout: post
title: "Prometheus Monitoring and Alerting: A Practical DevOps Guide"
date: 2026-12-07 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [prometheus, monitoring, alerting, kubernetes, devops, observability]
description: "A practical guide to setting up Prometheus for monitoring Kubernetes and Linux infrastructure, including service discovery, alert rules, and recording rules you can deploy today."
---

# Prometheus Monitoring and Alerting: A Practical DevOps Guide

Prometheus is the de facto standard for monitoring cloud-native infrastructure. While getting a basic server up and running is straightforward, building a sustainable monitoring setup requires service discovery, alert hygiene, and reusable rule patterns. This article walks through a production-ready Prometheus configuration for Kubernetes environments, with concrete examples you can adapt today.

## Why Prometheus?

Prometheus follows a pull-based model with an internal time-series database, designed for reliability and horizontal scalability. Its query language (PromQL) and alerting framework make it suitable for everything from single-node deployments to multi-cluster Kubernetes environments. Because it discovers targets dynamically, it integrates naturally with Kubernetes' own dynamism — pod IPs change, namespaces are created and deleted, and workloads scale up and down.

## Core Concepts

| Concept | What it is | Typical use |
|---|---|---|
| **Time-series data** | Metric name + label set + timestamp | `cpu_usage_percent{instance="worker-1", namespace="team-alpha"}` |
| **Labelset** | The combination of all labels for a metric | Enables filtering and aggregation without duplicate metrics |
| **Rule node** | Evaluated periodically (every 15s by default) | Recording rules pre-compute expensive queries; alert rules trigger notifications |
| **Exporter** | Converts application/metric output into Prometheus format | `node_exporter` for system metrics, `kube-state-metrics` for K8s object state |

## Deploying Prometheus with Kubernetes

The simplest way to get started is the Prometheus Operator, but a manual deployment gives you full control without additional custom resources. Below is a minimal setup using `kube-state-metrics` and `node_exporter` for demonstration purposes.

### Step 1: Install node_exporter and kube-state-metrics

If you're running Prometheus Operator, these are often pre-installed. For a manual setup:

```bash
# Install kube-state-metrics (exposes K8s object metrics)
kubectl apply -f https://github.com/kubernetes/kube-state-metrics/releases/latest/download/kube-state-metrics.yaml

# Install node-exporter as a DaemonSet (system metrics per node)
kubectl apply -f https://raw.githubusercontent.com/prometheus-operator/kube-prometheus/main/setup/node-exporter-ds.yaml
```

### Step 2: Deploy Prometheus

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus
  namespace: monitoring
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: prometheus
  namespace: monitoring
rules:
- apiGroups: [""]
  resources: ["nodes", "pods", "services", "endpoints"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: prometheus-access
  namespace: monitoring
subjects:
- kind: ServiceAccount
  name: prometheus
  namespace: monitoring
roleRef:
  kind: Role
  name: prometheus
  apiGroup: rbac.authorization.k8s.io
---
kind: Service
apiVersion: v1
metadata:
  name: prometheus
  namespace: monitoring
  labels:
    prometheus: alertmanager
spec:
  selector:
    prometheus: alertmanager
  ports:
  - name: http
    port: 9090
    targetPort: 9090
---
kind: Deployment
apiVersion: apps/v1
metadata:
  name: prometheus
  namespace: monitoring
  labels:
    prometheus: alertmanager
spec:
  replicas: 1
  selector:
    matchLabels:
      prometheus: alertmanager
  template:
    metadata:
      labels:
        prometheus: alertmanager
    spec:
      serviceAccountName: prometheus
      containers:
      - name: prometheus
        image: prom/prometheus:v2.53.0
        args:
        - "--config.file=/etc/prometheus/prometheus.yml"
        - "--storage.tsdb.path=/prometheus"
        - "--web.enable-lifecycle"
        ports:
        - containerPort: 9090
        volumeMounts:
        - name: config
          mountPath: /etc/prometheus/
        - name: data
          mountPath: /prometheus
      volumes:
      - name: config
        configMap:
          name: prometheus
      - name: data
        emptyDir: {}
```

### Step 3: Configuration ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus
  namespace: monitoring
labels:
  prometheus: alertmanager
data:
  prometheus.yml:
    global:
      scrape_interval: 15s
      evaluation_interval: 60s
      # Do not overwrite secrets via file; use Kubernetes secrets or env vars in production
      scrape_timeout: 10s

    # Scrape targets within the cluster
    scrape_configs:
      - job_name: "kubernetes-nodes"
        kubernetes_sd_configs:
        - role: node
        relabel_configs:
        - source_labels: [__address__]
          regex: (.+)
          target_label: __meta_kubernetes_node_name
          replacement: $1
          action: replace

      - job_name: "kubernetes-pods"
        kubernetes_sd_configs:
        - role: pod
        relabel_configs:
        - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
          regex: true
          action: keep

      - job_name: "kube-state-metrics"
        static_configs:
        - targets: ["kube-state-metrics.monitoring:8080"]

      - job_name: "alertmanager"
        static_configs:
        - targets: ["alertmanager.monitoring:9093"]
```

## Practical PromQL Queries

These queries are ready to paste into the Prometheus UI or Grafana. They cover common observability needs for Kubernetes workloads.

### CPU Usage (percentage of requested)

```promql
100 * (1 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * on (instance) group_left node_cpu_seconds_total{mode="system"}))
```

### Memory Usage (percentage of requested)

```promql
(node_memory_MemTotal_bytes{instance="worker-1"} - node_memory_MemAvailable_bytes{instance="worker-1"}) / node_memory_MemTotal_bytes{instance="worker-1"} * 100
```

### Pod Restart Rate (per minute)

```promql
rate(kube_pod_container_status_restarts_total[5m])
```

### Service Uptime (has been running > 0)

```promql
up{job="kubernetes-pods"} == 1
```

## Alerting Rules

Alert rules should be conservative — fire only when a condition persists, not on a single evaluation. Use the `for:` clause to add duration, and group alerts by namespace or deployment to reduce noise.

### Example: High CPU Usage on a Node

```yaml
groups:
- name: node-cpu-alerts
  interval: 60s
  rules:
  - alert: HighNodeCPUUsage
    expr: 100 * (1 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * on (instance) group_left node_cpu_seconds_total{mode="system"})) > 80
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage on {{ $labels.instance }}"
      description: |
        Node {{ $labels.instance }} in namespace {{ $labels.namespace }} has been above 80% CPU for 5 minutes.
        Current value: {{ $value }}%
        Run `kubectl describe node {{ $labels.instance }}` to investigate.
```

### Example: Pod Restart Storm

```yaml
- alert: PodRestartStorm
    expr: rate(kube_pod_container_status_restarts_total[5m]) > 5
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "Pod restart storm detected on {{ $labels.instance }}"
      description: |
        {{ $labels.pod }} in namespace {{ $labels.namespace }} has {{ $value }} restarts per minute over the last 5 minutes.
        This often indicates an application error, OOM kill, or configuration drift.
        Check pod logs: `kubectl logs {{ $labels.pod }} -n {{ $labels.namespace }}`
```

### Example: Service Discovery Failure

```yaml
- alert: PrometheusScrapeFailure
    expr: absent(down(cadvisor:node_cpu_seconds_total[1m]))
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: "Prometheus scrape failure on {{ $labels.instance }}"
      description: |
        Prometheus has not been able to scrape metrics from {{ $labels.instance }} for over 2 minutes.
        Check network connectivity and kubelet status on the node.
```

## Recording Rules (Pre-computed Queries)

Recording rules evaluate PromQL queries and store the result as a new time-series, making dashboards and alert rules faster since they query a single series instead of computing in real time.

```yaml
groups:
- name: recording-rules
  rules:
  - record: node:cpu:percent
    expr: 100 * (1 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * on (instance) group_left node_cpu_seconds_total{mode="system"}))

  - record: node:memory:percent
    expr: (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

  - record: k8s:pod:restart_rate
    expr: rate(kube_pod_container_status_restarts_total[5m])
```

Now a dashboard can query `node:cpu:percent` instead of re-evaluating the full expression, and alert rules can reference the recorded series for efficiency.

## Best Practices

| Practice | Recommendation |
|---|---|
| **Scrape targets selectively** | Use `kubernetes_sd_configs` with role filtering; avoid scraping every pod unless necessary |
| **Stable label sets** | Favor consistent labels (instance, namespace) so queries and alerts don't break when pods restart |
| **Alert duration** | Always add `for:` to avoid flapping. 1–5 minutes is typical depending on your application's criticality |
| **Group alerts** | Use `group_by: [namespace, pod]` to collapse multiple similar alerts into a single notification |
| **Avoid over-alerting** | Start with critical alerts (node down, OOM, high error rates) and expand gradually |
| **Use recording rules** | Pre-compute expensive queries for dashboards; reduces query latency and eval load |
| **Secure Prometheus** | Bind Prometheus to localhost or a private network; use TLS if exposing remotely; restrict RBAC |
| **Test in staging first** | Deploy recording rules and alerts in a dev namespace before applying to production |

## Getting Started Checklist

- [ ] Deploy `node_exporter` and `kube-state-metrics` to your cluster
- [ ] Install Prometheus with the config above (or via the Prometheus Operator)
- [ ] Verify metrics are reachable at `http://<prometheus-service>:9090/metrics`
- [ ] Add the CPU and memory recording rules
- [ ] Define 2–3 core alert rules (node CPU, pod restart storm, scrape failure)
- [ ] Connect Alertmanager or your preferred notification channel
- [ ] Build a basic Grafana dashboard using the recording rules
- [ ] Iterate: add more exporters (Postgres, Redis, application-specific) as needed

## Conclusion

Prometheus becomes truly valuable when it moves from a "set it and forget it" server to a structured monitoring system with service discovery, well-scoped alerts, and pre-computed queries. The patterns above — kubernetes SD, recording rules, duration-gated alerts — are the minimum viable foundation that scales from a single cluster to many.

Start by deploying the `node_exporter` and `kube-state-metrics`, then add one recording rule and one alert rule. Observe the data, adjust the thresholds, and build from there. The goal isn't perfect coverage from day one; it's a sustainable loop of observation → alert → response → improvement.

*Always test alert rules and recording rules in a non-production namespace first. The examples above use safe, read-only queries (`up`, `rate`) and configurable thresholds; avoid aggressive `for:` durations or hard limits until you understand your workload's normal behavior.*
---