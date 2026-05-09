# Multi-Cluster Thanos Monitoring Setup

## Architecture


Main Cluster
 ├── Prometheus
 ├── Thanos Sidecar
 ├── Thanos Query
 ├── Thanos Store Gateway
 ├── Grafana
 └── MinIO (shared object storage)
Database/Source Cluster
 ├── Prometheus
 └── Thanos Sidecar
 
 Features

Multi-cluster monitoring
Centralized Grafana dashboard
Live metrics from multiple clusters
Historical metrics using object storage
Long-term metric retention
Query metrics by:
cluster
namespace
pod
node

| Component            | Purpose                           |
| -------------------- | --------------------------------- |
| Prometheus           | Collect metrics                   |
| Thanos Sidecar       | Expose Prometheus StoreAPI        |
| Thanos Query         | Federated querying                |
| Thanos Store Gateway | Read historical blocks from MinIO |
| Grafana              | Visualization                     |
| MinIO                | Object storage for metrics        |

Test Queries
Query Clusters
```bash
curl 'http://thanos-query:9090/api/v1/query?query=count%20by%20(cluster)%20(up)'
```

Expected:

main-cluster
database-cluster

Example PromQL Queries
```bash 
# Pods Per Cluster
count(kube_pod_info) by (cluster)
# Per Namespace
count(kube_pod_info) by (cluster, namespace)
# Running Pods
count(kube_pod_status_phase{phase="Running"}) by (cluster, namespace)
# CPU Usage
sum(rate(container_cpu_usage_seconds_total{container!="",image!=""}[5m]))
by (cluster, namespace)
# Memory Usage
sum(container_memory_working_set_bytes{container!="",image!=""})
by (cluster, namespace)
# Nodes Per Cluster
count(kube_node_info) by (cluster)
```

Grafana Datasource

Datasource URL:

```bash 
http://thanos-query.monitoring.svc.cluster.local:9090
or:
http://thanos-query:9090
```