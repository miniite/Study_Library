---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sample_database_for_in_memory_oltp/04_Description_of_the_sample_tables_a"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample database for in-memory OLTP - Description of the sample tables and procedures - Tables added by the sample

[← Description of the sample tables and procedures](<03_Description_of_the_sample_tables_a.md>) · [Description of the sample tables and procedures - Differences between original disk-based and the new memory-optimized tables →](<05_Description_of_the_sample_tables_a.md>) · section 4/9 of [Sample database for in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn about the In-Memory OLTP feature and its performance benefits. This sample shows memory-optimized tables and natively compiled stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### The new tables

`Sales.SalesOrderHeader_inmem`

- Header information about sales orders. Each sales order has one row in this table.

`Sales.SalesOrderDetail_inmem`

- Details of sales orders. Each line item of a sales order has one row in this table.

`Sales.SpecialOffer_inmem`

- Information about special offers, including the discount percentage associated with each special offer.

`Sales.SpecialOfferProduct_inmem`

- Reference table between special offers and products. Each special offer can feature zero or more products, and each product can be featured in zero or more special offers.

`Production.Product_inmem`

- Information about products, including their list price.

`Demo.DemoSalesOrderDetailSeed`

- Used in the demo workload to construct sample sales orders.

Disk-based variations of the tables:

- `Sales.SalesOrderHeader_ondisk`

- `Sales.SalesOrderDetail_ondisk`

- `Sales.SpecialOffer_ondisk`

- `Sales.SpecialOfferProduct_ondisk`

- `Production.Product_ondisk`
