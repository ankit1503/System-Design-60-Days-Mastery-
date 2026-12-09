# System Design Interview Follow-up Bank

Use these after every architecture. Answer from simple explanation → example → scale → failure → trade-off.

## Requirements and estimates
1. Who are the users and their top actions? 2. What is out of scope? 3. Which requirement is the hardest constraint? 4. What is the read/write ratio? 5. What are retention and deletion rules? 6. Show average and peak QPS with units. 7. Estimate storage and bandwidth. 8. What headroom is needed? 9. Which assumption changes the architecture most?

## APIs and data
10. What are the API contracts and error semantics? 11. How does pagination behave while data changes? 12. What is the source of truth? 13. Which constraints enforce invariants? 14. How are schemas migrated without downtime? 15. Which data can be cached or recomputed?

## Scale and correctness
16. What bottleneck appears at 10×? 17. What are p50/p95/p99 targets? 18. Where can queues form? 19. Which keys or tenants become hot? 20. How do you test overload? 21. What if a request is delivered twice? 22. What if response is lost after commit? 23. Which operations need strong consistency? 24. What can be eventually consistent? 25. How do you fence stale lock holders?

## Reliability and operations
26. What happens when cache is unavailable? 27. What are timeout and retry budgets? 28. How do you prevent cascading failure? 29. What are SLI, SLO and error budget? 30. What are RPO and RTO? 31. How is restore tested? 32. What does the on-call engineer see first? 33. How do you roll back safely?

## Security and trade-offs
34. Where are trust boundaries? 35. How is tenant isolation enforced? 36. How are secrets and keys rotated? 37. How are audit events protected? 38. How does deletion propagate? 39. Why this database? 40. Why sync or async? 41. Which component would you remove from v1? 42. What metric triggers redesign? 43. What changes at 100× scale?

## Senior-level probes
44. Walk one successful request end to end. 45. Walk one partial failure end to end. 46. What happens if a consumer is down for 30 minutes? 47. How do you replay events without repeating side effects? 48. How do you handle a viral key? 49. How do you prove latency targets? 50. How do you lower cost without breaking SLOs?

## Scoring rubric (0–4 each)
- Requirements and assumptions
- Estimation and units
- Architecture and data ownership
- Correctness and consistency
- Scale, failure handling and operations
- Trade-off reasoning
- Clear communication

Aim for at least 3 in every category. A low score means repeat the relevant lesson and redraw the design without notes.
