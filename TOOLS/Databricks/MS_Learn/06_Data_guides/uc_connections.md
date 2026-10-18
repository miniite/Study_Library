---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/uc_connections"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/uc-connections"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog connections

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/uc-connections)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Unity Catalog connections, the securable objects that store endpoint and credential information for accessing external systems from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/uc-connections](https://learn.microsoft.com/en-us/azure/databricks/connect/uc-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *connection* is a securable object in Unity Catalog that stores the endpoint and credentials needed to access an external system. A connection includes:

- The endpoint or URL of the external system
- Authentication credentials
- Configuration parameters
- Owner and metadata

Connections are not the same as [storage credentials](<cloud_storage/_index.md>) (for cloud object storage) or [service credentials](<cloud_services.md>) (for non-storage cloud services). For more information, see [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>) and [Connection](<../27_Unity_Catalog/securable_objects/15_Connection.md#connection>).

## Connection types

Azure Databricks supports several connection types, each designed for a different integration pattern. The type you create determines how the connection is consumed and what governance it provides.

### Managed ingestion connections

Managed ingestion connections power Lakeflow Connect pipelines for fully-managed, serverless ingestion from external sources into Delta tables.

See [Connect to managed ingestion sources](<managed_ingestion.md>) and [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/).

### Query federation connections

Query federation connections enable read-only queries against external databases without moving data. They use foreign catalogs that mirror the external database structure. Queries are pushed down to the external database using JDBC.

See [What is query federation?](<database_federation/_index.md>).

### Catalog federation connections

Catalog federation connections connect external catalogs (a Hive Metastore or Snowflake Horizon Catalog) to Azure Databricks. Unity Catalog crawls the external catalog metadata and auto-populates a foreign catalog, so you can query data directly in the source file storage.

See [What is catalog federation?](<catalog_federation.md>).

### JDBC connections

JDBC connections provide read and write access to external databases using JDBC driver JARs with the Spark Data Source API or the Remote Query SQL API.

See [JDBC connection](<jdbc_connection/_index.md>).

### HTTP connections

HTTP connections enable communication with external HTTP services through a Azure Databricks-managed proxy. They power external REST APIs, integrate with Unity Catalog Model Context Protocol (MCP) Services for agent tools, and connect external service policies to third-party guardrail vendors.

See [Connect to external HTTP services](<http/_index.md>), [External MCP servers](<../12_Unity_Gateway/register_mcp_service.md>), and [Enforce a partner guardrail with an external service policy](<../27_Unity_Catalog/external_policies/_index.md>).

## Choose a connection type

The following table compares connection types to help you choose the right one for your use case.

| Type | Use case | Read | Write | Governance level |
| --- | --- | --- | --- | --- |
| [Managed ingestion](<managed_ingestion.md>) | Ingest data from SaaS apps or databases into Delta tables | Ingests to Delta | N/A | Connection-level |
| [Query federation](<database_federation/_index.md>) | Query an external database in place without copying data | Yes | No | Table-level |
| [Catalog federation](<catalog_federation.md>) | Connect external catalogs to query data directly in source file storage | Yes | No | Table-level |
| [JDBC](<jdbc_connection/_index.md>) | Read and write to an external database with a specific JDBC driver | Yes | Yes | Connection-level |
| [HTTP](<http/_index.md>) | Connect to external HTTP APIs, MCP servers, or agent tools | N/A | N/A | Connection-level |

## Create a connection

You can create connections using SQL, the Catalog Explorer UI (**Catalog** > **Create** > **Create a connection**), or the REST API and Databricks CLI.

The SQL `CREATE CONNECTION` statement supports the following TYPE values: `DATABRICKS`, `HTTP`, `MYSQL`, `POSTGRESQL`, `REDSHIFT`, `SNOWFLAKE`, `SQLDW`, `SQLSERVER`. SaaS ingestion types (such as Salesforce, HubSpot, and Jira) can only be created using the UI or APIs.

See [CREATE CONNECTION](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-connection) in the SQL reference.

## Connections and network policies

Security for outbound connectivity operates in the following layers:

- **Unity Catalog connections** govern credentials and connection configuration (URL, host, port, options). They provide a secure, governed way to store and share authentication details and connection settings for external systems without embedding secrets in code.
- **Network policies** govern network access. They control both outbound connectivity from Azure Databricks compute to external endpoints and inbound connectivity from external sources to your workspace. Unity Catalog connections do not enforce network restrictions. To manage allowed traffic in either direction, configure network rules.
