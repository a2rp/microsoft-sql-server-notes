# Chapter 21: Logins, Users, Roles, and Permissions

## Authentication and authorization

Authentication answers who is connecting. Authorization answers what that identity may do.

A SQL Server login is a server-level principal. A database user is a database-level principal mapped to a login or another supported identity. Contained databases and cloud services have additional patterns; follow the design for the target environment.

~~~sql
-- Server-level example; requires administrative permission
CREATE LOGIN AppLogin WITH PASSWORD = 'Use-A-Secret-From-A-Vault-Here';
GO

USE SqlLearning;
GO
CREATE USER AppUser FOR LOGIN AppLogin;
GO
~~~

Never commit real passwords to source control or learning notes. Use a secure secret store and current password policy. The placeholder above is illustrative and must not be reused as a credential.

## Roles and least privilege

A role groups permissions. Prefer built-in or custom roles with only the permissions required for a task.

~~~sql
CREATE ROLE ProductReader;
GRANT SELECT ON OBJECT::inventory.Product TO ProductReader;
ALTER ROLE ProductReader ADD MEMBER AppUser;
~~~

For an application that should call a procedure but not directly read every table, grant EXECUTE on the procedure when the security design allows:

~~~sql
GRANT EXECUTE ON OBJECT::reporting.FindProducts TO AppUser;
~~~

Avoid broad roles such as sysadmin for application accounts. Review both direct and role-derived permissions.

## GRANT, DENY, and REVOKE

- GRANT gives a permission.
- DENY explicitly blocks a permission and can override a grant in many permission checks.
- REVOKE removes a grant or deny statement but does not necessarily grant access.

Permission evaluation can be affected by ownership chaining, schemas, roles, and other principals. Test using the actual application identity.

## Schemas and ownership

Schemas can help organize ownership and permission boundaries. Grant permissions at an appropriate scope: database, schema, object, or column. Prefer least privilege and avoid granting server-level rights when database-level permissions suffice.

## Auditing and credential hygiene

Use individual accounts for people, managed identities or service principals where appropriate for applications, and avoid sharing credentials. Rotate and protect secrets according to organizational policy. Audit privileged access and failed logins using supported platform tools. Remove obsolete users and grants through a reviewed process.

## Exercises

1. Explain authentication versus authorization.
2. What is the difference between a login and a database user?
3. Create a role that can read one practice table.
4. Why should an application login not be sysadmin?
5. What does REVOKE do?

### Answers

1. Authentication verifies identity; authorization checks permitted actions.
2. A login is server-level; a user is database-level and maps an identity into a database.
3.
~~~sql
CREATE ROLE StudentReader;
GRANT SELECT ON OBJECT::dbo.Student TO StudentReader;
~~~
4. A compromised application would gain broad server control and could affect unrelated databases and configuration.
5. It removes an explicit grant or deny. It does not by itself guarantee that the principal has no access through another role or permission.

## Challenge: create a least-privilege reader

In a disposable database, create a role that can read a reporting view but cannot directly read a sensitive base table. Assign a test user, then verify using that user's connection.

### Challenge solution outline

~~~sql
CREATE ROLE CatalogViewReader;
GRANT SELECT ON OBJECT::reporting.PublicCatalog TO CatalogViewReader;
ALTER ROLE CatalogViewReader ADD MEMBER AppUser;
~~~

Test both the allowed view query and a direct base-table query as AppUser. The result depends on view ownership and permission chaining; if the base table remains accessible, review the complete ownership and permission design rather than adding broad DENY statements blindly.

## Further reading

- [Principals](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/principals-database-engine)
- [Database-level roles](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles)
- [GRANT object permissions](https://learn.microsoft.com/en-us/sql/t-sql/statements/grant-object-permissions-transact-sql)
- [Permissions hierarchy](https://learn.microsoft.com/en-us/sql/relational-databases/security/permissions-database-engine)
