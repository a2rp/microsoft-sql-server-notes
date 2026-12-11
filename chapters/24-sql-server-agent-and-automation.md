# Chapter 24: SQL Server Agent and Automation

## What SQL Server Agent does

SQL Server Agent runs scheduled or event-driven jobs on supported SQL Server installations. A job contains one or more steps, such as T-SQL, PowerShell, or other supported subsystems. Availability depends on edition, platform, and hosting service; verify support for your environment.

Typical uses include scheduled imports, maintenance tasks, alerts, and report preparation. Automation should be observable, repeatable, and safe to retry.

## Jobs, steps, schedules, and operators

- A job is the overall task.
- A step is one action in that job.
- A schedule defines when it runs.
- An operator can receive notifications.
- Job history helps diagnose successes and failures.

Create and manage jobs with SSMS or supported system stored procedures. In a lab, explore the Agent node and job history. Do not create schedules on a shared or production server without authorization and change control.

## T-SQL job step design

A job step should set its database context explicitly and handle failures clearly. Avoid relying on whichever database happens to be selected in a client window.

~~~sql
EXEC reporting.RefreshDailySummary;
~~~

The job step configuration should choose the intended database and define whether the job should stop, retry, or continue after failure. Retries should be used only when the operation is safe to repeat.

## Idempotent automation

A job may be retried or run twice. Design it so repeating it does not corrupt data or create duplicates. Use batch identifiers, unique constraints, transactions, and explicit upsert behavior where appropriate.

Record useful run metadata: start/end time, batch key, rows processed, and errors. Avoid logging credentials or sensitive payloads.

## Security

Run jobs under an appropriate service account or proxy with the minimum required permissions. Do not use sysadmin as a shortcut. Protect credentials, scripts, and output files. Review job ownership and permissions because job owners affect what steps can do.

## Alternatives and observability

For cloud or managed platforms, a different scheduler may be the supported option. Applications, orchestration tools, Azure services, and operating-system schedulers can also run tasks. Choose one system of record and avoid duplicate schedules.

Alert on failures and monitor job duration, last successful run, and overdue work. A green status once does not prove the automation remains healthy.

## Exercises

1. Name the main components of an Agent job.
2. Why should a job step set its database context?
3. What does idempotent mean for a scheduled import?
4. Why should a job avoid running as sysadmin?
5. Name two signals to monitor.

### Answers

1. Job, steps, schedule, owner/security context, history, and optionally an operator for notifications.
2. It prevents the task from accidentally running against an unintended current database.
3. Repeating the same input does not create incorrect duplicate effects.
4. A compromised or buggy step would have broad server-level access.
5. Examples: failure status, last successful run, duration trend, overdue execution, rows processed.

## Challenge: design a nightly summary job

Design a nightly job that refreshes a reporting summary. State its step, schedule, retry policy, failure notification, and monitoring. The procedure should be safe to rerun.

### Challenge answer outline

- Step: call a stored procedure with an explicit database context.
- Schedule: one daily run during an approved low-traffic period.
- Retry: limited retry only for transient failures; the operation must be idempotent.
- Failure path: stop the job and notify an operator with a run identifier.
- Monitoring: last successful run, duration, row counts, and error details without secrets.
- Recovery: document how to rerun the failed batch and prevent duplicate output.

## Further reading

- [SQL Server Agent](https://learn.microsoft.com/en-us/ssms/agent/sql-server-agent)
- [Create a job](https://learn.microsoft.com/en-us/ssms/agent/create-a-job)
- [SQL Server Agent security](https://learn.microsoft.com/en-us/ssms/agent/implement-sql-server-agent-security)
