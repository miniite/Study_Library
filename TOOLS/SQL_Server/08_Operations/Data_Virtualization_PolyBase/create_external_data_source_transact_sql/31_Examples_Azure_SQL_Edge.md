---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_data_source_transact_sql/31_Examples_Azure_SQL_Edge"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL DATA SOURCE (Transact-SQL) - Examples: Azure SQL Edge

[← Examples: Bulk operations](<30_Examples_Bulk_operations.md>) · [Related content →](<32_Related_content.md>) · section 31/45 of [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/45)** - CREATE EXTERNAL DATA SOURCE creates an external data source used to establish connectivity and data virtualization from SQL Server and Azure SQL platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> For information on configuring external data for Azure SQL Edge, see [Data streaming in Azure SQL Edge](https://learn.microsoft.com/en-us/azure/azure-sql-edge/stream-data).

### A. Create external data source to reference Kafka

**Applies to:** [Azure SQL Edge](https://learn.microsoft.com/en-us/azure/azure-sql-edge/overview) *only*

In this example, the external data source is a Kafka server with IP address xxx.xxx.xxx.xxx and listening on port 1900. The Kafka external data source is only for data streaming and doesn't support predicate push down.

```sql
-- Create an External Data Source for Kafka
CREATE EXTERNAL DATA SOURCE MyKafkaServer
WITH (
    LOCATION = 'kafka://xxx.xxx.xxx.xxx:1900'
);
```

### B. Create external data source to reference EdgeHub

**Applies to:** [Azure SQL Edge](https://learn.microsoft.com/en-us/azure/azure-sql-edge/overview) *only*

In this example, the external data source is a EdgeHub running on the same edge device as Azure SQL Edge. The edgeHub external data source is only for data streaming and doesn't support predicate push down.

```sql
-- Create an External Data Source for Kafka
CREATE EXTERNAL DATA SOURCE MyEdgeHub
WITH (
    LOCATION = 'edgehub://'
);
```
