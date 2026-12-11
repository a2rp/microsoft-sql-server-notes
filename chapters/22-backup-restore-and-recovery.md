# Chapter 22: Backup, Restore, and Recovery

## Why backups matter

A backup is a copy used to recover data after loss, corruption, or an unwanted change. A backup plan is not proven until restores are tested. Define recovery objectives with the system owner: recovery point objective (how much data loss is acceptable) and recovery time objective (how quickly service must return).

Never experiment with backup or restore commands on a production server. Use a disposable database and a safe destination approved by the administrator.

## Recovery models

The recovery model influences log management and recovery options:

- SIMPLE: log space is reused after checkpoints; point-in-time recovery using log backups is unavailable.
- FULL: log backups are required to manage log growth and support point-in-time recovery after a full backup.
- BULK_LOGGED: reduces logging for certain bulk operations while retaining log backups, with point-in-time limitations around minimally logged operations.

Choose based on recovery requirements and operate the required backup schedule. Setting FULL without taking log backups can allow the transaction log to grow.

## Backup types

- Full backup contains the database data needed as a base for restore.
- Differential backup contains changes since the most recent full backup.
- Transaction log backup contains log records since the previous log backup in supported recovery models.

A restore sequence depends on the backup chain, recovery model, and chosen recovery point. Preserve log backups in order and verify backup files.

## Example: lab-only full backup

This is an illustrative command. The SQL Server service account must have permission to write the target path. Use a unique file name and a disposable lab database only.

~~~sql
BACKUP DATABASE SqlLearning
TO DISK = N'D:SqlBackupsSqlLearning_full.bak'
WITH INIT, CHECKSUM, STATS = 10;
~~~

WITH INIT overwrites the backup media file. Do not use it on a file that must be preserved. Backups should be encrypted and stored separately from the server when required by security policy.

## Verify and restore testing

RESTORE VERIFYONLY can check that a backup set is readable, but it does not replace a real restore test. A restore test should confirm the database can be recovered and the application works.

~~~sql
RESTORE VERIFYONLY
FROM DISK = N'D:SqlBackupsSqlLearning_full.bak'
WITH CHECKSUM;
~~~

Restores overwrite or create databases depending on options. Before any restore, confirm the server, database name, file paths, backup chain, and overwrite intent. Production restore is a change-control operation.

## Point-in-time recovery concept

In FULL recovery, a typical sequence is restore the full backup, optionally restore the latest differential, then restore transaction log backups in order. The final log restore may use STOPAT to recover to a time before an unwanted event. Earlier restores use NORECOVERY to keep the restore sequence open; the final restore uses RECOVERY to bring the database online.

Exact commands depend on backup files and physical file paths. Always test the full runbook in a separate environment.

## Exercises

1. What does RPO describe?
2. What does RTO describe?
3. Which recovery model commonly supports point-in-time recovery with log backups?
4. Why is RESTORE VERIFYONLY insufficient as the only recovery test?
5. What can happen if FULL recovery is enabled but log backups are never taken?

### Answers

1. The maximum acceptable amount of data loss measured in time or data.
2. The target time to restore service after an incident.
3. FULL, with a valid backup chain and log backups.
4. It does not prove the database can be fully restored and the application can operate.
5. The transaction log can continue to grow and consume disk space.

## Challenge: write a restore runbook outline

Write a checklist for restoring a learning database on a different lab server. Include backup identification, file integrity check, restore test, application validation, and cleanup. Do not target a production database.

### Challenge answer outline

1. Confirm the lab destination and database name.
2. Identify the correct full backup and any required differential/log backups.
3. Verify backup checksums and confirm the backup chain.
4. Restore to a separate lab database and map files to safe paths.
5. Run integrity checks and application smoke tests.
6. Record restore duration and any missing data.
7. Clean up only the disposable lab copy after approval.

## Further reading

- [Backup overview](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-overview-sql-server)
- [Restore and recovery overview](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-and-recovery-overview-sql-server)
- [Recovery models](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server)
