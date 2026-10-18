---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_pushdown_computation/01_Enable_pushdown_computation"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pushdown computations in PolyBase - Enable pushdown computation

[← overview](<_index.md>) · [Key beneficial scenarios of pushdown computation →](<02_Key_beneficial_scenarios_of_pushdo.md>) · section 1/4 of [Pushdown computations in PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Enable pushdown computation to improve performance of queries on your Hadoop cluster. You can select a subset of rows/columns in an external table for pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following articles include information about configuring pushdown computation for specific types of external data sources:

- [Enable pushdown computation in Hadoop](<../polybase_configure_hadoop/_index.md>)
- [Configure PolyBase to access external data in Oracle](<../polybase_configure_oracle.md>)
- [Configure PolyBase to access external data in Teradata](<../polybase_configure_teradata.md>)
- [Configure PolyBase to access external data in MongoDB](<../polybase_configure_mongodb.md>)
- [Configure PolyBase to access external data with ODBC generic types](<../polybase_configure_odbc_generic/_index.md>)
- [Configure PolyBase to access external data in SQL Server](<../polybase_configure_sql_server.md>)

This table summarizes pushdown computation support on different external data sources:

| Data Source | Joins | Projections | Aggregations | Filters | Statistics |
| --- | --- | --- | --- | --- | --- |
| **Generic ODBC** | Yes | Yes | Yes | Yes | Yes |
| **Oracle** | Yes\+ | Yes | Yes | Yes | Yes |
| **SQL Server** | Yes | Yes | Yes | Yes | Yes |
| **Teradata** | Yes | Yes | Yes | Yes | Yes |
| **MongoDB\*** | **No** | Yes | Yes\*\*\* | Yes\*\*\* | Yes |
| **Hadoop** | **No** | Yes | Some\*\* | Some\*\* | Yes |
| **Azure Blob Storage** | No | No | No | No | Yes |

\* Azure Cosmos DB pushdown support is enabled via the Azure Cosmos DB API for MongoDB.

\*\* See [Pushdown computation and Hadoop providers](#pushdown-computation-and-hadoop-providers).

\*\*\* Pushdown support for aggregations and filters for the MongoDB ODBC connector for SQL Server 2019 was introduced with SQL Server 2019 CU18.

\+ Oracle supports pushdown for joins but you might need to create statistics on the join columns to achieve pushdown.

> **Note**
> Pushdown computation can be blocked by some T-SQL syntax. For more information, review [Syntax that prevents pushdown](<03_Syntax_that_prevents_pushdown.md#syntax-that-prevents-pushdown>).

### Pushdown computation and Hadoop providers

PolyBase currently supports two Hadoop providers: Hortonworks Data Platform (HDP) and Cloudera Distributed Hadoop (CDH). There are no differences between the two providers in terms of pushdown computation.

To use the computation pushdown functionality with Hadoop, the target Hadoop cluster must have the core components: HDFS, YARN, and MapReduce, with the job history server enabled. PolyBase submits the pushdown query via MapReduce and pulls status from the job history server. Without either component, the query fails.

Some aggregation must occur after the data reaches SQL Server. But a portion of the aggregation occurs in Hadoop. This method is common in computing aggregations in massively parallel processing systems.

Hadoop providers support the following aggregations and filters.

| Aggregations | Filters (binary comparison) |
| --- | --- |
| Count_Big | NotEqual |
| Sum | LessThan |
| Avg | LessOrEqual |
| Max | GreaterOrEqual |
| Min | GreaterThan |
| Approx_Count_Distinct | Is |
| | IsNot |
