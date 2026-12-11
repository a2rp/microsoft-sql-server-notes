# Chapter 12: Views and Indexed Views

## What is a view?

A view is a saved query exposed as a database object. It can simplify common joins, provide a stable column interface, or expose only selected columns to a user.

~~~sql
CREATE OR ALTER VIEW reporting.ActiveProduct
AS
    SELECT ProductId, Sku, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1;
GO

SELECT ProductName, UnitPrice
FROM reporting.ActiveProduct
ORDER BY ProductName;
~~~

A regular view stores the definition, not a separate copy of its result. SQL Server normally expands the view definition into the calling query and optimizes the combined statement.

Use schema-qualified names, explicit columns, and clear names. Avoid SELECT * in a view because adding columns to the underlying table does not automatically update a previously created view's metadata as many learners expect. Refresh metadata when appropriate and prefer explicit definitions.

## Views and security

A view can expose fewer columns than the base table. Permissions can be granted on the view rather than on the underlying table in supported ownership scenarios.

~~~sql
GRANT SELECT ON OBJECT::reporting.ActiveProduct TO ReportingReader;
~~~

Security design depends on ownership chaining, schemas, and database principals. Test permissions using a least-privileged account; a view is not automatically a complete security boundary in every design.

## Updating through a view

Some views can be updated when each output row maps unambiguously to one base-table row. Views with grouping, aggregates, DISTINCT, or complex joins may not support direct updates. An INSTEAD OF trigger can define custom behavior, but adds complexity.

Prefer modifying the base table through a controlled stored procedure or application command when the update semantics need to be explicit.

## Indexed views

An indexed view stores and maintains a result physically after meeting SQL Server requirements. The first index on a view must be a unique clustered index. Indexed views have restrictions on their definitions, required SET options, schema binding, and query expressions. They add work to writes and should be used only after measuring a demonstrated benefit.

~~~sql
CREATE VIEW reporting.ProductPriceSummary
WITH SCHEMABINDING
AS
    SELECT
        CategoryId,
        COUNT_BIG(*) AS ProductCount,
        SUM(UnitPrice) AS TotalPrice
    FROM inventory.Product
    GROUP BY CategoryId;
GO
~~~

This example is illustrative; creating an indexed view requires all referenced objects to meet the documented rules, including two-part names and required session options. Do not assume every normal view can be indexed.

## Inspecting and changing a view

Use ALTER VIEW or CREATE OR ALTER VIEW to update a definition where supported by the SQL Server version.

~~~sql
EXEC sys.sp_helptext N'reporting.ActiveProduct';
~~~

For scripts and source control, keep the view definition in a migration file. Do not depend only on a GUI-generated script.

## Exercises

1. Create a view that lists active products with their SKU and price.
2. Query the view sorted by price.
3. Explain whether a regular view stores a copy of the rows.
4. Name one reason to grant permission on a view.
5. Why can an indexed view slow down writes?

### Answers

1.
~~~sql
CREATE OR ALTER VIEW reporting.ActiveProduct
AS
    SELECT ProductId, Sku, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1;
~~~
2.
~~~sql
SELECT Sku, ProductName, UnitPrice
FROM reporting.ActiveProduct
ORDER BY UnitPrice, ProductName;
~~~
3. A regular view stores its query definition. SQL Server usually computes results from the underlying objects when the view is queried.
4. It can expose only approved columns or rows through a carefully configured permissions design.
5. The stored view result must be maintained as base-table data changes, which adds work to insert, update, or delete operations.

## Challenge: a public catalog view

Create a view that exposes only active products and columns appropriate for a public catalog. Do not expose internal notes or cost fields. Query the view.

### Challenge solution

~~~sql
CREATE OR ALTER VIEW reporting.PublicCatalog
AS
    SELECT Sku, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1;
GO

SELECT Sku, ProductName, UnitPrice
FROM reporting.PublicCatalog
ORDER BY ProductName, Sku;
~~~

Decide separately which database principal may read the view and verify the permissions with that principal.

## Further reading

- [CREATE VIEW](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-view-transact-sql)
- [Indexed views](https://learn.microsoft.com/en-us/sql/relational-databases/views/create-indexed-views)
- [GRANT object permissions](https://learn.microsoft.com/en-us/sql/t-sql/statements/grant-object-permissions-transact-sql)
