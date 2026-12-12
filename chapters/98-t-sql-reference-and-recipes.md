# T-SQL Reference and Practical Recipes

This file is a quick companion to the chapters. Verify syntax and feature availability against the SQL Server version you use.

## Select and sort

~~~sql
SELECT ProductId, ProductName
FROM inventory.Product
WHERE IsActive = 1
ORDER BY ProductName, ProductId;
~~~

Use explicit columns. Without ORDER BY, row order is not guaranteed.

## Safe date range for one day

~~~sql
DECLARE @Day date = '2026-01-01';

SELECT OrderId, OrderedAt
FROM sales.OrderHeader
WHERE OrderedAt >= @Day
  AND OrderedAt < DATEADD(day, 1, @Day);
~~~

The half-open interval includes every time during the day.

## Find missing relationships

~~~sql
SELECT c.CustomerId, c.CustomerName
FROM sales.Customer AS c
WHERE NOT EXISTS
(
    SELECT 1
    FROM sales.OrderHeader AS o
    WHERE o.CustomerId = c.CustomerId
);
~~~

NOT EXISTS is often easier to reason about than NOT IN when NULL values may appear.

## Rank rows within a group

~~~sql
SELECT CategoryId, ProductName, UnitPrice,
       ROW_NUMBER() OVER
       (
           PARTITION BY CategoryId
           ORDER BY UnitPrice DESC, ProductId
       ) AS PriceRank
FROM inventory.Product;
~~~

ROW_NUMBER assigns a unique sequence per partition according to the chosen ordering. RANK and DENSE_RANK have different behavior for ties.

## Insert and capture a generated key

~~~sql
DECLARE @NewCustomer TABLE (CustomerId int);

INSERT INTO sales.Customer (CustomerName, Email)
OUTPUT inserted.CustomerId INTO @NewCustomer(CustomerId)
VALUES (N'Example Customer', N'example@example.test');

SELECT CustomerId FROM @NewCustomer;
~~~

OUTPUT is useful for capturing generated values from multirow operations. Do not assume identity values are gap-free.

## Update with a preview

~~~sql
SELECT ProductId, UnitPrice
FROM inventory.Product
WHERE IsActive = 1 AND UnitPrice < 10;

BEGIN TRANSACTION;

UPDATE inventory.Product
SET UnitPrice = 10
OUTPUT deleted.ProductId, deleted.UnitPrice, inserted.UnitPrice
WHERE IsActive = 1 AND UnitPrice < 10;

-- Inspect before choosing COMMIT or ROLLBACK.
ROLLBACK TRANSACTION;
~~~

The rollback makes this example safe to practice. A production update needs a reviewed predicate and recovery plan.

## Aggregate with conditional counts

~~~sql
SELECT
    COUNT(*) AS TotalRows,
    SUM(CASE WHEN IsActive = 1 THEN 1 ELSE 0 END) AS ActiveRows
FROM inventory.Product;
~~~

## Safe optional search parameter

~~~sql
DECLARE @Prefix nvarchar(80) = N'P';

SELECT ProductId, Sku, ProductName
FROM inventory.Product
WHERE @Prefix IS NULL OR ProductName LIKE @Prefix + N'%'
ORDER BY ProductName, ProductId;
~~~

For application code, bind @Prefix through the driver parameter API.

## Paging

~~~sql
DECLARE @Page int = 1, @PageSize int = 20;

SELECT ProductId, ProductName
FROM inventory.Product
ORDER BY ProductName, ProductId
OFFSET (@Page - 1) * @PageSize ROWS
FETCH NEXT @PageSize ROWS ONLY;
~~~

Validate page values and use a deterministic ordering.

## Transaction with rollback on error

~~~sql
SET XACT_ABORT ON;

BEGIN TRY
    BEGIN TRANSACTION;
    -- related data changes
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0 ROLLBACK TRANSACTION;
    THROW;
END CATCH;
~~~

Keep transactions short and avoid external network calls while a transaction is open.

## Common reminders

- Use IS NULL, not = NULL.
- Use decimal for exact fixed-scale amounts.
- Use explicit INSERT column lists.
- Parameterize values in application code.
- Add a WHERE clause to targeted UPDATE and DELETE operations.
- Add ORDER BY when consumers depend on result ordering.
- Avoid applying functions to indexed filter columns unless the design supports it.
- Test restores; a successful backup job alone does not prove recoverability.

## Mini exercises and answers

1. Find products costing at least 100.
   ~~~sql
   SELECT ProductName, UnitPrice FROM inventory.Product WHERE UnitPrice >= 100;
   ~~~
2. Count orders per customer, including customers with no orders.
   ~~~sql
   SELECT c.CustomerId, c.CustomerName, COUNT(o.OrderId) AS OrderCount
   FROM sales.Customer AS c
   LEFT JOIN sales.OrderHeader AS o ON o.CustomerId = c.CustomerId
   GROUP BY c.CustomerId, c.CustomerName;
   ~~~
3. Find products without stock rows.
   ~~~sql
   SELECT p.ProductId, p.ProductName
   FROM inventory.Product AS p
   WHERE NOT EXISTS
   (
       SELECT 1 FROM inventory.Stock AS s
       WHERE s.ProductId = p.ProductId
   );
   ~~~
4. Convert a text amount safely.
   ~~~sql
   SELECT TRY_CONVERT(decimal(10, 2), N'19.95') AS Amount;
   ~~~

## Challenge

Write a query that returns the top three products by price within each category, with ties handled deterministically.

### Answer

~~~sql
WITH Ranked AS
(
    SELECT ProductId, CategoryId, ProductName, UnitPrice,
           ROW_NUMBER() OVER
           (
               PARTITION BY CategoryId
               ORDER BY UnitPrice DESC, ProductId
           ) AS RowNumber
    FROM inventory.Product
    WHERE IsActive = 1
)
SELECT CategoryId, ProductId, ProductName, UnitPrice
FROM Ranked
WHERE RowNumber <= 3
ORDER BY CategoryId, RowNumber;
~~~

## References

- [Microsoft Learn: SQL Server documentation](https://learn.microsoft.com/sql/sql-server/); [T-SQL reference](https://learn.microsoft.com/sql/t-sql/language-reference)
