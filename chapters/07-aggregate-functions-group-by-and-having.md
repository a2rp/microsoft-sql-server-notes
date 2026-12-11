# Chapter 07: Aggregate Functions, GROUP BY, and HAVING

## What aggregates do

Aggregate functions summarize multiple input rows into one value. Common examples are COUNT, SUM, AVG, MIN, and MAX.

~~~sql
SELECT
    COUNT(*) AS ProductRows,
    MIN(UnitPrice) AS LowestPrice,
    MAX(UnitPrice) AS HighestPrice,
    AVG(UnitPrice) AS AveragePrice,
    SUM(UnitPrice) AS SumOfPrices
FROM inventory.Product;
~~~

COUNT(*) counts rows. COUNT(column) counts non-NULL values in that column. COUNT(DISTINCT column) counts unique non-NULL values.

~~~sql
SELECT
    COUNT(*) AS AllProducts,
    COUNT(CategoryId) AS ProductsWithCategory,
    COUNT(DISTINCT CategoryId) AS DifferentCategories
FROM inventory.Product;
~~~

SUM and AVG ignore NULL inputs. If there are no non-NULL values, the result may be NULL. Do not silently replace NULL with zero unless that matches the business meaning.

## GROUP BY

GROUP BY creates one result group for each distinct combination of the listed grouping columns. Every selected expression must either be grouped or aggregated.

~~~sql
SELECT CategoryId, COUNT(*) AS ProductCount
FROM inventory.Product
GROUP BY CategoryId
ORDER BY CategoryId;
~~~

For multiple grouping columns:

~~~sql
SELECT IsActive, CategoryId, AVG(UnitPrice) AS AveragePrice
FROM inventory.Product
GROUP BY IsActive, CategoryId
ORDER BY IsActive, CategoryId;
~~~

To group NULL category values together, SQL Server treats them as one group.

## HAVING filters groups

WHERE filters source rows before grouping. HAVING filters aggregated groups after grouping.

~~~sql
SELECT CategoryId, COUNT(*) AS ProductCount
FROM inventory.Product
WHERE IsActive = 1
GROUP BY CategoryId
HAVING COUNT(*) >= 2
ORDER BY ProductCount DESC, CategoryId;
~~~

This first removes inactive products, then forms groups, then keeps groups with at least two rows. Prefer WHERE for row filters, because it can reduce the rows being aggregated.

## Conditional aggregation

CASE inside an aggregate can calculate several summaries in one pass:

~~~sql
SELECT
    COUNT(*) AS TotalProducts,
    SUM(CASE WHEN IsActive = 1 THEN 1 ELSE 0 END) AS ActiveProducts,
    SUM(CASE WHEN UnitPrice >= 50 THEN 1 ELSE 0 END) AS HigherPricedProducts
FROM inventory.Product;
~~~

For a condition-specific count, SQL Server also supports COUNT with CASE expressions. Return a deliberate 0 instead of NULL when that is the expected meaning.

## GROUPING SETS and rollups

For multiple levels of summary, GROUPING SETS can produce detail totals and a grand total:

~~~sql
SELECT CategoryId, IsActive, COUNT(*) AS ProductCount
FROM inventory.Product
GROUP BY GROUPING SETS
(
    (CategoryId, IsActive),
    (CategoryId),
    ()
);
~~~

A NULL in a grouping-set result can mean either source data was NULL or the column was omitted for a subtotal. GROUPING and GROUPING_ID help distinguish those cases. Learn these after ordinary GROUP BY is comfortable.

## Common mistakes

- Selecting an ungrouped column that is not aggregated.
- Using HAVING for a simple row condition that belongs in WHERE.
- Assuming COUNT(column) includes NULL values.
- Forgetting that grouping by a rounded or transformed expression may combine rows unexpectedly.
- Relying on implicit row order; add ORDER BY.

## Exercises

Use inventory.Product.

1. Count all products.
2. Count products with a non-NULL category.
3. Find the average price for each active flag.
4. Show categories having at least two products.
5. Return total products and active products in one row.
6. What is the difference between WHERE and HAVING?

### Answers

1.
~~~sql
SELECT COUNT(*) AS ProductCount FROM inventory.Product;
~~~
2.
~~~sql
SELECT COUNT(CategoryId) AS CategorizedProducts FROM inventory.Product;
~~~
3.
~~~sql
SELECT IsActive, AVG(UnitPrice) AS AveragePrice
FROM inventory.Product
GROUP BY IsActive;
~~~
4.
~~~sql
SELECT CategoryId, COUNT(*) AS ProductCount
FROM inventory.Product
GROUP BY CategoryId
HAVING COUNT(*) >= 2;
~~~
5.
~~~sql
SELECT COUNT(*) AS TotalProducts,
       SUM(CASE WHEN IsActive = 1 THEN 1 ELSE 0 END) AS ActiveProducts
FROM inventory.Product;
~~~
6. WHERE filters individual input rows before grouping. HAVING filters groups after aggregation.

## Challenge: category price report

Return one row per category with product count, active product count, and average price. Include only categories with at least one active product and order by active count descending.

### Challenge solution

~~~sql
SELECT
    CategoryId,
    COUNT(*) AS ProductCount,
    SUM(CASE WHEN IsActive = 1 THEN 1 ELSE 0 END) AS ActiveProductCount,
    AVG(UnitPrice) AS AveragePrice
FROM inventory.Product
GROUP BY CategoryId
HAVING SUM(CASE WHEN IsActive = 1 THEN 1 ELSE 0 END) > 0
ORDER BY ActiveProductCount DESC, CategoryId;
~~~

## Further reading

- [Aggregate functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/aggregate-functions-transact-sql)
- [GROUP BY](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql)
- [HAVING](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-having-transact-sql)
