# Day 37 — Deployments, Containers and Kubernetes

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Deployment strategies

- Rolling: replace instances gradually; requires compatibility between old and new versions.
- Blue-green: deploy new environment, validate, then switch traffic; fast rollback but temporarily requires extra capacity.
- Canary: route a small percentage to new version, compare SLIs and expand if healthy.
- Feature flags: separate code deployment from feature activation; flags need ownership and cleanup.

## 2. Containers

A container packages an application and dependencies while sharing the host kernel. Images should be reproducible, minimal, scanned and immutable. Containers are not VMs and are not a complete security boundary by themselves.

## 3. Kubernetes basics

- Pod: smallest deployable unit.
- Deployment: manages desired replica set and rolling updates.
- Service: stable network abstraction for pods.
- Ingress/Gateway: external HTTP routing.
- ConfigMap/Secret: configuration/secret injection (secrets still need encryption/access controls).
- Readiness probe: should receive traffic?
- Liveness probe: should be restarted?
- Startup probe: has slow-starting app completed initialization?
- HPA: scales replicas based on metrics.

## 4. Safe rollout

Use readiness gates, backward-compatible schema migrations, graceful shutdown, connection draining, progressive traffic and automatic rollback criteria. Avoid deploying a breaking DB schema before all old application versions stop using it.

## 5. Interview questions

1. Canary vs blue-green? Gradual exposure vs full environment switch.
2. Readiness vs liveness? Traffic eligibility vs process restart signal.
3. Why graceful shutdown? Finish in-flight work and stop receiving new requests.
4. Why immutable images? Reproducibility and reliable rollback.
5. What is HPA? Horizontal Pod Autoscaler scales replica count based on metrics.

## 6. Exercise and answer

Deploy v2 with a DB column rename. **Answer:** expand-contract migration: add new column, dual-read/write or backfill, deploy compatible app, switch reads, stop old writes, then remove old column after all old versions are gone.

## Further reading
- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Google SRE: Release Engineering](https://sre.google/sre-book/release-engineering/)
