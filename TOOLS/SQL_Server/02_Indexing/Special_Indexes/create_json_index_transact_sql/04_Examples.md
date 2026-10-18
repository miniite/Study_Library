---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_json_index_transact_sql/04_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE JSON INDEX (Transact-SQL) - Examples

[← Limitations](<03_Limitations.md>) · [overview ↑](<_index.md>) · section 4/4 of [CREATE JSON INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Creates a JSON index on a specified table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Create a JSON index on a JSON column

The following example creates a table named `docs` that contains a **json** type column, `content`. The example then creates a JSON index, `json_content_index`, on the `content` column. The example creates the **json** index on the entire JSON document or all SQL/JSON paths in the JSON document.

```sql
DROP TABLE IF EXISTS docs;

CREATE TABLE docs
(
    content JSON,
    id INT PRIMARY KEY
);

CREATE JSON INDEX json_content_index
    ON docs (content);
```

### B. Create a JSON index on a JSON column with specific paths

The following example creates a table named `docs` that contains a **json** type column, `content`. The example then creates a JSON index, `json_content_index`, on the `content` column. The example creates the **json** index on specific SQL/JSON paths in the JSON document.  
The example also sets the index FILLFACTOR to `80`.

```sql
DROP TABLE IF EXISTS docs;

CREATE TABLE docs
(
    content JSON,
    id INT PRIMARY KEY
);

CREATE JSON INDEX json_content_index
    ON docs (content)
    FOR ('$.a', '$.b') WITH (FILLFACTOR = 80);
```

### C. JSON index with array search optimization

The following example returns JSON indexes for the table `dbo.Customers`. The JSON index is created with the array search optimization option enabled.

```sql
DROP TABLE IF EXISTS dbo.Customers;

CREATE TABLE dbo.Customers
(
    customer_id INT IDENTITY PRIMARY KEY,
    customer_info JSON NOT NULL
);

CREATE JSON INDEX CustomersJsonIndex
    ON dbo.Customers (customer_info) WITH (OPTIMIZE_FOR_ARRAY_SEARCH = ON);

INSERT INTO dbo.Customers (customer_info)
VALUES ('{"name":"customer1", "email": "customer1@example.com", "phone":["123-456-7890", "234-567-8901"]}');

SELECT object_id,
       index_id,
       optimize_for_array_search
FROM sys.json_indexes AS ji
WHERE object_id = OBJECT_ID('dbo.Customers');
```

## Related content

- [DROP INDEX (Transact-SQL)](<../../Index_DDL_Reference/drop_index_transact_sql/_index.md>)
- [JSON data in SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/json/json-data-sql-server)
- [EVENTDATA (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/eventdata-transact-sql)
- [sys.index_columns (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-index-columns-transact-sql)
- [sys.indexes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql)
