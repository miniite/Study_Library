---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/manage_the_query_store/02_Custom_capture_policies"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for managing the Query Store - Custom capture policies

[← Set the optimal Query Store Capture Mode](<01_Set_the_optimal_Query_Store_Captur.md>) · [Query Store maximum size →](<03_Query_Store_maximum_size.md>) · section 2/7 of [Best practices for managing the Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn best practices for managing the SQL Server Query Store, including version specific details, managing custom capture policies, and other performance features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the CUSTOM Query Store Capture Mode is enabled, additional Query Store configurations are available under a new Query Store capture policy setting to fine-tune data collection in a specific server.<br /><br />The new custom settings define what happens during the internal capture policy time threshold. This is a time boundary during which the configurable conditions are evaluated and, if any are true, the query is eligible to be captured by Query Store.

The **Query Store Capture Mode** specifies the query capture policy for Query Store.

- **All**: Captures all queries. This option is the default in SQL Server 2016 (13.x) and SQL Server 2017 (14.x).
- **Auto**: Infrequent queries and queries with insignificant compile and execution duration are ignored. Thresholds for execution count, compile, and runtime duration are internally determined. Starting with SQL Server 2019 (15.x), this is the default option.
- **None**: Query Store stops capturing new queries.
- **Custom**: Allows additional control and the capability to fine-tune the data collection policy. The new custom settings define what happens during the internal capture policy time threshold. This is a time boundary during which the configurable conditions are evaluated and, if any are true, the query is eligible to be captured by Query Store.

Tuning an appropriate custom capture policy for your environment should be considered when:

- The database is very large.
- The database has a large number of unique, ad hoc queries.
- The database has specific size or growth limitations.

**SSMS**

![](<../../../_media/download_8f1574.svg>)**[Download the latest version of SQL Server Management Studio (SSMS)](https://aka.ms/ssms)**

To view current settings in Management Studio:

1. In SQL Server Management Studio Object Explorer, right-click on the database.
1. Select **Properties**.
1. Select **Query Store**. On the **Query Store** page, verify that the **Operation Mode (Requested)** is **Read write**.
1. Change **Query Store Capture Mode** to **Custom**.
1. Note the four capture policy fields under **Query Store Capture Policy** are now enabled and configurable.

**T-SQL**

Use the ALTER DATABASE .. SET syntax to set `QUERY_CAPTURE_MODE = CUSTOM` and then specify options for `QUERY_CAPTURE_POLICY`. See the following T-SQL examples and the [ALTER DATABASE SET options (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#query_capture_policy_option_list--) for details on the custom capture policy options.

---

### Example custom capture policies

The following example sets QUERY_CAPTURE_MODE to AUTO and sets a custom capture mode. Each of the following sets the custom capture policies to its default value in SQL Server 2022 (16.x). Consider adjusting these values to reduce the number of queries captured, and therefore reduce the on-disk footprint of the Query Store. It is recommended to gradually change these values by small increments.

```sql
ALTER DATABASE [QueryStoreDB]
SET QUERY_STORE = ON
    (
      OPERATION_MODE = READ_WRITE,
      CLEANUP_POLICY = ( STALE_QUERY_THRESHOLD_DAYS = 90 ),
      DATA_FLUSH_INTERVAL_SECONDS = 900,
      MAX_STORAGE_SIZE_MB = 1000,
      INTERVAL_LENGTH_MINUTES = 60,
      SIZE_BASED_CLEANUP_MODE = AUTO,
      QUERY_CAPTURE_MODE = CUSTOM,
      QUERY_CAPTURE_POLICY = (
        STALE_CAPTURE_POLICY_THRESHOLD = 24 HOURS,
        EXECUTION_COUNT = 30,
        TOTAL_COMPILE_CPU_TIME_MS = 1000,
        TOTAL_EXECUTION_CPU_TIME_MS = 100
      )
    );
```

The following sample query alters an existing Query Store to use a custom capture policy that overrides the default settings for `EXECUTION_COUNT` and `TOTAL_COMPILE_CPU_TIME_MS`.

```sql
ALTER DATABASE [QueryStoreDB]
SET QUERY_STORE = ON
    (
      QUERY_CAPTURE_MODE = CUSTOM,
      QUERY_CAPTURE_POLICY = (
        EXECUTION_COUNT = 100,
        TOTAL_COMPILE_CPU_TIME_MS = 10000
      )
    );
```
