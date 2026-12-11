# Chapter 17: Indexes and Data Access Paths

## What an index does

An index is a structure SQL Server can use to locate rows without scanning every row in a table. Indexes can improve reads, but they consume storage and add work to inserts, updates, and deletes. More indexes are not automatically better.

A heap is a table without a clustered index. A clustered index stores table rows in the order of its key structure. A table can have only one clustered index. A nonclustered index is a separate structure that points to rows.

## Create a nonclustered index

~~~sql
CREATE INDEX IX_Product_CategoryId
ON inventory.Product (CategoryId);
~~~

The index key order matters. An index on (CategoryId, ProductName) can help searches starting with CategoryId, but may not help a search only on ProductName.

~~~sql
CREATE INDEX IX_Product_Category_Name
ON inventory.Product (CategoryId, ProductName)
INCLUDE (UnitPrice, IsActive);
~~~

INCLUDE columns are stored at the leaf level to cover output needs without making those columns part of the key ordering. Keep indexes focused; wide indexes use more storage and increase write cost.

## Clustered key choice

A good clustered key is commonly narrow, stable, and unique. Primary keys are often clustered by default, but a primary key does not have to be clustered. If a nonunique clustered key is chosen, SQL Server adds an internal uniquifier for duplicate key values.

Changing clustering strategy affects the storage and access paths of the table. Choose it deliberately and test workload impact.

## Covering and key lookups

An index covers a query when it contains all columns needed by the query. Without coverage, SQL Server may seek an index and then look up additional columns from the base table. A key lookup can be efficient for a small number of rows but costly when repeated many times.

~~~sql
CREATE INDEX IX_Product_ActivePrice
ON inventory.Product (IsActive, UnitPrice)
INCLUDE (ProductName, Sku);
~~~

Do not add every selected column to every index. Confirm a meaningful benefit using actual plans and workload measurements.

## Filtered indexes

A filtered index includes only rows meeting a predicate. It can reduce size when the predicate selects a relatively small stable subset.

~~~sql
CREATE INDEX IX_Product_ActiveSku
ON inventory.Product (Sku)
INCLUDE (ProductName, UnitPrice)
WHERE IsActive = 1;
~~~

The query predicate should be compatible with the filter for SQL Server to use the index. Verify behavior with actual plans.

## SARGable predicates

A SARGable predicate can use an index search efficiently. Applying a function or conversion to the indexed column can prevent a seek.

~~~sql
-- Often less index-friendly
SELECT ProductId FROM inventory.Product
WHERE YEAR(CreatedAt) = 2026;

-- Range form can use an index on CreatedAt
SELECT ProductId FROM inventory.Product
WHERE CreatedAt >= '2026-01-01'
  AND CreatedAt <  '2027-01-01';
~~~

Implicit conversions can also harm access. Match parameter types to column types.

## Index maintenance and statistics

SQL Server statistics describe data distribution and help the optimizer estimate row counts. Index creation and data changes affect statistics. Maintenance should be based on evidence, not copied blanket scripts. Fragmentation is only one factor and is not automatically a reason to rebuild every index.

## Exercises

1. Create an index on Product CategoryId.
2. Add included columns for a query that filters by CategoryId and returns ProductName and UnitPrice.
3. Explain one tradeoff of adding an index.
4. Rewrite a YEAR(CreatedAt) filter as a date range.
5. What does it mean for an index to cover a query?

### Answers

1.
~~~sql
CREATE INDEX IX_Product_CategoryId
ON inventory.Product(CategoryId);
~~~
2.
~~~sql
CREATE INDEX IX_Product_Category_Cover
ON inventory.Product(CategoryId)
INCLUDE (ProductName, UnitPrice);
~~~
3. It can speed reads but takes storage and adds maintenance to writes.
4.
~~~sql
WHERE CreatedAt >= '2026-01-01'
  AND CreatedAt < '2027-01-01'
~~~
5. The index contains all columns needed to satisfy the query, so the engine may not need an additional base-table lookup.

## Challenge: support a catalog query

A frequent query returns active products for one category, ordered by price, and displays name and SKU. Propose an index and explain what you would check before keeping it.

### Challenge solution

~~~sql
CREATE INDEX IX_Product_Category_Active_Price
ON inventory.Product (CategoryId, UnitPrice, ProductId)
INCLUDE (ProductName, Sku)
WHERE IsActive = 1;
~~~

Check that the real query predicate matches the filter, compare actual execution plans and logical reads before and after, confirm write overhead and index size, and test with representative data. A design that helps one query may harm another workload.

## Further reading

- [SQL Server index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
- [CREATE INDEX](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql)
- [Statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics)
