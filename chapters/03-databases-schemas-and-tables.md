# Chapter 03: Databases, Schemas, and Tables

## The object hierarchy

A SQL Server database contains objects. A schema groups objects and provides a namespace. A table stores rows and columns. You will commonly refer to a table by schema and name, such as dbo.Product. The dbo schema is common; larger databases may use schemas such as sales, inventory, or reporting to organize objects and permissions.

~~~sql
CREATE SCHEMA inventory;
GO

CREATE TABLE inventory.Product
(
    ProductId int NOT NULL,
    ProductName nvarchar(120) NOT NULL,
    UnitPrice decimal(10, 2) NOT NULL,
    IsAvailable bit NOT NULL
);
~~~

For repeatable setup scripts, check whether the schema already exists:

~~~sql
IF SCHEMA_ID(N'inventory') IS NULL
    EXEC(N'CREATE SCHEMA inventory');
GO
~~~

## Creating and changing tables

Define columns with suitable types and nullability. Constraints describe rules SQL Server enforces.

~~~sql
CREATE TABLE inventory.Warehouse
(
    WarehouseId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Warehouse PRIMARY KEY,
    WarehouseCode varchar(12) NOT NULL
        CONSTRAINT UQ_Warehouse_WarehouseCode UNIQUE,
    WarehouseName nvarchar(100) NOT NULL,
    IsOpen bit NOT NULL
        CONSTRAINT DF_Warehouse_IsOpen DEFAULT (1),
    CreatedAt datetime2(0) NOT NULL
        CONSTRAINT DF_Warehouse_CreatedAt DEFAULT (SYSDATETIME())
);
~~~

IDENTITY generates a value when a row is inserted without an explicit identity value. DEFAULT supplies a value when an insert omits that column. Add a nullable column with ALTER TABLE:

~~~sql
ALTER TABLE inventory.Warehouse
ADD Notes nvarchar(300) NULL;
~~~

A type or nullability change can fail or affect applications. Inspect current values and dependencies before changing a production table.

~~~sql
ALTER TABLE inventory.Warehouse
ALTER COLUMN Notes nvarchar(500) NULL;
~~~

Dropping a table removes its data and object. Only use destructive DDL in a disposable learning database after confirming the exact target.

## Constraints

- PRIMARY KEY uniquely identifies rows.
- UNIQUE prevents duplicate values in a column or column combination.
- NOT NULL requires a value.
- CHECK restricts values using a condition.
- DEFAULT supplies an omitted value.
- FOREIGN KEY requires a matching referenced row.

~~~sql
CREATE TABLE inventory.StockItem
(
    StockItemId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_StockItem PRIMARY KEY,
    Sku varchar(30) NOT NULL
        CONSTRAINT UQ_StockItem_Sku UNIQUE,
    ItemName nvarchar(150) NOT NULL,
    UnitPrice decimal(10, 2) NOT NULL
        CONSTRAINT CK_StockItem_UnitPrice CHECK (UnitPrice >= 0),
    QuantityOnHand int NOT NULL
        CONSTRAINT DF_StockItem_Quantity DEFAULT (0)
        CONSTRAINT CK_StockItem_Quantity CHECK (QuantityOnHand >= 0)
);
~~~

Constraints are executable rules, not only documentation. Invalid inserts are rejected.

## Insert rows and inspect metadata

~~~sql
INSERT INTO inventory.StockItem (Sku, ItemName, UnitPrice)
VALUES ('PEN-BLUE', N'Blue pen', 15.50),
       ('NOTE-A5', N'A5 notebook', 62.00);

SELECT StockItemId, Sku, ItemName, UnitPrice, QuantityOnHand
FROM inventory.StockItem
ORDER BY StockItemId;
~~~

System catalog views describe database objects:

~~~sql
SELECT
    c.name AS ColumnName,
    ty.name AS DataType,
    c.max_length AS MaxLengthBytes,
    c.is_nullable AS IsNullable
FROM sys.columns AS c
JOIN sys.types AS ty ON ty.user_type_id = c.user_type_id
WHERE c.object_id = OBJECT_ID(N'inventory.StockItem')
ORDER BY c.column_id;
~~~

For nvarchar, max_length is reported in bytes, so a declared length of 150 characters typically allows up to 300 bytes. A value of -1 indicates a max type such as nvarchar(max).

## Temporary tables

A local temporary table starts with the # character and is scoped to a session or procedure. SQL Server removes it when its scope ends.

~~~sql
CREATE TABLE #TodayCounts
(
    Category nvarchar(50) NOT NULL,
    ItemCount int NOT NULL
);

INSERT INTO #TodayCounts (Category, ItemCount)
VALUES (N'Stationery', 2);

SELECT Category, ItemCount FROM #TodayCounts;
~~~

Temporary tables are useful for intermediate work, but are not permanent business tables.

## Design habits

Use clear, consistent names. Avoid spaces and reserved words in object names. Schema-qualify objects in scripts. Give constraints meaningful names. Choose a bounded type when the expected size is known instead of using max types everywhere.

## Exercises

1. Create a schema named training if it does not exist.
2. Create a Class table with an identity key, required title, optional room, and positive seat limit.
3. Insert two classes without providing identity values.
4. Query sys.columns to inspect the table.
5. Attempt a negative seat limit. What happens?

### Answers

1.
~~~sql
IF SCHEMA_ID(N'training') IS NULL
    EXEC(N'CREATE SCHEMA training');
~~~
2.
~~~sql
CREATE TABLE training.Class
(
    ClassId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Class PRIMARY KEY,
    Title nvarchar(100) NOT NULL,
    Room nvarchar(40) NULL,
    SeatLimit int NOT NULL
        CONSTRAINT CK_Class_SeatLimit CHECK (SeatLimit > 0)
);
~~~
3.
~~~sql
INSERT INTO training.Class (Title, Room, SeatLimit)
VALUES (N'Intro to SQL', N'Room 4', 20),
       (N'Online practice', NULL, 99);
~~~
4.
~~~sql
SELECT c.name, t.name AS DataType, c.is_nullable
FROM sys.columns AS c
JOIN sys.types AS t ON t.user_type_id = c.user_type_id
WHERE c.object_id = OBJECT_ID(N'training.Class')
ORDER BY c.column_id;
~~~
5. The CHECK constraint rejects the value because it violates SeatLimit > 0. The rule protects the table regardless of which client sends the insert.

## Challenge: a simple inventory catalog

Create a Category table and a Product table. Each product belongs to one category. Add identity keys, unique category names and SKUs, a nonnegative price, an active flag defaulting to 1, and a foreign key. Insert two categories and three products, then list the products.

### Challenge solution

~~~sql
CREATE TABLE inventory.Category
(
    CategoryId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Category PRIMARY KEY,
    CategoryName nvarchar(80) NOT NULL
        CONSTRAINT UQ_Category_CategoryName UNIQUE
);

CREATE TABLE inventory.Product
(
    ProductId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Product PRIMARY KEY,
    CategoryId int NOT NULL,
    Sku varchar(30) NOT NULL CONSTRAINT UQ_Product_Sku UNIQUE,
    ProductName nvarchar(120) NOT NULL,
    UnitPrice decimal(10, 2) NOT NULL
        CONSTRAINT CK_Product_UnitPrice CHECK (UnitPrice >= 0),
    IsActive bit NOT NULL CONSTRAINT DF_Product_IsActive DEFAULT (1),
    CONSTRAINT FK_Product_Category
        FOREIGN KEY (CategoryId) REFERENCES inventory.Category(CategoryId)
);

INSERT INTO inventory.Category (CategoryName)
VALUES (N'Writing'), (N'Paper');

INSERT INTO inventory.Product (CategoryId, Sku, ProductName, UnitPrice)
VALUES (1, 'PEN-BLACK', N'Black pen', 14.00),
       (1, 'PEN-GREEN', N'Green pen', 16.00),
       (2, 'PAD-A4', N'A4 writing pad', 75.00);

SELECT ProductId, Sku, ProductName, UnitPrice, IsActive
FROM inventory.Product
ORDER BY ProductName;
~~~

## Chapter checklist

You should be able to describe databases, schemas, tables, columns, data types, constraints, and temporary tables. You should know that destructive DDL removes data and belongs only in a verified context.

## Further reading

- [CREATE TABLE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql)
- [Schemas and ownership](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/ownership-and-user-schema-separation)
- [System catalog views](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/catalog-views-transact-sql)
