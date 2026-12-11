# Chapter 26: High Availability and Disaster Recovery

## Availability versus recovery

High availability (HA) reduces interruption when components fail. Disaster recovery (DR) restores service after a larger outage such as site loss, corruption, or regional failure. A replica is not a backup: unwanted deletes or corruption may replicate.

Define recovery time and recovery point objectives with the business. The design must be tested against those targets.

## Common SQL Server options

Depending on edition, platform, and architecture, SQL Server environments may use:

- Always On availability groups to keep selected databases on replicas and support failover.
- Failover cluster instances to provide instance-level availability across cluster nodes with shared storage.
- Log shipping to copy and restore transaction log backups to a secondary.
- Replication to distribute selected data for specific scenarios; it is not a general backup or HA replacement.
- Backups and restore to recover from loss, corruption, or user error.

These technologies solve different problems. Review current version and platform support before choosing.

## Replicas, failover, and data loss

Synchronous and asynchronous data movement have different latency and data-loss characteristics. Automatic failover depends on configuration, quorum, health, and supported topology. A failover plan must include client reconnection, DNS/listener behavior, jobs, logins, credentials, and validation.

Planned failover and forced failover are different. Forced failover may lose data when the secondary is behind. Never perform a failover exercise against production without an approved runbook and operator authorization.

## Backups still matter

Availability features do not protect against every logical mistake. Keep an independent backup strategy, protect backups from deletion, and regularly perform restore drills. Monitor backup age, chain continuity, replica health, and capacity.

## Disaster recovery runbook

A useful runbook states who declares an incident, which replica or site is the target, how data loss is assessed, how applications reconnect, how writes are validated, and how to fail back. Assign owners and keep contact information current. Test the runbook regularly.

## Exercises

1. Why is a secondary replica not a substitute for backups?
2. What do RTO and RPO describe?
3. What is the key tradeoff between synchronous and asynchronous data movement?
4. Name three non-database items that a failover plan should address.
5. Why test a DR runbook?

### Answers

1. Replicated accidental changes can reach the secondary; backups provide a separate recovery path and point in time.
2. RTO is the target recovery time; RPO is the acceptable data-loss window.
3. Synchronous movement can wait for acknowledgment and affect latency; asynchronous movement reduces that wait but may lag and lose recent changes during failover.
4. Client routing, logins, jobs, credentials, certificates, DNS/listeners, and application validation are examples.
5. Untested steps, permissions, dependencies, and timing assumptions may fail during a real incident.

## Challenge: choose a recovery design

A small internal application can tolerate 30 minutes of recovery time and 15 minutes of data loss. Propose a backup schedule and a secondary strategy, and list assumptions to validate. Do not claim the design meets targets until a restore/failover test measures it.

### Challenge answer outline

- Take full and differential backups on a schedule sized to the RPO, with log backups if using FULL recovery.
- Store protected copies separately from the primary failure domain.
- Consider log shipping or another supported secondary strategy if it meets measured RTO/RPO.
- Test application reconnect, authentication, jobs, and data consistency.
- Measure restore and failover time and adjust schedules/resources.
- Confirm business owners accept the residual data-loss and outage risks.

## Further reading

- [Always On availability groups](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server)
- [Failover cluster instances](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/windows/always-on-failover-cluster-instances-sql-server)
- [Log shipping](https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/about-log-shipping-sql-server)
