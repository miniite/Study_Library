---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sample_database_for_in_memory_oltp/01_Overview"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample database for in-memory OLTP - Overview

[← overview](<_index.md>) · [Install the in-memory OLTP sample based on AdventureWorks →](<02_Install_the_in_memory_OLTP_sample.md>) · section 1/9 of [Sample database for in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn about the In-Memory OLTP feature and its performance benefits. This sample shows memory-optimized tables and natively compiled stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This sample showcases the in-memory OLTP feature. It shows memory-optimized tables and natively compiled stored procedures, and can be used to demonstrate performance benefits of in-memory OLTP.

> **Note**
> To view this article for SQL Server 2014 (12.x), see [Extensions to AdventureWorks to Demonstrate In-Memory OLTP](<../overview_and_usage_scenarios/_index.md>).

The sample migrates five tables in the `AdventureWorks2025` database to memory-optimized, and it includes a demo workload for sales order processing. You can use this demo workload to see the performance benefit of using in-memory OLTP on your server.

In the description of the sample, we discuss the tradeoffs that were made in migrating the tables to in-memory OLTP to account for the features that aren't (yet) supported for memory-optimized tables.

The documentation of this sample is structured as follows:

- [Prerequisites](#prerequisites) for installing the sample and running the demo workload.

- Instructions for [Install the In-Memory OLTP sample based on AdventureWorks](#install-the-in-memory-oltp-sample-based-on-adventureworks).

- [Description of the sample tables and procedures](#description-of-the-sample-tables-and-procedures) - includes descriptions of the tables and procedures added to `AdventureWorks2025` by the in-memory OLTP sample, as well as considerations for migrating some of the original `AdventureWorks2025` tables to be memory-optimized.

- Instructions for performing [Performance measurements using the demo workload](#performance-measurements-using-the-demo-workload) - includes instructions for installing and running **ostress**, a tool using for driving the workload, and running the demo workload itself.

- [Memory and disk space utilization in the sample](#memory-and-disk-space-utilization-in-the-sample).

## Prerequisites

- SQL Server 2016 (13.x)

- For performance testing, a server with specifications similar to your production environment. For this particular sample, you should have at least 16 GB of memory available to SQL Server. For general guidelines on hardware for in-memory OLTP, see the following blog post: [Hardware considerations for In-Memory OLTP in SQL Server](<../blog_hardware_in_memory_oltp.md>)
