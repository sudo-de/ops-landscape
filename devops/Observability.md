# Observability

> If you can't see it, you can't fix it. Observability is the ability to understand the internal state of your system from its external outputs.

---

## The three pillars

```
Logs    — discrete events with context (structured JSON preferred)
Metrics — numerical measurements over time (CPU %, request rate, latency)
Traces  — end-to-end journey of a request across services
```

## Beginner

### Logs

```bash
# Structured logging (JSON) — searchable, filterable
{"timestamp":"2024-01-15T10:23:45Z","level":"error","msg":"DB connection failed","service":"api","user_id":"123","latency_ms":450}

# Bad — unstructured
ERROR: DB connection failed for user 123 after 450ms

# Centralized log collection
# Loki + Promtail → Grafana
# ELK stack (Elasticsearch + Logstash + Kibana)
# Datadog, Splunk
```

### Metrics with Prometheus

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'myapp'
    static_configs:
      - targets: ['myapp:3000']
```

```javascript
// Instrument your app (Node.js example)
const { collectDefaultMetrics, Registry, Counter, Histogram } = require('prom-client');
const register = new Registry();
collectDefaultMetrics({ register });

const httpRequests = new Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'route', 'status'],
  registers: [register],
});

const httpDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 5],
  registers: [register],
});

// Expose /metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

### PromQL — querying metrics

```promql
# Request rate over last 5 minutes
rate(http_requests_total[5m])

# Error rate
rate(http_requests_total{status=~"5.."}[5m])
  / rate(http_requests_total[5m])

# p99 latency
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Memory usage
container_memory_working_set_bytes{namespace="myapp"}
```

---

## Advanced

### SLOs and error budgets

```yaml
# SLO definition
Service: Payment API
SLI: ratio of successful requests (non-5xx)
SLO: 99.9% over 30 days
Error budget: 0.1% = 43.8 minutes of downtime per month

# If error budget is burning fast → freeze non-critical deploys
# If error budget has headroom → ship faster, experiment more
```

### Distributed tracing with OpenTelemetry

```javascript
// Instrument with OpenTelemetry (vendor-neutral)
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({
    url: 'http://jaeger:4318/v1/traces',
  }),
});
sdk.start();

// Now every request automatically gets a trace
// Parent span → child spans across services
// Find slow queries, N+1s, cascade failures
```

### Grafana dashboards

```
Key dashboards to build:
1. Service health — request rate, error rate, latency (RED method)
2. Infrastructure — CPU, memory, disk, network (USE method)
3. Business — signups, transactions, revenue per minute
4. SLO — error budget burn rate, remaining budget

RED method (for services):  Rate, Errors, Duration
USE method (for resources): Utilization, Saturation, Errors
```

---

## Pro

### Cardinality management

```
High cardinality kills Prometheus performance
BAD:  label user_id=<uuid>  → millions of time series
GOOD: label plan=free|pro   → 2 time series

Rules:
- Never use user IDs, request IDs, or UUIDs as labels
- Keep label cardinality under ~100 unique values per label
- Use exemplars to link high-cardinality data to traces
```

### Chaos engineering

```bash
# Chaos Monkey / Chaos Mesh / Litmus
# Deliberately inject failures to test resilience

# Pod failure
kubectl apply -f - <<EOF
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: pod-kill-test
spec:
  action: pod-kill
  selector:
    namespaces: [myapp]
    labelSelectors:
      app: myapp
  scheduler:
    cron: "@every 10m"
EOF
```

## Resources

| Resource | Level |
|---|---|
| [Prometheus docs](https://prometheus.io/docs) | All |
| [Grafana docs](https://grafana.com/docs) | All |
| [OpenTelemetry docs](https://opentelemetry.io/docs) | Advanced |
| [Google SRE book — ch. 6 Monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) | Advanced |
| [Observability Engineering](https://www.oreilly.com/library/view/observability-engineering/9781492076438/) | Book |
