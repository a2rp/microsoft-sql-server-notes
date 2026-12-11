# Chapter 14: User-Defined Functions

## What is a user-defined function?

A user-defined function (UDF) accepts inputs and returns a value or table. It can package reusable calculations, but it is not a general replacement for stored procedures. Functions have restrictions: they cannot perform arbitrary side effects such as changing database state with ordinary DML.

## Scalar functions

A scalar function returns one value.

~~~sql
CREATE OR ALTER FUNCTION dbo.AddTaxEstimate
(
    @Amount decimal(10, 2),
    @Rate decimal(5, 4)
)
RETURNS decimal(12, 2)
AS
BEGIN
    RETURN ROUND(@Amount * (1 + @Rate), 2);
END;
GO

SELECT dbo.AddTaxEstimate(100.00, 0.0800) AS ExampleTotal;
~~~

Keep scalar functions simple. Depending on SQL Server version and function shape, scalar UDF inlining may improve execution, but do not assume it always happens. Inspect plans and measure.

## Inline table-valued functions

An inline table-valued function returns the result of one SELECT expression. It can accept parameters and be queried like a table source.

~~~sql
CREATE OR ALTER FUNCTION reporting.ProductsAtLeast
(
    @MinimumPrice decimal(10, 2)
)
RETURNS TABLE
AS
RETURN
(
    SELECT ProductId, Sku, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1
      AND UnitPrice >= @MinimumPrice
);
GO

SELECT ProductName, UnitPrice
FROM reporting.ProductsAtLeast(25.00)
ORDER BY UnitPrice DESC, ProductId;
~~~

Inline TVFs are often composable and allow the optimizer to reason about the underlying query.

## Multi-statement table-valued functions

A multi-statement TVF declares a return table and fills it through statements. This can be useful for procedural logic but may provide weaker cardinality estimates or performance than an inline TVF. Prefer a simpler inline form when possible and test using representative data.

~~~sql
CREATE OR ALTER FUNCTION reporting.ExpensiveProducts
(
    @MinimumPrice decimal(10, 2)
)
RETURNS @Result TABLE
(
    ProductId int NOT NULL,
    ProductName nvarchar(120) NOT NULL
)
AS
BEGIN
    INSERT INTO @Result (ProductId, ProductName)
    SELECT ProductId, ProductName
    FROM inventory.Product
    WHERE UnitPrice >= @MinimumPrice;

    RETURN;
END;
GO
~~~

## Function versus procedure

Choose a function when a reusable value or table expression needs to participate in a query. Choose a stored procedure when you need a command or workflow, output parameters, transaction control, or data changes.

A function should not be assumed faster because it is reusable. Functions can hide work and be called many times. Review execution plans and test performance.

## Exercises

1. Create a scalar function that converts a decimal amount to a 10% example increase rounded to two places.
2. Create an inline TVF returning active products at or above a price.
3. Explain one difference between a function and a stored procedure.
4. Why should you measure a scalar function used for many rows?

### Answers

1.
~~~sql
CREATE OR ALTER FUNCTION dbo.AddTenPercent
(
    @Amount decimal(10, 2)
)
RETURNS decimal(12, 2)
AS
BEGIN
    RETURN ROUND(@Amount * 1.10, 2);
END;
GO
~~~
2.
~~~sql
CREATE OR ALTER FUNCTION reporting.ActiveProductsFrom
(
    @MinimumPrice decimal(10, 2)
)
RETURNS TABLE
AS
RETURN
(
    SELECT ProductId, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1 AND UnitPrice >= @MinimumPrice
);
GO
~~~
3. A function returns a value/table usable in a query and has restrictions on side effects. A procedure is invoked as a command and can implement workflows and data changes.
4. A function may be invoked for many rows; depending on its form and optimizer behavior, it may add substantial work or inhibit a good plan.

## Challenge: category-specific price filter

Create an inline table-valued function that accepts a category ID and minimum price and returns matching products. Query it for one category.

### Challenge solution

~~~sql
CREATE OR ALTER FUNCTION reporting.ProductsInCategoryFrom
(
    @CategoryId int,
    @MinimumPrice decimal(10, 2)
)
RETURNS TABLE
AS
RETURN
(
    SELECT ProductId, Sku, ProductName, UnitPrice
    FROM inventory.Product
    WHERE CategoryId = @CategoryId
      AND UnitPrice >= @MinimumPrice
      AND IsActive = 1
);
GO

SELECT ProductName, UnitPrice
FROM reporting.ProductsInCategoryFrom(1, 10.00)
ORDER BY ProductName, ProductId;
~~~

## Further reading

- [CREATE FUNCTION](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql)
- [Scalar UDF inlining](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/scalar-udf-inlining)
