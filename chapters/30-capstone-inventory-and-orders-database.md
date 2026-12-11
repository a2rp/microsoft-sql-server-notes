# Chapter 30: Capstone — Inventory and Orders Database

## Goal

Build a small database for products, stock locations, and customer orders. The capstone combines tables, keys, constraints, queries, joins, aggregates, transactions, and stored procedures from earlier chapters.

Run this only in SqlLearning or another disposable practice database. The setup creates objects once; if you rerun it, existing tables will cause errors. Inspect the target database before any cleanup and remove only disposable capstone tables in dependency order.

## Step 1: create the schema

~~~sql
IF SCHEMA_ID(N'capstone') IS NOT NULL
BEGIN
    DROP SCHEMA capstone;
END;
GO

CREATE SCHEMA capstone;
GO
~~~

SQL Server will not drop a nonempty schema. In that case, remove its practice objects individually after verifying the database.

## Step 2: create tables

~~~sql
CREATE TABLE capstone.Product
(
    ProductId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Capstone_Product PRIMARY KEY,
    Sku varchar(30) NOT NULL
        CONSTRAINT UQ_Capstone_Product_Sku UNIQUE,
    ProductName nvarchar(120) NOT NULL,
    UnitPrice decimal(10, 2) NOT NULL
        CONSTRAINT CK_Capstone_Product_UnitPrice CHECK (UnitPrice >= 0),
    IsActive bit NOT NULL
        CONSTRAINT DF_Capstone_Product_IsActive DEFAULT (1)
);

CREATE TABLE capstone.Stock
(
    ProductId int NOT NULL,
    QuantityOnHand int NOT NULL
        CONSTRAINT CK_Capstone_Stock_Quantity CHECK (QuantityOnHand >= 0),
    CONSTRAINT PK_Capstone_Stock PRIMARY KEY (ProductId),
    CONSTRAINT FK_Capstone_Stock_Product FOREIGN KEY (ProductId)
        REFERENCES capstone.Product(ProductId)
);

CREATE TABLE capstone.Customer
(
    CustomerId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Capstone_Customer PRIMARY KEY,
    CustomerName nvarchar(120) NOT NULL,
    Email nvarchar(254) NULL
);

CREATE TABLE capstone.OrderHeader
(
    OrderId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Capstone_OrderHeader PRIMARY KEY,
    CustomerId int NOT NULL,
    OrderedAt datetime2(0) NOT NULL
        CONSTRAINT DF_Capstone_Order_OrderedAt DEFAULT (SYSUTCDATETIME()),
    Status varchar(20) NOT NULL
        CONSTRAINT DF_Capstone_Order_Status DEFAULT ('Pending')
        CONSTRAINT CK_Capstone_Order_Status
            CHECK (Status IN ('Pending', 'Paid', 'Cancelled')),
    CONSTRAINT FK_Capstone_Order_Customer FOREIGN KEY (CustomerId)
        REFERENCES capstone.Customer(CustomerId)
);

CREATE TABLE capstone.OrderLine
(
    OrderId int NOT NULL,
    LineNumber int NOT NULL,
    ProductId int NOT NULL,
    Quantity int NOT NULL
        CONSTRAINT CK_Capstone_Line_Quantity CHECK (Quantity > 0),
    UnitPriceAtSale decimal(10, 2) NOT NULL
        CONSTRAINT CK_Capstone_Line_Price CHECK (UnitPriceAtSale >= 0),
    CONSTRAINT PK_Capstone_OrderLine PRIMARY KEY (OrderId, LineNumber),
    CONSTRAINT FK_Capstone_Line_Order FOREIGN KEY (OrderId)
        REFERENCES capstone.OrderHeader(OrderId),
    CONSTRAINT FK_Capstone_Line_Product FOREIGN KEY (ProductId)
        REFERENCES capstone.Product(ProductId)
);
GO
~~~

Stock is one row per product in this simplified model. A real business may need multiple warehouses and a separate stock-location key. UnitPriceAtSale preserves the amount agreed when the order was placed.

## Step 3: insert sample catalog and customers

~~~sql
INSERT INTO capstone.Product (Sku, ProductName, UnitPrice)
VALUES ('PEN-BLUE', N'Blue pen', 15.00),
       ('NOTE-A5', N'A5 notebook', 60.00),
       ('BAG-CANVAS', N'Canvas bag', 250.00);

INSERT INTO capstone.Stock (ProductId, QuantityOnHand)
SELECT ProductId,
       CASE Sku
           WHEN 'PEN-BLUE' THEN 100
           WHEN 'NOTE-A5' THEN 40
           ELSE 12
       END
FROM capstone.Product;

INSERT INTO capstone.Customer (CustomerName, Email)
VALUES (N'Mina Shah', N'mina@example.test'),
       (N'Kabir Das', N'kabir@example.test');
GO
~~~

## Step 4: inspect the catalog

~~~sql
SELECT p.ProductId, p.Sku, p.ProductName, p.UnitPrice,
       s.QuantityOnHand, p.IsActive
FROM capstone.Product AS p
JOIN capstone.Stock AS s ON s.ProductId = p.ProductId
ORDER BY p.ProductName;
~~~

Find low-stock products:

~~~sql
SELECT p.Sku, p.ProductName, s.QuantityOnHand
FROM capstone.Product AS p
JOIN capstone.Stock AS s ON s.ProductId = p.ProductId
WHERE s.QuantityOnHand < 20
ORDER BY s.QuantityOnHand, p.Sku;
~~~

## Step 5: create an order safely

A checkout should validate stock and update related data atomically. This simplified example creates one order line and reduces stock. It locks the chosen stock row during the transaction to reduce the chance of two sessions selling the same last unit. A production checkout needs additional protections such as request idempotency, payment workflow, multiple lines, and robust error handling.

~~~sql
DECLARE @CustomerId int = 1;
DECLARE @ProductId int = 1;
DECLARE @Quantity int = 2;
DECLARE @Available int;
DECLARE @OrderId int;
DECLARE @Price decimal(10, 2);

SET XACT_ABORT ON;

BEGIN TRY
    BEGIN TRANSACTION;

    SELECT @Available = s.QuantityOnHand,
           @Price = p.UnitPrice
    FROM capstone.Stock AS s WITH (UPDLOCK, HOLDLOCK)
    JOIN capstone.Product AS p ON p.ProductId = s.ProductId
    WHERE s.ProductId = @ProductId
      AND p.IsActive = 1;

    IF @Available IS NULL
        THROW 50060, 'Product is not available.', 1;

    IF @Quantity <= 0 OR @Available < @Quantity
        THROW 50061, 'Invalid quantity or insufficient stock.', 1;

    INSERT INTO capstone.OrderHeader (CustomerId)
    VALUES (@CustomerId);

    SET @OrderId = CONVERT(int, SCOPE_IDENTITY());

    INSERT INTO capstone.OrderLine
        (OrderId, LineNumber, ProductId, Quantity, UnitPriceAtSale)
    VALUES
        (@OrderId, 1, @ProductId, @Quantity, @Price);

    UPDATE capstone.Stock
    SET QuantityOnHand = QuantityOnHand - @Quantity
    WHERE ProductId = @ProductId;

    COMMIT TRANSACTION;

    SELECT @OrderId AS CreatedOrderId;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;
    THROW;
END CATCH;
GO
~~~

## Step 6: report order totals

~~~sql
SELECT
    o.OrderId,
    c.CustomerName,
    o.OrderedAt,
    o.Status,
    SUM(ol.Quantity * ol.UnitPriceAtSale) AS OrderTotal
FROM capstone.OrderHeader AS o
JOIN capstone.Customer AS c ON c.CustomerId = o.CustomerId
JOIN capstone.OrderLine AS ol ON ol.OrderId = o.OrderId
GROUP BY o.OrderId, c.CustomerName, o.OrderedAt, o.Status
ORDER BY o.OrderedAt DESC, o.OrderId DESC;
~~~

## Step 7: add a report procedure

~~~sql
CREATE OR ALTER PROCEDURE capstone.GetOrdersForCustomer
    @CustomerId int
AS
BEGIN
    SET NOCOUNT ON;

    SELECT o.OrderId, o.OrderedAt, o.Status,
           SUM(ol.Quantity * ol.UnitPriceAtSale) AS OrderTotal
    FROM capstone.OrderHeader AS o
    JOIN capstone.OrderLine AS ol ON ol.OrderId = o.OrderId
    WHERE o.CustomerId = @CustomerId
    GROUP BY o.OrderId, o.OrderedAt, o.Status
    ORDER BY o.OrderedAt DESC, o.OrderId DESC;
END;
GO

EXEC capstone.GetOrdersForCustomer @CustomerId = 1;
~~~

## Exercises

1. Add a fourth product with zero stock.
2. Return the number of products and total stock quantity.
3. Show order lines with product names and line totals.
4. Change an order to Paid and show the resulting status.
5. Explain why UnitPriceAtSale is stored on OrderLine.
6. What prevents a negative stock value in the current design?

### Answers

1.
~~~sql
INSERT INTO capstone.Product (Sku, ProductName, UnitPrice)
VALUES ('MUG-WHITE', N'White mug', 120.00);

INSERT INTO capstone.Stock (ProductId, QuantityOnHand)
SELECT ProductId, 0 FROM capstone.Product WHERE Sku = 'MUG-WHITE';
~~~
2.
~~~sql
SELECT COUNT(*) AS ProductCount,
       (SELECT SUM(QuantityOnHand) FROM capstone.Stock) AS TotalUnits
FROM capstone.Product;
~~~
3.
~~~sql
SELECT ol.OrderId, ol.LineNumber, p.ProductName,
       ol.Quantity, ol.UnitPriceAtSale,
       ol.Quantity * ol.UnitPriceAtSale AS LineTotal
FROM capstone.OrderLine AS ol
JOIN capstone.Product AS p ON p.ProductId = ol.ProductId
ORDER BY ol.OrderId, ol.LineNumber;
~~~
4.
~~~sql
UPDATE capstone.OrderHeader
SET Status = 'Paid'
WHERE OrderId = 1 AND Status = 'Pending';
~~~
5. The catalog price can change later; historical orders must retain the transaction price.
6. The CHECK constraint on QuantityOnHand rejects values below zero. The checkout transaction also checks available stock before subtracting.

## Challenge: improve the capstone

Extend the schema to support multiple warehouses. Introduce a Warehouse table and change Stock so a product can have separate quantities in multiple warehouses. Add keys and constraints, migrate the sample data, and update the low-stock report.

### Challenge solution sketch

Use Stock with a composite primary key (WarehouseId, ProductId), plus foreign keys to Warehouse and Product. QuantityOnHand remains nonnegative. For checkout, select and lock the chosen warehouse/product stock row, verify quantity, write order details, and decrement that row in one transaction. A complete solution must also handle missing stock rows and prevent duplicate requests.

## Further reading

- [Transactions and locking](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)
- [SCOPE_IDENTITY](https://learn.microsoft.com/en-us/sql/t-sql/functions/scope-identity-transact-sql)
- [CREATE PROCEDURE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql)

