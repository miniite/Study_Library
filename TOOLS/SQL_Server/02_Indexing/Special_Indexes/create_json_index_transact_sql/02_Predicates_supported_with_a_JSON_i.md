---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_json_index_transact_sql/02_Predicates_supported_with_a_JSON_i"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE JSON INDEX (Transact-SQL) - Predicates supported with a JSON index

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Limitations →](<03_Limitations.md>) · section 2/4 of [CREATE JSON INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Creates a JSON index on a specified table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Searching operations on JSON documents contained in a **json** column in a table can be optimized if a JSON index exists on the **json** column. The JSON index is used in queries with various JSON function-based expressions.

The following examples use the `Sales.SalesOrderHeader` table in the `AdventureWorks2025` database with a **json** column called `Info`. The `Info` column is created as a **json** type. A JSON index is also created on the `Info` column with default settings. The following code sample shows the `CREATE JSON INDEX` statement:

```sql
CREATE JSON INDEX sales_info_idx
    ON Sales.SalesOrderHeader (Info);
```

For the sample search expressions, use the following JSON documents as data:

| SalesOrderNumber | Info |
| --- | --- |
| `437` | `{"Customer":{"Name":"Kelsey Raje","ID":16517,"Type":"IN"},"Order":{"ID":43710,"Number":"SO43710","CreationDate":"2011-06-02T00:00:00","TotalDue":3953.9884}}` |
| `643` | `{"Customer":{"Name":"Aaron Campbell","ID":16167,"Type":"IN"},"Order":{"ID":64304,"Number":"SO64304","CreationDate":"2014-01-16T00:00:00","TotalDue":36.0230, "IsProcessed": true}}` |

### JSON_PATH_EXISTS function

Use the [JSON_PATH_EXISTS](https://learn.microsoft.com/en-us/sql/t-sql/functions/json-path-exists-transact-sql) function to test if a specified SQL/JSON path exists in a JSON document.

This query demonstrates `JSON_PATH_EXISTS` on a **json** column that can be optimized using a JSON index:

```sql
SELECT COUNT(*)
FROM Sales.SalesOrderHeader
WHERE JSON_PATH_EXISTS(Info, '$.Order.IsProcessed') = 1;
```

JSON index is supported with `JSON_PATH_EXISTS` predicate and the following operators:

- Comparison operators (`=`)
- `IS [NOT] NULL` predicate (Not currently supported)

### JSON_VALUE function

Use the [JSON_VALUE](https://learn.microsoft.com/en-us/sql/t-sql/functions/json-value-transact-sql) to extract the JSON text / scalar value in a specified SQL/JSON path in a JSON document. The following queries show how a `JSON_VALUE` expression on a **json** column can be optimized using a JSON index.

- Equality search for a JSON string in an object property:

  ```sql
  SELECT COUNT(*)
  FROM Sales.SalesOrderHeader
  WHERE JSON_VALUE(Info, '$.Customer.Type') = 'IN';
  ```

- Equality search for a JSON number in an object property after converting the value to an **int** data type:

  ```sql
  SELECT *
  FROM Sales.SalesOrderHeader
  WHERE JSON_VALUE(Info, '$.Customer.ID' RETURNING INT) = 16167;
  ```

- Range search for a JSON number in an object property after converting the value to an **int** data type:

  ```sql
  SELECT *
  FROM Sales.SalesOrderHeader
  WHERE JSON_VALUE(Info, '$.Customer.ID' RETURNING INT) IN (16167, 16517);
  ```

- Range search for a JSON number in an object property after converting the value to a **decimal** data type:

  ```sql
  SELECT *
  FROM Sales.SalesOrderHeader
  WHERE JSON_VALUE(Info, '$.Order.TotalDue RETURNING decimal(20, 4)) BETWEEN 1000 and 2000;
  ```

The JSON index is supported with a `JSON_VALUE` predicate, and the following operators:

- Comparison operators (`=`)
- `LIKE` predicate (not currently supported)
- `IS [NOT] NULL` predicate (not currently supported)

### JSON_CONTAINS function

The [JSON_CONTAINS](https://learn.microsoft.com/en-us/sql/t-sql/functions/json-contains-transact-sql) function supports easy searching of JSON values in a JSON document that can use a JSON index if present on a **json** column.

This function can be used to test if a JSON scalar value, object, or array is contained in the specified SQL/JSON path in a JSON document. The search values specified as SQL scalar types are converted per existing SQL/JSON type conversions.

## Requirement

A clustering key is required on the table that contains the JSON column. An error is raised if the clustering key is absent. The clustering key is limited to 31 columns and the maximum size of the index key should be less than 128 bytes.

## Permissions

The user must have `ALTER` permission on the table, or be a member of the **sysadmin** fixed server role, or the **db_ddladmin** and **db_owner** fixed database roles.
