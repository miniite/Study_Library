---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sample_database_for_in_memory_oltp/08_Memory_and_disk_space_utilization"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample database for in-memory OLTP - Memory and disk space utilization in the sample

[← Performance measurements using the demo workload](<07_Performance_measurements_using_the.md>) · [Related content →](<09_Related_content.md>) · section 8/9 of [Sample database for in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn about the In-Memory OLTP feature and its performance benefits. This sample shows memory-optimized tables and natively compiled stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the following example, we describe what to expect in terms of memory and disk space utilization for the sample database. We also show the results from on a test server with 16 logical cores.

### Memory utilization for the memory-optimized tables

#### Overall utilization of the database

The following query can be used to obtain the total memory utilization for In-Memory OLTP in the system.

```sql
SELECT type,
       name,
       pages_kb / 1024 AS pages_MB
FROM sys.dm_os_memory_clerks
WHERE type LIKE '%xtp%';
```

Snapshot after the database has just been created:

| type | name | pages_MB |
| --- | --- | --- |
| MEMORYCLERK_XTP | Default | 94 |
| MEMORYCLERK_XTP | DB_ID_5 | 877 |
| MEMORYCLERK_XTP | Default | 0 |
| MEMORYCLERK_XTP | Default | 0 |

The default memory clerks contain system-wide memory structures and are relatively small. The memory clerk for the user database, in this case database with ID 5 (the `database_id` might differ in your instance), is about 900 MB.

#### Memory utilization per table

The following query can be used to drill down into the memory utilization of the individual tables and their indexes:

```sql
SELECT object_name(t.object_id) AS [Table name],
       memory_allocated_for_table_kb,
       memory_allocated_for_indexes_kb
FROM sys.dm_db_xtp_table_memory_stats AS dms
     INNER JOIN sys.tables AS t
         ON dms.object_id = t.object_id
WHERE t.type = 'U';
```

The following table displays the results of this query for a fresh installation of the sample:

| Table name | `memory_allocated_for_table_kb` | `memory_allocated_for_indexes_kb` |
| --- | --- | --- |
| `SpecialOfferProduct_inmem` | 64 | 3840 |
| `DemoSalesOrderHeaderSeed` | 1984 | 5504 |
| `SalesOrderDetail_inmem` | 15316 | 663552 |
| `DemoSalesOrderDetailSeed` | 64 | 10432 |
| `SpecialOffer_inmem` | 3 | 8192 |
| `SalesOrderHeader_inmem` | 7168 | 147456 |
| `Product_inmem` | 124 | 12352 |

As you can see, the tables are fairly small: `SalesOrderHeader_inmem` is about 7 MB, and `SalesOrderDetail_inmem` is about 15 MB in size.

What is striking here is the size of the memory allocated for indexes, compared to the size of the table data. That is because the hash indexes in the sample are presized for a larger data size. Hash indexes have a fixed size, and thus their size doesn't grow with the size of data in the table.

#### Memory utilization after running the workload

After insert 10 million sales orders, the all-up memory utilization looks similar to the following query:

```sql
SELECT type,
       name,
       pages_kb / 1024 AS pages_MB
FROM sys.dm_os_memory_clerks
WHERE type LIKE '%xtp%';
```

Here's the result set.

| `type` | `name` | `pages_MB` |
| --- | --- | --- |
| MEMORYCLERK_XTP | Default | 146 |
| MEMORYCLERK_XTP | DB_ID_5 | 7374 |
| MEMORYCLERK_XTP | Default | 0 |
| MEMORYCLERK_XTP | Default | 0 |

As you can see, SQL Server is using a bit under 8 GB for the memory-optimized tables and indexes in the sample database.

Looking at the detailed memory usage per table after one example run:

```sql
SELECT object_name(t.object_id) AS [Table name],
       memory_allocated_for_table_kb,
       memory_allocated_for_indexes_kb
FROM sys.dm_db_xtp_table_memory_stats AS dms
     INNER JOIN sys.tables AS t
         ON dms.object_id = t.object_id
WHERE t.type = 'U';
```

Here's the result set.

| `Table name` | `memory_allocated_for_table_kb` | `memory_allocated_for_indexes_kb` |
| --- | --- | --- |
| SalesOrderDetail_inmem | 5113761 | 663552 |
| DemoSalesOrderDetailSeed | 64 | 10368 |
| SpecialOffer_inmem | 2 | 8192 |
| SalesOrderHeader_inmem | 1575679 | 147456 |
| Product_inmem | 111 | 12032 |
| SpecialOfferProduct_inmem | 64 | 3712 |
| DemoSalesOrderHeaderSeed | 1984 | 5504 |

We can see a total of about 6.5 GB of data. The size of the indexes on the table `SalesOrderHeader_inmem` and `SalesOrderDetail_inmem` is the same as the size of the indexes before inserting the sales orders. The index size didn't change because both tables are using hash indexes, and hash indexes are static.

#### After demo reset

The stored procedure `Demo.usp_DemoReset` can be used to reset the demo. It deletes the data in the tables `SalesOrderHeader_inmem` and `SalesOrderDetail_inmem`, and reseeds the data from the original tables `SalesOrderHeader` and `SalesOrderDetail`.

Now, even though the rows in the tables were deleted, this doesn't mean that memory is reclaimed immediately. SQL Server reclaims memory from deleted rows in memory-optimized tables in the background, as needed. You see that immediately after demo reset, with no transactional workload on the system, memory from deleted rows isn't yet reclaimed:

```sql
SELECT type,
       name,
       pages_kb / 1024 AS pages_MB
FROM sys.dm_os_memory_clerks
WHERE type LIKE '%xtp%';
```

Here's the result set.

| `type` | `name` | `pages_MB` |
| --- | --- | --- |
| MEMORYCLERK_XTP | Default | 2261 |
| MEMORYCLERK_XTP | DB_ID_5 | 7396 |
| MEMORYCLERK_XTP | Default | 0 |
| MEMORYCLERK_XTP | Default | 0 |

This is expected: memory is reclaimed when the transactional workload is running.

If you start a second run of the demo workload you see the memory utilization decrease initially, as the previously deleted rows are cleaned up. At some point, the memory size increases again until the workload finishes. After inserting 10 million rows after demo reset, the memory utilization is very similar to the utilization after the first run. For example:

```sql
SELECT type,
       name,
       pages_kb / 1024 AS pages_MB
FROM sys.dm_os_memory_clerks
WHERE type LIKE '%xtp%';
```

Here's the result set.

| `type` | `name` | `pages_MB` |
| --- | --- | --- |
| MEMORYCLERK_XTP | Default | 1863 |
| MEMORYCLERK_XTP | DB_ID_5 | 7390 |
| MEMORYCLERK_XTP | Default | 0 |
| MEMORYCLERK_XTP | Default | 0 |

### Disk utilization for memory-optimized tables

The overall on-disk size for the checkpoint files of a database at a given time can be found using the query:

```sql
SELECT SUM(df.size) * 8 / 1024 AS [On-disk size in MB]
FROM sys.filegroups AS f
     INNER JOIN sys.database_files AS df
         ON f.data_space_id = df.data_space_id
WHERE f.type = N'FX';
```

#### Initial state

When the sample filegroup and sample memory-optimized tables are created initially, several checkpoint files are precreated and the system starts filling the files - the number of checkpoint files precreated depends on the number of logical processors in the system. As the sample is initially very small, the precreated files are mostly empty after initial create.

The following code shows the initial on-disk size for the sample on a machine with 16 logical processors:

```sql
SELECT SUM(df.size) * 8 / 1024 AS [On-disk size in MB]
FROM sys.filegroups AS f
     INNER JOIN sys.database_files AS df
         ON f.data_space_id = df.data_space_id
WHERE f.type = N'FX';
```

Here's the result set.

| On-disk size in MB |
| --- |
| 2312 |

As you can see, there's a big discrepancy between the on-disk size of the checkpoint files, which is 2.3 GB, and the actual data size, which is closer to 30 MB.

Looking closer at where the disk-space utilization comes from, you can use the following query. The size on disk returned by this query is approximate for files with state in 5 (REQUIRED FOR BACKUP/HA), 6 (IN TRANSITION TO TOMBSTONE), or 7 (TOMBSTONE).

```sql
SELECT state_desc,
       file_type_desc,
       COUNT(*) AS [count],
       SUM(CASE WHEN state = 5 AND file_type = 0 THEN 128 * 1024 * 1024
                WHEN state = 5 AND file_type = 1 THEN 8 * 1024 * 1024
                WHEN state IN (6, 7) THEN 68 * 1024 * 1024
           ELSE file_size_in_bytes END) / 1024 / 1024 AS [on-disk size MB]
FROM sys.dm_db_xtp_checkpoint_files
GROUP BY state, state_desc, file_type, file_type_desc
ORDER BY state, file_type;
```

For the initial state of the sample, the result looks something like the following table for a server with 16 logical processors:

| state_desc | file_type_desc | count | on-disk size MB |
| --- | --- | --- | --- |
| PRECREATED | DATA | 16 | 2048 |
| PRECREATED | DELTA | 16 | 128 |
| UNDER CONSTRUCTION | DATA | 1 | 128 |
| UNDER CONSTRUCTION | DELTA | 1 | 8 |

As you can see, most of the space is used by precreated data and delta files. SQL Server precreated one pair of (data, delta) files per logical processor. In addition, data files are presized at 128 MB, and delta files at 8 MB, in order to make inserting data into these files more efficient.

The actual data in the memory-optimized tables is in the single data file.

#### After running the workload

After a single test run that inserts 10 million sales orders, the overall on-disk size looks something like this (for a 16-core test server):

```sql
SELECT SUM(df.size) * 8 / 1024 AS [On-disk size in MB]
FROM sys.filegroups AS f
     INNER JOIN sys.database_files AS df
         ON f.data_space_id = df.data_space_id
WHERE f.type = N'FX';
```

Here's the result set.

| On-disk size in MB |
| --- |
| 8828 |

The on-disk size is close to 9 GB, which comes close to the in-memory size of the data.

Looking more closely at the sizes of the checkpoint files across the various states:

```sql
SELECT state_desc,
       file_type_desc,
       COUNT(*) AS [count],
       SUM(CASE WHEN state = 5 AND file_type = 0 THEN 128 * 1024 * 1024
                WHEN state = 5 AND file_type = 1 THEN 8 * 1024 * 1024
                WHEN state IN (6, 7) THEN 68 * 1024 * 1024
            ELSE file_size_in_bytes END) / 1024 / 1024 AS [on-disk size MB]
FROM sys.dm_db_xtp_checkpoint_files
GROUP BY state, state_desc, file_type, file_type_desc
ORDER BY state, file_type;
```

Here's the result set.

| `state_desc` | `file_type_desc` | `count` | `on-disk size MB` |
| --- | --- | --- | --- |
| PRECREATED | DATA | 16 | 2048 |
| PRECREATED | DELTA | 16 | 128 |
| UNDER CONSTRUCTION | DATA | 1 | 128 |
| UNDER CONSTRUCTION | DELTA | 1 | 8 |

We still have 16 pairs of precreated files, ready to go as checkpoints are closed.

There's one pair under construction, which is used until the current checkpoint is closed. Along with the active checkpoint files this gives about 6.5 GB of disk utilization for 6.5 GB of data in memory. Recall that indexes aren't persisted on disk, and thus the overall size on disk is smaller than the size in memory in this case.

#### After demo reset

After demo reset, disk space isn't reclaimed immediately if there's no transactional workload on the system, and there aren't database checkpoints. For checkpoint files to be moved through their various stages and eventually be discarded, several checkpoints and log truncation events need to happen, to initiate merge of checkpoint files, as well as to initiate garbage collection. These happen automatically if you have a transactional workload in the system (and take regular log backups, in case you're using the FULL recovery model), but not when the system is idle, as in a demo scenario.

In the example, after demo reset, you might see something like:

```sql
SELECT SUM(df.size) * 8 / 1024 AS [On-disk size in MB]
FROM sys.filegroups AS f
     INNER JOIN sys.database_files AS df
         ON f.data_space_id = df.data_space_id
WHERE f.type = N'FX';
```

Here's the result set.

| On-disk size in MB |
| --- |
| 11839 |

At nearly 12 GB, this is significantly more than the 9 GB we had before the demo reset. This is because some checkpoint file merges were started, but some of the merge targets haven't yet been installed, and some of the merge source files haven't yet been cleaned up, as can be seen from the following example:

```sql
SELECT state_desc,
       file_type_desc,
       COUNT(*) AS [count],
       SUM(CASE WHEN state = 5 AND file_type = 0 THEN 128 * 1024 * 1024
                WHEN state = 5 AND file_type = 1 THEN 8 * 1024 * 1024
                WHEN state IN (6, 7) THEN 68 * 1024 * 1024
           ELSE file_size_in_bytes END) / 1024 / 1024 AS [on-disk size MB]
FROM sys.dm_db_xtp_checkpoint_files
GROUP BY state, state_desc, file_type, file_type_desc
ORDER BY state, file_type;
```

Here's the result set.

| `state_desc` | `file_type_desc` | `count` | `on-disk size MB` |
| --- | --- | --- | --- |
| PRECREATED | DATA | 16 | 2048 |
| PRECREATED | DELTA | 16 | 128 |
| ACTIVE | DATA | 38 | 5152 |
| ACTIVE | DELTA | 38 | 1331 |
| MERGE TARGET | DATA | 7 | 896 |
| MERGE TARGET | DELTA | 7 | 56 |
| MERGED SOURCE | DATA | 13 | 1772 |
| MERGED SOURCE | DELTA | 13 | 455 |

Merge targets are installed and merged source are cleaned up as transactional activity happens in the system.

After a second run of the demo workload, inserting 10 million sales orders after the demo reset, you see that the files constructed during the first run of the workload were cleaned up. If you run the previous query several times while the workload is running, you can see the checkpoint files make their way through the various stages.

After the second run of the workload insert 10 million sales orders you see disk utilization very similar to, though not necessarily the same as after the first run, as the system is dynamic in nature. For example:

```sql
SELECT state_desc,
       file_type_desc,
       COUNT(*) AS [count],
       SUM(CASE WHEN state = 5 AND file_type = 0 THEN 128 * 1024 * 1024
                WHEN state = 5 AND file_type = 1 THEN 8 * 1024 * 1024
                WHEN state IN (6, 7) THEN 68 * 1024 * 1024
           ELSE file_size_in_bytes END) / 1024 / 1024 AS [on-disk size MB]
FROM sys.dm_db_xtp_checkpoint_files
GROUP BY state, state_desc, file_type, file_type_desc
ORDER BY state, file_type;
```

Here's the result set.

| `state_desc` | `file_type_desc` | `count` | `on-disk size MB` |
| --- | --- | --- | --- |
| PRECREATED | DATA | 16 | 2048 |
| PRECREATED | DELTA | 16 | 128 |
| UNDER CONSTRUCTION | DATA | 2 | 268 |
| UNDER CONSTRUCTION | DELTA | 2 | 16 |
| ACTIVE | DATA | 41 | 5608 |
| ACTIVE | DELTA | 41 | 328 |

In this case, there are two checkpoint file pairs in the `UNDER CONSTRUCTION` state, which means multiple file pairs were moved to the `UNDER CONSTRUCTION` state, likely due to the high level of concurrency in the workload. Multiple concurrent threads required a new file pair at the same time, and thus moved a pair from `PRECREATED` to `UNDER CONSTRUCTION`.
