# Chapter 29: Database Deployment and Version Control

## Treat schema as code

Store schema definitions, stored procedures, views, and repeatable reference data in version control. A database should be reproducible from reviewed source and deployment steps, not only from an administrator's memory or a single SSMS session.

Use meaningful commits and review changes just like application code. Keep environment-specific secrets and machine paths out of the repository.

## Migration-based deployment

A migration records a schema change, such as adding a column or index. Migrations are ordered and applied once. A deployment tool usually records which migrations ran.

A safe migration should be:
- Reviewed and tested on representative data.
- Compatible with the application rollout sequence.
- Observable, with expected duration and lock impact.
- Paired with a recovery or forward-fix plan.

A destructive change may require an expand-and-contract rollout: add a compatible new column, deploy application support, backfill safely, switch reads/writes, then remove the old structure in a later release.

## Example migration

~~~sql
ALTER TABLE sales.Customer
ADD PreferredLanguage nvarchar(20) NULL;
~~~

This additive change permits existing rows to remain valid. A later migration may backfill and then add stricter constraints after validating the data.

## DACPAC and declarative deployment

SQL Server Data Tools can build a DACPAC representing a database schema model. Deployment tools compare the model with a target and generate changes. Review the generated deployment plan carefully; settings can permit destructive changes.

Migration-based and declarative approaches both have tradeoffs. Choose one clear source of truth and establish review, testing, and release rules.

## Deployment safety

Before deploying:
1. Confirm target server and database.
2. Review schema and data changes.
3. Test against a recent sanitized copy or representative dataset.
4. Check locks, duration, disk/log growth, and compatibility.
5. Back up when required by the recovery plan.
6. Coordinate application and database rollout order.
7. Monitor errors and key queries after deployment.

Never assume a database rollback is always a simple inverse migration. Data transformations may lose information; a forward fix or restore may be safer.

## Version and compatibility

SQL Server engine version, database compatibility level, client driver, and tooling version are separate concerns. A database can run at a compatibility level different from the engine default. Confirm feature availability and plan behavior on the target version.

## Exercises

1. Why keep schema definitions in version control?
2. What is a migration?
3. Why might a column removal be split into multiple releases?
4. Name four checks before production deployment.
5. What is a DACPAC used for?

### Answers

1. It provides review history, repeatability, collaboration, and a source of truth.
2. A recorded, ordered database change applied through a deployment process.
3. Old application versions may still read or write the column; gradual rollout reduces incompatibility risk.
4. Target confirmation, testing, lock/log impact, backup/recovery plan, application compatibility, and monitoring are examples.
5. It packages a database schema model for comparison and deployment with SQL Server Data Tools and related tooling.

## Challenge: plan a nonbreaking column rename

An application needs CustomerName renamed to DisplayName. Propose a staged deployment that allows the old and new application versions to overlap temporarily.

### Challenge answer outline

1. Add DisplayName as nullable while retaining CustomerName.
2. Deploy application code that writes both columns and reads the new one with a safe fallback.
3. Backfill existing rows in manageable batches and validate equality.
4. Deploy code that no longer needs the old column.
5. Confirm no old clients use CustomerName.
6. Remove the old column in a later reviewed migration.
7. Keep a forward-fix plan and monitor each deployment.

## Further reading

- [SQL Server Data Tools](https://learn.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt)
- [DacFx and SqlPackage](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage)
- [Database DevOps](https://learn.microsoft.com/en-us/sql/ssdt/sql-server-data-tools)
