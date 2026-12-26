# JSON Functions in SQL Server and Azure SQL: Detailed Reference

Scope: the built-in JSON functions, operators, and objects used with JSON columns in SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. It also maps each item to the DP-800 skills measured (as of March 12, 2026).

Version key used below:
- **2016+**: the original JSON functions (`ISJSON`, `JSON_VALUE`, `JSON_QUERY`, `JSON_MODIFY`, `OPENJSON`, `FOR JSON`)
- **2022+**: construction functions (`JSON_OBJECT`, `JSON_ARRAY`, `JSON_OBJECTAGG`, `JSON_ARRAYAGG`) and type-aware `ISJSON`
- **2025+**: native `json` data type, `JSON_CONTAINS`, JSON indexes, `modify()`, and `RETURNING` in `JSON_VALUE`. Per Microsoft's JSON documentation, these are generally available in SQL Server 2025, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.

Database compatibility level must be 130 or higher for JSON support.

---

## 1. Overview table

| Function | Syntax | Description | Sample | Version |
|---|---|---|---|---|
| `ISJSON` | `ISJSON(expression [, type])` | Returns 1 if the text is valid JSON, 0 if not, NULL if the input is NULL. The optional type checks for an object, array, or scalar | `SELECT ISJSON(N'{"a":1}');` → `1` | 2016+ (type argument 2022+) |
| `JSON_VALUE` | `JSON_VALUE(expression, path [RETURNING type])` | Extracts one scalar (string, number, boolean) as `nvarchar(4000)`, or as a typed value with `RETURNING` | `SELECT JSON_VALUE(@j, '$.customer.name');` → `Asha` | 2016+ (`RETURNING` 2025+) |
| `JSON_QUERY` | `JSON_QUERY(expression, path)` | Extracts an object or array as JSON text | `SELECT JSON_QUERY(@j, '$.items');` → `[{"sku":"A-1",...}]` | 2016+ |
| `JSON_MODIFY` | `JSON_MODIFY(expression, path, newValue)` | Returns a new JSON string with a value set, appended, inserted, or removed | `SELECT JSON_MODIFY(@j, '$.customer.tier', 'platinum');` | 2016+ |
| `OPENJSON` | `OPENJSON(expression [, path]) [WITH (...)]` | Table function that turns JSON into rows. Without `WITH` returns key, value, type. With `WITH` returns typed columns | `SELECT * FROM OPENJSON(@j,'$.items') WITH (sku NVARCHAR(20) '$.sku');` | 2016+ |
| `FOR JSON` | `SELECT ... FOR JSON {AUTO\|PATH} [, options]` | Formats query results as JSON | `SELECT OrderId AS [orderId] FROM dbo.Orders FOR JSON PATH, WITHOUT_ARRAY_WRAPPER;` | 2016+ |
| `JSON_OBJECT` | `JSON_OBJECT('key': value [, ...])` | Builds a JSON object from key/value pairs with correct escaping | `SELECT JSON_OBJECT('id': 1, 'name': 'Asha');` → `{"id":1,"name":"Asha"}` | 2022+ |
| `JSON_ARRAY` | `JSON_ARRAY(value [, ...])` | Builds a JSON array from values | `SELECT JSON_ARRAY('a','b');` → `["a","b"]` | 2022+ |
| `JSON_OBJECTAGG` | `JSON_OBJECTAGG(key : value)` | Aggregate. Builds one object from many rows | `SELECT JSON_OBJECTAGG(sku : qty) FROM dbo.Lines;` → `{"A-1":2,"B-7":1}` | 2022+ |
| `JSON_ARRAYAGG` | `JSON_ARRAYAGG(value)` | Aggregate. Builds one array from many rows | `SELECT JSON_ARRAYAGG(sku) FROM dbo.Lines;` → `["A-1","B-7"]` | 2022+ |
| `JSON_CONTAINS` | `JSON_CONTAINS(target, search_value [, path] [, search_mode])` | Returns 1 if a SQL value or JSON value is found at a path; 0 if not; NULL if an argument is NULL or the path is missing | `SELECT JSON_CONTAINS(@j, 56, '$[*].a');` → `1` | 2025+ |
| `JSON_PATH_EXISTS` | `JSON_PATH_EXISTS(expression, path)` | Returns whether a path exists. Used with JSON indexes for `=` predicates | `WHERE JSON_PATH_EXISTS(Payload, '$.gift') = 1` | 2025+ (verify signature in the reference) |
| `modify()` method | `json_column.modify(path, value)` | Changes a value in a native `json` column in place | `UPDATE t SET Payload.modify('$.customer.tier', 'platinum')` | 2025+ |
| `JSON_QUERY ... WITH ARRAY WRAPPER` | `JSON_QUERY(expr, path WITH ARRAY WRAPPER)` | Wraps a scalar or object result in an array | `SELECT JSON_QUERY(@j, '$.customer' WITH ARRAY WRAPPER);` | 2025+ |
| `CREATE JSON INDEX` | `CREATE JSON INDEX name ON table (json_col) [FOR (path,...)] [WITH (...)]` | Indexes a native `json` column, optionally only for given paths | `CREATE JSON INDEX ix ON dbo.OrderDocs (Payload) FOR ('$.orderId','$.customer');` | 2025+ |

---

## 2. Sample document used in the explanations

```sql
DECLARE @j JSON = N'{
  "orderId": 1001,
  "customer": { "name": "Asha", "tier": "gold" },
  "items": [
    { "sku": "A-1", "qty": 2, "price": 9.50 },
    { "sku": "B-7", "qty": 1, "price": 30.00 }
  ],
  "tags": ["priority", "gift"]
}';
```

The `JSON` type in the declaration works on SQL Server 2025 and Azure SQL. On older versions use `NVARCHAR(MAX)`. Each example below notes where the variable type matters.

---

## 3. Path syntax and strict/lax modes

### 3.1 Path syntax

| Element | Meaning | Example |
|---|---|---|
| `$` | Root of the document | `$` |
| `.name` | Property | `$.customer.name` |
| `"name with space"` | Quoted property name | `$.info."Address Line 1"` |
| `[n]` | Array element, zero-based | `$.items[0].sku` |
| `[last]` | Last array element | `$.items[last]` (check your version) |
| `[*]` | Wildcard over array elements | `$.items[*].qty` (used by `JSON_CONTAINS` and 2025+ path features) |

Paths are case-sensitive and follow JavaScript-like syntax.

### 3.2 Strict and lax modes

Prefix a path with `lax` (default) or `strict`.

| Path (on the sample) | Lax | Strict |
|---|---|---|
| `$` (used with `JSON_VALUE`) | NULL | Error: not a scalar, use `JSON_QUERY` |
| `$.customer.name` | `Asha` | `Asha` |
| `$.customer` (used with `JSON_VALUE`) | NULL | Error: not a scalar |
| `$.tags` (used with `JSON_VALUE`) | NULL | Error: not a scalar |
| `$.tags[0]` | `priority` | `priority` |
| `$.customer.missing` | NULL | Error: property does not exist |

Rules:
- Lax mode returns NULL for missing or non-scalar targets. It is forgiving and suits exploratory queries.
- Strict mode raises an error. Use it when a missing field must be treated as a data problem.
- `OPENJSON ... WITH` also accepts `strict` on individual column paths, for example `id INT 'strict $.id'`.

---

## 4. Function details

### 4.1 `ISJSON`

**Purpose:** validate text before parsing. It is the first guard in any JSON pipeline.

```sql
SELECT ISJSON(@j);                 -- 1
SELECT ISJSON(N'{"a":');           -- 0
SELECT ISJSON(NULL);               -- NULL
SELECT ISJSON(N'[1,2]', ARRAY);    -- 1 (type argument, 2022+)
SELECT ISJSON(N'[1,2]', OBJECT);   -- 0
SELECT ISJSON(N'5', SCALAR);       -- 1
```

Enforce it on a column:
```sql
ALTER TABLE dbo.OrderDocs
ADD CONSTRAINT CK_OrderDocs_Payload CHECK (ISJSON(Payload) = 1);
```

Notes:
- `ISJSON` does not work on `json` columns in a way that adds value, because the native type is always valid. Keep the check for `nvarchar` columns.
- Empty strings are not valid JSON.

### 4.2 `JSON_VALUE`

**Purpose:** return a single scalar from a path.

```sql
SELECT JSON_VALUE(@j, '$.orderId');            -- '1001' (nvarchar)
SELECT JSON_VALUE(@j, '$.customer.name');      -- 'Asha'
SELECT JSON_VALUE(@j, '$.items[1].sku');       -- 'B-7'

-- 2025+: typed result
SELECT JSON_VALUE(@j, '$.orderId' RETURNING INT);   -- 1001 (int)
```

Return value and limits:
- Without `RETURNING`, the result is `nvarchar(4000)` in the input's collation.
- If the value is longer than 4,000 characters, lax mode returns NULL and strict mode raises an error. Use `OPENJSON` for long scalars.
- `RETURNING` is 2025+ and works with the `json` type. Supported types include `int`, `bigint`, `decimal`, `float`, `varchar(max)`, `nvarchar(max)`, `date`, `time`, `datetime2`, and `datetimeoffset`.

Common uses:
```sql
-- Filter
SELECT OrderDocId FROM dbo.OrderDocs
WHERE JSON_VALUE(Payload, '$.customer.tier') = 'gold';

-- Sort
SELECT OrderDocId FROM dbo.OrderDocs
ORDER BY JSON_VALUE(Payload, '$.orderId');

-- Assign to a variable
DECLARE @firstTag NVARCHAR(50) = JSON_VALUE(@j, '$.tags[0]');
```

Gotcha: `JSON_VALUE` returns text, so comparing a number needs a cast or `RETURNING` (2025+). A string `'1001'` compared with `1001` depends on implicit conversion.

### 4.3 `JSON_QUERY`

**Purpose:** return an object or array as JSON text, so it can be passed to another JSON function.

```sql
SELECT JSON_QUERY(@j, '$.items');              -- array text
SELECT JSON_QUERY(@j, '$.customer');           -- object text
SELECT JSON_QUERY(@j, '$.customer.name');      -- NULL (scalar, not allowed)

-- 2025+: wrap a result in an array
SELECT JSON_QUERY(@j, '$.customer' WITH ARRAY WRAPPER);   -- [{"name":"Asha","tier":"gold"}]
```

Use it when:
- A subtree must be re-parsed (`OPENJSON(JSON_QUERY(...))`).
- You insert a fragment into another document with `JSON_MODIFY`.
- You build output with `FOR JSON` and want the object to be nested, not escaped.

### 4.4 `JSON_MODIFY`

**Purpose:** return an updated JSON string. It does not change the input.

```sql
-- Set a value
SELECT JSON_MODIFY(@j, '$.customer.tier', 'platinum');

-- Append to an array
SELECT JSON_MODIFY(@j, 'append $.tags', 'express');

-- Insert an object (wrap with JSON_QUERY)
SELECT JSON_MODIFY(@j, '$.customer.address', JSON_QUERY(N'{"city":"Kochi"}'));

-- Remove a property
SELECT JSON_MODIFY(@j, '$.customer.tier', NULL);
```

Persist the change:
```sql
UPDATE dbo.OrderDocs
SET Payload = JSON_MODIFY(Payload, '$.customer.tier', 'platinum')
WHERE OrderDocId = 1;
```

On a native `json` column (2025+), prefer `modify()`:
```sql
UPDATE dbo.OrderDocsNative
SET Payload.modify('$.customer.tier', 'platinum')
WHERE OrderDocId = 1;
```

### 4.5 `OPENJSON`

**Purpose:** shred JSON into rows. It is the most important JSON function for relational work.

Default form (no `WITH`):
```sql
SELECT [key], value, type FROM OPENJSON(@j, '$.customer');
-- key = 'name', value = 'Asha', type = 1
-- key = 'tier', value = 'gold', type = 1
```

Type codes: 0 null, 1 string, 2 number, 3 true, 4 false, 5 array, 6 object.

Typed form (`WITH`):
```sql
SELECT orderId, sku, qty, price
FROM OPENJSON(@j)
WITH
(
    orderId INT                    '$.orderId',
    items   NVARCHAR(MAX)          '$.items' AS JSON     -- keep the array for a second pass
) AS root
CROSS APPLY OPENJSON(root.items)
WITH
(
    sku   NVARCHAR(20)   '$.sku',
    qty   INT            '$.qty',
    price DECIMAL(10,2)  '$.price'
) AS line;
```

Key points:
- `AS JSON` keeps a nested object or array as JSON text so it can be shredded again.
- Column paths can use `strict`.
- Pair `OPENJSON` with `CROSS APPLY` to join against a table of documents.
- Wrap the call in an inline table-valued function to reuse it (DP-800 "Create table-valued functions").

```sql
CREATE OR ALTER FUNCTION dbo.fn_OrderLines (@Payload NVARCHAR(MAX))
RETURNS TABLE
AS RETURN
(
    SELECT sku, qty, price
    FROM OPENJSON(@Payload, '$.items')
    WITH (sku NVARCHAR(20) '$.sku', qty INT '$.qty', price DECIMAL(10,2) '$.price')
);
```

### 4.6 `FOR JSON`

**Purpose:** produce JSON from relational results. Use it at the end of a query to return an API-ready payload.

```sql
-- PATH: you control the shape. Dots create nested objects.
SELECT o.OrderId AS [orderId], c.Name AS [customer.name], c.Tier AS [customer.tier]
FROM dbo.Orders AS o
JOIN dbo.Customers AS c ON c.CustomerId = o.CustomerId
WHERE o.OrderId = 1001
FOR JSON PATH, WITHOUT_ARRAY_WRAPPER;
-- {"orderId":1001,"customer":{"name":"Asha","tier":"gold"}}

-- AUTO: shape follows table names
SELECT c.CustomerId, c.Name, o.OrderId
FROM dbo.Customers AS c
JOIN dbo.Orders AS o ON o.CustomerId = c.CustomerId
FOR JSON AUTO;
```

Options:

| Option | Effect |
|---|---|
| `PATH` | Shape from aliases |
| `AUTO` | Shape from the FROM clause |
| `ROOT('name')` | Wrap in a named root property |
| `WITHOUT_ARRAY_WRAPPER` | Single object, no `[ ]` |
| `INCLUDE_NULL_VALUES` | Keep NULL properties |

Restriction: `FOR JSON` is not supported on Azure Synapse Analytics (per Microsoft's JSON documentation).

### 4.7 `JSON_OBJECT` and `JSON_ARRAY` (2022+)

**Purpose:** build JSON from values inside a query. Both escape special characters automatically.

```sql
SELECT JSON_OBJECT('orderId': 1001, 'customer': JSON_OBJECT('name': 'Asha'));
-- {"orderId":1001,"customer":{"name":"Asha"}}

SELECT JSON_ARRAY('SQL Server', 'Azure SQL Database', 'SQL Database in Fabric');
-- ["SQL Server","Azure SQL Database","SQL Database in Fabric"]

-- NULL handling: JSON_OBJECT keeps null properties with the NULL ABSENT ON NULL option (verify syntax on your version)
```

Prefer these over string concatenation. Concatenated JSON breaks when a value contains a quote.

### 4.8 `JSON_OBJECTAGG` and `JSON_ARRAYAGG` (2022+)

**Purpose:** aggregate rows into one JSON value.

```sql
-- One object from key/value rows
SELECT JSON_OBJECTAGG(sku : qty)
FROM (VALUES ('A-1', 2), ('B-7', 1)) AS v(sku, qty);
-- {"A-1":2,"B-7":1}

-- One array from rows, grouped per order
SELECT OrderId,
       JSON_ARRAYAGG(sku) AS SkuList
FROM dbo.OrderLines
GROUP BY OrderId;
```

Use `JSON_ARRAYAGG` in a `GROUP BY` to build one document per parent row. It is the set-based alternative to a nested `FOR JSON` subquery.

### 4.9 `JSON_CONTAINS` (2025+)

**Purpose:** test whether a SQL value or a JSON value appears at a path. It can use JSON indexes.

Syntax:
```sql
JSON_CONTAINS(target_expression, search_value_expression [, path_expression] [, search_mode])
```

Arguments:
- `target_expression`: a `json` value, or a string containing JSON
- `search_value_expression`: a SQL scalar. A `json` value is not supported as the search value
- `path_expression`: default `$`. Lax is the default mode
- `search_mode`: `0` (default) equality, `1` LIKE semantics, only for character strings

Return: `1` found, `0` not found, `NULL` if an argument is NULL or the path is not found.

```sql
DECLARE @d JSON = '{"a":1,"b":2,"c":{"d":4,"ce":["dd"]},"d":[1,3,{"df":[89]}, false],"e":null,"f":true}';

SELECT JSON_CONTAINS(@d, 1, '$.a');            -- 1
SELECT JSON_CONTAINS(@d, 'dd', '$.c.ce[*]');   -- 1
SELECT JSON_CONTAINS(@d, 3, '$.d[*]');         -- 1 (value in array)

DECLARE @arr JSON = '[{"a":1},{"b":2},{"c":3},{"a":56}]';
SELECT JSON_CONTAINS(@arr, 56, '$[*].a');      -- 1
```

Matching rules:
- A scalar search value matches an array if any element equals it.
- A JSON array search value matches if each element is contained in some element of the target array.
- A JSON object search value matches if each key/value pair exists in the target object.
- The SQL type of the search value drives the comparison. `JSON_VALUE` always returns text, so the two can behave differently.

Documentation note: the reference page describes `path` as optional in one place and as required in its limitations section. Pass the path explicitly.

### 4.10 `JSON_PATH_EXISTS` (2025+)

**Purpose:** check whether a path exists in a document. Used with JSON indexes for equality predicates.

```sql
SELECT OrderDocId
FROM dbo.OrderDocsNative
WHERE JSON_PATH_EXISTS(Payload, '$.gift') = 1;
```

Verify the exact signature in the reference before using it in production code.

### 4.11 The native `json` type and `modify()` (2025+)

```sql
CREATE TABLE dbo.OrderDocsNative
(
    OrderDocId INT IDENTITY(1,1) PRIMARY KEY,
    Payload    JSON NOT NULL
);

INSERT INTO dbo.OrderDocsNative (Payload) VALUES (@j);
```

Benefits, per Microsoft's JSON documentation:
- Stored in a native binary format, so reads do not re-parse the text
- Individual values can be updated without rewriting the whole document
- Compression-friendly storage
- Existing JSON functions still work and remain the most efficient way to query the type

The `json` type is generally available in SQL Server 2025, Azure SQL Database, SQL database in Fabric, and Azure SQL Managed Instance (SQL Server 2025 or Always-up-to-date update policy).

### 4.12 `CREATE JSON INDEX` (2025+)

Syntax (as documented):
```sql
CREATE JSON INDEX name ON table_name (json_column_name)
  [ FOR ( sql_json_path [ , ...n ] ) ]
  [ WITH ( <json_index_option> [ , ...n ] ) ]
  [ ON { filegroup_name | "default" } ];
```

Example from the documentation pattern:
```sql
CREATE TABLE dbo.docs
(
    id      INT PRIMARY KEY,
    content JSON
);

CREATE JSON INDEX json_content_index
    ON dbo.docs (content)
    FOR ('$.a', '$.b')
    WITH (FILLFACTOR = 80);
```

Key rules:
- The `FOR` paths define what is indexed. The default `$` indexes the whole document. Each path indexes its keys and values recursively, up to 128 levels.
- Paths cannot overlap. `$.a` and `$.a.b` together raise an error.
- The table needs a clustered primary key. The clustering key is limited to 31 columns and under 128 bytes.
- One JSON index per `json` column. Up to 249 JSON indexes per table.
- Not allowed on computed `json` columns, `json` columns in views, table variables, memory-optimized tables, or indexed views.
- Only `ONLINE = OFF`. Create, alter, and drop take a Sch-M lock that blocks user access.
- Changing paths requires dropping and recreating the index.
- Supported predicates: `JSON_PATH_EXISTS` with `=`; `JSON_VALUE` with `=` and range comparisons (not `LIKE` or `IS NULL`); `JSON_CONTAINS`.
- Permissions: `ALTER` on the table, or membership in `sysadmin`, `db_ddladmin`, or `db_owner`.

Because of the Sch-M lock and the no-computed-column rule, a JSON index replaces the older pattern of a persisted computed column plus a B-tree index, but only for native `json` columns. For `nvarchar` columns, keep the persisted computed column approach.

---

## 5. Choosing the right function

| Task | Use |
|---|---|
| Is this text valid JSON? | `ISJSON` |
| Get one value for a filter, sort, or variable | `JSON_VALUE` |
| Get a subtree to pass on | `JSON_QUERY` |
| Change a value in text | `JSON_MODIFY` |
| Change a value in a `json` column | `modify()` |
| Turn an array into rows | `OPENJSON` with `WITH` |
| Turn a row into JSON for an API or LLM | `FOR JSON` or `JSON_OBJECT` |
| Combine many rows into one array or object | `JSON_ARRAYAGG`, `JSON_OBJECTAGG` |
| Test whether a value exists in an array | `JSON_CONTAINS` |
| Speed up filters on a `json` column | `CREATE JSON INDEX` |
| Speed up filters on an `nvarchar` column | Persisted computed column plus index |

---

## 6. DP-800 skills mapping

Skills measured as of March 12, 2026, from Microsoft's DP-800 study guide:

| Domain and subdomain | Skill objective (as published) | Where it is covered here |
|---|---|---|
| Design and develop database solutions (35–40%): Design and implement database objects | Design and implement JSON columns and indexes | Sections 4.11, 4.12, and the persisted computed column in the earlier guide |
| Design and develop: Implement programmability objects | Create scalar functions | Earlier guide, section 3.1 |
| Design and develop: Implement programmability objects | Create table-valued functions | Earlier guide, sections 3.2 and 3.3; section 4.5 (`OPENJSON` wrapped in an iTVF) |
| Design and develop: Write advanced T-SQL code | Write queries that include `JSON_OBJECT`, `JSON_ARRAY`, `JSON_ARRAYAGG`, `JSON_CONTAINS`, `OPENJSON`, and `JSON_VALUE` | Sections 4.2, 4.5, 4.7, 4.8, 4.9 |
| Implement AI capabilities in database solutions (25–30%): Design and implement retrieval-augmented generation (RAG) | Convert structured data to JSON for language model processing | Sections 4.6 (`FOR JSON`) and 4.7 (`JSON_OBJECT`) |

The DP-800 study guide notes that most questions cover GA features, and that some Preview features may appear if commonly used. The JSON features above are GA on the platforms listed.

Exam-focus summary: be able to choose between `JSON_VALUE` and `JSON_QUERY`, write an `OPENJSON ... WITH` query, build JSON from relational data, and explain how a JSON index is created and what it can and cannot do.

---

## 7. Practice questions

1. A column contains `{"tags":["a","b"]}`. What does `JSON_VALUE(col, '$.tags')` return in lax mode, and which function should be used instead?
2. Write `OPENJSON` with `WITH` to return `sku` and `qty` for each element of `$.items`.
3. Why does `JSON_MODIFY(@j, '$.a', @obj)` produce escaped text unless `@obj` is wrapped in `JSON_QUERY`?
4. Which aggregate builds a single array from the rows of a `GROUP BY`?
5. What does `JSON_CONTAINS(@arr, 56, '$[*].a')` return for `@arr = [{"a":1},{"a":56}]`?
6. Name two restrictions on `CREATE JSON INDEX`.
7. Why can a JSON path `$.a` and `$.a.b` not both appear in the `FOR` clause?

<details>
<summary>Answers</summary>

1. NULL in lax mode, because the target is not a scalar. Use `JSON_QUERY`.
2. `SELECT sku, qty FROM OPENJSON(@j, '$.items') WITH (sku NVARCHAR(20) '$.sku', qty INT '$.qty');`
3. Without `JSON_QUERY` the object is inserted as a string, so its quotes are escaped.
4. `JSON_ARRAYAGG`.
5. `1`.
6. Any two of: only `ONLINE = OFF`; needs a clustered primary key; not allowed on computed columns, views, table variables, or memory-optimized tables; paths cannot overlap; one JSON index per column.
7. The paths overlap, and overlapping paths raise an error.

</details>

---

## 8. Sources

- Microsoft Learn, JSON data in SQL Server: https://learn.microsoft.com/en-us/sql/relational-databases/json/json-data-sql-server
- Microsoft Learn, JSON_VALUE: https://learn.microsoft.com/en-us/sql/t-sql/functions/json-value-transact-sql
- Microsoft Learn, JSON_CONTAINS: https://learn.microsoft.com/en-us/sql/t-sql/functions/json-contains-transact-sql
- Microsoft Learn, CREATE JSON INDEX: https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql
- Microsoft Learn, Process JSON data with built-in functions: https://learn.microsoft.com/en-us/training/modules/write-advanced-sql-code/4-json-functions
- DP-800 study guide: https://learn.microsoft.com/credentials/certifications/resources/study-guides/dp-800

Items marked "verify" were not confirmed against the reference page in this research pass.
