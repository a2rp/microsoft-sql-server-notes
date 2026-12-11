# Chapter 02: Relational Database and SQL Foundations

## Why databases use tables

A relational database organizes information into tables. A table has columns that describe values and rows that represent individual records. For example, a Customer table can store one row per customer.

| CustomerId | Name | City |
| ---: | --- | --- |
| 101 | Asha | Jaipur |
| 102 | Ravi | Pune |

Tables are not spreadsheets: columns have defined types, constraints protect data quality, and SQL Server manages concurrent access.

## Rows, columns, and data types

A column has a name and data type. A row holds one set of values. Common SQL Server types include:

- int for whole numbers, bigint for larger whole numbers.
- decimal(p, s) for exact decimals such as prices. p is total digits and s is digits after the decimal point.
- date for a calendar date and datetime2 for date plus time.
- bit for 0, 1, or NULL.
- varchar(n) for non-Unicode text where the selected code page is suitable.
- nvarchar(n) for Unicode text. Prefix Unicode string literals with N, for example N'नमस्ते'.

Choose types to match the meaning and expected range of data. Avoid storing dates or numbers as text just because they look readable.

~~~sql
CREATE TABLE dbo.Customer
(
    CustomerId int NOT NULL,
    Name nvarchar(100) NOT NULL,
    City nvarchar(80) NULL,
    IsActive bit NOT NULL,
    CreditLimit decimal(12, 2) NOT NULL,
    JoinedOn date NOT NULL
);
~~~

NOT NULL means every row must provide a value. NULL means the value can be absent or unknown. NULL is not zero, an empty string, or the word "NULL".

## Keys and relationships

A primary key identifies each row and must be unique and non-null. A foreign key points to a key in another table, keeping relationships consistent.

~~~sql
CREATE TABLE dbo.Department
(
    DepartmentId int NOT NULL
        CONSTRAINT PK_Department PRIMARY KEY,
    DepartmentName nvarchar(80) NOT NULL
        CONSTRAINT UQ_Department_DepartmentName UNIQUE
);

CREATE TABLE dbo.Employee
(
    EmployeeId int NOT NULL
        CONSTRAINT PK_Employee PRIMARY KEY,
    EmployeeName nvarchar(100) NOT NULL,
    DepartmentId int NULL,
    CONSTRAINT FK_Employee_Department
        FOREIGN KEY (DepartmentId)
        REFERENCES dbo.Department (DepartmentId)
);
~~~

An employee can have no department because the foreign key column is nullable. When it is not NULL, it must match a department row. Constraints make the database reject invalid relationships.

## SQL statement groups

These labels describe groups of statements:

- DQL: querying data, commonly SELECT.
- DML: changing rows, such as INSERT, UPDATE, and DELETE.
- DDL: defining objects, such as CREATE TABLE and ALTER TABLE.
- DCL: managing access, such as GRANT and REVOKE.
- TCL: transaction control, such as BEGIN TRANSACTION, COMMIT, and ROLLBACK.

Teams and documentation may group these terms differently. Learn the statements and behavior rather than relying only on labels.

## A complete small example

Run this in the SqlLearning database from Chapter 01. This reset script removes only these practice tables. Do not run it against data you need.

~~~sql
IF OBJECT_ID(N'dbo.Enrollment', N'U') IS NOT NULL DROP TABLE dbo.Enrollment;
IF OBJECT_ID(N'dbo.Course', N'U') IS NOT NULL DROP TABLE dbo.Course;
IF OBJECT_ID(N'dbo.Student', N'U') IS NOT NULL DROP TABLE dbo.Student;
GO

CREATE TABLE dbo.Student
(
    StudentId int NOT NULL CONSTRAINT PK_Student PRIMARY KEY,
    StudentName nvarchar(80) NOT NULL,
    Email nvarchar(254) NULL
);

CREATE TABLE dbo.Course
(
    CourseId int NOT NULL CONSTRAINT PK_Course PRIMARY KEY,
    CourseName nvarchar(100) NOT NULL,
    Fee decimal(8, 2) NOT NULL
);

CREATE TABLE dbo.Enrollment
(
    StudentId int NOT NULL,
    CourseId int NOT NULL,
    EnrolledOn date NOT NULL,
    CONSTRAINT PK_Enrollment PRIMARY KEY (StudentId, CourseId),
    CONSTRAINT FK_Enrollment_Student FOREIGN KEY (StudentId)
        REFERENCES dbo.Student (StudentId),
    CONSTRAINT FK_Enrollment_Course FOREIGN KEY (CourseId)
        REFERENCES dbo.Course (CourseId)
);
GO

INSERT INTO dbo.Student (StudentId, StudentName, Email)
VALUES (1, N'Mina Shah', N'mina@example.test'),
       (2, N'Kabir Das', NULL);

INSERT INTO dbo.Course (CourseId, CourseName, Fee)
VALUES (10, N'SQL Basics', 0.00),
       (20, N'Data Modeling', 499.00);

INSERT INTO dbo.Enrollment (StudentId, CourseId, EnrolledOn)
VALUES (1, 10, '2026-01-05'),
       (1, 20, '2026-01-08'),
       (2, 10, '2026-01-09');
GO

SELECT StudentId, StudentName, Email FROM dbo.Student;
~~~

Enrollment is a bridge between students and courses. Its composite primary key (StudentId, CourseId) prevents the same student enrolling in the same course twice. Each foreign key protects one side of the relationship.

## How SQL statements are shaped

SQL keywords are commonly uppercase for readability, although SQL Server usually treats keywords case-insensitively. Object-name case sensitivity depends on collation. Qualify tables with their schema, such as dbo.Student.

~~~sql
SELECT CourseName, Fee
FROM dbo.Course;
~~~

Before changing rows, inspect the target with a SELECT using the same filter:

~~~sql
SELECT StudentId, StudentName
FROM dbo.Student
WHERE StudentId = 2;

UPDATE dbo.Student
SET Email = N'kabir@example.test'
WHERE StudentId = 2;
~~~

## Understanding NULL

Comparisons with NULL do not behave like comparisons with ordinary values. Use IS NULL or IS NOT NULL, not = NULL.

~~~sql
SELECT StudentId, StudentName
FROM dbo.Student
WHERE Email IS NULL;
~~~

A condition can evaluate to true, false, or unknown. WHERE keeps only rows for which the condition is true.

## Exercises

Use the sample tables above.

1. Identify the primary key in each table.
2. Which Enrollment columns are foreign keys?
3. Find students whose email is missing.
4. Insert a student with ID 3 and no email.
5. Try adding an enrollment for a nonexistent student. Why is it rejected?
6. Explain why decimal(8, 2) is a better money example than float.

### Exercise answers

1. Student.StudentId, Course.CourseId, and the pair (Enrollment.StudentId, Enrollment.CourseId).
2. Enrollment.StudentId references Student.StudentId; Enrollment.CourseId references Course.CourseId.
3.
~~~sql
SELECT StudentId, StudentName
FROM dbo.Student
WHERE Email IS NULL;
~~~
4.
~~~sql
INSERT INTO dbo.Student (StudentId, StudentName, Email)
VALUES (3, N'Leena Rao', NULL);
~~~
5. The foreign key requires a matching Student row, so SQL Server rejects the invalid relationship. Test in a learning database and roll back afterward if an error leaves a transaction open.
6. decimal stores a defined number of decimal digits exactly. Floating-point types are approximate and may produce rounding differences.

## Challenge: add a classroom

Add a Room table with an integer key and required name. Add a nullable RoomId foreign key to Course, create two rooms, assign one course, and list courses with their room identifier.

### Challenge solution

~~~sql
CREATE TABLE dbo.Room
(
    RoomId int NOT NULL CONSTRAINT PK_Room PRIMARY KEY,
    RoomName nvarchar(50) NOT NULL
);

ALTER TABLE dbo.Course ADD RoomId int NULL;

ALTER TABLE dbo.Course
ADD CONSTRAINT FK_Course_Room
FOREIGN KEY (RoomId) REFERENCES dbo.Room (RoomId);

INSERT INTO dbo.Room (RoomId, RoomName)
VALUES (1, N'North Lab'), (2, N'Online');

UPDATE dbo.Course SET RoomId = 1 WHERE CourseId = 10;

SELECT CourseId, CourseName, RoomId
FROM dbo.Course
ORDER BY CourseId;
~~~

## Chapter checklist

You should be able to describe rows, columns, data types, primary keys, foreign keys, and nullable values, and explain how constraints prevent invalid data.

## Further reading

- [Data types (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql)
- [Primary and foreign key constraints](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints)
- [Unique and check constraints](https://learn.microsoft.com/en-us/sql/relational-databases/tables/unique-constraints-and-check-constraints)
