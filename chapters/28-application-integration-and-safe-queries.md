# Chapter 28: Application Integration and Safe Queries

## Applications connect through drivers

Applications connect to SQL Server through drivers such as Microsoft.Data.SqlClient for .NET and other supported providers for different languages. A driver manages connections, parameters, commands, result readers, and transactions.

Use a connection string from secure configuration. Do not hard-code passwords in source code or commit them. Prefer managed identity or an approved secret store where supported.

## Parameterized queries

Never build a query by concatenating user input:

~~~text
"SELECT ... WHERE Email = '" + userInput + "'"
~~~

Instead, send a parameter with an explicit type and value. In .NET with Microsoft.Data.SqlClient:

~~~csharp
using Microsoft.Data.SqlClient;
using System.Data;

await using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();

const string sql =
    "SELECT CustomerId, CustomerName FROM sales.Customer WHERE Email = @Email;";

await using var command = new SqlCommand(sql, connection);
command.Parameters.Add("@Email", SqlDbType.NVarChar, 254).Value = email;

await using var reader = await command.ExecuteReaderAsync();
while (await reader.ReadAsync())
{
    Console.WriteLine(reader.GetString(1));
}
~~~

Use parameter types and sizes that match the database columns. Parameters protect values, but cannot substitute table or column names. For dynamic identifiers, allowlist choices and safely quote them.

## Connection management

Open a connection for the unit of work and dispose it promptly. Connection pooling typically reuses physical connections behind short-lived logical connections. Do not keep a connection open while waiting for user input or performing unrelated network calls.

Handle transient connection failures according to the driver and platform guidance. Retries should be bounded and safe; do not retry a non-idempotent payment or insert blindly.

## Transactions in application code

Use a database transaction when multiple statements must succeed or fail together. Keep it short, use consistent access order where practical, and roll back on failure.

~~~csharp
await using var transaction = await connection.BeginTransactionAsync();
try
{
    // Create command objects, assign connection and transaction,
    // execute related changes, then:
    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}
~~~

This is a pattern sketch; actual APIs and exception handling depend on the driver version and application design.

## Result handling

Read only the columns needed. Check for NULL before reading nullable values. Use async APIs in asynchronous application paths and avoid loading an unbounded result set into memory.

## Security checklist

- Use parameterized statements.
- Use least-privileged database identities.
- Store secrets securely and rotate them under policy.
- Encrypt connections according to the server and organizational requirements.
- Avoid logging passwords, tokens, or sensitive query values.
- Validate authorization in the application and database where appropriate.
- Keep driver packages supported and patched.

## Exercises

1. Why is string concatenation unsafe for SQL values?
2. Can a parameter stand in for a table name?
3. Why should a connection be disposed promptly?
4. When should an application use a transaction?
5. Name two ways to protect database credentials.

### Answers

1. Input may be interpreted as SQL syntax, creating injection vulnerabilities and query errors.
2. No. Parameters represent values, not identifiers. Use a strict allowlist for dynamic identifiers.
3. It returns the logical connection to the pool and avoids holding scarce resources unnecessarily.
4. When multiple related changes must commit or roll back atomically.
5. Use a managed identity or secure secret store; avoid hard-coding credentials and committing them.

## Challenge: secure customer lookup

Write an application method that looks up a customer by email using a typed parameter and returns only the identifier and display name. Include null handling and disposal.

### Challenge solution sketch

Use a parameterized command such as:

~~~sql
SELECT CustomerId, CustomerName
FROM sales.Customer
WHERE Email = @Email;
~~~

In the application, define @Email as nvarchar(254), assign the input as a value, open the connection only for the call, handle zero or one expected result, check nullable columns before reading, and dispose the reader, command, and connection even when an exception occurs.

## Further reading

- [Microsoft.Data.SqlClient](https://learn.microsoft.com/en-us/sql/connect/ado-net/introduction-microsoft-data-sqlclient-namespace)
- [SQL injection](https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-injection)
- [ADO.NET commands and parameters](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/commands-and-parameters)
