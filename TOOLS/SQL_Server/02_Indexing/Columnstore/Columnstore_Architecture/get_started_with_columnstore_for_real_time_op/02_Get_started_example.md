---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/get_started_with_columnstore_for_real_time_op/02_Get_started_example"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/get-started-with-columnstore-for-real-time-operational-analytics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with columnstore indexes for real-time operational analytics - Get started example

[← Real-time operational analytics explained](<01_Real_time_operational_analytics_ex.md>) · [Blog posts →](<03_Blog_posts.md>) · section 2/6 of [Get started with columnstore indexes for real-time operational analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Get started using columnstore indexes for real-time operational analytics, to run analytics and OLTP workloads on the same database tables at the same time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/get-started-with-columnstore-for-real-time-operational-analytics](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/get-started-with-columnstore-for-real-time-operational-analytics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get started with real-time analytics:

1. Identify the tables in your operational schema that contain data required for analytics.

1. For each table, drop all B-tree indexes that are primarily designed to speed up existing analytics on your OLTP workload. Replace them with a single nonclustered columnstore index. This can improve the overall performance of your OLTP workload since there are fewer indexes to maintain.

    ```sql
    --This example creates a nonclustered columnstore index on an existing OLTP table.
    --Create the table
    CREATE TABLE t_account (
        accountkey int PRIMARY KEY,
        accountdescription nvarchar (50),
        accounttype nvarchar(50),
        unitsold int
    );

    --Create the columnstore index with a filtered condition
    CREATE NONCLUSTERED COLUMNSTORE INDEX account_NCCI
    ON t_account (accountkey, accountdescription, unitsold)
    ;
    ```

     The columnstore index on a memory-optimized table allows operational analytics by integrating In-memory OLTP and columnstore technologies to deliver high performance for both OLTP and analytics workloads. The columnstore index on a memory-optimized table must be the clustered index, in other words it must include all columns.

    ```sql
    -- This example creates a memory-optimized table with a columnstore index.
    CREATE TABLE t_account (
        accountkey int NOT NULL PRIMARY KEY NONCLUSTERED,
        Accountdescription nvarchar (50),
        accounttype nvarchar(50),
        unitsold int,
        INDEX t_account_cci CLUSTERED COLUMNSTORE
        )
        WITH (MEMORY_OPTIMIZED = ON );
    ```

You are now ready to run real-time operational analytics without making any changes to your application. Analytics queries will run against the columnstore index and OLTP operations will keep running against your OLTP B-tree indexes. The OLTP workloads continue to perform, but incur some additional overhead to maintain the columnstore index. See the performance optimizations in the next section.
