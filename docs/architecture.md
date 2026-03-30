# Architecture

## Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│                     Kubernetes Cluster                       │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Namespace   │  │  Namespace   │  │  Namespace   │         │
│  │  team-a      │  │  team-b      │  │  team-c      │         │
│  │             │  │             │  │             │         │
│  │  Pods emit  │  │  Pods emit  │  │  Pods emit  │         │
│  │  metrics    │  │  metrics    │  │  metrics    │         │
│  │  logs       │  │  logs       │  │  logs       │         │
│  │  traces     │  │  traces     │  │  traces     │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
│         │                │                │                 │
│         ▼                ▼                ▼                 │
│  ┌──────────────────────────────────────────────────┐       │
│  │         OTel Collector (DaemonSet)                │       │
│  │                                                  │       │
│  │  1. Scrape metrics (Prometheus receiver)          │       │
│  │  2. Receive logs/traces (OTLP receiver)           │       │
│  │  3. Add k8s metadata (k8sattributes processor)    │       │
│  │  4. Extract tenant: namespace → X-Scope-OrgID     │       │
│  │  5. Drop debug metrics (filter processor)         │       │
│  │  6. Enforce memory limit (memory_limiter)         │       │
│  │  7. Batch and export                              │       │
│  └──────┬──────────────┬──────────────┬──────────┘       │
│         │              │              │                   │
│         ▼              ▼              ▼                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │  Mimir   │  │   Loki   │  │  Tempo   │               │
│  │          │  │          │  │          │               │
│  │ Metrics  │  │  Logs    │  │ Traces   │               │
│  │ per-     │  │ per-     │  │ per-     │               │
│  │ tenant   │  │ tenant   │  │ tenant   │               │
│  │ in S3    │  │ in S3    │  │ in S3    │               │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘               │
│       └──────────────┼──────────────┘                     │
│                      ▼                                     │
│              ┌──────────────┐                              │
│              │   Grafana    │                              │
│              │              │                              │
│              │  Datasource  │                              │
│              │  per tenant  │                              │
│              │  with        │                              │
│              │  X-Scope-    │                              │
│              │  OrgID       │                              │
│              └──────────────┘                              │
└─────────────────────────────────────────────────────────────┘
```

## Tenant Isolation Model

### How it works

1. **OTel Collector** reads `k8s.namespace.name` from pod metadata
2. Maps it to `X-Scope-OrgID` header via the `attributes/tenant` processor
3. All exporters (Mimir, Loki, Tempo) send this header with every request
4. Backends store data in per-tenant partitions (separate TSDB/chunks in S3)
5. Grafana datasources are configured with `X-Scope-OrgID` per tenant

### What this guarantees

| Guarantee | How |
|-----------|-----|
| Write isolation | Each tenant's data goes to its own S3 prefix |
| Read isolation | Grafana queries include `X-Scope-OrgID`, backends filter by tenant |
| Rate limiting | Per-tenant ingestion limits in Mimir/Loki/Tempo |
| Retention | Per-tenant retention policies (e.g., team-a: 30d, team-b: 14d) |
| Cost visibility | S3 storage is measurable per tenant prefix |

## Tiered Scraping

Not all workloads need the same scrape frequency. We use two tiers:

| Tier | Interval | Target | Rationale |
|------|----------|--------|-----------|
| Critical | 30s | Latency-sensitive, user-facing services | Need real-time visibility for SLOs |
| Standard | 120s | Batch jobs, internal tools, CI runners | Lower priority, high cardinality |

This reduced total active series by ~42% and Mimir storage by ~40%.

See [examples/tiered-scraping.yaml](../examples/tiered-scraping.yaml) for the full config.

## Storage Backend

All three backends use S3 with IRSA (IAM Roles for Service Accounts):

```
s3://observability-metrics/    ← Mimir (per-tenant TSDB blocks)
s3://observability-logs/       ← Loki (per-tenant chunks + index)
s3://observability-traces/     ← Tempo (per-tenant trace blocks)
```

Each backend's ServiceAccount is annotated with an IAM role that has
least-privilege access to its specific S3 bucket only.
