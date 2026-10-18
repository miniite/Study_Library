---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/security_cache/03_Security_cache_definition"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/security-cache"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security cache concepts - Security cache definition

[← No cache workflow](<02_No_cache_workflow.md>) · [Known issues →](<04_Known_issues.md>) · section 3/5 of [Security cache concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Discover how the security cache in SQL Server and Azure SQL operates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/security-cache](https://learn.microsoft.com/en-us/sql/relational-databases/security-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The security cache stores permissions for a user or a login for various securable objects in a database or server. One of the benefits is that it speeds up query execution. Before SQL Server executes a query, it checks if the user has the necessary permissions for different database securables, such as schema-level permissions, table-level permissions, and column permissions.

### Security cache objects

To make the workflow explained in the previous section faster, SQL Server caches many different objects inside security caches. Some of the objects that are cached include:

| Token | Description |
| --- | --- |
| `SecContextToken` | The server-wide security context for a principal is held within this structure. It contains a hashtable of user tokens and serves as the starting point or base for all other caches. Includes references to the login token, user token, audit cache, and TokenPerm cache. Additionally, it acts as the base token for a login at the server level. |
| `LoginToken` | Similar to the security context token. Contains details of server-level principals. The login token includes various elements such as SID, login ID, login type, login name, isDisabled status, and server fixed role membership. Additionally, it encompasses special roles at the server level, such as sysadmin and security admin. |
| `UserToken` | This structure is related to database-level principals. It includes details such as username, database roles, SID, default language, default schema, ID, roles, and name. There's one user token per database for a login. |
| `TokenPerm` | Records all permissions for a securable object for a UserToken or SecContextToken. |
| `TokenAudit` | Key is the class and ID of a securable object. The entry is a series of lists containing audit IDs for each auditable operation on an object. Server audit is based on permission checks, detailing each auditable operation a specific user has on a particular object. |
| `TokenAccessResult` | This cache stores query permission check results for individual queries, with one entry per query plan. It's the most important and commonly used cache, as it's the first thing checked during query execution. To prevent ad hoc queries from flooding the cache, it only stores query permission check results if the query is executed three times. |
| `ObjectPerm` | This records all permissions for an object in the database for all users within the database. The difference between TokenPerm and ObjectPerm is that TokenPerm is for a specific user, while ObjectPerm can be for all users in the database. |

### Security cache stores

The tokens are stored inside different cache stores.

| Store | Description |
| --- | --- |
| `TokenAndPermUserStore` | One big store which contains all of the following objects:<br /><br />- `SecContextToken`<br />- `LoginToken`<br />- `UserToken`<br />- `TokenPerm`<br />- `TokenAudit` |
| `SecCtxtACRUserStore` | Access check result (ACR) store. Every login has their own separate security context user store. |
| `ACRUserStore` | Access check result store<br />`<unique id>` - <br />`<db id>`<br />- `<user id>`<br /><br />Every user has individual ACR user store. For example, two logins with five users in two different databases amounts to two `SecCtxtACRUserStore` and 10 different `ACRUserStore`. |
| `ObjectPerm` | One per database `ObjPerm` tokens. All different securables inside the database. |
