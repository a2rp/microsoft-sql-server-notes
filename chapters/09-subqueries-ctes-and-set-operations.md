# Chapter 09: Subqueries, CTEs, and Set Operations

## Subqueries

A subquery is a query nested inside another statement. A scalar subquery returns one value; use it where one value is expected.

~~~sql
SELECT ProductName, UnitPrice
FROM inventory.Product
WHERE UnitPrice >
(
    SELECT AVG(UnitPrice)
    FROM inventory.Product
);
~~~

A subquery used with IN can return a list of values:

~~~sql
SELECT StudentName
FROM dbo.Student
WHERE StudentId IN
(
    SELECT StudentId
    FROM dbo.Enrollment
    WHERE CourseId = 10
);
~~~

Use EXISTS when you only need to know whether a related row exists:

~~~sql
SELECT s.StudentId, s.StudentName
FROM dbo.Student AS s
WHERE EXISTS
(
    SELECT 1
    FROM dbo.Enrollment AS e
    WHERE e.StudentId = s.StudentId
);
~~~

NOT EXISTS finds rows without a match. It avoids the NULL trap that can affect NOT IN subqueries.

## Correlated subqueries

A correlated subquery refers to a column from the outer query and is logically associated with each outer row. The optimizer may transform it; do not assume it literally runs once per row.

~~~sql
SELECT c.CourseId, c.CourseName
FROM dbo.Course AS c
WHERE EXISTS
(
    SELECT 1
    FROM dbo.Enrollment AS e
    WHERE e.CourseId = c.CourseId
);
~~~

The example returns courses that have at least one enrollment.

## Common table expressions

A common table expression (CTE) names a query expression for one statement. It improves structure and can be referenced by the following statement.

~~~sql
;WITH ActiveProducts AS
(
    SELECT ProductId, ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1
)
SELECT ProductName, UnitPrice
FROM ActiveProducts
WHERE UnitPrice >= 25
ORDER BY UnitPrice DESC, ProductId;
~~~

The semicolon before WITH safely ends the preceding statement. A CTE is not automatically materialized or cached; the optimizer decides how to execute the query.

CTEs can be recursive for hierarchical data, such as a category tree. Recursive queries need a termination condition and may use MAXRECURSION to cap recursion.

## Set operators

Set operators combine compatible result sets. Both sides need the same number of columns and compatible types in corresponding positions.

- UNION combines results and removes duplicates.
- UNION ALL combines results and keeps duplicates; it is usually cheaper when duplicates are acceptable.
- INTERSECT returns rows present in both results.
- EXCEPT returns rows from the first result absent from the second.

~~~sql
SELECT StudentId FROM dbo.Enrollment WHERE CourseId = 10
UNION
SELECT StudentId FROM dbo.Enrollment WHERE CourseId = 20;
~~~

ORDER BY belongs at the end of the combined query. It applies to the combined result.

## Window functions preview

A window function computes across related rows without collapsing them into one row per group:

~~~sql
SELECT
    ProductName,
    CategoryId,
    UnitPrice,
    AVG(UnitPrice) OVER (PARTITION BY CategoryId) AS CategoryAverage
FROM inventory.Product;
~~~

This retains each product row while adding a category-level average. A later chapter covers ranking and window frames in depth.

## Exercises

1. Find products priced above the overall average.
2. Find students with at least one enrollment using EXISTS.
3. Find courses with no enrollments using NOT EXISTS.
4. Explain the difference between UNION and UNION ALL.
5. Write a CTE for active products and return those below price 30.

### Answers

1.
~~~sql
SELECT ProductName, UnitPrice
FROM inventory.Product
WHERE UnitPrice > (SELECT AVG(UnitPrice) FROM inventory.Product);
~~~
2.
~~~sql
SELECT s.StudentName
FROM dbo.Student AS s
WHERE EXISTS
(
    SELECT 1 FROM dbo.Enrollment AS e
    WHERE e.StudentId = s.StudentId
);
~~~
3.
~~~sql
SELECT c.CourseName
FROM dbo.Course AS c
WHERE NOT EXISTS
(
    SELECT 1 FROM dbo.Enrollment AS e
    WHERE e.CourseId = c.CourseId
);
~~~
4. UNION removes duplicate result rows, whereas UNION ALL preserves them. UNION ALL can avoid the work of duplicate elimination.
5.
~~~sql
;WITH ActiveProducts AS
(
    SELECT ProductName, UnitPrice
    FROM inventory.Product
    WHERE IsActive = 1
)
SELECT ProductName, UnitPrice
FROM ActiveProducts
WHERE UnitPrice < 30;
~~~

## Challenge: compare two course rosters

Return students enrolled in either course 10 or course 20, once each. Then change the query to return only students who are in both rosters.

### Challenge solution

~~~sql
-- Either roster, once each
SELECT StudentId FROM dbo.Enrollment WHERE CourseId = 10
UNION
SELECT StudentId FROM dbo.Enrollment WHERE CourseId = 20;

-- Present in both rosters
SELECT StudentId FROM dbo.Enrollment WHERE CourseId = 10
INTERSECT
SELECT StudentId FROM dbo.Enrollment WHERE CourseId = 20;
~~~

## Further reading

- [Subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries)
- [WITH common table expression](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql)
- [UNION, INTERSECT, and EXCEPT](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/set-operators-union-transact-sql)
