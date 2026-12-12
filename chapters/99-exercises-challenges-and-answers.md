# Exercises, Challenges, and Answers

Use SqlLearning and the practice tables from the chapters. If you do not have them, use the schemas in the corresponding chapters. Keep all changes in a disposable database. Read each problem first, try it without the answer, then compare and explain the result.

## Exercises: Set A — SELECT and filtering

1. Return product names and prices for active products.
2. Find products priced between 20 and 100 inclusive.
3. Find products whose SKU begins with PEN.
4. Return the five most expensive products with deterministic tie-breaking.
5. Find products with no category.

### Answers A

~~~sql
SELECT ProductName, UnitPrice
FROM inventory.Product
WHERE IsActive = 1;

SELECT ProductName, UnitPrice
FROM inventory.Product
WHERE UnitPrice BETWEEN 20 AND 100;

SELECT Sku, ProductName
FROM inventory.Product
WHERE Sku LIKE 'PEN%';

SELECT TOP (5) ProductId, ProductName, UnitPrice
FROM inventory.Product
ORDER BY UnitPrice DESC, ProductId;

SELECT ProductId, ProductName
FROM inventory.Product
WHERE CategoryId IS NULL;
~~~

## Set B: joins and aggregation

6. List each student and the courses they take.
7. Return every course and its enrollment count, including courses with no students.
8. Find customers with no orders.
9. Return average product price per category.
10. Return categories whose average price is above 50.

### Answers B

~~~sql
SELECT s.StudentName, c.CourseName
FROM dbo.Enrollment AS e
JOIN dbo.Student AS s ON s.StudentId = e.StudentId
JOIN dbo.Course AS c ON c.CourseId = e.CourseId
ORDER BY s.StudentName, c.CourseName;

SELECT c.CourseId, c.CourseName, COUNT(e.StudentId) AS EnrollmentCount
FROM dbo.Course AS c
LEFT JOIN dbo.Enrollment AS e ON e.CourseId = c.CourseId
GROUP BY c.CourseId, c.CourseName
ORDER BY c.CourseName;

SELECT c.CustomerId, c.CustomerName
FROM sales.Customer AS c
WHERE NOT EXISTS
(
    SELECT 1 FROM sales.OrderHeader AS o
    WHERE o.CustomerId = c.CustomerId
);

SELECT CategoryId, AVG(UnitPrice) AS AveragePrice
FROM inventory.Product
GROUP BY CategoryId;

SELECT CategoryId, AVG(UnitPrice) AS AveragePrice
FROM inventory.Product
GROUP BY CategoryId
HAVING AVG(UnitPrice) > 50;
~~~

## Set C: data changes and safety

11. Insert one product with a unique SKU.
12. Update one product price after previewing the target.
13. Delete a practice row only when its key matches a known test value.
14. Explain how to test a multirow change without keeping it.

### Answers C

~~~sql
INSERT INTO inventory.Product (CategoryId, Sku, ProductName, UnitPrice)
VALUES (1, 'PRACTICE-001', N'Practice item', 12.00);

SELECT ProductId, UnitPrice
FROM inventory.Product
WHERE Sku = 'PRACTICE-001';

UPDATE inventory.Product
SET UnitPrice = 13.00
WHERE Sku = 'PRACTICE-001';

DELETE FROM inventory.Product
WHERE Sku = 'PRACTICE-001';
~~~

For a multirow test in a disposable database, begin a transaction, perform the change, inspect affected rows and values, then ROLLBACK. Do not leave a transaction open.

## Set D: data design

15. Design a table that stores one product's current stock at one warehouse.
16. Add a constraint that prevents negative stock.
17. Explain why an order line stores a snapshot unit price.

### Answers D

~~~sql
CREATE TABLE inventory.WarehouseStock
(
    WarehouseId int NOT NULL,
    ProductId int NOT NULL,
    QuantityOnHand int NOT NULL
        CONSTRAINT CK_WarehouseStock_Quantity CHECK (QuantityOnHand >= 0),
    CONSTRAINT PK_WarehouseStock PRIMARY KEY (WarehouseId, ProductId),
    CONSTRAINT FK_WarehouseStock_Product FOREIGN KEY (ProductId)
        REFERENCES inventory.Product(ProductId)
);
~~~

A complete design also creates Warehouse and a foreign key from WarehouseStock.WarehouseId. The snapshot price preserves what the customer agreed to even if the product's current catalog price changes.

## Set E: transactions and security

18. What ACID property means a transaction happens completely or not at all?
19. Why should application code use parameters?
20. Why is a production app identity usually not granted sysadmin?

### Answers E

18. Atomicity.
19. Parameters keep user values separate from SQL syntax, reducing injection risk and improving correctness.
20. Least privilege limits damage if the application is compromised or contains a bug.

## Capstone challenge: simple order summary

For each customer, return the number of orders and total sales amount. Include customers with no orders. Assume order lines store Quantity and UnitPriceAtSale.

### Solution

~~~sql
SELECT
    c.CustomerId,
    c.CustomerName,
    COUNT(DISTINCT o.OrderId) AS OrderCount,
    COALESCE(SUM(ol.Quantity * ol.UnitPriceAtSale), 0) AS SalesAmount
FROM sales.Customer AS c
LEFT JOIN sales.OrderHeader AS o ON o.CustomerId = c.CustomerId
LEFT JOIN sales.OrderLine AS ol ON ol.OrderId = o.OrderId
GROUP BY c.CustomerId, c.CustomerName
ORDER BY c.CustomerName, c.CustomerId;
~~~

COUNT(DISTINCT o.OrderId) avoids counting an order once per line. If an order has no lines, the SUM is NULL and COALESCE returns zero for display. Confirm that zero is the desired business meaning.

## Capstone challenge: top product per category

Return one highest-priced active product per category. Use a stable tie-breaker.

### Solution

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
WHERE RowNumber = 1
ORDER BY CategoryId;
~~~

## Review checklist

You have practiced selecting, filtering, sorting, grouping, joining, constraints, safe changes, transactions, application parameters, and basic design. For further practice, add your own test rows, write a query first, predict its output, execute it, and compare. Keep the answer key as a way to check reasoning, not as a substitute for experimentation.


## References

- [Microsoft Learn: SQL Server documentation](https://learn.microsoft.com/sql/sql-server/); [SQL Server sample databases](https://learn.microsoft.com/sql/samples/)
