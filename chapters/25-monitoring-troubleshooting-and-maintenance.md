# Chapter 25: Monitoring, Troubleshooting, and Maintenance

## Troubleshoot from symptoms and evidence

Start with the impact: which users, application, database, and time period are affected? Is the issue slow queries, failed connections, blocked requests, storage, or job failures? Capture timestamps, errors, and a repeatable example before changing configuration.

Avoid restart-first troubleshooting. A restart may clear evidence and briefly hide the cause.

## Useful monitoring areas

Monitor availability, CPU, memory pressure, storage capacity, transaction log growth, waits, blocking, query duration, failed jobs, backups, and error logs. Establish a normal baseline so unusual behavior can be identified.

SQL Server Dynamic Management Views (DMVs) expose current and historical diagnostic information, but many require permissions and may reset after restart or failover. They are evidence, not a complete long-term monitoring system.

~~~sql
SELECT
    session_id,
    status,
    wait_type,
    wait_time,
    blocking_session_id,
    DB_NAME(database_id) AS DatabaseName
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID;
~~~

This shows currently executing requests. An empty result does not prove there was no earlier problem.

## Blocking investigation

Identify the blocked session and blocker, then inspect application behavior and transaction duration. Do not kill a session without understanding the transaction and business impact. SQL Server may need time to roll back a killed transaction.

Review deadlock graphs from appropriate monitoring or Extended Events. Look for inconsistent access order, long transactions, and missing indexes, then test a targeted fix.

## Query and wait analysis

Wait statistics show where SQL Server has spent time waiting, but they are cumulative and need context. A wait name alone does not prove a problem. Query Store and performance monitoring tools can help associate regressions with specific queries and plans.

Capture actual execution plans and logical reads for slow queries. Compare before and after under similar conditions.

## Integrity and maintenance

DBCC CHECKDB checks logical and physical integrity. Run it according to an operational plan and capacity. It can consume resources; do not schedule heavy maintenance without understanding workload.

~~~sql
-- Run only in an approved maintenance window and on the intended database
DBCC CHECKDB (N'SqlLearning') WITH NO_INFOMSGS;
~~~

Index and statistics maintenance should be based on workload, data changes, and platform guidance. Avoid generic scripts that rebuild every index on a fixed interval without checking cost and benefit.

## Incident notes

A useful incident record includes start/end times, symptoms, scope, relevant errors, actions taken, measured impact, recovery state, and follow-up work. Avoid putting passwords or sensitive personal data in diagnostic logs.

## Exercises

1. Why is restarting the service not a complete troubleshooting method?
2. What can sys.dm_exec_requests show?
3. Why are wait statistics not a diagnosis by themselves?
4. What does DBCC CHECKDB help verify?
5. Name three operational metrics to monitor.

### Answers

1. It may clear diagnostic evidence and does not explain or fix the underlying cause.
2. Current requests, waits, blocking relationships, and related session/database information, subject to permissions.
3. Waits need workload, time-window, and baseline context.
4. Database logical and physical integrity.
5. Examples: backup success, job failures, log growth, storage free space, CPU, query duration, blocking.

## Challenge: create a first-response checklist

Write a first-response checklist for a slow report. Include the user's impact, time window, query parameters, actual plan, logical reads, blocking, and a rollback path for any change.

### Challenge answer outline

1. Confirm affected report, users, start time, and whether all executions are slow.
2. Capture query text and parameter values safely, removing sensitive values where required.
3. Check active blocking and recent deployment or data-volume changes.
4. Capture actual plan, duration, CPU, logical reads, and Query Store history.
5. Form one testable hypothesis and change one item in a test environment.
6. Compare result correctness and performance; document rollback.
7. Deploy through approved change control and monitor after release.

## Further reading

- [Dynamic management views](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/system-dynamic-management-views)
- [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql)
- [Extended Events](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events)
