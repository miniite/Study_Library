# D1-B. Programmability, advanced T-SQL and AI tools

[Index](00_Index.md) · [← Database objects](01_D1_Database_Objects.md) · [Next: Security →](03_D2_Security.md) · [Short notes](../SHORT_NOTES/02_Domain1_Design_Develop.md)

---

## 1. Views

> 📂 **SQL / T-SQL notes:** [Using views](../../../../01_Databases_and_SQL/Database_Objects/Views/Using_Views_Effectively.md) · [Indexed views](../../../../TOOLS/SQL_Server/SQL_Server_Platform/Clustered_Indexes_and_Indexed_Views.md)

| Option | Effect |
|---|---|
| `SCHEMABINDING` | base objects cannot change in a way that breaks the view; two-part names required |
| `WITH CHECK OPTION` | writes through the view must stay visible in it |
| `ENCRYPTION` | hides the definition text |

Indexed view rules: `SCHEMABINDING`, first index is **unique clustered**, deterministic expressions only, and a grouped view needs `COUNT_BIG(*)`. `WITH (NOEXPAND)` makes a query use the view's index directly.

A view is updatable only when the change maps to one base table with no aggregate, `DISTINCT` or `GROUP BY`. Otherwise use an `INSTEAD OF` trigger.

---

## 2. Functions

> 📂 **SQL / T-SQL notes:** [Scalar vs table-valued](../../../../01_Databases_and_SQL/SQL_Language/SQL_Functions/Scalar_vs_Table-valued_Functions.md) · [UDF performance](../../../../01_Databases_and_SQL/SQL_Language/SQL_Functions/UDF_Performance.md) · [CROSS / OUTER APPLY](../../../../TOOLS/SQL_Server/T-SQL/CROSS_APPLY_and_OUTER_APPLY.md)

| Type | Optimizer sees inside? | Note |
|---|---|---|
| Inline TVF | yes, expanded like a view | best default |
| Multi-statement TVF | no | table variable; row estimates can be poor |
| Scalar UDF | only when inlined (compat 150+ and eligible) | otherwise runs row by row and blocks parallelism |

- Functions cannot change permanent data, use `TRY...CATCH`, or run dynamic SQL.
- Non-deterministic built-ins such as `GETDATE()` are allowed in a function but make it non-deterministic, so it cannot back an indexed computed column.
- `CROSS APPLY` ≈ inner join, `OUTER APPLY` ≈ left join.

---

## 3. Stored procedures

> 📂 **SQL / T-SQL notes:** [Stored procedures](../../../../01_Databases_and_SQL/Database_Objects/Stored_Procedures/Stored_Procedure_Fundamentals.md) · [Parameters](../../../../01_Databases_and_SQL/Database_Objects/Stored_Procedures/Procedure_Parameters.md) · [MERGE and error handling](../../../../TOOLS/SQL_Server/T-SQL/MERGE_Pitfalls_and_Error_Handling.md) · [Dynamic SQL](../../../../01_Databases_and_SQL/Database_Internals/DBMS_Concepts/Dynamic_SQL.md) · [Parameter sensitivity](../../../../TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/_index.md)

```sql
CREATE OR ALTER PROCEDURE dbo.AddOrder
    @CustomerID int,
    @Lines dbo.OrderLineType READONLY,   -- table-valued parameter must be READONLY
    @OrderID int OUTPUT
WITH EXECUTE AS OWNER
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;
    BEGIN TRY
        BEGIN TRAN;
        INSERT dbo.Orders (CustomerID) VALUES (@CustomerID);
        SET @OrderID = SCOPE_IDENTITY();
        INSERT dbo.OrderLine (OrderID, ProductID, Qty)
        SELECT @OrderID, ProductID, Qty FROM @Lines;
        COMMIT;
    END TRY
    BEGIN CATCH
        IF XACT_STATE() <> 0 ROLLBACK;
        THROW;
    END CATCH
END;
```

### Error handling facts

| Item | Detail |
|---|---|
| `XACT_STATE()` | 1 committable · 0 no transaction · -1 doomed, rollback only |
| `XACT_ABORT ON` | a run-time error dooms or rolls back the whole transaction |
| `TRY...CATCH` misses | severity 10 or lower, compile errors in the same scope |
| `THROW;` | re-raises the original error; only inside `CATCH` |
| `THROW n, msg, state` | n ≥ 50000, severity 16; statement before it needs `;` |
| `RAISERROR` | chooses severity, supports `%s` / `%d` formatting |
| `SAVE TRANSACTION x` | partial rollback; there are no real nested commits |

### Dynamic SQL and parameter sniffing

```sql
EXEC sys.sp_executesql
     N'SELECT * FROM dbo.Orders WHERE CustomerID = @c',
     N'@c int', @c = @CustomerID;          -- parameters, never concatenation
-- object names cannot be parameters: check an allow-list, then QUOTENAME()
```

```
Same procedure, sometimes slow (parameter sniffing)
├── OPTION (RECOMPILE) ............. new plan every run
├── OPTIMIZE FOR (@p = value) ...... plan for a typical value
├── OPTIMIZE FOR UNKNOWN ........... plan for average density
└── Query Store: force plan or hint
```

---

## 4. Triggers

> 📂 **SQL / T-SQL notes:** [DML vs DDL triggers](../../../../01_Databases_and_SQL/Database_Objects/Triggers/DML_vs_DDL_Triggers.md) · [Trigger behaviour](../../../../01_Databases_and_SQL/Database_Objects/Triggers/Triggers_Behavior_Performance_and_Alternatives.md)

```
INSERT → inserted      DELETE → deleted      UPDATE → both
```

| Fact | Detail |
|---|---|
| Order | `INSTEAD OF` runs before constraints; `AFTER` runs after they pass |
| Fires | once per statement, even for 0 or 1,000 rows |
| Early exit | `IF ROWCOUNT_BIG() = 0 RETURN;` |
| Column test | `UPDATE(col)` is true when the column was in the statement, changed or not |
| Ordering | `sp_settriggerorder` sets First / Last |
| Nesting | up to 32 levels |
| DDL details | `EVENTDATA()` returns XML |
| Inside | `ROLLBACK` cancels the triggering statement's transaction |

---

## 5. CTEs and window functions

> 📂 **SQL / T-SQL notes:** [CTEs in SQL Server](../../../../TOOLS/SQL_Server/SQL_Server_Platform/CTEs_in_SQL_Server.md) · [Recursive CTEs](../../../../01_Databases_and_SQL/SQL_Language/CTEs_and_Recursive_Queries/Recursive_CTEs_and_Materialization.md) · [ROW_NUMBER, RANK, DENSE_RANK](../../../../01_Databases_and_SQL/SQL_Language/Window_Functions/ROW_NUMBER_RANK_and_DENSE_RANK.md) · [T-SQL window functions](../../../../TOOLS/SQL_Server/06_T-SQL_Programming/Window_Functions/_index.md) · [EXISTS and semi-joins](../../../../01_Databases_and_SQL/SQL_Language/Joins_and_Subqueries/EXISTS_Semi-joins_and_Predicate_Placement.md) · [NULL handling](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/NULL_Handling.md)

- A CTE is not stored: referencing it twice can run it twice. Use a `#temp` table to materialise.
- Recursive CTE default limit is 100 levels; change with `OPTION (MAXRECURSION n)`, 0 = no limit.
- A CTE can be the target of `UPDATE` or `DELETE` (common for removing duplicates with `ROW_NUMBER`).

| Value | 90 | 90 | 80 |
|---|---|---|---|
| `ROW_NUMBER` | 1 | 2 | 3 |
| `RANK` | 1 | 1 | 3 |
| `DENSE_RANK` | 1 | 1 | 2 |

`NTILE(n)` splits into n buckets. `LAST_VALUE` needs `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, otherwise it returns the current row.

### Subquery traps

| Trap | Fix |
|---|---|
| `NOT IN` with a NULL in the list returns nothing | `NOT EXISTS` |
| Scalar subquery returns two rows | error; aggregate or `TOP (1)` |

---

## 6. JSON, regex, fuzzy

> 📂 **SQL / T-SQL notes:** [JSON and XML (T-SQL)](../../../../TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML/_index.md) · [Import JSON](../../../../TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML/import_json_documents_into_sql_server.md) · [String functions](../../../../01_Databases_and_SQL/SQL_Language/SQL_Functions/String_Functions.md)

```
lax (default)  missing path → NULL
strict         missing path → error
```

| Symptom | Cause | Fix |
|---|---|---|
| `JSON_VALUE` returns NULL | path holds an object or array | `JSON_QUERY` |
| `JSON_QUERY` returns NULL | path holds a scalar | `JSON_VALUE` |
| Nested array lost in `OPENJSON WITH` | missing `AS JSON` | `tags nvarchar(max) '$.tags' AS JSON` |
| Long text truncated to NULL | `JSON_VALUE` 4,000 character limit | `OPENJSON` with `nvarchar(max)` |

```sql
SELECT JSON_OBJECT('id': ProductID, 'name': Name) FROM dbo.Product;
SELECT JSON_ARRAYAGG(Name ORDER BY Name) FROM dbo.Product;
UPDATE dbo.Product SET Attributes = JSON_MODIFY(Attributes, '$.color', 'red') WHERE ProductID = 1;
-- append to an array: 'append $.tags'
```

Fuzzy and string helpers:

| Function | Note |
|---|---|
| `SOUNDEX`, `DIFFERENCE` | phonetic, English-leaning; `DIFFERENCE` 4 = closest |
| `TRANSLATE(s, from, to)` | character-for-character; `from` and `to` same length |
| `EDIT_DISTANCE`, `JARO_WINKLER_*` | check the current preview status and platform for your version |

Run a cheap indexed filter first, then fuzzy compare the survivors.

---

## 7. AI-assisted development

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

```
Risk                         Example                              Control
├── data leaves boundary ... schema and sample rows in prompt ... policy, content exclusion, synthetic data
├── secrets ................ connection string in open file ..... env vars, Key Vault, secret scanning
├── prompt injection ....... text in a row says "ignore rules" .. treat data as data, limit tool rights
├── over-privileged tool ... MCP login is db_owner .............. least-privilege, read-only identity
└── bad code ............... concatenated dynamic SQL ........... review, test, parameterise
```

| File | Scope |
|---|---|
| `.github/copilot-instructions.md` | every chat request in the repository |
| `.github/instructions/*.instructions.md` | files matching `applyTo` |
| `.github/prompts/*.prompt.md` | reusable prompt you run on demand |
| `.vscode/mcp.json` | MCP servers for the workspace |

Model choice is made in the Copilot Chat picker. An MCP server publishes **tools** (name, description, input schema); the assistant picks a tool from its description, so disable the tools you do not want used.
