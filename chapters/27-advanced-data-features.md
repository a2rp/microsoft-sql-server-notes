# Chapter 27: Advanced SQL Server Data Features

This chapter is an orientation to features you may encounter in larger systems. Availability, licensing, platform support, and syntax can differ by SQL Server release. Check documentation for the exact target version before adoption.

## Sequences

A sequence generates numeric values independently of a table. Unlike IDENTITY, one sequence can be used by multiple tables. Gaps are possible and expected.

~~~sql
CREATE SEQUENCE sales.OrderNumberSequence
    AS bigint
    START WITH 1000
    INCREMENT BY 1;
GO

SELECT NEXT VALUE FOR sales.OrderNumberSequence AS NextNumber;
~~~

Use sequences when independent number generation is needed. Do not treat generated values as gap-free business numbering.

## Temporal tables

System-versioned temporal tables keep current rows and historical versions as data changes. They can support point-in-time queries, but history storage and retention need planning.

~~~sql
CREATE TABLE audit.ProductPrice
(
    ProductId int NOT NULL PRIMARY KEY,
    UnitPrice decimal(10, 2) NOT NULL,
    ValidFrom datetime2 GENERATED ALWAYS AS ROW START NOT NULL,
    ValidTo datetime2 GENERATED ALWAYS AS ROW END NOT NULL,
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo)
)
WITH
(
    SYSTEM_VERSIONING = ON
    (
        HISTORY_TABLE = audit.ProductPriceHistory
    )
);
~~~

Query historical state with FOR SYSTEM_TIME AS OF using a timestamp. Temporal history is not a replacement for backups or a complete audit of every business action.

## Change Data Capture and Change Tracking

Change Data Capture (CDC) records changes in change tables using log-based capture jobs in supported environments. Change Tracking records that rows changed, without preserving every changed column value. Choose based on the consumer's need for full change detail, retention, and latency.

These features require configuration and ongoing monitoring. Plan retention cleanup and permissions. Do not assume they are enabled by default.

## Columnstore indexes

Columnstore indexes store data in a compressed column-oriented format and can accelerate analytical scans and aggregations over large tables. They are often used in analytical workloads, while traditional rowstore indexes are common for selective transactional lookups.

~~~sql
CREATE NONCLUSTERED COLUMNSTORE INDEX NCCI_Sales_Analytics
ON sales.SalesFact (OrderDate, ProductId, Quantity, NetAmount);
~~~

Choose columns and index type based on workload. Test inserts, updates, compression, query performance, and version support.

## Partitioning

Partitioning divides a large table or index into ranges based on a partition function and scheme. It can simplify data lifecycle operations and maintenance, but does not automatically make every query faster. Partition elimination depends on query predicates and design.

Partitioning adds operational complexity. Design the partition key, boundaries, filegroups, and retention process together.

## Full-text search and graph data

Full-text search supports linguistic searches across text and is different from a normal B-tree index. Graph tables can represent node and edge relationships for graph-shaped queries. Use these features when their capabilities match the problem; ordinary relational tables may be simpler.

## Exercises

1. Can a sequence guarantee gap-free business numbers?
2. What does a temporal table preserve?
3. How does Change Tracking differ from CDC at a high level?
4. What kind of workload may benefit from columnstore?
5. Does partitioning automatically improve query speed?

### Answers

1. No. Gaps can occur due to caching, failures, or unused values.
2. Current and historical row versions over time.
3. Change Tracking indicates that rows changed; CDC can capture more detailed change information, subject to configuration.
4. Large analytical scans and aggregations.
5. No. It is primarily a data-management and scalability tool; performance depends on predicates and workload.

## Challenge: evaluate a feature request

A team asks for a temporal table to track price history and a columnstore index for dashboards. List questions to answer before implementing either feature.

### Challenge answer outline

For temporal history: retention duration, storage growth, point-in-time query needs, audit requirements, access controls, and backup strategy.

For columnstore: table size, query patterns, load/update frequency, target platform/version, compression, maintenance cost, and measured plan improvement. Prototype with representative data and preserve a rollback plan.

## Further reading

- [Sequences](https://learn.microsoft.com/en-us/sql/relational-databases/sequence-numbers/sequence-numbers)
- [Temporal tables](https://learn.microsoft.com/en-us/sql/relational-databases/tables/temporal-tables)
- [Change Data Capture](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-data-capture-sql-server)
- [Columnstore indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview)
- [Partitioned tables and indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes)
