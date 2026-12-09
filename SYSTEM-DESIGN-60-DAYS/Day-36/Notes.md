# Day 36 — SLI, SLO, SLA and Error Budgets

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Define the service promise

- **SLI:** what is measured (e.g. successful valid requests / all eligible valid requests).
- **SLO:** target for that indicator over a time window.
- **SLA:** external commitment with consequences if the commitment is missed.

A useful SLI specifies population, measurement boundary, numerator, denominator, window and exclusions.

## 2. Availability math

`Availability = successful eligible requests / total eligible requests`

For a 99.9% success SLO, error budget is 0.1%. With 5,000,000 eligible requests, allowed failures are 5,000. For time-based uptime, 99.9% of a 30-day month permits about 43.2 minutes downtime.

Do not mix request-based and time-based denominators.

## 3. Latency SLOs

A latency objective might state 99% of eligible requests complete under 300 ms over a rolling 28-day window. Use histograms rather than averaging averages. Define which routes and payload sizes are included.

## 4. Error budgets and burn rate

Error budget gives a shared way to balance shipping and reliability. Burn rate is the rate at which the budget is consumed relative to the allowed rate. Fast burn should trigger investigation; sustained budget exhaustion may pause risky changes.

## 5. Interview questions

1. SLI vs SLO vs SLA? Measurement, target, contractual commitment.
2. Why define denominator? Avoid misleading percentages and hidden exclusions.
3. Why use error budgets? Make reliability trade-offs explicit.
4. Why not promise 100%? Cost and impossibility of eliminating all failures; choose targets aligned with user needs.
5. What is burn rate? How quickly errors consume budget relative to target.

## 6. Exercise and answer

A service handled 2 million eligible requests and 1,000 failed. Success rate = 1 - 1,000/2,000,000 = 99.95%. For a 99.9% objective it is within budget for that window, assuming the SLI definition matches.

## Further reading
- [Google SRE Workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
