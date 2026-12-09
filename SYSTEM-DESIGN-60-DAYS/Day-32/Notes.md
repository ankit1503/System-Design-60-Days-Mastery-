# Day 32 — Sidecars and Service Mesh

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Sidecar pattern

A sidecar is a helper process/container deployed alongside an application instance. It can handle proxying, telemetry, certificate rotation, policy enforcement or protocol translation. It shares lifecycle and often network namespace with the application.

## 2. Service mesh

A service mesh provides service-to-service traffic management, identity, encryption, retries/timeouts and telemetry. The data plane handles traffic (often proxies); the control plane distributes configuration and certificates.

Benefits: consistent cross-cutting policies and workload identity. Costs: extra hops, resource use, configuration complexity, debugging layers and possible retry amplification.

## 3. What belongs where?

Business rules belong in services. Cross-cutting transport policies may fit a mesh. API consumer policies often belong at an API gateway. Do not blindly configure retries at both client and mesh; nested retries can multiply attempts.

## 4. Interview questions

1. What is sidecar? A companion process providing supporting capabilities.
2. Data plane vs control plane? Traffic handling vs configuration/identity/policy distribution.
3. Does a mesh remove network failures? No; it helps manage them.
4. Why not always use a mesh? Small systems may not justify complexity and resource overhead.

## 5. Exercise and answer

A company wants mTLS and uniform telemetry for 100 services. **Answer:** a mesh can centralize workload identity and traffic telemetry, but define service identity, certificate rotation, policy rollout and failure behavior. Keep business authorization in application services.

## Further reading
- [Istio documentation](https://istio.io/latest/docs/)
- [Linkerd documentation](https://linkerd.io/2/overview/)
- [Kubernetes sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
