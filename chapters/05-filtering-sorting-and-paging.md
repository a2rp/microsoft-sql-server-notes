# Chapter 05: Filtering, Sorting, and Paging

## WHERE keeps matching rows

WHERE filters rows before they are returned. Comparison operators include =, <>, <, <=, >, and >=.

~~~sql
SELECT ProductName, UnitPrice
FROM inventory.Product
WHERE UnitPrice >= 50;
~~~

Combine conditions with AND and OR. Parentheses make logic clear:

~~~sql
SELECT ProductName, UnitPrice, IsActive
FROM inventory.Product
WHERE IsActive = 1
  AND (UnitPrice < 20 OR UnitPrice >= 70);
~~~

## Text, ranges, and lists

LIKE supports patterns: percent matches any sequence of characters; underscore matches one character. Case sensitivity depends on collation.

~~~sql
SELECT ProductName
FROM inventory.Product
WHERE ProductName LIKE N'%pen%';
~~~

BETWEEN includes both endpoints:

~~~sql
SELECT ProductName, UnitPrice
FROM inventory.Product
WHERE UnitPrice BETWEEN 10 AND 50;
~~~

IN checks whether a value matches any listed value:

~~~sql
SELECT ProductName
FROM inventory.Product
WHERE ProductId IN (1, 3, 5);
~~~

Use caution with NOT IN when the list or subquery might contain NULL. The result can be unknown; NOT EXISTS is often a safer anti-match pattern.

## Filtering NULL and dates

NULL means missing or unknown. Use IS NULL or IS NOT NULL, not = NULL.

~~~sql
SELECT ProductName
FROM inventory.Product
WHERE CategoryId IS NULL;
~~~

For a date/time column, a half-open range includes the entire calendar day:

~~~sql
DECLARE @StartDate date = '2026-01-01';
DECLARE @NextDate date = DATEADD(day, 1, @StartDate);

SELECT OrderId, CreatedAt
FROM sales.[Order]
WHERE CreatedAt >= @StartDate
  AND CreatedAt < @NextDate;
~~~

This also avoids applying a conversion function to each stored value.

## ORDER BY and stable results

ORDER BY defines result order. Add a unique tie-breaker to make the ordering deterministic:

~~~sql
SELECT ProductId, ProductName, UnitPrice
FROM inventory.Product
ORDER BY UnitPrice DESC, ProductId ASC;
~~~

SQL Server places NULL before non-NULL values for ascending order. Use CASE when you need another order:

~~~sql
SELECT ProductName, CategoryId
FROM inventory.Product
ORDER BY CASE WHEN CategoryId IS NULL THEN 1 ELSE 0 END,
         CategoryId, ProductName;
~~~

## Paging

OFFSET/FETCH returns a slice of an ordered result:

~~~sql
DECLARE @PageSize int = 10;
DECLARE @PageNumber int = 2;

SELECT ProductId, ProductName, UnitPrice
FROM inventory.Product
ORDER BY ProductName, ProductId
OFFSET (@PageNumber - 1) * @PageSize ROWS
FETCH NEXT @PageSize ROWS ONLY;
~~~

Validate page size and page number in an application. Large offsets can be expensive. Keyset pagination can be better for deep pages or frequently changing data:

~~~sql
DECLARE @LastProductId int = 100;
DECLARE @Take int = 20;

SELECT TOP (@Take) ProductId, ProductName
FROM inventory.Product
WHERE ProductId > @LastProductId
ORDER BY ProductId;
~~~

Keyset pagination needs a stable unique ordering key. If ordering by a nonunique value, include a unique key in the ordering and continuation condition.

## Parameterized filters

Applications should pass values through a database driver's parameter API instead of concatenating user text into SQL. Parameters keep values separate from query syntax.

~~~sql
DECLARE @MinimumPrice decimal(10, 2) = 25.00;

SELECT ProductName, UnitPrice
FROM inventory.Product
WHERE UnitPrice >= @MinimumPrice;
~~~

## Exercises

1. Find active products priced at least 20.
2. Find product names containing pad.
3. Find products priced from 10 through 60, inclusive.
4. Sort by price descending and product name ascending.
5. Return page 2 with a page size of 5 using stable ordering.
6. Why may comparing a datetime column to the date literal 2026-01-01 fail to find all rows from that day?

### Answers

1.
~~~sql
SELECT ProductName, UnitPrice FROM inventory.Product
WHERE IsActive = 1 AND UnitPrice >= 20;
~~~
2.
~~~sql
SELECT ProductName FROM inventory.Product
WHERE ProductName LIKE N'%pad%';
~~~
3.
~~~sql
SELECT ProductName, UnitPrice FROM inventory.Product
WHERE UnitPrice BETWEEN 10 AND 60;
~~~
4.
~~~sql
SELECT ProductName, UnitPrice FROM inventory.Product
ORDER BY UnitPrice DESC, ProductName ASC, ProductId;
~~~
5.
~~~sql
SELECT ProductId, ProductName FROM inventory.Product
ORDER BY ProductName, ProductId
OFFSET 5 ROWS FETCH NEXT 5 ROWS ONLY;
~~~
6. The converted date is at midnight; values later in the day have a different time. Use a half-open range from the day start to the next day start.

## Challenge: searchable inventory page

Use variables for a minimum price, optional name prefix, page size, and page number. Return active products matching the prefix, ordered by name and ID. A NULL prefix means no name filter.

### Challenge solution

~~~sql
DECLARE @MinimumPrice decimal(10, 2) = 0;
DECLARE @NamePrefix nvarchar(50) = NULL;
DECLARE @PageSize int = 10;
DECLARE @PageNumber int = 1;

SELECT ProductId, Sku, ProductName, UnitPrice
FROM inventory.Product
WHERE IsActive = 1
  AND UnitPrice >= @MinimumPrice
  AND (@NamePrefix IS NULL OR ProductName LIKE @NamePrefix + N'%')
ORDER BY ProductName, ProductId
OFFSET (@PageNumber - 1) * @PageSize ROWS
FETCH NEXT @PageSize ROWS ONLY;
~~~

The optional-filter OR pattern is convenient but may not suit every workload. Test with realistic data and query plans.

## Chapter checklist

You should be able to filter with comparisons, LIKE, IN, ranges, handle NULL, specify deterministic ordering, and page through results.

## Further reading

- [WHERE clause](https://learn.microsoft.com/en-us/sql/t-sql/queries/where-transact-sql)
- [ORDER BY, OFFSET, and FETCH](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql)
