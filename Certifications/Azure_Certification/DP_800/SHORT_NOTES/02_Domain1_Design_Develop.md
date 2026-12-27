# Domain 1: Design and develop (35-40 %)

[↑ Tracker](00_Tracker.md) · [Cram sheet](01_Must_Know_Cram.md) · [Domain 2 →](03_Domain2_Secure_Optimize_Deploy.md) · [All Domain 1 questions](../DUMPS/DP800_Questions_1_Design_and_Develop.md)

**Reading the tables:** "Seen" = in your question files. "Could also ask" = my suggested variants, not from the files.

```
Domain 1
├── 1 Tables: types, indexes, constraints, sequences, partitioning
├── 2 Specialized tables: temporal, ledger, memory, external, graph
├── 3 Programmability: view, function, procedure, trigger
├── 4 Advanced T-SQL: JSON, regex, fuzzy, window, CTE, errors
└── 5 AI-assisted tools: Copilot, MCP, instructions
```

---

## 1. Tables, constraints, sequences, indexes, partitioning

### Data types

```
Value
├── exact      int types (tinyint 1B · smallint 2B · int 4B · bigint 8B), decimal(p,s), money
├── approximate float / real        (never for money, avoid = comparison)
├── text       char fixed · varchar variable · n* = Unicode (about 2x)
├── time       date 3B · datetime2(n) 6-8B · datetimeoffset (has time zone)
└── special    json · vector · xml · uniqueidentifier · rowversion · geography/geometry · hierarchyid
```

### Constraints

| Constraint | Enforces | Remember |
|---|---|---|
| PRIMARY KEY | unique row, no NULL | one per table, clustered by default, can be composite |
| UNIQUE | no duplicates | many per table, one `NULL`, nonclustered |
| FOREIGN KEY | parent row exists | actions: `NO ACTION` (default), `CASCADE`, `SET NULL`, `SET DEFAULT` |
| CHECK | rule is not false | `NULL` passes, so add `NOT NULL` |
| DEFAULT | value when omitted | pair with `NOT NULL` to guarantee a value |

```sql
CREATE TABLE dbo.SalesOrderDetail (
  OrderID int NOT NULL, LineNumber int NOT NULL,
  ProductID int NOT NULL REFERENCES dbo.Product(ProductID),
  Quantity int NOT NULL CHECK (Quantity > 0),
  Discount decimal(5,2) NOT NULL DEFAULT 0,
  PRIMARY KEY (OrderID, LineNumber));
```

### SEQUENCE vs IDENTITY

```
Auto number
├── IDENTITY  one column, one table, value only at INSERT
└── SEQUENCE  independent object
              ├── shared by many tables
              ├── NEXT VALUE FOR before the insert
              └── MINVALUE / MAXVALUE / CYCLE / CACHE
```

```sql
CREATE SEQUENCE dbo.OrderSeq AS int START WITH 1000 INCREMENT BY 5
  MINVALUE 1000 MAXVALUE 9999 CYCLE;
ALTER TABLE dbo.Orders ADD CONSTRAINT DF_OrderID DEFAULT (NEXT VALUE FOR dbo.OrderSeq) FOR OrderID;
```

### Indexes

```
Index
├── rowstore  (seek: few rows)
│   ├── clustered      = the table itself, one only
│   └── nonclustered   key columns + INCLUDE (covering) + WHERE (filtered)
├── columnstore  (scan: millions of rows)
│   ├── clustered      = fact table / warehouse
│   └── nonclustered   = analytics on top of an OLTP table
└── special  full-text · JSON · vector
```

| Need | Answer |
|---|---|
| Filter by column, return other columns | key = filter column, `INCLUDE` = returned columns |
| Only `active = 1` rows queried | filtered index |
| Real-time analytics on OLTP table | nonclustered columnstore |
| Huge aggregations, small storage | clustered columnstore |
| Many small delta rowgroups | `ALTER INDEX … REORGANIZE` |

**SARGable:** `=`, ranges, `IN`, `LIKE 'abc%'` can seek. `YEAR(col)=2026`, `LIKE '%abc'`, `col+1=5` cannot.

```sql
-- good: range instead of a function on the column
WHERE CreateDate >= @Start AND CreateDate < DATEADD(day, 1, @Start)
```

### Partitioning

```
partition function (boundary values, LEFT | RIGHT)
      └── partition scheme (partition → filegroup; Azure SQL: PRIMARY only)
              └── table + aligned indexes  →  SWITCH / per-partition maintenance
```

- `RANGE RIGHT`: boundary value belongs to the partition on the right (usual for dates).
- N boundaries = N+1 partitions. `SPLIT` adds, `MERGE` removes.
- `SWITCH` needs **all indexes aligned** (same partition column and scheme).

| Asked like this (Seen) | Answer |
|---|---|
| Composite key + FK + check + default | one `CREATE TABLE` with all four, watch `>` vs `>=` |
| Sequence that restarts at the limit | `CYCLE` with `MINVALUE` |
| Auto number but migration can supply one | `DEFAULT NEXT VALUE FOR` |
| Fixed fields to sort + flexible attributes | columns for fixed, `json` column for the rest |
| Shared invoice numbering | sequence |
| Orphan child rows must stop | foreign key |
| All partitions being read | remove the function around the partition column |

| Could also ask | Answer |
|---|---|
| Delete parent removes children | `ON DELETE CASCADE` |
| Unique only when value is not NULL | filtered unique index |
| Purge a month instantly | partition `SWITCH` then truncate |
| Exact currency type | `decimal`, not `float` |

---

## 2. Specialized tables

| Type | One line | Trigger words | Create with |
|---|---|---|---|
| **Temporal** | keeps old row versions | "as of", "state on a date", undo | `SYSTEM_VERSIONING = ON` + period columns |
| **Ledger** | tamper-evident, hashed | "prove not altered", auditors | `LEDGER = ON` (`APPEND_ONLY = ON` for insert-only) |
| **Memory-optimized** | in RAM, no latches | latch contention, high insert rate | `MEMORY_OPTIMIZED = ON` |
| **External** | schema here, data elsewhere | data lake, no data movement | external data source + credential |
| **Graph** | nodes and edges | relationships, paths, fraud rings | `AS NODE` / `AS EDGE` |

```
Memory-optimized
├── DURABILITY: SCHEMA_AND_DATA (default) | SCHEMA_ONLY (data lost on restart)
└── Index: hash (= lookups, size BUCKET_COUNT) | nonclustered (ranges, ORDER BY)
    no clustered index
```

```sql
-- temporal query
SELECT * FROM dbo.Account FOR SYSTEM_TIME AS OF '2026-01-31' WHERE AccountID = 7;

-- graph: colleagues in the same department (two aliases of the edge)
SELECT e1.Name, e2.Name, d.Name
FROM Employee e1, WorksIn w1, Department d, WorksIn w2, Employee e2
WHERE MATCH(e1-(w1)->d<-(w2)-e2) AND e1.ID <> e2.ID;
```

Unknown number of hops → `SHORTEST_PATH` with a quantifier, plus `FOR PATH` aliases and `LAST_NODE` / `STRING_AGG ... WITHIN GROUP (GRAPH PATH)`.

| Asked like this (Seen) | Answer |
|---|---|
| Balance as it existed on a past date | temporal |
| Last-page latch contention, short-lived rows | memory-optimized with hash index |
| Append-only provenance / archive / relationships | ledger append-only / external / graph |
| Reach a flagged account through 2-6 hops | `SHORTEST_PATH` |

---

## 3. Views, functions, procedures, triggers

```
Need reusable logic?
├── returns ONE value ........... scalar function
├── returns ROWS
│   ├── no parameters ........... view
│   ├── parameters, one SELECT .. inline TVF  (preferred)
│   └── parameters, many steps .. multi-statement TVF
├── changes data / transaction .. stored procedure
└── must run automatically ...... trigger
```

| Object | Can do | Cannot do |
|---|---|---|
| View | hide columns and joins; `WITH CHECK OPTION`; indexed with `SCHEMABINDING` | parameters, `ORDER BY` without `TOP` |
| Function | be used in `SELECT`, `WHERE`, `APPLY` | change data, `TRY...CATCH` |
| Procedure | transactions, output parameters, DML | be used in `FROM` |
| Trigger | react to DML / DDL / logon | be called directly |

```sql
CREATE FUNCTION Sales.GetCustomerOrders(@CustomerID int, @Min money)
RETURNS TABLE AS RETURN
( SELECT OrderID, Total FROM Sales.Orders
  WHERE CustomerID = @CustomerID AND Total >= @Min );
-- call per row
SELECT * FROM Sales.Customers c CROSS APPLY Sales.GetCustomerOrders(c.CustomerID, 1000) o;
```

`CROSS APPLY` drops rows with no result, `OUTER APPLY` keeps them.

### Stored procedure with error handling

```sql
BEGIN TRY
  BEGIN TRAN;
    INSERT INTO dbo.Orders(CustomerID) VALUES (@CustomerID);
    SET @OrderID = SCOPE_IDENTITY();
    UPDATE dbo.Inventory SET Qty -= @Qty WHERE ProductID = @ProductID;
  COMMIT;
END TRY
BEGIN CATCH
  IF @@TRANCOUNT > 0 ROLLBACK;                 -- 1 rollback first
  INSERT dbo.ErrorLog VALUES (ERROR_NUMBER(), ERROR_MESSAGE(), SYSDATETIME());  -- 2 log
  THROW;                                       -- 3 re-raise
END CATCH
```

"Return zero instead of empty" → aggregate without `GROUP BY` + `ISNULL`.

### Triggers

```
Trigger
├── DML   AFTER (after the change) | INSTEAD OF (replaces it; works on views)
│         uses inserted / deleted; fires once per STATEMENT, so write set-based code
├── DDL   ON DATABASE | ALL SERVER; text via EVENTDATA()
└── Logon ON ALL SERVER
```

| Asked like this (Seen) | Answer |
|---|---|
| Parameterised rowset usable in `FROM` | inline TVF |
| Table variable, several updates, then return | multi-statement TVF |
| Hide card number from analysts | view without the column |
| One `DECIMAL` calculation reused in `SELECT` and `WHERE` | scalar function |
| Typo-tolerant product search within a category, 70 % similar | filter by indexed columns first, then `EDIT_DISTANCE_SIMILARITY >= 70` |
| Audit old and new price, many rows | `AFTER UPDATE` joining `inserted` to `deleted` |
| Insert through a two-table view fails | `INSTEAD OF INSERT` trigger |
| Log table DDL from pipelines | DDL trigger for table events |
| Stop a DDL trigger without dropping it | `DISABLE TRIGGER` |
| Days or years since order | `DATEDIFF(day/year, @OrderDate, GETDATE())` |

| Could also ask | Answer |
|---|---|
| Materialise a view | indexed view (`SCHEMABINDING` + unique clustered index) |
| Plan good for one parameter, bad for others | parameter sniffing: `OPTION (RECOMPILE)` / `OPTIMIZE FOR` |
| Block updates that would leave the view | `WITH CHECK OPTION` |

---

## 4. Advanced T-SQL (biggest block in the question files)

### JSON

```
JSON
├── build    JSON_OBJECT · JSON_ARRAY · JSON_ARRAYAGG · FOR JSON PATH/AUTO
├── read     JSON_VALUE (scalar) · JSON_QUERY (object/array) · OPENJSON (rows)
├── test     ISJSON · JSON_CONTAINS
└── change   JSON_MODIFY
```

```sql
SELECT o.OrderID, i.ProductID, i.Qty
FROM dbo.Orders o
CROSS APPLY OPENJSON(o.Items) WITH (ProductID int '$.ProductID', Qty int '$.Qty') i;
```

| `FOR JSON` option | Effect |
|---|---|
| `WITHOUT_ARRAY_WRAPPER` | drop `[ ]` for one row |
| `INCLUDE_NULL_VALUES` | keep null properties |
| `ROOT('name')` | wrap in a named property |

`NULL ON NULL` / `ABSENT ON NULL` control nulls in `JSON_OBJECT` and `JSON_ARRAY`.

### Regular expressions

| Function | Returns | Use |
|---|---|---|
| `REGEXP_LIKE` | true/false | validate (needs compat level 170) |
| `REGEXP_REPLACE` | string | clean |
| `REGEXP_SUBSTR` | matching part (can pick a group) | extract |
| `REGEXP_INSTR` | position | locate |
| `REGEXP_COUNT` | number | count |
| `REGEXP_MATCHES` / `REGEXP_SPLIT_TO_TABLE` | rows | split |

```sql
REGEXP_REPLACE(phone, '\D', '')                 -- digits only
REGEXP_LIKE(digits, '^\d{10}$')                 -- valid 10 digits
REGEXP_REPLACE(email, '\+.*@', '@')             -- remove +tag
```
Symbols: `^` start · `$` end · `\d` digit · `\D` non-digit · `?` 0-1 · `+` 1+ · `*` 0+ · `{n}` exactly n. Flag `i` = ignore case.

### Fuzzy matching

| Function | Scale | Best for |
|---|---|---|
| `EDIT_DISTANCE` | number of edits, 0 = same | typos |
| `EDIT_DISTANCE_SIMILARITY` | 0-100, 100 = same | threshold filter |
| `JARO_WINKLER_DISTANCE` | 0 = same, 1 = different | names, prefix weighted |
| `JARO_WINKLER_SIMILARITY` | 0-100 | same, as percent |

De-duplicate pairs: join on `a.id < b.id`, then filter on similarity.

### Window functions and CTEs

```
OVER ( PARTITION BY group   ORDER BY sequence   ROWS BETWEEN ... )
        restart per group     order inside         frame
```

| Need | Code |
|---|---|
| Running total | `SUM(x) OVER (PARTITION BY r ORDER BY d ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` |
| 3-row moving average | `AVG(x) OVER (PARTITION BY c ORDER BY d, id ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` |
| Previous / next value | `LAG(x,1,x)` / `LEAD(x,1,x)` (third argument = default) |
| First row per group | `ROW_NUMBER()` then `WHERE rn = 1` |
| Rank ties, no gaps | `DENSE_RANK()` |
| Reuse one window | `WINDOW w AS (...)` |

Default frame is `RANGE` (ties counted together); write `ROWS` for row-by-row.

```sql
WITH Sales AS (SELECT ProductID, SUM(Amt) AS T FROM dbo.Sale GROUP BY ProductID),
     Top1  AS (SELECT * FROM Sales WHERE T > 1000)      -- one WITH, comma separated
SELECT * FROM Top1;
```

Recursive CTE = anchor `UNION ALL` recursive member (org hierarchy, `ManagerID IS NULL` as anchor).

### Correlated subquery

`WHERE EXISTS (SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID AND o.Total > 5000)`

| Asked like this (Seen) | Answer |
|---|---|
| Array of customer id + product from JSON | `JSON_ARRAY(CustomerID, JSON_VALUE(...))` |
| One row per array item | `CROSS APPLY OPENJSON ... WITH` |
| Slow filter on a JSON property | computed column + index |
| Customers whose array contains a value | search the array (`OPENJSON` / `JSON_CONTAINS`), not by position |
| Keep null properties, top level | one extra `FOR JSON` option; read which one the parser needs |
| Phone validate and normalise | `REGEXP_REPLACE` then `REGEXP_LIKE` |
| Extract a product code, any case | `REGEXP_SUBSTR` with flag `i`, group 1 |
| Similar customer names | `EDIT_DISTANCE_SIMILARITY` |
| Monthly rank per region | CTE aggregate, then `DENSE_RANK` |

| Could also ask | Answer |
|---|---|
| Update one JSON property | `JSON_MODIFY` |
| Aggregate rows into one JSON array | `JSON_ARRAYAGG` |
| Split a string by pattern | `REGEXP_SPLIT_TO_TABLE` |

---

## 5. AI-assisted tools (Copilot and MCP)

```
Copilot
├── enable     Fabric: tenant setting "Users can use Copilot…" + capacity
│              SSMS 22 / VS Code: GitHub sign-in (needs internet)
├── context    open editor, schema of the active connection, instruction files, MCP tools
├── rules      .github/copilot-instructions.md          (whole repo)
│              .github/instructions/*.instructions.md   (applyTo pattern)
└── tools      MCP servers  →  VS Code: .vscode/mcp.json · Visual Studio: .mcp.json
```

| Risk | Control |
|---|---|
| Prompts and schema leave your boundary | security review, tenant and region settings |
| Tool can read too much | least-privilege identity, expose only needed tables |
| Secrets exposed through MCP | managed identity, deny sensitive tables |
| Production data reached from agent | use dev endpoint with masked data |

| Asked like this (Seen) | Answer |
|---|---|
| Copilot pane missing in Fabric | admin tenant setting |
| Same coding standards for every developer | repo instruction file |
| Copilot should know real tables | connect an MCP server |
| Turn off repo instructions just for me | your own Copilot Chat user setting |
| Copilot limited in SSMS | limited by your database permissions |
| MCP in Container Apps without password | `azure-identity`, deny secret tables |
| Devices block local IDE | GitHub Codespaces |
| Instruction to stop SQL injection | bind values as parameters |
| Use one Fabric data agent only | Fabric MCP server, enable only that tool |

---

## Extra points

Fuller explanations: [database objects](../DETAILED_NOTES/01_D1_Database_Objects.md) · [programmability and T-SQL](../DETAILED_NOTES/02_D1_Programmability_TSQL_AI_Tools.md)

```
Platform
├── Azure SQL Database ........ PaaS, per database, serverless, Hyperscale
├── Managed Instance .......... instance features (Agent, cross-database)
├── SQL Server on VM .......... OS control
└── Fabric SQL database ....... auto-mirrored to OneLake
```

| Point | Remember |
|---|---|
| `WITH NOCHECK` constraint | untrusted; fix with `WITH CHECK CHECK CONSTRAINT` |
| `RANK` vs `DENSE_RANK` on 90, 90, 80 | 1,1,3 vs 1,1,2 |
| Temporal `CONTAINED IN` | row opened **and** closed inside the range |
| Recursive CTE limit | 100 by default; `MAXRECURSION 0` = none |
| `NOT IN` with NULL | returns nothing; use `NOT EXISTS` |
| Grouped indexed view | needs `COUNT_BIG(*)` |
| Table-valued parameter | `READONLY` |
| `XACT_STATE() = -1` | only rollback is possible |
| `THROW;` | re-raises the original error |
| Path missing: lax / strict | NULL / error |
| `AS JSON` in `OPENJSON WITH` | needed to pass a nested array on |
| Prompt injection | stored or user text must not act as instructions |
