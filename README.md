# otel-multitenant-stack

Production-tested multi-tenant observability stack on Kubernetes.

Tenant isolation is achieved through `X-Scope-OrgID` header routing — a single OTel Collector fleet serves multiple teams while keeping their data strictly separated in Mimir (metrics), Loki (logs), and Tempo (traces).

## Architecture

```
                        ┌──────────────────────────────────────────────┐
                        │            Kubernetes Cluster                │
                        │                                              │
  ┌───────────┐         │  ┌─────────────────────────────────────┐     │
  │ Team-A    │───scrape─▶│       OTel Collector (DaemonSet)     │     │
  │ Namespace │         │  │                                     │     │
  └───────────┘         │  │  ┌─────────────────────────────┐    │     │
                        │  │  │ Processor: tenant_router     │    │     │
  ┌───────────┐         │  │  │ namespace → X-Scope-OrgID   │    │     │
  │ Team-B    │───scrape─▶│  └─────────────────────────────┘    │     │
  │ Namespace │         │  │          │          │         │      │     │
  └───────────┘         │  └──────────┼──────────┼─────────┼─────┘     │
                        │             ▼          ▼         ▼           │
                        │  ┌────────┐ ┌────────┐ ┌────────┐           │
                        │  │ Mimir  │ │  Loki  │ │ Tempo  │           │
                        │  │metrics │ │  logs  │ │ traces │           │
                        │  └───┬────┘ └───┬────┘ └───┬────┘           │
                        │      └──────────┼──────────┘                │
                        │                 ▼                            │
                        │          ┌──────────┐                       │
                        │          │ Grafana   │                       │
                        │          │ per-tenant│                       │
                        │          │datasources│                       │
                        │          └──────────┘                       │
                        └──────────────────────────────────────────────┘
```

## Why Multi-Tenancy?

In shared Kubernetes clusters, multiple teams deploy their workloads in separate namespaces. Without tenant isolation:

- Team A's noisy metrics pollute Team B's dashboards
- Log queries scan all tenants, wasting resources
- No access control — anyone can query anyone's data

This stack maps **Kubernetes namespaces to tenant IDs** via `X-Scope-OrgID`, providing:

- **Data isolation**: each tenant's metrics/logs/traces are stored separately
- **Query isolation**: Grafana datasources are scoped per tenant
- **Cost attribution**: per-tenant storage and query costs are measurable

## Components

| Component | Role | Config |
|-----------|------|--------|
| [OTel Collector](./otel-collector/) | Scrape, route, and export telemetry with tenant headers | DaemonSet + ConfigMap |
| [Mimir](./mimir/) | Multi-tenant metrics storage (Prometheus-compatible) | `X-Scope-OrgID` header |
| [Loki](./loki/) | Multi-tenant log aggregation | `X-Scope-OrgID` header |
| [Tempo](./tempo/) | Multi-tenant distributed tracing | `X-Scope-OrgID` header |
| [Grafana](./grafana/) | Per-tenant datasource provisioning | Datasource-as-code |
| [Examples](./examples/) | Tiered scraping, alert routing | Production patterns |

## Quick Start

```bash
# 1. Deploy OTel Collector
kubectl apply -f otel-collector/

# 2. Install backends (Helm)
helm upgrade --install mimir grafana/mimir-distributed -f mimir/values.yaml -n observability
helm upgrade --install loki grafana/loki -f loki/values.yaml -n observability
helm upgrade --install tempo grafana/tempo-distributed -f tempo/values.yaml -n observability

# 3. Configure Grafana datasources
kubectl apply -f grafana/datasources.yaml
```

## Key Design Decisions

| Decision | Why |
|----------|-----|
| Namespace-based tenant ID | Aligns with K8s RBAC — no extra identity system needed |
| OTel Collector as the routing layer | Single point of tenant injection, backends stay stateless |
| Tiered scrape intervals | Critical workloads at 30s, non-critical at 120s — 60% fewer samples without losing visibility |
| `X-Scope-OrgID` over label-based isolation | Native support in Mimir/Loki/Tempo, zero query-time overhead |

## Production Lessons

- **Tiered scraping** cut Mimir storage by ~40% without losing visibility on critical services. See [examples/tiered-scraping.yaml](./examples/tiered-scraping.yaml).
- **Memory limiter processor** is non-negotiable. Without it, a single namespace emitting high-cardinality metrics can OOM the entire Collector DaemonSet.
- **Tenant-aware alerting** requires Mimir ruler to evaluate rules per tenant. A single `anonymous` tenant for shared alerts + per-tenant rulers for team-specific rules works well in practice.

## Related

- [Grafana Mimir Multi-tenancy Docs](https://grafana.com/docs/mimir/latest/configure/about-tenant-ids/)
- [OpenTelemetry Collector Configuration](https://opentelemetry.io/docs/collector/configuration/)
- [Loki Multi-tenancy](https://grafana.com/docs/loki/latest/operations/multi-tenancy/)

## License

MIT
