# Chapter 01: Introduction, Installation, and Tools

## What is Microsoft SQL Server?

Microsoft SQL Server is a relational database management system (RDBMS). It stores data in tables, helps applications read and change that data, and provides tools for security, backup, monitoring, and reporting.

A database is more than a file full of values. SQL Server runs as a database engine that accepts requests, checks permissions, finds or changes rows, and returns results. A client such as an application or SQL Server Management Studio (SSMS) sends those requests to the engine.

### A small example

Imagine a shop with a `Products` table:

| ProductId | ProductName | Price |
| ---: | --- | ---: |
| 1 | Notebook | 45.00 |
| 2 | Pen | 12.50 |

A query asks the database for information:

```sql
SELECT ProductName, Price
FROM dbo.Products;
```

SQL Server returns rows that match the request. SQL is the language used to describe many of these requests; T-SQL (Transact-SQL) is Microsoft's SQL Server dialect, with additional syntax and features.

## Engine, instance, database, and tools

These words describe different layers:

- **Database engine**: the service that stores and processes database work.
- **Instance**: an installation of the engine with its own configuration and databases. A machine can host a default instance and, when configured, named instances.
- **Database**: a container for related objects such as schemas, tables, views, and procedures.
- **Schema**: a namespace inside a database. `dbo` is a commonly used schema name.
- **Client tool**: a program used to connect to the engine and send SQL. SSMS is a popular Windows graphical client; command-line tools and application drivers are other clients.

SSMS is separate from the SQL Server engine. Installing SSMS gives you a way to connect and work; it does not by itself install a database engine. For a local learning setup, install an edition of the engine appropriate for your computer and install a compatible client. Express and Developer editions are common learning choices; check Microsoft's current edition terms and feature limits before choosing one. Developer edition is intended for development and testing, not production use.

## Install and connect safely

The exact setup screens can vary by SQL Server release. Use Microsoft's current installation documentation and select a supported release for your operating system. During setup:

1. Install the database engine on a computer you control, or choose a trusted hosted learning environment.
2. Note the instance name and authentication method selected by setup.
3. Install SSMS separately if you want the graphical interface.
4. Open SSMS and connect to the instance. For a default local instance, a server name such as `localhost` may work; for a named instance, the name commonly has the form `localhost\\InstanceName`. Use the actual name shown by your setup.
5. For a local learning machine, prefer Windows Authentication when available. Avoid enabling network access or weakening authentication just to make a local exercise work.

A successful connection lets you run a harmless version query:

```sql
SELECT @@VERSION AS SqlServerVersion;
```

You can also inspect the current database and login:

```sql
SELECT
    DB_NAME() AS CurrentDatabase,
    SUSER_SNAME() AS CurrentLogin,
    SYSDATETIME() AS ServerLocalDateTime;
```

The result is evidence that the client reached an engine and the engine processed the request. `@@VERSION` returns a descriptive string; application code should not parse that string as a reliable version API.

## First steps in SSMS

In SSMS, connect to your server, open a new query window, type a query, and select **Execute**. The results appear in a grid or text pane. The Object Explorer shows databases and their objects; refresh it after creating something.

A query window is connected to one server and has a current database context. You can choose a database from the toolbar, or set the context in a script:

```sql
USE master;
GO

SELECT DB_NAME() AS CurrentDatabase;
GO
```

`GO` is a batch separator understood by tools such as SSMS and `sqlcmd`; it is not a T-SQL statement sent to the engine. Some application drivers do not accept `GO`. When writing scripts for an application, send individual SQL statements using that driver's API instead.

## Create a disposable practice database

Use a clearly named database for learning. The following creates a database if it does not already exist:

```sql
IF DB_ID(N'SqlLearning') IS NULL
BEGIN
    CREATE DATABASE SqlLearning;
END;
GO

USE SqlLearning;
GO

SELECT DB_NAME() AS CurrentDatabase;
GO
```

Creating a database requires suitable permission. If your account cannot create one, ask the administrator of your learning environment or use a database they provide. Do not run practice changes against a production database.

Create a small table and add two rows:

```sql
CREATE TABLE dbo.Greeting
(
    GreetingId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Greeting PRIMARY KEY,
    Message nvarchar(100) NOT NULL
);
GO

INSERT INTO dbo.Greeting (Message)
VALUES (N'Hello, SQL Server!'), (N'I am learning T-SQL.');
GO

SELECT GreetingId, Message
FROM dbo.Greeting
ORDER BY GreetingId;
GO
```

`IDENTITY` asks SQL Server to generate an increasing number for new rows. `nvarchar` stores Unicode text. The primary key identifies each row. You will study these ideas in detail in later chapters.

## How a query runs, at a high level

A client sends a request. SQL Server parses the text, checks whether it is valid, checks permissions, chooses an execution plan, accesses data, and returns a result or an error. The optimizer may choose different plans as data, indexes, statistics, or settings change. For now, focus on writing correct requests and understanding the returned rows.

A query that reads data:

```sql
SELECT Message
FROM dbo.Greeting
WHERE GreetingId = 1;
```

A statement that changes data:

```sql
UPDATE dbo.Greeting
SET Message = N'Hello from my first database!'
WHERE GreetingId = 1;
```

A `WHERE` condition limits the affected rows. Before running an `UPDATE` or `DELETE`, inspect the matching rows with a `SELECT` using the same condition. This habit helps prevent accidental broad changes.

## Common beginner errors

- **Cannot connect**: confirm the engine is installed and running, the server or instance name is correct, and the chosen authentication method is allowed.
- **Login failed**: check which account SSMS is using and whether it has permission. Do not solve this by granting broad administrator access.
- **Invalid object name**: confirm the database context, schema, and table spelling. `dbo.Greeting` includes both schema and table.
- **Permission denied**: ask for the minimum permission needed in the learning environment.
- **`GO` is rejected**: `GO` belongs to client tools such as SSMS, not the SQL Server language itself. Remove it or split batches when using a driver that does not recognize it.
- **A query returns no rows**: verify the current database, table contents, and filter conditions.

Read the complete error message. It often includes the object name and line number that help identify the problem.

## Exercises

Try each exercise in the practice database. Answers follow immediately after the questions so you can check your work.

1. Write a query that displays the SQL Server version.
2. Show the current database and login in one result.
3. Select all messages from `dbo.Greeting`, ordered by `GreetingId`.
4. Add one more greeting of your choice, then query the table again.
5. In your own words, explain the difference between SSMS and the SQL Server engine.

### Exercise answers

1.

   ```sql
   SELECT @@VERSION AS SqlServerVersion;
   ```

2.

   ```sql
   SELECT DB_NAME() AS CurrentDatabase,
          SUSER_SNAME() AS CurrentLogin;
   ```

3.

   ```sql
   SELECT GreetingId, Message
   FROM dbo.Greeting
   ORDER BY GreetingId;
   ```

4.

   ```sql
   INSERT INTO dbo.Greeting (Message)
   VALUES (N'Practice makes SQL clearer.');

   SELECT GreetingId, Message
   FROM dbo.Greeting
   ORDER BY GreetingId;
   ```

5. SSMS is a client application for connecting to and managing SQL Server. The database engine is the service that stores data and executes SQL requests. They are separate pieces of software.

## Challenge: build a tiny reading list

Create a `dbo.Book` table with an integer identity primary key, a required title up to 150 Unicode characters, and an optional author up to 100 Unicode characters. Insert two books and list them in title order.

### Challenge solution

```sql
CREATE TABLE dbo.Book
(
    BookId int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Book PRIMARY KEY,
    Title nvarchar(150) NOT NULL,
    Author nvarchar(100) NULL
);

INSERT INTO dbo.Book (Title, Author)
VALUES
    (N'The Little Database', N'R. Learner'),
    (N'Query Practice', NULL);

SELECT BookId, Title, Author
FROM dbo.Book
ORDER BY Title;
```

The `NULL` author means that the value is unknown or not supplied; it is different from an empty string. Later chapters explain `NULL` in more depth.

## Chapter checklist

You are ready to continue when you can explain the difference between an engine, database, and client; connect to a practice SQL Server instance; run a `SELECT`; and identify the current database. Keep all exercises in a learning environment.

## Further reading

- [SQL Server tutorials](https://learn.microsoft.com/en-us/sql/sql-server/tutorials-for-sql-server?view=sql-server-ver17)
- [Install SQL Server from the installation wizard](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server-from-the-installation-wizard-setup)
- [Install SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/download-sql-server-management-studio-ssms)
- [Write Transact-SQL statements](https://learn.microsoft.com/en-us/sql/t-sql/tutorial-writing-transact-sql-statements?view=sql-server-ver17)
