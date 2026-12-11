# Chapter 13: Stored Procedures and Parameters

## What is a stored procedure?

A stored procedure is a named collection of T-SQL statements stored in the database. Applications can call it with parameters. Procedures can centralize data operations, provide a permission boundary, and keep frequently used SQL in one place.

~~~sql
CREATE OR ALTER PROCEDURE reporting.GetProductsByMinimumPrice
    @MinimumPrice decimal(10, 2)
AS
BEGIN
    SET NOCOUNT ON;

    SELECT ProductId, Sku, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1
      AND UnitPrice >= @MinimumPrice
    ORDER BY ProductName, ProductId;
END;
GO

EXEC reporting.GetProductsByMinimumPrice @MinimumPrice = 25.00;
~~~

SET NOCOUNT ON suppresses row-count messages for each statement, which is often convenient for clients.

## Input and output parameters

Input parameters pass values into a procedure. Output parameters return a value in addition to result sets.

~~~sql
CREATE OR ALTER PROCEDURE sales.GetOrderCount
    @CustomerId int,
    @OrderCount int OUTPUT
AS
BEGIN
    SET NOCOUNT ON;

    SELECT @OrderCount = COUNT(*)
    FROM sales.OrderHeader
    WHERE CustomerId = @CustomerId;
END;
GO

DECLARE @Count int;
EXEC sales.GetOrderCount @CustomerId = 7, @OrderCount = @Count OUTPUT;
SELECT @Count AS OrderCount;
~~~

Use named arguments in EXEC examples to make calls easier to review. A procedure can return an integer status code with RETURN, but use result sets or output parameters for data.

## Defaults and validation

A parameter can have a default value. Validate input at the boundary and report invalid requests clearly.

~~~sql
CREATE OR ALTER PROCEDURE reporting.SearchProducts
    @Prefix nvarchar(80) = NULL,
    @Take int = 20
AS
BEGIN
    SET NOCOUNT ON;

    IF @Take < 1 OR @Take > 100
        THROW 50001, 'Take must be between 1 and 100.', 1;

    SELECT TOP (@Take) ProductId, ProductName, Sku
    FROM inventory.Product
    WHERE IsActive = 1
      AND (@Prefix IS NULL OR ProductName LIKE @Prefix + N'%')
    ORDER BY ProductName, ProductId;
END;
GO
~~~

The prefix is a data parameter, not executable SQL text. If dynamic SQL is needed, use parameterized sp_executesql rather than concatenating untrusted input.

## Error handling and transactions

Procedures may use TRY/CATCH and transactions for a multi-step operation. Transaction design is covered later. Keep transactions short and handle rollback on error.

~~~sql
CREATE OR ALTER PROCEDURE sales.SetProductPrice
    @ProductId int,
    @NewPrice decimal(10, 2)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    IF @NewPrice < 0
        THROW 50002, 'Price cannot be negative.', 1;

    UPDATE inventory.Product
    SET UnitPrice = @NewPrice
    WHERE ProductId = @ProductId;

    IF @@ROWCOUNT = 0
        THROW 50003, 'Product was not found.', 1;
END;
GO
~~~

This simple update is one statement. More complex multi-statement changes should define atomicity and error behavior explicitly.

## Permissions and deployment

Applications can be granted EXECUTE on a procedure while table permissions remain restricted, if the ownership and security design supports it. Review execution context and ownership chaining carefully. Do not grant broad privileges just to make a procedure work.

Store procedure definitions in version control and deploy changes through a repeatable migration process.

## Exercises

1. Create a procedure that returns active products.
2. Add a minimum-price input parameter.
3. Add a maximum row-count parameter with validation.
4. Explain why an input parameter is safer than concatenating user text into SQL.
5. Name one output parameter use case.

### Answers

1.
~~~sql
CREATE OR ALTER PROCEDURE reporting.ListActiveProducts
AS
BEGIN
    SET NOCOUNT ON;
    SELECT ProductId, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1;
END;
GO
~~~
2.
~~~sql
CREATE OR ALTER PROCEDURE reporting.ListActiveProducts
    @MinimumPrice decimal(10, 2)
AS
BEGIN
    SET NOCOUNT ON;
    SELECT ProductId, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1 AND UnitPrice >= @MinimumPrice;
END;
GO
~~~
3. Check that @Take falls within a documented range and THROW an error outside it, as shown in SearchProducts.
4. Parameters keep values as data rather than allowing them to alter SQL syntax, reducing injection risk and improving clarity.
5. Returning a count, generated key, or status value alongside a result set.

## Challenge: safe product search procedure

Create a procedure that searches active products by optional name prefix and minimum price, limits output to at most 50 rows, and orders deterministically.

### Challenge solution

~~~sql
CREATE OR ALTER PROCEDURE reporting.FindProducts
    @NamePrefix nvarchar(80) = NULL,
    @MinimumPrice decimal(10, 2) = 0,
    @Take int = 20
AS
BEGIN
    SET NOCOUNT ON;

    IF @Take < 1 OR @Take > 50
        THROW 50010, 'Take must be between 1 and 50.', 1;

    SELECT TOP (@Take) ProductId, Sku, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1
      AND UnitPrice >= @MinimumPrice
      AND (@NamePrefix IS NULL OR ProductName LIKE @NamePrefix + N'%')
    ORDER BY ProductName, ProductId;
END;
GO

EXEC reporting.FindProducts
    @NamePrefix = N'P',
    @MinimumPrice = 10,
    @Take = 10;
~~~

## Further reading

- [CREATE PROCEDURE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql)
- [Execute a stored procedure](https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/execute-a-stored-procedure)
- [THROW](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/throw-transact-sql)
