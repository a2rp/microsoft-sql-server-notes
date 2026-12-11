# Chapter 10: INSERT, UPDATE, and DELETE

## INSERT adds rows

Name the target columns so the statement remains understandable if the table changes.

~~~sql
INSERT INTO dbo.Student (StudentId, StudentName, Email)
VALUES (3, N'Leena Rao', N'leena@example.test');
~~~

Insert several rows in one statement:

~~~sql
INSERT INTO dbo.Course (CourseId, CourseName, Fee)
VALUES (30, N'Query Writing', 199.00),
       (40, N'Database Design', 299.00);
~~~

For identity columns, omit the identity value unless you have a specific, authorized reason to preserve explicit values.

INSERT ... SELECT copies a query result into a target table:

~~~sql
INSERT INTO inventory.ProductArchive (ProductId, Sku, ProductName, UnitPrice)
SELECT ProductId, Sku, ProductName, UnitPrice
FROM inventory.Product
WHERE IsActive = 0;
~~~

The target table must exist and the selected columns must match target types and order.

## UPDATE changes matching rows

Always preview the target rows with the same WHERE condition:

~~~sql
SELECT ProductId, UnitPrice
FROM inventory.Product
WHERE ProductId = 1;

UPDATE inventory.Product
SET UnitPrice = 18.00
WHERE ProductId = 1;
~~~

Without a WHERE clause, UPDATE affects every row in the table. For multirow changes, test the filter in a transaction in a learning database and verify the results before committing.

~~~sql
BEGIN TRANSACTION;

UPDATE inventory.Product
SET IsActive = 0
WHERE UnitPrice = 0;

SELECT ProductId, ProductName, IsActive
FROM inventory.Product
WHERE UnitPrice = 0;

-- Choose exactly one after inspecting:
-- COMMIT TRANSACTION;
-- ROLLBACK TRANSACTION;
~~~

Do not leave a transaction open. Long-running transactions can hold locks and use resources.

## DELETE removes rows

Preview the rows first, then delete with a precise condition:

~~~sql
SELECT ProductId, ProductName
FROM inventory.Product
WHERE ProductId = 999;

DELETE FROM inventory.Product
WHERE ProductId = 999;
~~~

DELETE without a WHERE clause removes every row. A foreign key may prevent deletion when related rows exist. Deletion behavior should be part of an explicit data-retention design, not an experiment on valuable data.

## OUTPUT shows affected rows

OUTPUT can return inserted, updated, or deleted values. It is useful for auditing a statement's effects:

~~~sql
UPDATE inventory.Product
SET UnitPrice = UnitPrice + 1.00
OUTPUT inserted.ProductId,
       deleted.UnitPrice AS OldPrice,
       inserted.UnitPrice AS NewPrice
WHERE ProductId = 1;
~~~

For INSERT, use inserted; for DELETE, use deleted. OUTPUT returns values from the statement, but a separate audit table may be needed for durable audit history.

## MERGE caution

MERGE combines insert/update/delete logic, but its semantics and concurrency behavior require careful design. For beginner workflows, explicit INSERT and UPDATE statements are often easier to reason about. Use current Microsoft guidance and test concurrency if considering MERGE.

## Exercises

1. Insert a course with ID 50 and fee 150.
2. Increase the price of product 1 by 2.50 after previewing it.
3. Show an UPDATE that changes only inactive products.
4. Explain what happens if UPDATE has no WHERE clause.
5. Use OUTPUT to show the old and new price for a practice product.

### Answers

1.
~~~sql
INSERT INTO dbo.Course (CourseId, CourseName, Fee)
VALUES (50, N'SQL Practice', 150.00);
~~~
2.
~~~sql
SELECT ProductId, UnitPrice FROM inventory.Product WHERE ProductId = 1;

UPDATE inventory.Product
SET UnitPrice = UnitPrice + 2.50
WHERE ProductId = 1;
~~~
3.
~~~sql
SELECT ProductId, ProductName
FROM inventory.Product
WHERE IsActive = 0;

UPDATE inventory.Product
SET UnitPrice = UnitPrice * 1.01
WHERE IsActive = 0;
~~~
The preview and update use the same predicate. Run this only in the practice database; in real work, choose and verify the intended inactive products.
4. It changes every row in the target table.
5.
~~~sql
UPDATE inventory.Product
SET UnitPrice = UnitPrice + 1
OUTPUT deleted.ProductId, deleted.UnitPrice AS OldPrice,
       inserted.UnitPrice AS NewPrice
WHERE ProductId = 1;
~~~

## Challenge: controlled price adjustment

In a disposable practice database, increase prices by 5% for active products whose current price is under 100. Preview the target set. Run the change in a transaction, inspect OUTPUT, and roll it back after learning.

### Challenge solution

~~~sql
SELECT ProductId, ProductName, UnitPrice
FROM inventory.Product
WHERE IsActive = 1 AND UnitPrice < 100
ORDER BY ProductId;

BEGIN TRANSACTION;

UPDATE inventory.Product
SET UnitPrice = ROUND(UnitPrice * 1.05, 2)
OUTPUT inserted.ProductId, deleted.UnitPrice AS OldPrice,
       inserted.UnitPrice AS NewPrice
WHERE IsActive = 1 AND UnitPrice < 100;

-- After inspecting the results for this exercise:
ROLLBACK TRANSACTION;
~~~

The rollback is deliberate because this is a practice exercise. In real work, confirm the business rule, affected row count, and recovery plan before committing.

## Further reading

- [INSERT](https://learn.microsoft.com/en-us/sql/t-sql/statements/insert-transact-sql)
- [UPDATE](https://learn.microsoft.com/en-us/sql/t-sql/queries/update-transact-sql)
- [DELETE](https://learn.microsoft.com/en-us/sql/t-sql/statements/delete-transact-sql)
- [OUTPUT clause](https://learn.microsoft.com/en-us/sql/t-sql/queries/output-clause-transact-sql)

