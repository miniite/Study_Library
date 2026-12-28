# D1-A. Database objects in detail

[Index](00_Index.md) · [Next: Programmability and T-SQL →](02_D1_Programmability_TSQL_AI_Tools.md) · [Short notes](../SHORT_NOTES/02_Domain1_Design_Develop.md)

---

## 1. Where the database runs

> 📂 **SQL / T-SQL notes:** [Azure and hybrid](../../../../TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/_index.md)

```
How much do you want to manage?
├── nothing below the database ........ Azure SQL Database (PaaS)
├── instance features, little admin ... Azure SQL Managed Instance (PaaS)
├── OS and engine, full control ....... SQL Server on Azure VM (IaaS)
└── database inside analytics SaaS .... SQL database in Microsoft Fabric
```

| Need | Pick |
|---|---|
| SQL Agent, cross-database queries, lift and shift | Managed Instance |
| OS access, third-party agents, a specific version | SQL Server on VM |
| Per-database scaling, serverless, Hyperscale | Azure SQL Database |
| Data mirrored automatically to OneLake for analytics | Fabric SQL database |

---

## 2. Data types and row design

> 📂 **SQL / T-SQL notes:** [Row storage and data types](../../../../TOOLS/SQL_Server/01_Architecture_and_Storage/Row_Storage_and_Data_Types/_index.md) · [Date and time types](../../../../TOOLS/SQL_Server/SQL_Server_Platform/Date_and_Time_Types.md) · [Computed column indexes](../../../../TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/indexes_on_computed_columns.md) · [Data compression](../../../../TOOLS/SQL_Server/01_Architecture_and_Storage/Data_Compression/_index.md)

| Choose | Instead of | Why |
|---|---|---|
| `datetime2(n)` | `datetime` | wider range, finer precision, same or smaller size |
| `datetimeoffset` | `datetime2` | when the time zone offset must be kept |
| `decimal(p,s)` | `float` | exact; float is approximate |
| `nvarchar` | `varchar` | multilingual text (unless a UTF-8 collation is used) |
| `json` | `nvarchar(max)` | validated, binary storage, partial updates |

- Narrow rows mean more rows per 8 KB page, so less I/O.
- `(max)` values above the in-row limit move off-row and cost extra reads.
- A random `uniqueidentifier` (`NEWID()`) as clustered key causes page splits. Use `int`/`bigint` identity, or `NEWSEQUENTIALID()`.

### Computed columns

```sql
ALTER TABLE dbo.Product ADD Total AS (Price * Qty);              -- computed on read
ALTER TABLE dbo.Product ADD TotalP AS (Price * Qty) PERSISTED;   -- stored on write
```
Indexing one needs a deterministic expression. A scalar function used in it needs `SCHEMABINDING`.

### Compression

```
NONE → ROW (variable-length storage) → PAGE (ROW + prefix + dictionary)
Columnstore has its own: COLUMNSTORE, COLUMNSTORE_ARCHIVE (coldest data)
```
Estimate first with `sp_estimate_data_compression_savings`. More compression costs more CPU.

---

## 3. Indexes in depth

> 📂 **SQL / T-SQL notes:** [SQL Server indexing](../../../../TOOLS/SQL_Server/02_Indexing/_index.md) · [Columnstore](../../../../TOOLS/SQL_Server/02_Indexing/Columnstore/_index.md) · [Special indexes](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/_index.md) · [Filtered indexes (T-SQL)](../../../../TOOLS/SQL_Server/T-SQL/Filtered_Indexes_and_Plan_Cache.md) · [Sargability](../../../../01_Databases_and_SQL/Query_Performance/Execution_Plans/Statistics_and_Sargability.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](09_Index_Walkthrough.md)

```
Query shape                          Index
├── one row / small range ......... clustered or covering nonclustered
├── filter + a few columns ........ nonclustered (key) + INCLUDE
├── always the same subset ........ filtered (WHERE in the index)
├── scan + aggregate .............. columnstore
└── OLTP table that also reports .. nonclustered columnstore on top
```

| Rule | Detail |
|---|---|
| Key order | equality columns first, then range columns |
| `INCLUDE` | leaf level only; removes key lookups without widening the key |
| Key size | 900 bytes clustered, 1,700 bytes nonclustered |
| Filtered index trap | a parameter or variable may stop the optimizer using it; use a literal or `OPTION (RECOMPILE)` |
| Columnstore loading | batches of 102,400+ rows go straight to compressed rowgroups; smaller go to the delta store |
| Columnstore speed | segment elimination + batch mode |

| Maintenance | Effect |
|---|---|
| `REORGANIZE` | light, always online |
| `REBUILD` | full rebuild; `ONLINE = ON` keeps the table usable |

---

## 4. Constraints: the fine print

> 📂 **SQL / T-SQL notes:** [Primary and unique keys](../../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Primary_and_Unique_Keys.md) · [Foreign keys](../../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Foreign_Keys.md) · [CHECK and NOT NULL](../../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Check_and_NOT_NULL_Constraints.md) · [Referential actions](../../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Referential_Actions.md) · [Integrity checks](../../../../01_Databases_and_SQL/Database_Design/Normalization/Referential_Integrity_Checks.md) · [Surrogate keys](../../../../01_Databases_and_SQL/Database_Design/Normalization/Surrogate_Keys_in_Normalization.md) · [T-SQL data modification](../../../../TOOLS/SQL_Server/06_T-SQL_Programming/Data_Modification/_index.md)

| Point | Detail |
|---|---|
| `WITH NOCHECK` | existing rows not validated; constraint is **untrusted** (`is_not_trusted = 1`) and ignored for plan simplification |
| Make it trusted | `ALTER TABLE t WITH CHECK CHECK CONSTRAINT name;` |
| `UNIQUE` and NULL | only one NULL allowed; for many NULLs use a filtered unique index |
| Cascades | multiple or circular cascade paths are rejected when created |
| Sequence `CACHE` | faster, but a restart can leave gaps |
| Identity value | use `SCOPE_IDENTITY()` or `OUTPUT`, not `@@IDENTITY` (triggers change it) |

---

## 5. JSON columns and JSON indexes

> 📂 **SQL / T-SQL notes:** [JSON and XML](../../../../TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML/_index.md) · [CREATE JSON INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_json_index_transact_sql/_index.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](09_Index_Walkthrough.md#5-json-index)

```
Attribute
├── filtered / joined / constrained often → real column
├── varies per row, rarely filtered ....... json column
└── inside JSON but filtered often ........ computed column + index, or JSON index
```

```sql
CREATE TABLE dbo.Product (
    ProductID int PRIMARY KEY,
    Attributes json NULL);

-- index one property through a computed column
ALTER TABLE dbo.Product ADD Color AS JSON_VALUE(Attributes, '$.color');
CREATE INDEX IX_Product_Color ON dbo.Product(Color);

-- native JSON index over the json column
CREATE JSON INDEX IXJ_Product ON dbo.Product(Attributes);
```
The `json` type and JSON indexes are for SQL Server 2025, Azure SQL Database, Managed Instance (matching update policy) and Fabric SQL database. A JSON index needs a clustered primary key.

---

## 6. Partitioning, step by step

> 📂 **SQL / T-SQL notes:** [Partitioned indexes](../../../../TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/_index.md) · [Modify a partition function](../../../../TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/modify_a_partition_function.md) · [Partition pruning](../../../../01_Databases_and_SQL/Database_Internals/DBMS_Concepts/Partitioning_and_Partition_Pruning.md)

```sql
CREATE PARTITION FUNCTION pfMonth (date)
AS RANGE RIGHT FOR VALUES ('2026-01-01', '2026-02-01', '2026-03-01');   -- 3 values = 4 partitions

CREATE PARTITION SCHEME psMonth AS PARTITION pfMonth ALL TO ([PRIMARY]);

CREATE TABLE dbo.Sales (
    SaleDate date NOT NULL, SaleID bigint NOT NULL, Amount decimal(12,2),
    CONSTRAINT PK_Sales PRIMARY KEY (SaleDate, SaleID)
) ON psMonth(SaleDate);
```
The partitioning column must be part of every unique index that is aligned.

```
Sliding window each month
1  ALTER PARTITION SCHEME psMonth NEXT USED [PRIMARY];
2  ALTER PARTITION FUNCTION pfMonth() SPLIT RANGE ('2026-04-01');   -- keep it empty
3  ALTER TABLE dbo.Sales SWITCH PARTITION 2 TO dbo.Sales_Old;       -- metadata only
4  ALTER PARTITION FUNCTION pfMonth() MERGE RANGE ('2026-01-01');
```

| `SWITCH` fails when | Fix |
|---|---|
| target not empty | empty the target first |
| columns, indexes or constraints differ | make the structures match |
| different filegroup | put both on the same one |
| an index is not aligned | rebuild it on the partition scheme |

`$PARTITION.pfMonth('2026-02-15')` tells which partition a value falls in. Partitioning is mainly for management; queries gain only when they filter on the partitioning column.

---

## 7. Specialized tables in detail

> 📂 **SQL / T-SQL notes:** [Temporal and graph](../../../../TOOLS/SQL_Server/06_T-SQL_Programming/Temporal_and_Graph_Tables/_index.md) · [In-Memory OLTP](../../../../TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/_index.md) · [Memory-optimized indexes](../../../../TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes/_index.md) · [External tables (PolyBase)](../../../../TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/_index.md) · [Ledger digests](../../../../TOOLS/SQL_Server/08_Operations/Security/ledger_digest_management/_index.md)

### Temporal

```sql
CREATE TABLE dbo.Price (
  ProductID int PRIMARY KEY, Price decimal(10,2),
  ValidFrom datetime2 GENERATED ALWAYS AS ROW START HIDDEN,
  ValidTo   datetime2 GENERATED ALWAYS AS ROW END HIDDEN,
  PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo))
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.PriceHistory,
                              HISTORY_RETENTION_PERIOD = 1 YEAR));
```

| `FOR SYSTEM_TIME` | Returns rows |
|---|---|
| `AS OF t` | valid at instant t |
| `FROM a TO b` | active in the range, upper boundary excluded |
| `BETWEEN a AND b` | same, but rows starting exactly at b included |
| `CONTAINED IN (a, b)` | opened **and** closed inside the range |
| `ALL` | current + history |

Period times are UTC.

### Ledger

| Kind | Allows | Keeps |
|---|---|---|
| Updatable ledger | insert, update, delete | history table + ledger view |
| Append-only ledger | insert only | the rows themselves |

`sp_generate_database_ledger_digest` produces a digest to store outside the database; `sp_verify_database_ledger` checks the data against digests. Ledger detects tampering, it does not prevent reading. Verification fails with an error if a ledger database has a table with a `vector` column.

### Memory-optimized

- Needs a memory-optimized filegroup where you manage files (SQL Server); Azure SQL needs Business Critical or Premium.
- Hash index `BUCKET_COUNT`: about 1 to 2 times the distinct key values.
- Natively compiled procedures use `WITH NATIVE_COMPILATION, SCHEMABINDING` and a `BEGIN ATOMIC` block.

### Graph

```
NODE table  → $node_id
EDGE table  → $edge_id, $from_id, $to_id
```
```sql
CREATE TABLE dbo.Reports (CONSTRAINT EC_Reports CONNECTION (Person TO Person)) AS EDGE;
INSERT dbo.Reports ($from_id, $to_id)
VALUES ((SELECT $node_id FROM Person WHERE ID = 2), (SELECT $node_id FROM Person WHERE ID = 1));
```
Edge constraints limit which node types can connect. Index `$from_id` and `$to_id` for traversal.
