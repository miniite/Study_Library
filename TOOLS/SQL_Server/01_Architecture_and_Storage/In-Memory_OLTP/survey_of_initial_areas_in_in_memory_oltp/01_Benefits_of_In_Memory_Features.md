---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp/01_Benefits_of_In_Memory_Features"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP - Benefits of In-Memory Features

[← overview](<_index.md>) · [Features of In-Memory OLTP →](<02_Features_of_In_Memory_OLTP.md>) · section 1/11 of [Survey of Initial Areas in In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server provides In-Memory features that can greatly improve the performance of many application systems. The most straight forward considerations are described in this section.  
  
  
### Features for OLTP (Online Transactional Processing)  
  
  
Systems that must process large numbers of SQL INSERTs concurrently are excellent candidates for the OLTP features.  
  
- Our benchmarks show that speed improvements from 5 times to 20 times faster are achievable by adoption of the In-Memory features.  
  
  
Systems which process heavy calculations in Transact-SQL are excellent candidates.  
  
- A stored procedure that is dedicated to heavy calculations can run up to 99 times faster.  
  
  
Later you might visit the following articles which offer demonstrations of performance gains from In-Memory OLTP:  
  
- [Demonstration: Performance Improvement of In-Memory OLTP](<../demonstration_performance_improvement_of_in_m.md>) offers a small-scale demonstration of the larger potential performance gains.  
- [Sample Database for In-Memory OLTP](<../sample_database_for_in_memory_oltp/_index.md>) offers a larger scale demonstration.  
  
  
  
### Features for Operational Analytics  
  
In-Memory Analytics refers to SQL SELECTs which aggregate transactional data, typically by inclusion of a GROUP BY clause. The index type called *columnstore* is central to operational analytics.  
  
There are two major scenarios:  
  
- *Batch Operational Analytics* refers to aggregation processes that run either after business hours or on secondary hardware which has copies of the transactional data.  
  - [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/sql-data-warehouse-overview-what-is) also relates to batch operational analytics.  
- *Real-time Operational Analytics* refers to aggregation processes that run during business hours and on the primary hardware which is used for transactional workloads.  
  
  
The present article focuses on OLTP, and not on Analytics. For information on how columnstore indexes bring Analytics to SQL, see:  
  
- [Get started with Columnstore for real time operational analytics](<../../../02_Indexing/Columnstore/Columnstore_Architecture/get_started_with_columnstore_for_real_time_op/_index.md>)  
- [Columnstore Indexes Guide](<../../../02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>)  
  
### Columnstore

A sequence of excellent blog posts elegantly explains columnstore indexes from several perspectives. The majority of the posts describe further the concept of real-time operational analytics, which columnstore supports.  These posts were authored by Sunil Agarwal, a Program Manager at Microsoft, in March 2016.

#### Real-time Operational Analytics

1. [Real-Time Operational Analytics Using In-Memory Technology](https://blogs.technet.microsoft.com/dataplatforminsider/2015/12/09/real-time-operational-analytics-using-in-memory-technology/)
2. [Real-Time Operational Analytics - Overview nonclustered columnstore index (NCCI)](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/real-time-operational-analytics-using-nonclustered-columnstore-index)
3. [Real-Time Operational Analytics: Simple example using nonclustered clustered columnstore index (NCCI) in SQL Server 2016](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/real-time-operational-analytics-simple-example-using-nonclustered-clustered-columnstore-index-ncci)
4. [Real-Time Operational Analytics: DML operations and nonclustered columnstore index (NCCI) in SQL Server 2016](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/real-time-operational-analytics-dml-operations-and-nonclustered-columnstore-index-ncci-in-sql-server-2016)
5. [Real-Time Operational Analytics: Filtered nonclustered columnstore index (NCCI)](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/real-time-operational-analytics-filtered-nonclustered-columnstore-index-ncci)
6. [Real-Time Operational Analytics: Compression Delay Option for Nonclustered columnstore index (NCCI)](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/real-time-operational-analytics-compression-delay-option-for-nonclustered-columnstore-index-ncci)
7. [Real-Time Operational Analytics: Compression Delay option with NCCI and the performance](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/real-time-operational-analytics-compression-delay-option-with-ncci-and-the-performance)
8. [Real-Time Operational Analytics: Memory-Optimized Tables and columnstore index](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/real-time-operational-analytics-memory-optimized-table-and-columnstore-index)

#### Defragment a columnstore index

1. [Columnstore index Defragmentation using REORGANIZE Command](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/columnstore-index-defragmentation-using-reorganize-command)
2. [Columnstore index Merge Policy for REORGANIZE](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/columnstore-index-merge-policy-for-reorganize)

#### Bulk importation of data

1. [Clustered Column Store: Bulk Load](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/clustered-column-store-index-bulk-loading-the-data)
2. [Clustered columnstore index: Data Load Optimizations - Minimal Logging](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/clustered-columnstore-index-data-load-optimizations-minimal-logging)
3. [Clustered columnstore index: Data Load Optimization - Parallel Bulk Import](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/clustered-columnstore-index-parallel-bulk-import)

<a name="features-on-in-memory-oltp-13b"></a>
