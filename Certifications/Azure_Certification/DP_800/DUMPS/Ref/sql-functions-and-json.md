# SQL Server and Azure SQL: Functions and JSON

This guide covers T-SQL functions (built-in, scalar, inline table-valued, multi-statement table-valued) and the JSON features that work with them in SQL Server and Azure SQL Database. Version notes are included where a feature depends on the release. Check your target version before relying on a feature.

---

## 1. Function types at a glance

| Type | Returns | Typical use | Performance notes |
|---|---|---|---|
| Built-in scalar (e.g. `LEN`, `DATEADD`) | One value | Anywhere an expression is allowed | Fastest, always available |
| Scalar UDF | One value | Reusable calculations | Historically slow when called row by row. Inlined since SQL Server 2019 when eligible |
| Inline table-valued function (iTVF) | A table | Parameterised views | Expanded into the calling query like a view. Preferred TVF form |
| Multi-statement TVF (MSTVF) | A table built by multiple statements | Logic that needs several steps | Optimizer cannot see the row count. Often causes poor plans |
| CLR function | Scalar or table | .NET logic, regex, complex parsing | Needs CLR enabled. Not available in Azure SQL Database |

Rule of thumb: use built-ins first, then an iTVF, then a scalar UDF only when a single value is truly needed. Avoid MSTVFs for large sets.

---

## 2. Built-in function families

**String**
- `CONCAT`, `CONCAT_WS`, `STRING_AGG` (aggregate, 2017+), `STRING_SPLIT` (2016+; `ordinal` column added in 2022+)
- `TRIM`, `LTRIM`, `RTRIM`, `LEFT`, `RIGHT`, `SUBSTRING`, `CHARINDEX`, `PATINDEX`, `REPLACE`, `STRING_ESCAPE`
- `TRANSLATE` (2017+), `FORMAT` (slow on large sets; prefer `CONVERT` or `FORMATMESSAGE` where possible)

**Date and time**
- `GETDATE`, `SYSDATETIME`, `SYSUTCDATETIME`, `DATEADD`, `DATEDIFF`, `DATEDIFF_BIG`, `EOMONTH`
- `DATETRUNC`, `DATE_BUCKET` (2022+ and Azure SQL)

**Conversion and logic**
- `CAST`, `CONVERT`, `TRY_CAST`, `TRY_CONVERT`, `PARSE`, `TRY_PARSE`
- `ISNULL`, `COALESCE`, `NULLIF`, `IIF`, `CHOOSE`
- `GREATEST`, `LEAST` (2022+ and Azure SQL)

**Ranking and windowing**
- `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`
- Aggregates used with `OVER (...)`: `SUM`, `AVG`, `COUNT`, `MIN`, `MAX`

**JSON** (covered in section 6)
- `ISJSON`, `JSON_VALUE`, `JSON_QUERY`, `JSON_MODIFY`, `OPENJSON`, `JSON_OBJECT`, `JSON_ARRAY`, `JSON_OBJECTAGG`, `JSON_ARRAYAGG`

**Metadata and system**
- `OBJECT_ID`, `OBJECT_NAME`, `SCHEMA_NAME`, `COL_LENGTH`, `TYPEPROPERTY`, `SERVERPROPERTY`, `DB_NAME`, `SUSER_SNAME`, `SESSION_CONTEXT`

---

## 3. User-defined functions (UDFs)

### 3.1 Scalar UDF

```sql
CREATE OR ALTER FUNCTION dbo.fn_GrossAmount
(
    @NetAmount DECIMAL(12,2),
    @TaxRate   DECIMAL(5,4)
)
RETURNS DECIMAL(12,2)
WITH SCHEMABINDING                 -- binds to referenced objects; required for indexed computed columns
AS
BEGIN
    RETURN @NetAmount * (1 + @TaxRate);
END;
GO

SELECT dbo.fn_GrossAmount(100.00, 0.1800);   -- always call with the schema name
```

Key points:
- Always call with a two-part name (`dbo.fn_...`). Otherwise the plan cache cannot reuse the plan and lookups get slower.
- `SCHEMABINDING` prevents dropping or changing referenced tables and columns. It is also needed for a function used in a persisted computed column or index.
- Functions cannot change database state. They cannot run `INSERT`, `UPDATE`, `DELETE`, or `MERGE` against permanent tables, call stored procedures, use `TRY...CATCH`, or return output parameters.
- Functions can be used in `SELECT`, `WHERE`, `JOIN`, `CHECK`, `DEFAULT`, and computed-column expressions.

### 3.2 Inline table-valued function (iTVF)

```sql
CREATE OR ALTER FUNCTION dbo.fn_OrdersByCustomer
(
    @CustomerId INT
)
RETURNS TABLE
AS
RETURN
(
    SELECT OrderId, OrderDate, TotalAmount
    FROM dbo.Orders
    WHERE CustomerId = @CustomerId
);
GO

SELECT * FROM dbo.fn_OrdersByCustomer(42);

-- Use per row with APPLY
SELECT c.CustomerId, o.OrderId, o.TotalAmount
FROM dbo.Customers AS c
CROSS APPLY dbo.fn_OrdersByCustomer(c.CustomerId) AS o;
```

Why iTVFs are preferred:
- The body is a single `SELECT`, so the optimizer expands it into the outer query. It gets real cardinality estimates and can use indexes.
- They work like parameterised views.

### 3.3 Multi-statement table-valued function (MSTVF)

```sql
CREATE OR ALTER FUNCTION dbo.fn_TopCustomers (@N INT)
RETURNS @result TABLE
(
    CustomerId INT PRIMARY KEY,
    Total      DECIMAL(18,2) NOT NULL
)
AS
BEGIN
    INSERT INTO @result (CustomerId, Total)
    SELECT TOP (@N) CustomerId, SUM(TotalAmount)
    FROM dbo.Orders
    GROUP BY CustomerId
    ORDER BY SUM(TotalAmount) DESC;

    RETURN;
END;
GO
```

Drawbacks:
- The optimizer does not know the row count. Older versions assumed one row, and newer versions use a fixed estimate. Interleaved execution (SQL Server 2017+ and Azure SQL) and deferred compilation improve this but do not remove it.
- Joins against MSTVFs often pick nested loops over the wrong data size.
- Fix by rewriting as an iTVF where possible, or by materialising into a temp table and joining that, which gets statistics.

### 3.4 Scalar UDF inlining (SQL Server 2019+ and Azure SQL)

When the database is at compatibility level 150 or higher, SQL Server can turn eligible scalar UDFs into set-based expressions. This removes the per-row function call.

Things that block inlining (non-exhaustive):
- Loops, cursors, or `TRY...CATCH` in the body
- Table variables or temp tables inside the function
- Some non-deterministic built-ins (for example `NEWID`, `RAND`)
- Certain system functions and dynamic `EXEC`
- Calling another UDF that is not itself inlineable

To check:
```sql
-- Inlineability (SQL Server 2019+)
SELECT OBJECT_NAME(object_id) AS function_name, is_inlineable
FROM sys.sql_modules
WHERE object_id = OBJECT_ID('dbo.fn_GrossAmount');

-- Runtime cost of scalar UDFs (SQL Server 2016+)
SELECT OBJECT_NAME(object_id) AS function_name, execution_count, total_elapsed_time
FROM sys.dm_exec_function_stats;
```

### 3.5 Refactoring guidance

| Problem | Fix |
|---|---|
| Scalar UDF runs on every row of a large query | Rewrite as an iTVF with `CROSS APPLY`, or as a `CASE` or expression |
| Scalar UDF blocks parallelism (older versions) | Upgrade compatibility level, or inline the expression |
| MSTVF gives bad plans | Convert to iTVF, or load into a temp table with an index |
| UDF used in a `WHERE` on a big table | Ensure the predicate is SARGable. Do not wrap the indexed column in a function call |

---

## 4. Calling functions correctly

- Use `dbo.` (or your schema) on every call.
- Use `CROSS APPLY` to call a table function once per outer row. Use `OUTER APPLY` to keep outer rows that return no inner rows.
- Put parameters in a form that matches the column type so the index can still be used (avoid implicit conversion).
- Check actual plans with `SET STATISTICS IO ON` and the execution plan viewer. Look for scalar UDF operators and warnings about implicit conversions.

---

## 5. Permissions and deployment

- `EXECUTE` on a function is granted with `GRANT EXECUTE ON dbo.fn_name TO role;`. Inline and multi-statement table-valued functions need `SELECT` on the function as well in some scenarios. Test with a non-admin account.
- Use `CREATE OR ALTER` in source-controlled scripts so deployments are idempotent.
- With `SCHEMABINDING`, you must drop or alter dependent objects before changing the referenced table. Plan migrations accordingly.
- Azure SQL Database supports the same T-SQL functions. CLR functions are not supported there.

---

## 6. JSON in SQL Server and Azure SQL

JSON is stored as text (`NVARCHAR(MAX)`, `VARCHAR`, or the native `json` type where available). Functions read and write it. There is no separate JSON data type in older versions, so validate with `ISJSON`.

### 6.1 Sample document used below

```sql
DECLARE @j NVARCHAR(MAX) = N'{
  "orderId": 1001,
  "customer": { "name": "Asha", "tier": "gold" },
  "items": [
    { "sku": "A-1", "qty": 2, "price": 9.50 },
    { "sku": "B-7", "qty": 1, "price": 30.00 }
  ],
  "tags": ["priority", "gift"]
}';
```

### 6.2 Validation: `ISJSON`

```sql
SELECT ISJSON(@j);                    -- 1 = valid, 0 = invalid, NULL if input is NULL
SELECT ISJSON(@j, OBJECT);            -- type-specific check (2022+ and Azure SQL)
SELECT ISJSON(@j, ARRAY);
SELECT ISJSON(N'5', SCALAR);
```

Enforce validity on a column:
```sql
ALTER TABLE dbo.OrderDocs
ADD CONSTRAINT CK_OrderDocs_Payload_IsJson CHECK (ISJSON(Payload) = 1);
```

### 6.3 Scalar extraction: `JSON_VALUE` and `JSON_QUERY`

| Function | Returns | Use it for |
|---|---|---|
| `JSON_VALUE` | `NVARCHAR(4000)` scalar | Strings, numbers, booleans. Returns NULL for objects or arrays |
| `JSON_QUERY` | JSON text | Objects and arrays. Returns NULL for scalars |

```sql
SELECT JSON_VALUE(@j, '$.orderId')        AS OrderId;      -- '1001' (nvarchar)
SELECT JSON_VALUE(@j, '$.customer.name')  AS CustomerName; -- 'Asha'
SELECT JSON_VALUE(@j, '$.tags[0]')        AS FirstTag;     -- 'priority'
SELECT JSON_QUERY(@j, '$.items')          AS ItemsJson;    -- array as text
SELECT JSON_QUERY(@j, '$.customer')       AS CustomerObj;  -- object as text
```

Notes:
- `JSON_VALUE` returns at most 4,000 characters. A longer value returns NULL in lax mode and raises an error in strict mode. Use `OPENJSON` for longer scalar values.
- Path syntax: `$` is the root, `.name` is a property, `[n]` is an array index. Wildcards are not supported in these two functions.
- Lax mode (the default) returns NULL for a missing path. Strict mode raises an error. Set it with a prefix such as `'strict $.missing'`.

### 6.4 Modifying JSON: `JSON_MODIFY`

```sql
-- Set a property
SELECT JSON_MODIFY(@j, '$.customer.tier', 'platinum');

-- Append to an array
SELECT JSON_MODIFY(@j, 'append $.tags', 'express');

-- Insert an object as a JSON fragment (wrap with JSON_QUERY so it is not escaped as a string)
SELECT JSON_MODIFY(@j, '$.customer.address', JSON_QUERY(N'{"city":"Kochi"}'));

-- Remove a property (set to NULL)
SELECT JSON_MODIFY(@j, '$.customer.tier', NULL);
```

`JSON_MODIFY` returns a new string. It does not change the original value. Use `UPDATE` to persist the result.

### 6.5 Shredding JSON into rows: `OPENJSON`

Default form (key, value, type):
```sql
SELECT [key], value, type
FROM OPENJSON(@j, '$.customer');
```

Type codes: 0 null, 1 string, 2 number, 3 true, 4 false, 5 array, 6 object.

With an explicit schema (`WITH`), which is the form you usually want:
```sql
SELECT sku, qty, price
FROM OPENJSON(@j, '$.items')
WITH
(
    sku   NVARCHAR(20)    '$.sku',
    qty   INT             '$.qty',
    price DECIMAL(10,2)   '$.price'
);
```

Nested arrays: use `AS JSON` for a column that holds a fragment you will shred again.
```sql
SELECT o.orderId, i.sku
FROM OPENJSON(@j)
WITH (orderId INT '$.orderId', items NVARCHAR(MAX) '$.items' AS JSON) AS o
CROSS APPLY OPENJSON(o.items)
WITH (sku NVARCHAR(20) '$.sku') AS i;
```

Use `OPENJSON` with a table of documents:
```sql
SELECT d.OrderDocId, l.sku, l.qty, l.price
FROM dbo.OrderDocs AS d
CROSS APPLY OPENJSON(d.Payload, '$.items')
WITH (sku NVARCHAR(20) '$.sku', qty INT '$.qty', price DECIMAL(10,2) '$.price') AS l;
```

### 6.6 Producing JSON from tables: `FOR JSON`

```sql
SELECT o.OrderId        AS [orderId],
       c.Name           AS [customer.name],
       c.Tier           AS [customer.tier]
FROM dbo.Orders AS o
JOIN dbo.Customers AS c ON c.CustomerId = o.CustomerId
WHERE o.OrderId = 1001
FOR JSON PATH, WITHOUT_ARRAY_WRAPPER;
```

Output:
```json
{"orderId":1001,"customer":{"name":"Asha","tier":"gold"}}
```

Options:
- `PATH`: you control the shape. Dots in aliases create nested objects.
- `AUTO`: shape follows the `FROM` clause and table names.
- `ROOT('name')`: wraps the output in a named root.
- `WITHOUT_ARRAY_WRAPPER`: returns one object without the outer `[ ]`.
- `INCLUDE_NULL_VALUES`: keeps NULL properties. By default they are omitted.

### 6.7 Building JSON in code (2022+ and Azure SQL)

```sql
SELECT JSON_OBJECT('id': 1, 'name': 'Asha', 'tags': JSON_ARRAY('a', 'b'));
-- {"id":1,"name":"Asha","tags":["a","b"]}

SELECT JSON_OBJECTAGG(sku : qty) FROM (VALUES ('A-1', 2), ('B-7', 1)) AS v(sku, qty);
-- {"A-1":2,"B-7":1}

SELECT JSON_ARRAYAGG(sku) FROM (VALUES ('A-1'), ('B-7')) AS v(sku);
-- ["A-1","B-7"]
```

`JSON_OBJECT` and `JSON_ARRAY` are preferred over string concatenation because they escape values correctly.

### 6.8 Native `json` data type (generally available in SQL Server 2025, Azure SQL Database, SQL database in Fabric, and Azure SQL Managed Instance)

```sql
CREATE TABLE dbo.OrderDocsNative
(
    OrderDocId INT IDENTITY PRIMARY KEY,
    Payload    JSON NOT NULL
);
```

Benefits: values are validated on write, stored in a binary form, and cannot hold invalid JSON. Existing `NVARCHAR` code still works. Check the current Microsoft Learn page for the exact conversion functions and supported operations on your version.

---

## 7. Indexing JSON

`JSON_VALUE` in a `WHERE` clause on a large table causes a scan unless you index it. Use a persisted computed column:

```sql
ALTER TABLE dbo.OrderDocs
ADD OrderIdJson AS CAST(JSON_VALUE(Payload, '$.orderId') AS INT) PERSISTED;

CREATE INDEX IX_OrderDocs_OrderIdJson
ON dbo.OrderDocs (OrderIdJson);

-- Query that uses the index
SELECT OrderDocId, Payload
FROM dbo.OrderDocs
WHERE OrderIdJson = 1001;
```

Notes:
- The expression must be deterministic. `CAST` to a fixed type keeps it deterministic.
- Index only the paths you filter or join on. Extra indexes slow writes.
- SQL Server 2025 and Azure SQL support `CREATE JSON INDEX` on the native `json` type (GA). It replaces the computed-column pattern for `json` columns. See `json-functions-reference.md`.

---

## 8. Combining functions and JSON

### 8.1 Scalar wrapper for JSON extraction

```sql
CREATE OR ALTER FUNCTION dbo.fn_JsonText
(
    @Payload NVARCHAR(MAX),
    @Path    NVARCHAR(400)
)
RETURNS NVARCHAR(4000)
AS
BEGIN
    RETURN JSON_VALUE(@Payload, @Path);
END;
GO

SELECT dbo.fn_JsonText(Payload, '$.customer.name') FROM dbo.OrderDocs;
```

Warning: this is a scalar UDF. It is inlineable on compatibility level 150+ and the `JSON_VALUE` path is a runtime argument, which limits how much the optimizer can do. Prefer direct `JSON_VALUE` calls in hot queries.

### 8.2 Inline TVF that shreds order lines

```sql
CREATE OR ALTER FUNCTION dbo.fn_OrderLines (@Payload NVARCHAR(MAX))
RETURNS TABLE
AS
RETURN
(
    SELECT sku, qty, price
    FROM OPENJSON(@Payload, '$.items')
    WITH (sku NVARCHAR(20) '$.sku', qty INT '$.qty', price DECIMAL(10,2) '$.price')
);
GO

SELECT d.OrderDocId, l.sku, l.qty * l.price AS LineTotal
FROM dbo.OrderDocs AS d
CROSS APPLY dbo.fn_OrderLines(d.Payload) AS l;
```

This is the preferred pattern. It is an iTVF wrapping `OPENJSON`, so the optimizer can expand it.

### 8.3 Aggregating JSON into a report

```sql
SELECT d.OrderDocId,
       JSON_QUERY((
           SELECT l.sku, l.qty, l.price
           FROM dbo.fn_OrderLines(d.Payload) AS l
           FOR JSON PATH
       )) AS LinesJson
FROM dbo.OrderDocs AS d;
```

---

## 9. Error handling and gotchas

| Issue | Cause | Fix |
|---|---|---|
| `JSON_VALUE` returns NULL | Path wrong, or the target is an object or array | Check the path. Use `JSON_QUERY` for objects and arrays |
| Error 13608 (property not found) | Strict mode path | Remove `strict` or handle the error in the caller |
| Numbers come back as strings | `JSON_VALUE` returns `NVARCHAR` | `CAST` or use `WITH` in `OPENJSON` |
| Escaped JSON inside JSON | Inserted a string with `JSON_MODIFY` without `JSON_QUERY` | Wrap fragments in `JSON_QUERY` |
| Slow filter on JSON | No index | Persisted computed column and index (section 7) |
| NULL or error on long value | `JSON_VALUE` 4,000-character limit | Use `OPENJSON` for long scalars |
| Dates wrong | JSON uses ISO strings, SQL uses `DATETIME2` | `CAST` with style 126 or 127, or parse explicitly |
| Mixed case paths | Paths are case-sensitive | Match the document's casing |

---

## 10. Practice questions

1. Why is an inline TVF usually faster than a multi-statement TVF for the same logic?
2. What does `ISJSON(@j, ARRAY)` return if `@j` is an object?
3. Which function returns an object as text: `JSON_VALUE` or `JSON_QUERY`?
4. Why do you need `JSON_QUERY` when you insert an object with `JSON_MODIFY`?
5. What must be true of a computed column before you can index it?
6. How do you produce a single JSON object (not an array) from a `SELECT` using `FOR JSON`?

<details>
<summary>Answers</summary>

1. The iTVF is a single `SELECT` that the optimizer expands into the outer query, so it gets real row estimates. The MSTVF gives the optimizer no row count.
2. `0`. It is an object, not an array.
3. `JSON_QUERY`.
4. Without it, the object is inserted as an escaped string, not as JSON structure.
5. It must be deterministic, and it must be persisted if you index it.
6. Add `WITHOUT_ARRAY_WRAPPER` to `FOR JSON PATH`.

</details>

---

## 11. Quick reference

```sql
-- Scalar UDF
CREATE OR ALTER FUNCTION dbo.f(@x INT) RETURNS INT WITH SCHEMABINDING AS BEGIN RETURN @x * 2; END;

-- Inline TVF
CREATE OR ALTER FUNCTION dbo.t(@x INT) RETURNS TABLE AS RETURN (SELECT @x AS x);

-- JSON extraction
SELECT JSON_VALUE(@j, '$.a.b'), JSON_QUERY(@j, '$.arr'), ISJSON(@j);

-- JSON shredding
SELECT * FROM OPENJSON(@j, '$.arr') WITH (id INT '$.id');

-- JSON production
SELECT ... FOR JSON PATH, WITHOUT_ARRAY_WRAPPER;
```
