# Chapter 20: JSON and XML Data

## JSON in SQL Server

Many SQL Server deployments store JSON text in nvarchar columns and use built-in functions to read and create JSON. Feature availability and limits can depend on SQL Server version. Validate JSON at the boundary and check the current documentation for your target release.

~~~sql
DECLARE @Document nvarchar(max) =
N'{"orderId":42,"customer":{"name":"Mina"},"tags":["new","priority"]}';

SELECT
    ISJSON(@Document) AS IsValidJson,
    JSON_VALUE(@Document, '$.customer.name') AS CustomerName;
~~~

ISJSON checks whether text is valid JSON. JSON_VALUE extracts a scalar. JSON_QUERY extracts an object or array.

~~~sql
SELECT
    JSON_QUERY(@Document, '$.tags') AS TagsArray,
    JSON_VALUE(@Document, '$.orderId') AS OrderIdText;
~~~

JSON_VALUE returns a text value for a scalar; convert it deliberately if a numeric type is needed.

## Parse arrays and objects with OPENJSON

OPENJSON turns JSON into rows. The default form returns key, value, and type columns. Use WITH to define a typed shape:

~~~sql
DECLARE @Items nvarchar(max) =
N'[{"sku":"PEN-BLUE","quantity":2},{"sku":"NOTE-A5","quantity":1}]';

SELECT Sku, Quantity
FROM OPENJSON(@Items)
WITH
(
    Sku varchar(30) '$.sku',
    Quantity int '$.quantity'
);
~~~

Use typed columns and validate required values. Do not assume that input JSON is trustworthy merely because it parses.

## Return query results as JSON

FOR JSON PATH serializes a query result as JSON:

~~~sql
SELECT ProductId, Sku, ProductName, UnitPrice
FROM inventory.Product
WHERE IsActive = 1
ORDER BY ProductName
FOR JSON PATH, ROOT('products');
~~~

JSON output is useful for application APIs, but applications should still handle encoding, nulls, and schema expectations deliberately.

## XML basics

SQL Server has an xml data type and XQuery methods. XML is useful when a contract or integration specifically uses XML. Define schemas and validation when required by the application.

~~~sql
DECLARE @Xml xml =
N'<order id="42"><item sku="PEN-BLUE" quantity="2" /></order>';

SELECT @Xml.value('(/order/@id)[1]', 'int') AS OrderId,
       @Xml.value('(/order/item/@sku)[1]', 'varchar(30)') AS Sku;
~~~

The [1] indicates the XQuery expression is expected to return one value. XML methods have their own rules; test with optional nodes and namespaces.

## Choosing JSON, XML, or relational columns

Keep frequently filtered, joined, constrained, or updated facts in relational columns when practical. JSON or XML can be appropriate for flexible attributes or document exchange, but indexing and validation require additional design. Avoid putting an entire relational model into one opaque document without a clear use case.

## Exercises

1. Check whether a JSON string is valid.
2. Extract a scalar order ID from JSON.
3. Parse an array of product codes and quantities into rows.
4. Serialize active products as JSON.
5. Give one reason not to store every field in one JSON document.

### Answers

1.
~~~sql
SELECT ISJSON(N'{"ok":true}') AS IsValid;
~~~
2.
~~~sql
DECLARE @Json nvarchar(max) = N'{"orderId":42}';
SELECT TRY_CONVERT(int, JSON_VALUE(@Json, '$.orderId')) AS OrderId;
~~~
3.
~~~sql
DECLARE @JsonArray nvarchar(max) =
N'[{"code":"A","qty":2},{"code":"B","qty":3}]';

SELECT Code, Qty
FROM OPENJSON(@JsonArray)
WITH (Code varchar(20) '$.code', Qty int '$.qty');
~~~
4.
~~~sql
SELECT ProductId, ProductName
FROM inventory.Product
WHERE IsActive = 1
FOR JSON PATH;
~~~
5. Frequently queried facts may need constraints, joins, indexes, or independent updates. Keeping them relational can make those rules clearer and more efficient.

## Challenge: validate and import a small JSON list

Parse a JSON array of SKU and quantity values. Reject invalid JSON before parsing, then return typed rows. In production, also validate positive quantities and whether each SKU exists.

### Challenge solution

~~~sql
DECLARE @Payload nvarchar(max) =
N'[{"sku":"PEN-BLUE","quantity":2},{"sku":"NOTE-A5","quantity":1}]';

IF ISJSON(@Payload) <> 1
    THROW 50050, 'Payload must be valid JSON.', 1;

SELECT Sku, Quantity
FROM OPENJSON(@Payload)
WITH
(
    Sku varchar(30) '$.sku',
    Quantity int '$.quantity'
)
WHERE Sku IS NOT NULL
  AND Quantity > 0;
~~~

## Further reading

- [JSON data in SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/json/json-data-sql-server)
- [ISJSON](https://learn.microsoft.com/en-us/sql/t-sql/functions/isjson-transact-sql)
- [OPENJSON](https://learn.microsoft.com/en-us/sql/t-sql/functions/openjson-transact-sql)
- [XML data type methods](https://learn.microsoft.com/en-us/sql/t-sql/xml/xml-data-type-methods)
