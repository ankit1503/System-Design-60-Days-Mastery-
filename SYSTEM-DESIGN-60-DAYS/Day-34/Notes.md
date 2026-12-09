# Day 34 — Disaster Recovery, Backups, RPO and RTO

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Disaster recovery is a tested capability

Disaster recovery (DR) is the ability to restore service and data after a severe failure such as region loss, accidental deletion, ransomware or corruption. A backup that has never been restored is an assumption, not a proven recovery capability.

## 2. RPO and RTO

- **RPO (Recovery Point Objective):** maximum acceptable data loss measured in time.
- **RTO (Recovery Time Objective):** maximum acceptable time to restore service.

Example: RPO 5 minutes means recovery may lose at most 5 minutes of data under the plan; RTO 60 minutes means service should be restored within one hour.

## 3. Backup strategies

- Full backup: copy all selected data.
- Incremental/differential: copy changes since a baseline.
- Point-in-time recovery: restore base backup plus transaction logs.
- Immutable/offline backup: protect against deletion or ransomware.
- Cross-account/cross-region copy: reduce common-mode risk.

Replication is not backup: corruption or malicious deletion can replicate too.

## 4. DR runbook

1. Declare incident and assign incident commander.
2. Identify failure and data-loss window.
3. Stop/fence unsafe writes.
4. Restore/promote from known-good recovery point.
5. Validate data integrity and dependencies.
6. Route traffic gradually.
7. Reconcile queued/ambiguous operations.
8. Communicate status and document timeline.
9. Test failback later.

## 5. Interview questions

1. RPO vs RTO? Data-loss tolerance vs recovery-time tolerance.
2. Is replication a backup? No; it can replicate corruption/deletion.
3. Why immutable backup? Protect from attackers or accidental deletion.
4. What is point-in-time recovery? Restore to a specific time using backups plus logs.
5. How prove DR works? Regular restore/failover drills and measured recovery.

## 6. Exercise and answer

A payment ledger has RPO 0 for acknowledged transactions and RTO 30 minutes. **Answer:** define synchronous durability/replication guarantee for acknowledged commits, durable log retention and tested regional recovery; ensure all dependent services can recover within 30 minutes. This is costly and must be validated with failure drills.

## Further reading
- [AWS Backup documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [Google SRE: Disaster planning](https://sre.google/sre-book/service-best-practices/)
- [PostgreSQL continuous archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)
