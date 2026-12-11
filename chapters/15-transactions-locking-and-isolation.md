# Chapter 15: Transactions, Locking, and Isolation

## Why transactions exist

A transaction groups work so it either completes as a unit or is undone. The ACID properties describe common transaction goals: atomicity, consistency, isolation, and durability.

~~~sql
BEGIN TRANSACTION;

UPDATE dbo.Account
SET Balance = Balance - 25.00
WHERE AccountId = 1;

UPDATE dbo.Account
SET Balance = Balance + 25.00
WHERE AccountId = 2;

COMMIT TRANSACTION;
~~~

A transfer needs checks, such as confirming the source exists and has sufficient funds. In real systems, handle errors and concurrency carefully. Never leave a transaction open after an exercise.

## COMMIT and ROLLBACK

COMMIT makes successful work permanent. ROLLBACK undoes work in the current transaction.

~~~sql
BEGIN TRANSACTION;

UPDATE inventory.Product
SET UnitPrice = UnitPrice + 1
WHERE ProductId = 1;

SELECT ProductId, UnitPrice
FROM inventory.Product
WHERE ProductId = 1;

ROLLBACK TRANSACTION;
~~~

This example deliberately rolls back its change. Transactions can consume locks and log space; keep them short.

## Error handling

SET XACT_ABORT ON makes many run-time errors terminate and roll back the transaction. TRY/CATCH can provide explicit cleanup and rethrowing.

~~~sql
SET XACT_ABORT ON;

BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE inventory.Product
    SET UnitPrice = UnitPrice + 1
    WHERE ProductId = 1;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;

    THROW;
END CATCH;
~~~

The transaction state can be uncommittable after certain errors. XACT_STATE helps distinguish that situation.

## Locks and blocking

SQL Server uses locks to coordinate concurrent access. A transaction may hold locks until completion. Blocking occurs when one session waits for another to release a resource. Blocking is normal for short periods; long waits may indicate long transactions, poor indexing, or application behavior.

A deadlock occurs when sessions wait on one another in a cycle. SQL Server chooses a victim transaction and returns an error. Applications should handle retryable deadlock errors carefully and make operations idempotent where practical.

## Isolation levels

Isolation controls what one transaction can observe while another changes data. Common levels include:

- READ UNCOMMITTED: may read uncommitted changes; dirty reads are possible.
- READ COMMITTED: prevents dirty reads; this is the default isolation level in many configurations, though settings affect behavior.
- REPEATABLE READ: protects rows already read from being changed by another transaction until completion.
- SERIALIZABLE: strongest locking isolation; can prevent phantoms but may increase blocking.
- SNAPSHOT: uses row versions when enabled and can reduce reader/writer blocking, with version-store costs.
- READ COMMITTED SNAPSHOT: changes read committed behavior to use row versions when enabled for a database.

Do not choose isolation levels by intuition alone. Understand business consistency requirements, database settings, and version-store impact.

## A safe two-session exercise concept

To observe blocking, open two query windows connected to a disposable learning database. In session A, begin a transaction and update one row without committing. In session B, attempt to update the same row. Session B may wait. Roll back or commit session A promptly, then verify session B completes. Use a practice database only and never leave a session waiting.

## Exercises

1. In your own words, explain COMMIT and ROLLBACK.
2. Why should transactions be short?
3. What is blocking?
4. What is a deadlock?
5. Which isolation level may permit dirty reads?

### Answers

1. COMMIT keeps the transaction's changes; ROLLBACK undoes uncommitted changes.
2. Long transactions can hold locks, block other work, and consume log resources.
3. Blocking is a wait caused by another session holding a conflicting lock or resource.
4. A deadlock is a cycle of sessions waiting on each other; the engine selects a victim to break the cycle.
5. READ UNCOMMITTED may allow dirty reads.

## Challenge: atomic two-row change

In a practice table with two accounts, transfer a fixed amount only if the source has sufficient funds. Make the operation transactional and roll it back for the exercise. Include an error if the source row is missing or balance is insufficient.

### Challenge solution

~~~sql
SET XACT_ABORT ON;

DECLARE @FromId int = 1;
DECLARE @ToId int = 2;
DECLARE @Amount decimal(12, 2) = 25.00;
DECLARE @Balance decimal(12, 2);

BEGIN TRY
    BEGIN TRANSACTION;

    SELECT @Balance = Balance
    FROM dbo.Account WITH (UPDLOCK, HOLDLOCK)
    WHERE AccountId = @FromId;

    IF @Balance IS NULL
        THROW 50020, 'Source account not found.', 1;

    IF @Balance < @Amount
        THROW 50021, 'Insufficient funds.', 1;

    UPDATE dbo.Account
    SET Balance = Balance - @Amount
    WHERE AccountId = @FromId;

    UPDATE dbo.Account
    SET Balance = Balance + @Amount
    WHERE AccountId = @ToId;

    -- For the learning challenge, undo the transfer:
    ROLLBACK TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;
    THROW;
END CATCH;
~~~

A production transfer must also validate the destination, currency, limits, duplicate requests, and business/audit rules. The locking hints shown are not a universal transaction recipe; design and test with the actual schema and workload.

## Further reading

- [Transactions and the transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)
- [SET TRANSACTION ISOLATION LEVEL](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql)
- [TRY...CATCH](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql)
