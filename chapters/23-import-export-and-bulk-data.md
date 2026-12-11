# Chapter 23: Import, Export, and Bulk Data

## Choose an import path

SQL Server can load data through SSMS import tools, bcp, BULK INSERT, SSIS, application code, or managed cloud services. Choose based on file size, repeatability, transformation needs, and operational control. For a recurring import, use a scripted and monitored process rather than undocumented manual steps.

## Prepare the source

Before importing, understand the file encoding, delimiter, quoting, header row, null representation, date format, and column order. Inspect a sample. Load into a staging table first when data needs validation or transformation.

A staging table often uses permissive text columns first, followed by explicit validation and conversion into trusted business tables.

## BULK INSERT example

BULK INSERT reads a file from the perspective of the SQL Server service account or configured data source. The server must be able to access the path. Test with a small file in a lab.

~~~sql
BULK INSERT staging.ProductImport
FROM 'D:Importproducts.csv'
WITH
(
    FORMAT = 'CSV',
    FIRSTROW = 2,
    FIELDQUOTE = '"',
    CODEPAGE = '65001',
    TABLOCK
);
~~~

Options and support can vary by SQL Server version and file format. Confirm current documentation. Do not grant broad file system access to make an import work.

## Validate staged data

Validate required values, duplicates, and conversions before moving data to final tables.

~~~sql
SELECT RowNumber, Sku, UnitPriceText
FROM staging.ProductImport
WHERE NULLIF(LTRIM(RTRIM(Sku)), N'') IS NULL
   OR TRY_CONVERT(decimal(10, 2), UnitPriceText) IS NULL;
~~~

Use TRY_CONVERT to identify bad values without aborting the whole scan. Decide whether to reject, quarantine, or correct invalid rows. Keep a record of source file and import time when traceability matters.

## Exporting query results

SSMS can save results; bcp and other tools can export query output. Specify encoding, delimiter, quoting, and NULL behavior as part of the interface contract. CSV is not always trivial: values can contain commas, quotes, or line breaks.

Do not assume a query result has stable order without ORDER BY. Do not export secrets or personal data unless authorized and protected.

## Idempotency and repeatability

An import should define what happens when the same file is submitted twice. Options include a batch ID, source-row key, deduplication rule, or explicit replace behavior. Avoid accidental duplicate inserts. Record row counts and failures for each batch.

## Exercises

1. Why use a staging table?
2. Name four CSV properties to confirm before importing.
3. How can TRY_CONVERT help validate numeric text?
4. Why should a repeated import have an idempotency plan?
5. What account needs access to a file used by BULK INSERT?

### Answers

1. It separates raw incoming data from trusted application tables and provides a place to validate and transform.
2. Examples: encoding, delimiter, quote character, header row, null representation, date format, column order.
3. It returns NULL for values that cannot be converted, allowing invalid rows to be selected and handled.
4. Without a rule, a retry may insert duplicate business records.
5. The SQL Server service context or configured credential/data source must have appropriate access, depending on setup.

## Challenge: validate a staging batch

Assume staging.ProductImport has Sku, ProductName, UnitPriceText, and BatchId. Write a query that returns invalid rows and a second query that counts valid rows for one batch.

### Challenge solution

~~~sql
DECLARE @BatchId uniqueidentifier = '11111111-1111-1111-1111-111111111111';

SELECT Sku, ProductName, UnitPriceText
FROM staging.ProductImport
WHERE BatchId = @BatchId
  AND
  (
      NULLIF(LTRIM(RTRIM(Sku)), N'') IS NULL
      OR NULLIF(LTRIM(RTRIM(ProductName)), N'') IS NULL
      OR TRY_CONVERT(decimal(10, 2), UnitPriceText) IS NULL
      OR TRY_CONVERT(decimal(10, 2), UnitPriceText) < 0
  );

SELECT COUNT(*) AS ValidRowCount
FROM staging.ProductImport
WHERE BatchId = @BatchId
  AND NULLIF(LTRIM(RTRIM(Sku)), N'') IS NOT NULL
  AND NULLIF(LTRIM(RTRIM(ProductName)), N'') IS NOT NULL
  AND TRY_CONVERT(decimal(10, 2), UnitPriceText) >= 0;
~~~

## Further reading

- [BULK INSERT](https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql)
- [bcp utility](https://learn.microsoft.com/en-us/sql/tools/bcp-utility)
- [Import and export data](https://learn.microsoft.com/en-us/sql/integration-services/import-export-data/import-and-export-data-with-the-sql-server-import-and-export-wizard)
