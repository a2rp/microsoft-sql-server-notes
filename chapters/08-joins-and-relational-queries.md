# Chapter 08: Joins and Relational Queries

## Why join tables?

Related facts are split across tables to reduce duplication. A join combines rows based on a relationship, often a primary key and foreign key. The examples use Student, Course, and Enrollment from Chapter 02.

## INNER JOIN

INNER JOIN returns rows with matching values on both sides:

~~~sql
SELECT s.StudentName, c.CourseName, e.EnrolledOn
FROM dbo.Enrollment AS e
INNER JOIN dbo.Student AS s ON s.StudentId = e.StudentId
INNER JOIN dbo.Course AS c ON c.CourseId = e.CourseId
ORDER BY s.StudentName, c.CourseName;
~~~

Aliases keep queries readable. Put each relationship in ON. Join keys should have compatible types.

## LEFT JOIN

LEFT JOIN returns every row from the left table plus matching right-side values. When there is no match, right-side columns are NULL.

~~~sql
SELECT s.StudentName, e.CourseId
FROM dbo.Student AS s
LEFT JOIN dbo.Enrollment AS e ON e.StudentId = s.StudentId
ORDER BY s.StudentName;
~~~

Find students with no enrollments by checking a right-side key that cannot be NULL in a real enrollment:

~~~sql
SELECT s.StudentId, s.StudentName
FROM dbo.Student AS s
LEFT JOIN dbo.Enrollment AS e ON e.StudentId = s.StudentId
WHERE e.StudentId IS NULL;
~~~

NOT EXISTS is another clear anti-join pattern.

## ON versus WHERE

The position of a right-side condition matters for an outer join. This keeps every student and matches only course 10 enrollments:

~~~sql
SELECT s.StudentName, e.CourseId
FROM dbo.Student AS s
LEFT JOIN dbo.Enrollment AS e
    ON e.StudentId = s.StudentId
   AND e.CourseId = 10;
~~~

Putting the course condition in WHERE removes rows without that match. Decide whether a condition limits join matches or filters final results.

## Other join forms

- RIGHT JOIN preserves all rows from its right input. Reversing the table order and using LEFT JOIN is often easier to read.
- FULL OUTER JOIN preserves matched and unmatched rows from both inputs.
- CROSS JOIN combines every left row with every right row. Its result count is the product of the input counts, so use deliberately.
- A self-join relates rows in one table, such as employees to managers.

~~~sql
SELECT e.EmployeeName, m.EmployeeName AS ManagerName
FROM dbo.Employee AS e
LEFT JOIN dbo.Employee AS m ON m.EmployeeId = e.ManagerId;
~~~

This example requires a ManagerId column that references EmployeeId.

## Cardinality and duplicates

If one customer has several orders, joining Customers to Orders returns one row per matching order. Customer values repeat; that is expected. Do not add DISTINCT just to hide an incorrect join. Understand whether the relationship is one-to-one, one-to-many, or many-to-many.

Use aggregates when you need summaries rather than detail rows. Verify whether each side can have multiple matches before combining tables.

## Exercises

1. List students with their course names.
2. Show every student, including those without enrollments.
3. Find students who are not enrolled in any course.
4. Explain why a student may appear multiple times in the joined result.
5. What appears in right-side columns when a LEFT JOIN finds no match?

### Answers

1.
~~~sql
SELECT s.StudentName, c.CourseName
FROM dbo.Enrollment AS e
JOIN dbo.Student AS s ON s.StudentId = e.StudentId
JOIN dbo.Course AS c ON c.CourseId = e.CourseId
ORDER BY s.StudentName, c.CourseName;
~~~
2.
~~~sql
SELECT s.StudentName, e.CourseId
FROM dbo.Student AS s
LEFT JOIN dbo.Enrollment AS e ON e.StudentId = s.StudentId
ORDER BY s.StudentName;
~~~
3.
~~~sql
SELECT s.StudentId, s.StudentName
FROM dbo.Student AS s
WHERE NOT EXISTS
(
    SELECT 1 FROM dbo.Enrollment AS e
    WHERE e.StudentId = s.StudentId
);
~~~
4. A student can have several enrollment rows, one for each course. The join returns one row per relationship.
5. SQL Server supplies NULL for right-side columns in unmatched rows.

## Challenge: course roster counts

List every course, including courses with no students, with an enrollment count. Sort by count descending and course name.

### Challenge solution

~~~sql
SELECT c.CourseId, c.CourseName, COUNT(e.StudentId) AS EnrollmentCount
FROM dbo.Course AS c
LEFT JOIN dbo.Enrollment AS e ON e.CourseId = c.CourseId
GROUP BY c.CourseId, c.CourseName
ORDER BY EnrollmentCount DESC, c.CourseName;
~~~

COUNT(e.StudentId) is used instead of COUNT(*) because an outer join creates a placeholder row for a course with zero enrollments. The placeholder's e.StudentId is NULL.

## Chapter checklist

You should understand inner and outer joins, relationship predicates, NULL placeholders, and why one-to-many joins repeat rows.

## Further reading

- [Joins](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins)
- [FROM clause and join syntax](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql)
