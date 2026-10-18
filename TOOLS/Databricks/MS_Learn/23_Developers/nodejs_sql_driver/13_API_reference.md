---
id: "TOOLS/Databricks/MS_Learn/23_Developers/nodejs_sql_driver/13_API_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Node.js - API reference

[← Testing](<12_Testing.md>) · [overview ↑](<_index.md>) · section 13/13 of [Databricks SQL Driver for Node.js](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/13)** - Demonstrates how to use the Databricks SQL Driver for Node.js, a Node.js library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Classes](#classes)
  - [`DBSQLClient` class](#dbsqlclient-class)
    - [Methods](#methods)
      - [`connect` method](#connect-method)
      - [`openSession` method](#opensession-method)
      - [`getClient` method](#getclient-method)
      - [`close` method](#close-method)
  - [`DBSQLSession` class](#dbsqlsession-class)
    - [Methods](#methods)
      - [`executeStatement` method](#executestatement-method)
      - [`close` method](#close-method)
      - [`getId` method](#getid-method)
      - [`getTypeInfo` method](#gettypeinfo-method)
      - [`getCatalogs` method](#getcatalogs-method)
      - [`getSchemas` method](#getschemas-method)
      - [`getTables` method](#gettables-method)
      - [`getFunctions` method](#getfunctions-method)
      - [`getPrimaryKeys` method](#getprimarykeys-method)
      - [`getCrossReference` method](#getcrossreference-method)
  - [`DBSQLOperation` class](#dbsqloperation-class)
    - [Methods](#methods)
      - [`getId` method](#getid-method)
      - [`fetchAll` method](#fetchall-method)
      - [`fetchChunk` method](#fetchchunk-method)
      - [`close` method](#close-method)

### Classes

#### `DBSQLClient` class

Main entry point for interacting with a database.

##### Methods

###### `connect` method

Opens a connection to the database.

| Parameters |
| --- |
| **options** Type: `ConnectionOptions` The set of options used to connect to the database. The `host`, `path`, and other required fields must be populated. See [Authentication](#authentication). The `userAgentEntry` field allows you to provide the User-Agent to include in the HTTP request header for usage tracking. See [Set User-Agent](#user-agent). |

Returns:
`Promise<IDBSQLClient>`

###### `openSession` method

Opens session between DBSQLClient and database.

| Parameters |
| --- |
| **request** Type: `OpenSessionRequest` A set of optional parameters for specifying initial schema and initial catalog Example: `const session = await client.openSession({ initialCatalog: 'catalog' });` |

Returns:
`Promise<IDBSQLSession>`

###### `getClient` method

Returns internal thrift TCLIService.Client object. Must be called after DBSQLClient has connected.

No parameters

Returns `TCLIService.Client`

###### `close` method

Closes the connection to the database and releases all associated resources on the server. Any additional calls to this client will throw error.

No parameters.

No return value.

#### `DBSQLSession` class

DBSQLSessions are primarily used for the execution of statements against the databbase as well as various metadata fetching operations.

##### Methods

###### `executeStatement` method

Executes a statement with the options provided.

| Parameters |
| --- |
| **statement** Type: `str` The statement to be executed. **options** Type: `ExecuteStatementOptions` A set of optional parameters for determining query timeout, max rows for direct results, and whether to run the query asynchronously. By default `maxRows` is set to 10000. If `maxRows` is set to null, the operation will run with the direct results feature off. Example: `const session = await client.openSession({ initialCatalog: 'catalog' });` `` `queryOperation = await session.executeStatement('SELECT "Hello, World!"', { runAsync: true });` |

Returns:
`Promise<IOperation>`

###### `close` method

Closes the session. Must be done after using session.

No parameters.

No return value.

###### `getId` method

Returns the GUID of the session.

No parameters.

Returns:
`str`

###### `getTypeInfo` method

Returns information about supported data types.

| Parameters |
| --- |
| **request** Type: `TypeInfoRequest` Request parameters. |

Returns:
`Promise<IOperation>`

###### `getCatalogs` method

Gets list of catalogs.

| Parameters |
| --- |
| **request** Type: `CatalogsRequest` Request parameters. |

Returns:
`Promise<IOperation>`

###### `getSchemas` method

Gets list of schemas.

| Parameters |
| --- |
| **request** Type: `SchemasRequest` Request parameters. Fields `catalogName` and `schemaName` can be used for filtering purposes. |

Returns:
`Promise<IOperation>`

###### `getTables` method

Gets list of tables.

| Parameters |
| --- |
| **request** Type: `TablesRequest` Request parameters. Fields `catalogName` and `schemaName` and `tableName` can be used for filtering. |

Returns:
`Promise<IOperation>`

###### `getFunctions` method

Gets list of tables.

| Parameters |
| --- |
| **request** Type: `FunctionsRequest` Request parameters. Field `functionName` is required. |

Returns:
`Promise<IOperation>`

###### `getPrimaryKeys` method

Gets list of primary keys.

| Parameters |
| --- |
| **request** Type: `PrimaryKeysRequest` Request parameters. Fields `schemaName` and `tableName` are required. |

Returns:
`Promise<IOperation>`

###### `getCrossReference` method

Gets information about foreign keys between two tables.

| Parameters |
| --- |
| **request** Type: `CrossReferenceRequest` Request parameters. Schema, Parent, and Catalog name must be specified for both tables. |

Returns:
`Promise<IOperation>`

#### `DBSQLOperation` class

DBSQLOperations are created by DBSQLSessions and can be used to fetch the results of statements and check up on their execution. Data is fetched through functions fetchChunk and fetchAll.

##### Methods

###### `getId` method

Returns the GUID of the operation.

No parameters.

Returns:
`str`

###### `fetchAll` method

Waits for operation completion, then fetches all rows from operation.

Parameters: None

Returns:
`Promise<Array<object>>`

###### `fetchChunk` method

Waits for operation completion, then fetches up to a specified number of rows from an operation.

| Parameters |
| --- |
| **options** Type: `FetchOptions` Options used to fetch. Currently, the only option is maxRows, which corresponds to the max number of data objects to be returned in any given array. |

Returns:
`Promise<Array<object>>`

###### `close` method

Closes the operation and releases all associated resources. Must be done after no longer using operation.

No parameters.

No return value.
