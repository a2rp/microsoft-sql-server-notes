# Chapter 06: Expressions, Operators, and Built-in Functions

## Expressions and operators

An expression combines values, columns, and operators to produce a value. Arithmetic operators include +, -, *, /, and %. Use parentheses to make intended calculation order clear.

~~~sql
SELECT
    19 + 4 AS Addition,
    19 - 4 AS Subtraction,
    19 * 4 AS Multiplication,
    19 / 4 AS IntegerDivision,
    19 % 4 AS Remainder,
    19.0 / 4 AS DecimalDivision;
~~~

Integer divided by integer may produce an integer result. Use decimal inputs when fractional results are needed. Be deliberate about precision and scale when working with decimals.

Comparison operators and logical operators are used in WHERE. When combining AND and OR, use parentheses instead of relying on memory of precedence rules.

## NULL and conditional expressions

COALESCE returns the first non-NULL expression. ISNULL is SQL Server-specific and takes two arguments; its result type is based on the first argument.

~~~sql
SELECT
    COALESCE(Email, N'(not provided)') AS EmailDisplay,
    ISNULL(Email, N'(not provided)') AS IsNullDisplay
FROM dbo.Student;
~~~

CASE expresses conditional logic:

~~~sql
SELECT
    ProductName,
    UnitPrice,
    CASE
        WHEN UnitPrice >= 100 THEN N'Premium'
        WHEN UnitPrice >= 30 THEN N'Standard'
        ELSE N'Budget'
    END AS PriceBand
FROM inventory.Product;
~~~

Use CASE for result values. It does not replace row filtering; use WHERE when rows should be excluded.

## String functions

Useful string functions include CONCAT, LEN, UPPER, LOWER, LEFT, RIGHT, SUBSTRING, TRIM, and REPLACE. Some functions count trailing spaces differently; verify semantics for the data type and function you use.

~~~sql
SELECT
    ProductName,
    LEN(ProductName) AS CharacterCount,
    UPPER(ProductName) AS UpperName,
    LEFT(ProductName, 4) AS FirstFour,
    REPLACE(ProductName, N'pen', N'marker') AS ExampleReplacement
FROM inventory.Product;
~~~

TRIM can clean leading and trailing spaces. Cleaning incoming data may be useful, but applying a function to a search column can prevent an index seek. For frequent searches, consider cleaning values on write or using an appropriate persisted/computed design.

## Numeric functions

ROUND rounds a numeric value. CEILING rounds upward to an integer; FLOOR rounds downward. ABS returns magnitude.

~~~sql
SELECT
    UnitPrice,
    ROUND(UnitPrice * 1.08, 2) AS ExampleRoundedAmount,
    CEILING(UnitPrice) AS RoundedUp,
    FLOOR(UnitPrice) AS RoundedDown,
    ABS(UnitPrice - 50) AS DistanceFrom50
FROM inventory.Product;
~~~

Rounding policy for money is a business rule. Decide whether to round per item, line, or invoice and use exact decimal types.

## Date and time functions

GETDATE returns the current server date and time as datetime. SYSDATETIME returns higher fractional-second precision. GETUTCDATE and SYSUTCDATETIME return UTC values. Use UTC consistently in distributed systems when that matches the application design.

~~~sql
SELECT
    SYSDATETIME() AS ServerLocalNow,
    SYSUTCDATETIME() AS UtcNow,
    CAST(SYSDATETIME() AS date) AS TodayOnServer;
~~~

DATEADD adds an interval. DATEDIFF counts date-part boundaries crossed, which is not always the same as elapsed duration.

~~~sql
DECLARE @Today date = CAST(SYSDATETIME() AS date);

SELECT DATEADD(day, 7, @Today) AS OneWeekFromToday,
       DATEDIFF(day, @Today, DATEADD(day, 7, @Today)) AS DayBoundaries;
~~~

FORMAT is convenient for display but can be slower than simpler conversions. Prefer formatting in the application for large result sets.

## Conversion and validation

CAST and CONVERT change a value's type. TRY_CONVERT returns NULL when conversion fails instead of raising a conversion error.

~~~sql
SELECT
    TRY_CONVERT(decimal(10, 2), N'42.75') AS ValidAmount,
    TRY_CONVERT(decimal(10, 2), N'forty') AS InvalidAmount;
~~~

Use explicit conversions when precision or interpretation matters. Avoid relying on ambiguous date strings; ISO-style values such as YYYY-MM-DD are clearer for dates.

## Exercises

1. Return product name and a 5% example increase rounded to two decimals.
2. Label products as Low when under 25 and High otherwise.
3. Convert an input string to an integer safely.
4. Show today's date and a date 30 days later.
5. Explain the difference between COALESCE and testing for empty text.

### Answers

1.
~~~sql
SELECT ProductName, ROUND(UnitPrice * 1.05, 2) AS ExamplePrice
FROM inventory.Product;
~~~
2.
~~~sql
SELECT ProductName,
       CASE WHEN UnitPrice < 25 THEN N'Low' ELSE N'High' END AS PriceGroup
FROM inventory.Product;
~~~
3.
~~~sql
SELECT TRY_CONVERT(int, N'123') AS GoodValue,
       TRY_CONVERT(int, N'12x') AS BadValue;
~~~
4.
~~~sql
DECLARE @Today date = CAST(SYSDATETIME() AS date);
SELECT @Today AS Today, DATEADD(day, 30, @Today) AS Later;
~~~
5. COALESCE checks for NULL. An empty string is still a non-NULL value, so use NULLIF(value, N'') if an empty string should be treated as missing.

## Challenge: normalize display labels

Create a result with product name trimmed, SKU in uppercase, and a label that shows name plus price band. If the name is NULL, display Unknown; otherwise trim it. Do not modify stored values.

### Challenge solution

~~~sql
SELECT
    COALESCE(NULLIF(TRIM(ProductName), N''), N'Unknown') AS CleanName,
    UPPER(Sku) AS NormalizedSku,
    CONCAT(
        COALESCE(NULLIF(TRIM(ProductName), N''), N'Unknown'),
        N' - ',
        CASE WHEN UnitPrice >= 50 THEN N'High' ELSE N'Everyday' END
    ) AS ProductLabel
FROM inventory.Product;
~~~

## Further reading

- [String functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/string-functions-transact-sql)
- [Date and time functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/date-and-time-data-types-and-functions-transact-sql)
- [CAST and CONVERT](https://learn.microsoft.com/en-us/sql/t-sql/functions/cast-and-convert-transact-sql)
- [CASE expression](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/case-transact-sql)

