# Chapter 16: Error Handling and Dynamic SQL

## Errors and TRY/CATCH

T-SQL TRY/CATCH handles many run-time errors. The CATCH block can inspect ERROR_NUMBER, ERROR_MESSAGE, ERROR_LINE, and related functions.

~~~sql
BEGIN TRY
    SELECT CONVERT(int, N'not a number') AS Value;
END TRY
BEGIN CATCH
    SELECT
        ERROR_NUMBER() AS ErrorNumber,
        ERROR_MESSAGE() AS ErrorMessage,
        ERROR_LINE() AS ErrorLine;
END CATCH;
~~~

Not every error is catchable at the same execution scope. Compile errors and connection-ending errors may behave differently. Do not return sensitive internal error details directly to end users; log them appropriately and return a safe message.

## THROW and RAISERROR

THROW is the modern way to raise or rethrow an error. Use a custom error number 50000 or greater for a new error.

~~~sql
IF @Quantity <= 0
    THROW 50030, 'Quantity must be greater than zero.', 1;
~~~

Inside CATCH, a bare THROW rethrows the original error and preserves its details:

~~~sql
BEGIN TRY
    -- Work that may fail
    SELECT 1 / 0;
END TRY
BEGIN CATCH
    -- Log safe diagnostic context if appropriate
    THROW;
END CATCH;
~~~

## Dynamic SQL

Dynamic SQL builds a statement at runtime. It is useful for dynamic object names or optional query structure, but concatenating untrusted values creates SQL injection risk.

Do not do this:

~~~sql
-- Unsafe: user input is concatenated into executable SQL
DECLARE @Unsafe nvarchar(max) =
    N'SELECT * FROM dbo.Customer WHERE CustomerName = N''' +
    @UserInput + N'''';
~~~

Use sp_executesql with parameters for data values:

~~~sql
DECLARE @Sql nvarchar(max) =
    N'SELECT CustomerId, CustomerName
      FROM dbo.Customer
      WHERE CustomerName = @Name';

EXEC sys.sp_executesql
    @Sql,
    N'@Name nvarchar(120)',
    @Name = @UserInput;
~~~

Parameters cannot stand in for table or column names. If object identifiers must vary, validate them against an allowlist and quote them with QUOTENAME. Never assume QUOTENAME alone validates whether a requested object is allowed.

~~~sql
DECLARE @Schema sysname = N'dbo';
DECLARE @Table sysname = N'Customer';

IF NOT EXISTS
(
    SELECT 1
    FROM sys.tables AS t
    JOIN sys.schemas AS s ON s.schema_id = t.schema_id
    WHERE s.name = @Schema AND t.name = @Table
)
    THROW 50031, 'Requested table is not allowed.', 1;

DECLARE @SqlText nvarchar(max) =
    N'SELECT COUNT(*) AS RowCount FROM ' +
    QUOTENAME(@Schema) + N'.' + QUOTENAME(@Table);

EXEC sys.sp_executesql @SqlText;
~~~

Use dynamic SQL only when static SQL is insufficient. Review permissions and execution context because dynamic SQL can affect ownership chaining.

## Error handling with transactions

Use XACT_ABORT where appropriate and roll back when a transaction remains active:

~~~sql
SET XACT_ABORT ON;

BEGIN TRY
    BEGIN TRANSACTION;
    -- transactional statements here
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;
    THROW;
END CATCH;
~~~

## Exercises

1. Raise a custom error when a supplied quantity is zero or negative.
2. Explain why SQL parameters cannot usually represent a table name.
3. Rewrite a value-based dynamic query using sp_executesql.
4. What does a bare THROW inside CATCH do?
5. Name one safe practice for dynamic object names.

### Answers

1.
~~~sql
IF @Quantity <= 0
    THROW 50040, 'Quantity must be positive.', 1;
~~~
2. SQL parameters represent data values in an already-parsed statement. Identifiers are part of SQL syntax and must be validated and safely quoted if dynamic.
3. Declare a parameter marker in the SQL string and pass the value and its type separately through sp_executesql.
4. It rethrows the error currently being handled, preserving the original error information.
5. Validate against an allowlist or system catalog, then quote the identifier with QUOTENAME.

## Challenge: safe sort selection

Write a search query whose sort column is selected from a small allowlist. Use dynamic SQL only for the identifier and parameterize the search prefix.

### Challenge solution

~~~sql
DECLARE @SortChoice sysname = N'ProductName';
DECLARE @Prefix nvarchar(80) = N'P';

IF @SortChoice NOT IN (N'ProductName', N'Sku')
    THROW 50041, 'Unsupported sort choice.', 1;

DECLARE @Statement nvarchar(max) =
    N'SELECT ProductId, Sku, ProductName
      FROM inventory.Product
      WHERE ProductName LIKE @Prefix + N''%''
      ORDER BY ' + QUOTENAME(@SortChoice) + N', ProductId;';

EXEC sys.sp_executesql
    @Statement,
    N'@Prefix nvarchar(80)',
    @Prefix = @Prefix;
~~~

The allowlist prevents a caller from requesting arbitrary identifiers, while the prefix remains a data parameter.

## Further reading

- [TRY...CATCH](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql)
- [THROW](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/throw-transact-sql)
- [sp_executesql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql)
- [QUOTENAME](https://learn.microsoft.com/en-us/sql/t-sql/functions/quotename-transact-sql)
