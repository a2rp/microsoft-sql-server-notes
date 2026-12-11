# Chapter 11: Primary Keys, Foreign Keys, and Constraints

## Why constraints matter

Constraints make data rules enforceable by SQL Server. Application validation improves the user experience, but database constraints protect data from every client that writes to the database.

## Primary keys

A primary key uniquely identifies each row and cannot contain NULL. A table has one primary key, which can contain one or more columns.

~~~sql
CREATE TABLE sales.Customer
(
    CustomerId int IDENTITY(1, 1) NOT NULL,
    CustomerName nvarchar(120) NOT NULL,
    CONSTRAINT PK_Customer PRIMARY KEY (CustomerId)
);
~~~

A composite key combines columns. Choose a key based on stable identity, not a value likely to change.

~~~sql
CREATE TABLE sales.OrderLine
(
    OrderId int NOT NULL,
    LineNumber int NOT NULL,
    ProductId int NOT NULL,
    Quantity int NOT NULL,
    CONSTRAINT PK_OrderLine PRIMARY KEY (OrderId, LineNumber)
);
~~~

## Foreign keys

A foreign key requires a matching candidate key in another table. It prevents orphan references.

~~~sql
ALTER TABLE sales.OrderLine
ADD CONSTRAINT FK_OrderLine_Product
FOREIGN KEY (ProductId) REFERENCES inventory.Product(ProductId);
~~~

A foreign key does not automatically create an index on its referencing columns. Indexes may be useful for joins and delete/update checks, but should be based on workload.

When a referenced row is deleted or its key changes, SQL Server can reject the change, cascade it, or set referencing columns to NULL if the constraint is configured for those actions. Cascades should be chosen carefully because one change can affect many rows.

## UNIQUE, CHECK, and DEFAULT

UNIQUE enforces uniqueness. A CHECK constraint validates a condition. DEFAULT supplies a value when an INSERT omits a column.

~~~sql
CREATE TABLE sales.DiscountCode
(
    DiscountCodeId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_DiscountCode PRIMARY KEY,
    Code varchar(20) NOT NULL
        CONSTRAINT UQ_DiscountCode_Code UNIQUE,
    PercentOff decimal(5, 2) NOT NULL
        CONSTRAINT CK_DiscountCode_Percent CHECK (PercentOff > 0 AND PercentOff <= 100),
    IsEnabled bit NOT NULL
        CONSTRAINT DF_DiscountCode_IsEnabled DEFAULT (1)
);
~~~

CHECK constraints pass when the expression evaluates TRUE or UNKNOWN. If a column must have a value, also use NOT NULL.

## Adding constraints to existing data

Before adding a constraint, find and correct existing rows that violate the rule. SQL Server validates existing rows when the constraint is added unless explicitly told not to trust it.

~~~sql
SELECT Code, COUNT(*) AS Occurrences
FROM sales.DiscountCode
GROUP BY Code
HAVING COUNT(*) > 1;
~~~

Use WITH CHECK when validating existing data. Constraints created with untrusted state may not be used by the optimizer and leave a data-quality gap. Verify trust state through catalog views when maintaining a database.

## Constraint errors and naming

Name constraints intentionally, such as PK_Table, FK_Child_Parent, CK_Table_Rule, DF_Table_Column, and UQ_Table_Column. Clear names make errors easier to diagnose and deployments more predictable.

## Exercises

1. Create a table with an identity primary key and a required name.
2. Add a foreign key from a child table to that table.
3. Add a CHECK constraint requiring a nonnegative amount.
4. What does a foreign key prevent?
5. Why should you inspect existing rows before adding a new constraint?

### Answers

1.
~~~sql
CREATE TABLE training.Room
(
    RoomId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Room PRIMARY KEY,
    RoomName nvarchar(80) NOT NULL
);
~~~
2.
~~~sql
CREATE TABLE training.Seat
(
    SeatId int IDENTITY(1, 1) NOT NULL CONSTRAINT PK_Seat PRIMARY KEY,
    RoomId int NOT NULL,
    SeatLabel nvarchar(20) NOT NULL,
    CONSTRAINT FK_Seat_Room FOREIGN KEY (RoomId)
        REFERENCES training.Room(RoomId)
);
~~~
3.
~~~sql
ALTER TABLE training.Seat
ADD Capacity int NOT NULL
    CONSTRAINT DF_Seat_Capacity DEFAULT (1)
    CONSTRAINT CK_Seat_Capacity CHECK (Capacity >= 0);
~~~
4. It prevents a child row from referring to a parent key that does not exist, and by default prevents deleting a referenced parent row.
5. Existing invalid rows can cause the constraint addition to fail. Even if it succeeds with validation bypassed, the database may still contain violations.

## Challenge: protect a simple order line

Create a practice OrderHeader and OrderLine. The header has a primary key and required order date. Each line has a composite key, references its header, has positive quantity, and nonnegative unit price. Add two lines and try an invalid quantity.

### Challenge solution

~~~sql
CREATE TABLE sales.OrderHeader
(
    OrderId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_OrderHeader PRIMARY KEY,
    OrderDate date NOT NULL
        CONSTRAINT DF_OrderHeader_OrderDate DEFAULT (CONVERT(date, SYSDATETIME()))
);

CREATE TABLE sales.OrderLine
(
    OrderId int NOT NULL,
    LineNumber int NOT NULL,
    ProductName nvarchar(100) NOT NULL,
    Quantity int NOT NULL CONSTRAINT CK_OrderLine_Quantity CHECK (Quantity > 0),
    UnitPrice decimal(10, 2) NOT NULL
        CONSTRAINT CK_OrderLine_UnitPrice CHECK (UnitPrice >= 0),
    CONSTRAINT PK_OrderLine PRIMARY KEY (OrderId, LineNumber),
    CONSTRAINT FK_OrderLine_OrderHeader
        FOREIGN KEY (OrderId) REFERENCES sales.OrderHeader(OrderId)
);
~~~

Insert a header first, capture its identity with OUTPUT, then use that key for its lines. The constraints reject invalid references and values.

## Further reading

- [Primary and foreign key constraints](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints)
- [Unique and check constraints](https://learn.microsoft.com/en-us/sql/relational-databases/tables/unique-constraints-and-check-constraints)
- [Disable and enable constraints](https://learn.microsoft.com/en-us/sql/relational-databases/tables/disable-foreign-key-constraints-with-insert-and-update-statements)
