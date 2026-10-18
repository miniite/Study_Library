---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sample_database_for_in_memory_oltp/03_Description_of_the_sample_tables_a"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample database for in-memory OLTP - Description of the sample tables and procedures

[← Install the in-memory OLTP sample based on AdventureWorks](<02_Install_the_in_memory_OLTP_sample.md>) · [Description of the sample tables and procedures - Tables added by the sample →](<04_Description_of_the_sample_tables_a.md>) · section 3/9 of [Sample database for in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn about the In-Memory OLTP feature and its performance benefits. This sample shows memory-optimized tables and natively compiled stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The sample creates new tables for products and sales orders, based on existing tables in `AdventureWorks2025`. The schema of the new tables is similar to the existing tables, with a few differences, as explained later in this section.

The new memory-optimized tables carry the suffix `_inmem`. The sample also includes corresponding tables carrying the suffix `_ondisk` - these tables can be used to make a one-to-one comparison between the performance of memory-optimized tables and disk-based tables on your system.

The memory-optimized tables used in the workload for performance comparison are fully durable and fully logged. They don't sacrifice durability or reliability to attain the performance gain.

The target workload for this sample is sales order processing, where we consider also information about products and discounts. To this end, we use the tables `SalesOrderHeader`, `SalesOrderDetail`, `Product`, `SpecialOffer`, and `SpecialOfferProduct`.

Two new stored procedures, `Sales.usp_InsertSalesOrder_inmem` and `Sales.usp_UpdateSalesOrderShipInfo_inmem`, are used to insert sales orders and to update the shipping information of a given sales order.

The new schema `Demo` contains helper tables and stored procedures to execute a demo workload.

Concretely, the In-Memory OLTP sample adds the following objects to `AdventureWorks2025`:
