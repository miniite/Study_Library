# D1/D3. Index walkthrough: the 6 index types, when to use, when to skip

[Index](00_Index.md) · [Database objects](01_D1_Database_Objects.md) · [Performance](04_D2_Performance_Transactions.md) · [Search and RAG](07_D3_Search_RAG.md) · [Short notes](../SHORT_NOTES/02_Domain1_Design_Develop.md)

**The six:** 1 clustered · 2 nonclustered · 3 columnstore · 4 full-text · 5 JSON · 6 vector.
Filtered, unique and covering are options of nonclustered (2). Hash, XML and spatial are in [other indexes](#other-indexes-you-may-meet).

**Which code runs where**

| Sections | Runs on | Status here |
|---|---|---|
| Setup, 1, 2, 3 | SQL Server 2022 or later | run on a local SQL Server 2022 Express |
| 4 full-text | any edition with Full-Text Search installed | not run |
| 5 JSON, 6 vector | SQL Server 2025 or Azure SQL (see each section) | not run; syntax taken from the Microsoft Learn copies in your library |

---

## Pick in 20 seconds

```
What is the query doing?
│
├── finding a FEW rows by a value or range
│     ├── it is how the table is mostly read and ordered ........ 1 CLUSTERED
│     └── another column, or a second way in .................... 2 NONCLUSTERED
│            ├── only a fixed subset (Status='Open') ............    filtered
│            ├── no duplicates allowed ..........................    unique
│            └── plan shows Key Lookup ..........................    add INCLUDE
│
├── SUM / COUNT / GROUP BY over MILLIONS of rows ................ 3 COLUMNSTORE
│     ├── warehouse or log table ................................    clustered columnstore
│     └── live OLTP table that also reports .....................    nonclustered columnstore
│
├── finding WORDS or phrases inside text ........................ 4 FULL-TEXT
├── filtering on a property INSIDE a json column ................ 5 JSON
└── finding rows with similar MEANING (embeddings) .............. 6 VECTOR
```

| # | Index | Good for | How many per table | Main cost |
|---|---|---|---|---|
| 1 | Clustered | ranges, ordering, primary access | 1 | choice affects every other index |
| 2 | Nonclustered | selective lookups | up to 999 | each one slows writes, takes space |
| 3 | Columnstore | scans and aggregates | 1 columnstore (2022 and earlier) | poor at single-row work |
| 4 | Full-text | words, phrases, inflections | 1 | separate population, extra feature |
| 5 | JSON | paths inside `json` | 1 per `json` column | offline build only |
| 6 | Vector | nearest neighbours | per vector column | approximate answers |

---

## Setup (run once)

```sql
CREATE TABLE dbo.Orders (
    OrderID    int IDENTITY(1,1) NOT NULL,
    CustomerID int           NOT NULL,
    OrderDate  datetime2(0)  NOT NULL,
    Status     varchar(10)   NOT NULL,
    Amount     decimal(12,2) NOT NULL,
    Email      varchar(100)  NULL,
    Notes      nvarchar(200) NULL
);

INSERT dbo.Orders (CustomerID, OrderDate, Status, Amount, Email, Notes)
SELECT value % 5000,
       DATEADD(MINUTE, value, '2025-01-01'),
       CASE WHEN value % 100 = 0 THEN 'Open' ELSE 'Closed' END,   -- 1 % open
       (value % 900) + 10.00,
       CASE WHEN value % 2 = 0 THEN CONCAT('u', value, '@example.com') END,   -- half are NULL
       N'standard delivery'
FROM GENERATE_SERIES(1, 200000);     -- needs compatibility level 160
GO
```

At this point the table is a **heap** (no clustered index). Turn on the measurements while you experiment, and press `Ctrl+M` in SSMS for the actual plan:

```sql
SET STATISTICS IO ON;    -- compare "logical reads" before and after each index
SET STATISTICS TIME ON;
```

---

## 1. Clustered index

**What it is:** the table itself, stored as a B-tree in key order. One per table.

**Scenario:** an order table that mostly receives new orders and is read by order number or by a run of recent orders.

```sql
ALTER TABLE dbo.Orders ADD CONSTRAINT PK_Orders PRIMARY KEY CLUSTERED (OrderID);
GO
SELECT OrderID, CustomerID, Amount
FROM dbo.Orders
WHERE OrderID BETWEEN 150000 AND 150100;     -- Clustered Index Seek
```

**Different key from the primary key.** If most queries are date ranges, make the primary key nonclustered and cluster on the date:

```sql
CREATE TABLE dbo.OrderEvent (
    EventID   bigint IDENTITY NOT NULL,
    EventDate datetime2(0)    NOT NULL,
    Detail    nvarchar(200)   NULL,
    CONSTRAINT PK_OrderEvent PRIMARY KEY NONCLUSTERED (EventID));

CREATE UNIQUE CLUSTERED INDEX CIX_OrderEvent ON dbo.OrderEvent (EventDate, EventID);
```

**A good key is:** narrow · unique · ever-increasing · never updated.

| Choose it when | Skip or change it when |
|---|---|
| almost every table (default choice) | staging table: bulk load, read all, truncate → leave a heap |
| range and `ORDER BY` queries on the key | key is a random `NEWID()` → page splits; use identity or `NEWSEQUENTIALID()` |
| foreign keys point at a small integer | key is wide (it is copied into every nonclustered index) |
| | key values are updated often |
| | very high concurrent inserts fight for the last page → `OPTIMIZE_FOR_SEQUENTIAL_KEY = ON` |

**Library:** [Clustered indexes](../../../../TOOLS/SQL_Server/02_Indexing/Clustered_Indexes/_index.md) · [Clustered indexes and indexed views](../../../../TOOLS/SQL_Server/SQL_Server_Platform/Clustered_Indexes_and_Indexed_Views.md) · [Design guide: clustered](../../../../TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/08_Clustered_index_design_guidelines.md) · [Heaps](../../../../TOOLS/SQL_Server/01_Architecture_and_Storage/Heaps_and_Forwarded_Records/_index.md) · [Page splits and fill factor](../../../../TOOLS/SQL_Server/01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/_index.md)

---

## 2. Nonclustered index

**What it is:** a separate B-tree holding the key columns plus a pointer to the row (the clustered key).

### 2a. Plain, then covering

**Scenario:** the support screen lists one customer's orders.

```sql
CREATE INDEX IX_Orders_Customer ON dbo.Orders (CustomerID);
GO
SELECT OrderDate, Amount FROM dbo.Orders WHERE CustomerID = 42;
-- 40 rows: the optimizer can seek and then do one Key Lookup per row
```

Add the other columns at the leaf so the lookups disappear:

```sql
CREATE INDEX IX_Orders_Customer ON dbo.Orders (CustomerID, OrderDate)   -- key: filter, then sort
INCLUDE (Amount)                                                        -- returned only
WITH (DROP_EXISTING = ON);
GO
SELECT OrderDate, Amount FROM dbo.Orders WHERE CustomerID = 42 ORDER BY OrderDate;
-- Index Seek only: no Key Lookup, no Sort
```

**Key order:** equality columns first, then range or sort columns. `(CustomerID, OrderDate)` helps `WHERE CustomerID = 42`, not `WHERE OrderDate = ...` alone.

### 2b. Filtered

**Scenario:** a worker polls open orders, which are 1 % of the table.

```sql
CREATE INDEX IX_Orders_Open ON dbo.Orders (OrderDate)
INCLUDE (CustomerID, Amount)
WHERE Status = 'Open';
GO
SELECT OrderDate, CustomerID, Amount FROM dbo.Orders
WHERE Status = 'Open' ORDER BY OrderDate;           -- uses the small index
```

With `WHERE Status = @s` the optimizer cannot prove the filter matches, so it ignores the index unless you add `OPTION (RECOMPILE)`.

### 2c. Unique

**Scenario:** e-mail must be unique, but many rows have none.

```sql
CREATE UNIQUE INDEX UX_Orders_Email ON dbo.Orders (Email)
WHERE Email IS NOT NULL;
```

A `UNIQUE` constraint allows only one `NULL`; the filtered unique index allows many.

### 2d. The function trap (index exists but is not used)

```sql
SELECT COUNT(*) FROM dbo.Orders WHERE YEAR(OrderDate) = 2025 AND CustomerID = 42;   -- date part cannot seek
SELECT COUNT(*) FROM dbo.Orders
WHERE CustomerID = 42 AND OrderDate >= '2025-01-01' AND OrderDate < '2026-01-01';   -- seeks on both
```

| Choose it when | Skip it when |
|---|---|
| the filter returns a small part of the table | the query returns a large share of rows (a scan is cheaper) |
| join and foreign key columns | the column has very few values (`Status`, `Gender`) → filtered index instead |
| a plan shows Key Lookup on a frequent query | the table is tiny (a few pages) |
| uniqueness must be enforced | an existing index already starts with the same columns → widen that one |
| | the table is write-heavy and the query is rare |

**Check before and after adding one**

```sql
SELECT i.name, s.user_seeks, s.user_scans, s.user_lookups, s.user_updates
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s
       ON s.object_id = i.object_id AND s.index_id = i.index_id AND s.database_id = DB_ID()
WHERE i.object_id = OBJECT_ID('dbo.Orders');
-- many updates and no seeks or scans = a candidate to drop (counters reset on restart)
```

**Library:** [Nonclustered indexes](../../../../TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/_index.md) · [Covering and included columns](../../../../TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Covering_and_Included_Columns/_index.md) · [Filtered indexes](../../../../TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes/_index.md) · [T-SQL: filtered indexes and plan cache](../../../../TOOLS/SQL_Server/T-SQL/Filtered_Indexes_and_Plan_Cache.md) · [Unique indexes](../../../../TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/create_unique_indexes.md) · [Seeks, scans, lookups](../../../../TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/Seeks_Scans_and_Lookups/_index.md) · [Composite column order](../../../../01_Databases_and_SQL/Query_Performance/Indexing/Composite_Indexes_and_Column_Order.md) · [Sargability](../../../../01_Databases_and_SQL/Query_Performance/Execution_Plans/Statistics_and_Sargability.md) · [OR conditions](../../../../TOOLS/SQL_Server/SQL_Server_Platform/OR_Conditions_and_Index_Usage.md) · [Index DMVs](../../../../TOOLS/SQL_Server/02_Indexing/Index_Analysis_DMVs/_index.md)

---

## 3. Columnstore index

**What it is:** data stored column by column, compressed, in rowgroups of up to 1,048,576 rows. A query reads only the columns it needs, skips segments, and runs in batch mode.

### 3a. Nonclustered columnstore: reporting on a live table

**Scenario:** the same `Orders` table takes inserts all day, and a dashboard totals sales by status and month.

```sql
CREATE NONCLUSTERED COLUMNSTORE INDEX NCCI_Orders
ON dbo.Orders (OrderDate, Status, Amount, CustomerID);
GO
SELECT Status, DATETRUNC(MONTH, OrderDate) AS Mth, SUM(Amount) AS Total, COUNT(*) AS Cnt
FROM dbo.Orders
GROUP BY Status, DATETRUNC(MONTH, OrderDate);
```

Small writes still use the rowstore indexes; the report uses the columnstore.

### 3b. Clustered columnstore: the fact table

**Scenario:** a sales history loaded in large batches, queried only by totals.

```sql
CREATE TABLE dbo.SalesFact (
    SaleDate  date          NOT NULL,
    ProductID int           NOT NULL,
    Qty       int           NOT NULL,
    Amount    decimal(12,2) NOT NULL,
    INDEX CCI_SalesFact CLUSTERED COLUMNSTORE);
GO
INSERT dbo.SalesFact
SELECT DATEADD(DAY, value % 365, '2025-01-01'), value % 200, 1 + value % 5, 10.00 + value % 90
FROM GENERATE_SERIES(1, 500000);
GO
SELECT ProductID, SUM(Amount) FROM dbo.SalesFact
WHERE SaleDate >= '2025-12-01' GROUP BY ProductID;

-- rowgroup health: COMPRESSED is good; many small OPEN or CLOSED groups are not
SELECT state_desc, total_rows, deleted_rows, trim_reason_desc
FROM sys.dm_db_column_store_row_group_physical_stats
WHERE object_id = OBJECT_ID('dbo.SalesFact');
```

| Fact | Detail |
|---|---|
| Bulk load | 102,400+ rows in one batch go straight to compressed rowgroups |
| Smaller inserts | land in the delta store first |
| Also need single-row seeks or a primary key | add a nonclustered B-tree index on top |
| Segment elimination on date | load in date order, or use `ORDER (SaleDate)` where supported |
| Cleanup | `ALTER INDEX CCI_SalesFact ON dbo.SalesFact REORGANIZE;` |

| Choose it when | Skip it when |
|---|---|
| millions of rows, aggregates over a few columns | under about 1 million rows per partition |
| warehouse facts, logs, IoT | queries fetch single rows or small ranges |
| storage must shrink | more than about 10 % of operations are updates or deletes (clustered) |
| reports on live OLTP data (nonclustered) | data is short-lived staging |

**Library:** [Columnstore](../../../../TOOLS/SQL_Server/02_Indexing/Columnstore/_index.md) · [Design guidance](../../../../TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_design_guidance/_index.md) · [With rowstore](../../../../TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_with_Rowstore/_index.md) · [Batch mode](../../../../TOOLS/SQL_Server/02_Indexing/Columnstore/Batch_Mode_Execution/_index.md) · [Segment elimination](../../../../TOOLS/SQL_Server/02_Indexing/Columnstore/Segment_and_Rowgroup_Elimination/_index.md) · [Loading and maintenance](../../../../TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance/_index.md)

---

## 4. Full-text index

**What it is:** an index of the words in text columns, so you can search words, phrases, prefixes and word forms.

**Scenario:** search help articles for "mountain bike", including "bikes" and "riding".

```sql
CREATE TABLE dbo.Article (
    ArticleID int NOT NULL CONSTRAINT PK_Article PRIMARY KEY,
    Title     nvarchar(200) NOT NULL,
    Body      nvarchar(max) NOT NULL);
GO
CREATE FULLTEXT CATALOG ftc AS DEFAULT;
GO
CREATE FULLTEXT INDEX ON dbo.Article (Title LANGUAGE 1033, Body LANGUAGE 1033)
    KEY INDEX PK_Article              -- unique, single column, not nullable
    WITH CHANGE_TRACKING AUTO;
GO
SELECT ArticleID, Title FROM dbo.Article
WHERE CONTAINS((Title, Body), N'"mountain bike" OR FORMSOF(INFLECTIONAL, ride)');

SELECT a.ArticleID, a.Title, k.[RANK]
FROM CONTAINSTABLE(dbo.Article, Body, N'"bik*"') AS k
JOIN dbo.Article AS a ON a.ArticleID = k.[KEY]
ORDER BY k.[RANK] DESC;
```

| Choose it when | Skip it when |
|---|---|
| word or phrase search in long text | `LIKE 'abc%'` is enough → nonclustered index |
| ranking, prefixes, inflections, synonyms | you need any substring (`'%abc%'`): full-text matches words, not fragments |
| keyword half of hybrid search | you need search by meaning → vector |
| | the feature is not installed (check `SERVERPROPERTY('IsFullTextInstalled')`) |

**Library:** [Special indexes](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/_index.md) · [CREATE FULLTEXT INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_fulltext_index_transact_sql/_index.md) · [ALTER FULLTEXT INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/alter_fulltext_index_transact_sql/_index.md) · [JSON and text-search indexes](../../../../01_Databases_and_SQL/Query_Performance/Indexing/JSON_and_Text_Search_Indexes.md)

---

## 5. JSON index

**What it is:** an index over the paths inside a column of the `json` type. SQL Server 2025, Azure SQL Database, Managed Instance, Fabric SQL database. Check the current preview status for your platform.

**Scenario:** products have different attributes, and users filter on whichever exists.

```sql
CREATE TABLE dbo.Product (
    ProductID  int NOT NULL PRIMARY KEY CLUSTERED,   -- required
    Attributes json NULL);
GO
INSERT dbo.Product VALUES
 (1, '{"color":"red",  "size":42, "tags":["road","sale"]}'),
 (2, '{"color":"blue", "size":38, "tags":["city"]}');
GO
CREATE JSON INDEX IXJ_Product ON dbo.Product (Attributes)
    FOR ('$.color', '$.size', '$.tags');        -- omit FOR to index every path
GO
SELECT ProductID FROM dbo.Product WHERE JSON_VALUE(Attributes, '$.color') = 'red';
SELECT ProductID FROM dbo.Product WHERE JSON_VALUE(Attributes, '$.size' RETURNING int) = 42;
SELECT ProductID FROM dbo.Product WHERE JSON_CONTAINS(Attributes, 'sale', '$.tags[*]') = 1;
```

With only two rows the optimizer may still scan; the gain shows on a large table.

**One property only, or an older version:** computed column plus a normal index.

```sql
ALTER TABLE dbo.Product ADD Color AS CAST(JSON_VALUE(Attributes, '$.color') AS nvarchar(20));
GO
CREATE INDEX IX_Product_Color ON dbo.Product (Color);
```

| Choose it when | Skip it when |
|---|---|
| filters on many or unpredictable paths | one or two known paths → computed column + index |
| `JSON_VALUE`, `JSON_PATH_EXISTS`, `JSON_CONTAINS` predicates | the column is `nvarchar(max)`, not `json` |
| | the value is filtered or joined constantly → make it a real column |
| | you need `LIKE` or `IS NULL` on the path (not supported) |
| | the table is memory-optimized, or the build must be online |

**Library:** [CREATE JSON INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_json_index_transact_sql/_index.md) · [Supported predicates](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_json_index_transact_sql/02_Predicates_supported_with_a_JSON_i.md) · [JSON and XML in T-SQL](../../../../TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML/_index.md) · [Indexes on computed columns](../../../../TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/indexes_on_computed_columns.md)

---

## 6. Vector index

**What it is:** a DiskANN graph over a `vector` column that finds **approximately** the nearest rows.

| Platform | State (per your library copy) |
|---|---|
| Azure SQL Database, Fabric SQL database, MI (always-up-to-date) | generally available, latest index version: table stays writable |
| SQL Server 2025 | preview, needs `PREVIEW_FEATURES = ON`, earlier index behaviour |

**Scenario:** "find articles that mean something like this question". Three dimensions keep the demo readable; real embeddings have hundreds or more.

```sql
ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW_FEATURES = ON;   -- SQL Server 2025 only
GO
CREATE TABLE dbo.Doc (
    DocID     int NOT NULL PRIMARY KEY CLUSTERED,
    Category  nvarchar(20) NOT NULL,
    Embedding vector(3) NOT NULL);
GO
INSERT dbo.Doc (DocID, Category, Embedding)          -- latest version needs 100+ rows
SELECT value,
       CASE WHEN value % 2 = 0 THEN N'bike' ELSE N'shoe' END,
       CAST(JSON_ARRAY(value % 7 + 1, value % 11 + 1, value % 13 + 1) AS vector(3))
FROM GENERATE_SERIES(1, 500);
GO
CREATE VECTOR INDEX VIX_Doc ON dbo.Doc (Embedding)
    WITH (METRIC = 'cosine', TYPE = 'DiskANN');
CREATE INDEX IX_Doc_Category ON dbo.Doc (Category);   -- helps filtered vector search
GO
DECLARE @q vector(3) = '[1, 2, 3]';

-- A. exact: reads every candidate, never uses the vector index
SELECT TOP (5) DocID, VECTOR_DISTANCE('cosine', Embedding, @q) AS dist
FROM dbo.Doc
WHERE Category = N'bike'
ORDER BY dist;

-- B. approximate, latest index version (Azure SQL, Fabric)
SELECT TOP (5) WITH APPROXIMATE d.DocID, s.distance
FROM VECTOR_SEARCH(TABLE = dbo.Doc AS d, COLUMN = Embedding,
                   SIMILAR_TO = @q, METRIC = 'cosine') AS s
WHERE d.Category = N'bike'
ORDER BY s.distance;

-- C. approximate, earlier syntax (SQL Server 2025 preview)
SELECT d.DocID, s.distance
FROM VECTOR_SEARCH(TABLE = dbo.Doc AS d, COLUMN = Embedding,
                   SIMILAR_TO = @q, METRIC = 'cosine', TOP_N = 5) AS s
ORDER BY s.distance;
```

Run B **or** C, whichever your platform accepts, each in its own batch with the `DECLARE`.

| Choose it when | Skip it when |
|---|---|
| large vector set and a latency target | small table, or a filter leaves a few thousand rows → exact `VECTOR_DISTANCE` |
| near-best results are acceptable (RAG) | the true nearest rows are mandatory |
| query metric matches the index metric | exact words, codes or IDs → full-text or nonclustered |
| | earlier index version and the table must stay writable |
| | you need partitioning or `TRUNCATE TABLE` (preview limits) |

**Library:** [CREATE VECTOR INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/_index.md) · [Limitations](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/04_Limitations_and_considerations.md) · [Vector similarity in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/Vector_Similarity_in_SQL.md)

---

## Scenario drill (answer first, then read the right column)

| # | Scenario | Pick | Why not the obvious other |
|---|---|---|---|
| 1 | 80 M-row sales history, monthly totals, nightly bulk load | clustered columnstore | many B-trees: large and slow to aggregate |
| 2 | OLTP orders table, live dashboard, no ETL | nonclustered columnstore | clustered columnstore hurts single-row updates |
| 3 | `WHERE CustomerID = @c ORDER BY OrderDate`, returns `Amount` | nonclustered `(CustomerID, OrderDate) INCLUDE (Amount)` | index on `OrderDate` alone cannot seek the customer |
| 4 | 0.5 % of a queue table is `Pending`, polled every second | filtered index | full index on `Status`: low selectivity, bigger |
| 5 | Unique tax number, optional column | unique filtered index | `UNIQUE` constraint allows one `NULL` only |
| 6 | Staging table: load, transform, truncate | no index (heap) | indexes only slow the load |
| 7 | Search manuals for "hydraulic pump" and "pumping" | full-text | `LIKE '%pump%'` scans and does not rank |
| 8 | Filter on any of dozens of JSON attributes | JSON index | one computed column per attribute does not scale |
| 9 | Filter on `$.sku` only, SQL Server 2022 | computed column + index | JSON index needs the 2025 `json` type |
| 10 | 30 M embeddings, answer in milliseconds | vector index | `VECTOR_DISTANCE` reads every row |
| 11 | 2,000 documents per tenant, must be the true top 5 | no vector index; exact search + index on `TenantID` | approximate search may miss rows |
| 12 | Error codes like `E-4471` must match exactly | nonclustered index | vector search matches meaning, not identifiers |
| 13 | Questions use synonyms **and** product codes | full-text + vector, merged with RRF | either one alone misses half |
| 14 | Delete a month of data instantly | partitioning with aligned indexes and `SWITCH` | an index does not make bulk `DELETE` instant |
| 15 | Query has `WHERE YEAR(OrderDate) = 2025` and scans | rewrite as a date range | a new index does not fix the function |

## Before you create any index

```
1. Is the query slow and frequent?            no → stop
2. Can the predicate seek? (no function, same data type)   no → rewrite first
3. Does an existing index nearly fit?         yes → widen it
4. Which type? use the tree at the top
5. Measure logical reads and write cost, before and after
```

## Other indexes you may meet

| Index | Use | Library |
|---|---|---|
| Hash (memory-optimized) | equality lookups only; size `BUCKET_COUNT` about 1-2 × distinct keys | [Memory-optimized indexes](../../../../TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes/_index.md) |
| XML | queries inside `xml` columns | [CREATE XML INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_xml_index_transact_sql/_index.md) |
| Spatial | `geography` / `geometry` searches | [CREATE SPATIAL INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_spatial_index_transact_sql/_index.md) |
| Partitioned | any index split like its table | [Partitioned indexes](../../../../TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/_index.md) |
