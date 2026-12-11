# Chapter 19: Data Modeling and Normalization

## Start from real requirements

Data modeling turns business facts into entities, attributes, and relationships. Before creating tables, ask what facts must be stored, how they relate, which values identify a fact, and what rules must always hold.

For a simple store, possible entities include Customer, Product, Order, and OrderLine. An order can contain many products; OrderLine records each product and quantity for one order.

## Keys and relationship cardinality

- One-to-one: one row relates to at most one row on the other side.
- One-to-many: one parent row can relate to many child rows.
- Many-to-many: many rows on each side relate through a bridge table.

A many-to-many relationship should usually be represented with a bridge table. The Enrollment table in earlier chapters connects students and courses.

## Normalization

Normalization reduces duplicated facts and update anomalies.

Suppose a sales table repeats customer address on every order line. If the address changes, many rows must be updated; a missed update creates inconsistency. Store the customer fact once in Customer and reference it by key.

First normal form (1NF) commonly means each column holds one value for the row and repeating groups are represented as rows, not columns like Phone1, Phone2, Phone3.

Second normal form (2NF) concerns non-key attributes depending on the whole composite key, not just part of it. For a line table keyed by OrderId and LineNumber, product description should not depend only on ProductId if ProductId is a separate entity.

Third normal form (3NF) aims to keep non-key facts dependent on the key, the whole key, and nothing but the key. If an Order stores CustomerId and CustomerCity, and city depends on customer rather than order, keep that fact with Customer unless a deliberate snapshot is required.

Normalization has practical judgment. An order may store a shipping address snapshot because it must preserve where that order was shipped even if the customer's current address changes.

## A normalized store schema

~~~sql
CREATE TABLE sales.Customer
(
    CustomerId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Customer PRIMARY KEY,
    CustomerName nvarchar(120) NOT NULL,
    Email nvarchar(254) NULL
);

CREATE TABLE inventory.Product
(
    ProductId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Product PRIMARY KEY,
    Sku varchar(30) NOT NULL
        CONSTRAINT UQ_Product_Sku UNIQUE,
    ProductName nvarchar(120) NOT NULL,
    CurrentPrice decimal(10, 2) NOT NULL
        CONSTRAINT CK_Product_CurrentPrice CHECK (CurrentPrice >= 0)
);

CREATE TABLE sales.OrderHeader
(
    OrderId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_OrderHeader PRIMARY KEY,
    CustomerId int NOT NULL,
    OrderedAt datetime2(0) NOT NULL
        CONSTRAINT DF_OrderHeader_OrderedAt DEFAULT (SYSUTCDATETIME()),
    CONSTRAINT FK_OrderHeader_Customer
        FOREIGN KEY (CustomerId) REFERENCES sales.Customer(CustomerId)
);

CREATE TABLE sales.OrderLine
(
    OrderId int NOT NULL,
    LineNumber int NOT NULL,
    ProductId int NOT NULL,
    Quantity int NOT NULL CHECK (Quantity > 0),
    UnitPriceAtSale decimal(10, 2) NOT NULL CHECK (UnitPriceAtSale >= 0),
    CONSTRAINT PK_OrderLine PRIMARY KEY (OrderId, LineNumber),
    CONSTRAINT FK_OrderLine_Order FOREIGN KEY (OrderId)
        REFERENCES sales.OrderHeader(OrderId),
    CONSTRAINT FK_OrderLine_Product FOREIGN KEY (ProductId)
        REFERENCES inventory.Product(ProductId)
);
~~~

UnitPriceAtSale is a snapshot. Product.CurrentPrice describes today's catalog price, while the order line keeps the price agreed at checkout.

## Natural and surrogate keys

A natural key comes from business data, such as a carefully defined code. A surrogate key is an artificial identifier, often an identity or generated key. Surrogate keys are stable for relationships, but natural uniqueness rules may still need UNIQUE constraints.

Do not use an identity value as a business sequence guarantee. Gaps can occur after rollbacks, failures, or caching and are normal.

## When denormalization is considered

Denormalization intentionally duplicates or precomputes data to meet measured read-performance or reporting needs. It adds consistency work. Preserve a clear source of truth and define how duplicates are maintained.

## Exercises

1. Choose a relationship between Customer and OrderHeader.
2. Why should order lines store the sale price instead of always reading the current product price?
3. What update anomaly can occur when a customer address is copied onto every order line?
4. What table models many students enrolling in many courses?
5. What is a surrogate key?

### Answers

1. One customer can have many orders, while each order belongs to one customer: one-to-many.
2. The catalog price can change after a purchase; the order should preserve the agreed transaction price.
3. An address change must update many rows; missed rows leave conflicting versions.
4. A bridge table such as Enrollment with StudentId and CourseId keys.
5. An artificial identifier created to identify a row, independent of business meaning.

## Challenge: model a library checkout

Design Member, Book, and Loan tables. A member can borrow many books over time. A book can appear in many loans over time, but should not have two active loans at once. Store checkout and return dates. Write a schema sketch and state which rule needs additional enforcement.

### Challenge solution sketch

~~~sql
CREATE TABLE library.Member
(
    MemberId int IDENTITY(1, 1) NOT NULL PRIMARY KEY,
    MemberName nvarchar(120) NOT NULL
);

CREATE TABLE library.Book
(
    BookId int IDENTITY(1, 1) NOT NULL PRIMARY KEY,
    Isbn varchar(20) NULL UNIQUE,
    Title nvarchar(200) NOT NULL
);

CREATE TABLE library.Loan
(
    LoanId bigint IDENTITY(1, 1) NOT NULL PRIMARY KEY,
    MemberId int NOT NULL REFERENCES library.Member(MemberId),
    BookId int NOT NULL REFERENCES library.Book(BookId),
    CheckedOutAt datetime2(0) NOT NULL,
    ReturnedAt datetime2(0) NULL,
    CHECK (ReturnedAt IS NULL OR ReturnedAt >= CheckedOutAt)
);
~~~

The rule that a book may have only one active loan needs enforcement beyond the basic row check. A filtered unique index on BookId where ReturnedAt IS NULL can enforce it in SQL Server. Confirm the exact design against return and archival rules.

## Further reading

- [Database normalization basics](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-normalization-description)
- [Primary and foreign keys](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints)
