# Chapter 18: Query Plans and Performance Tuning

## Start with a measurable problem

Performance tuning begins by identifying a slow or resource-heavy query and collecting evidence. Define the symptom: response time, CPU, reads, blocking, or frequency. Capture representative parameters and data volume. Avoid tuning from a single tiny sample.

In SSMS, enable the actual execution plan before running a query. The actual plan includes runtime information from that execution. An estimated plan shows the optimizer's plan without running the query.

## Read a plan carefully

An execution plan is a tree of operators. Data generally flows from lower operators toward the final result. Common operators include:

- Index Seek: accesses a subset through an index.
- Index Scan or Table Scan: reads many or all entries.
- Key Lookup: fetches columns absent from a nonclustered index.
- Nested Loops, Hash Match, and Merge Join: ways to combine inputs.
- Sort: orders rows and may use memory or spill to tempdb.

A scan is not automatically bad. Scanning a small table or reading most of a large table may be the best choice. A seek is not automatically good if it repeats millions of times or reads many pages.

## Compare estimated and actual rows

Large differences between estimated and actual row counts can lead to poor plans. Causes include stale or insufficient statistics, skewed data, parameter sensitivity, or expressions that hide useful information. Use the actual plan and runtime metrics to investigate.

~~~sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT ProductId, ProductName, UnitPrice
FROM inventory.Product
WHERE IsActive = 1 AND UnitPrice >= 50;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
~~~

Logical reads count pages read from the buffer cache. Compare the same query, parameters, and environment before and after a change. Do not compare unrelated runs and claim the index caused the difference.

## Query Store

Query Store records query, plan, and runtime history for supported SQL Server versions and configurations. It helps identify plan changes and regressions. Check whether Query Store is enabled and review the appropriate database-level settings for the installed version.

Plan forcing can be a temporary mitigation, but it can hide the root cause and may become harmful as data changes. Document and monitor it.

## Common tuning workflow

1. Reproduce the workload with representative parameters.
2. Capture duration, CPU, logical reads, actual plan, and relevant waits.
3. Check for scans, lookups, sorts, spills, conversions, and row-estimate errors.
4. Change one factor at a time: query shape, index, statistics, or application behavior.
5. Compare results and verify correctness.
6. Test under concurrency and keep a rollback plan.

Do not add an index solely because an estimated plan shows a missing-index suggestion. Treat suggestions as clues and consider existing indexes, write overhead, and the wider workload.

## Parameter sensitivity

A cached plan may be good for one parameter value and poor for another when data distribution is skewed. This is commonly called parameter sensitivity or parameter sniffing. Measure several representative values before changing behavior. Options may include query rewriting, updated statistics, recompilation in targeted cases, or other version-specific features. Each has tradeoffs.

## Exercises

1. How does an actual execution plan differ from an estimated plan?
2. Why is a table scan not always a problem?
3. Name two useful runtime measurements.
4. What should you do before adding an index suggested by a plan?
5. What does a large estimated-versus-actual row difference suggest?

### Answers

1. An actual plan includes execution runtime details; an estimated plan is produced without executing the query.
2. It may be optimal for a small table or when a large share of rows is needed.
3. Examples include duration, CPU time, logical reads, waits, and actual row counts.
4. Inspect workload, indexes, selectivity, write costs, and validate with representative tests.
5. The optimizer's cardinality estimate may be inaccurate, so investigate statistics, data skew, parameter values, and predicates.

## Challenge: compare access paths

Run a filtered product query before and after creating a candidate index. Record actual plan, logical reads, elapsed time, and result correctness. Drop the candidate index after the experiment if it is not useful.

### Challenge procedure

~~~sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT ProductId, ProductName, UnitPrice
FROM inventory.Product
WHERE CategoryId = 1 AND IsActive = 1
ORDER BY UnitPrice;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
~~~

First record a baseline. Then test an index designed for that access pattern:

~~~sql
CREATE INDEX IX_Product_Category_Active_Price_Test
ON inventory.Product (CategoryId, IsActive, UnitPrice)
INCLUDE (ProductName);
~~~

Rerun with the same data and parameters. On a tiny table, SQL Server may correctly prefer a scan. Do not keep an index solely because it exists; compare the wider write and storage costs.

## Further reading

- [Execution plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans)
- [Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
- [SET STATISTICS IO](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-io-transact-sql)
