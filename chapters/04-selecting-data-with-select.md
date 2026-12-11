# Chapter 04: Selecting Data with SELECT

## The basic query

SELECT reads data and returns a result set. A simple query names the columns and table:

~~~sql
SELECT ProductId, ProductName, UnitPrice
FROM inventory.Product;
~~~

The result contains only the requested columns. SQL Server does not promise a particular row order unless you use ORDER BY.

Use a table alias to make longer queries easier to read:

~~~sql
SELECT p.ProductName, p.UnitPrice
FROM inventory.Product AS p;
~~~

## Select expressions and aliases

A SELECT list can contain columns, calculations, and constants. An alias names a result column:

~~~sql
SELECT
    ProductName AS Name,
    UnitPrice AS Price,
    UnitPrice * 1.10 AS PriceWithTaxEstimate,
    N'Catalog' AS Source
FROM inventory.Product;
~~~

The tax calculation is illustrative only; real tax rules depend on jurisdiction and product. Computed columns in a query do not change stored data.

## Avoid SELECT * in lasting code

SELECT * returns all columns. It can be convenient when exploring a small table, but explicit columns are safer in applications and reports. Explicit lists document what the consumer needs and avoid unexpected changes when a table gains a column.

~~~sql
-- Useful while exploring
SELECT * FROM inventory.Product;

-- Prefer for stable scripts
SELECT ProductId, Sku, ProductName
FROM inventory.Product;
~~~

## DISTINCT and expressions

DISTINCT removes duplicate result rows. It applies to the complete selected row, not just one chosen column.

~~~sql
SELECT DISTINCT IsActive
FROM inventory.Product;
~~~

String concatenation with + can produce NULL if an input is NULL. CONCAT treats NULL as an empty string:

~~~sql
SELECT CONCAT(ProductName, N' (', Sku, N')') AS Label
FROM inventory.Product;
~~~

## TOP and ordering

TOP limits the number of returned rows. Without ORDER BY, which rows appear is not deterministic. Use ORDER BY to define the selection:

~~~sql
SELECT TOP (3) ProductName, UnitPrice
FROM inventory.Product
ORDER BY UnitPrice DESC, ProductId;
~~~

For a percentage, TOP (10) PERCENT returns an approximate portion of qualifying rows. Use this only when that behavior is intended.

## INTO creates a new table

SELECT INTO creates a table from query results. It copies selected columns and values, but does not automatically recreate all constraints, indexes, triggers, or permissions from the source.

~~~sql
SELECT ProductId, ProductName, UnitPrice
INTO #ProductSnapshot
FROM inventory.Product;

SELECT ProductId, ProductName, UnitPrice
FROM #ProductSnapshot;
~~~

The example uses a temporary table so it is removed when the session ends. Do not use SELECT INTO to overwrite an existing table.

## Logical processing order

Although SELECT appears first in the statement, SQL logically processes FROM, then WHERE, GROUP BY, HAVING, SELECT, and ORDER BY (with additional rules for TOP and other clauses). This explains why a SELECT alias is generally unavailable in WHERE: WHERE is logically evaluated before the SELECT list.

~~~sql
-- Use the source column in WHERE
SELECT UnitPrice * 1.10 AS PriceWithEstimate
FROM inventory.Product
WHERE UnitPrice > 50;
~~~

## Exercises

Assume inventory.Product from Chapter 03 exists.

1. Return product name and SKU.
2. Return price and a result column showing price multiplied by 1.08.
3. Return the three lowest-priced products, with stable ordering.
4. List unique active flag values.
5. Explain why SELECT * is usually avoided in a report that other systems depend on.

### Answers

1.
~~~sql
SELECT ProductName, Sku
FROM inventory.Product;
~~~
2.
~~~sql
SELECT ProductName, UnitPrice, UnitPrice * 1.08 AS ExampleAdjustedPrice
FROM inventory.Product;
~~~
3.
~~~sql
SELECT TOP (3) ProductId, ProductName, UnitPrice
FROM inventory.Product
ORDER BY UnitPrice, ProductId;
~~~
4.
~~~sql
SELECT DISTINCT IsActive
FROM inventory.Product;
~~~
5. Adding a column to the table can silently change the result shape, return unnecessary data, and break consumers that expect a stable set of columns. Explicit columns make the contract clear.

## Challenge: a compact catalog card

Return the first five active products in alphabetical order. Include SKU, name, price, and a formatted display label such as SKU - ProductName. Use a table alias and stable tie-breaking.

### Challenge solution

~~~sql
SELECT TOP (5)
    p.Sku,
    p.ProductName,
    p.UnitPrice,
    CONCAT(p.Sku, N' - ', p.ProductName) AS DisplayLabel
FROM inventory.Product AS p
WHERE p.IsActive = 1
ORDER BY p.ProductName, p.ProductId;
~~~

## Chapter checklist

You should be able to select columns, calculate output values, use aliases and DISTINCT, and explain why ORDER BY is needed for predictable ordering.

## Further reading

- [SELECT (Transact-SQL)](https://learn.microsoft.com/sql/t-sql/queries/select-transact-sql/)
