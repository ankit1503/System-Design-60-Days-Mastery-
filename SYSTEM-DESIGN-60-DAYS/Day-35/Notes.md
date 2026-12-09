# Day 35 — Observability: Metrics, Logs, Traces and Alerting

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Observability vs monitoring

Monitoring checks known conditions. Observability helps infer internal system behavior from emitted signals. A dashboard can show that latency rose; traces and correlated logs help explain why.

## 2. Metrics

Metrics are numeric time-series. Useful signals:
- latency histograms and percentiles;
- request rate;
- errors;
- saturation (CPU, memory, queue, pool wait);
- business outcomes (orders completed, payments declined).

Avoid unbounded label cardinality such as user ID or request ID in metric labels. Use logs/traces for high-cardinality details.

## 3. Logs

Use structured logs with timestamp, severity, service, environment, trace ID, request ID and stable event names. Do not log passwords, tokens, payment secrets or unnecessary personal data. Define retention and access controls.

## 4. Distributed tracing

A trace represents one request across services. Spans capture operations and parent/child relationships. Propagate trace context across HTTP/RPC/message boundaries. Sampling controls cost but should preserve enough data for slow/error requests.

## 5. Alerting

Alert on user-impacting symptoms and SLO burn, not every internal metric fluctuation. Page only when action is needed. Dashboards are for investigation; alerts are for urgent response.

## 6. Interview questions

1. Metrics vs logs? Aggregated numeric trends vs detailed event records.
2. What does tracing reveal? Critical path and time spent across components.
3. Why avoid user ID metric labels? Cardinality explosion.
4. RED method? Rate, errors, duration for services.
5. USE method? Utilization, saturation, errors for resources.
6. What makes a good alert? Actionable, symptom-oriented, low-noise and tied to user impact.

## 7. Exercise and answer

p99 rises but average is stable. **Answer:** inspect histograms by route/region/tenant, trace slow samples, compare queue wait and downstream spans, check retries and saturation. Averages hide tail behavior.

## Further reading
- [OpenTelemetry docs](https://opentelemetry.io/docs/)
- [Google SRE Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Prometheus documentation](https://prometheus.io/docs/introduction/overview/)
