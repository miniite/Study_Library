---
id: "TOOLS/Databricks/MS_Learn/23_Developers/properties/05_Performance_and_connection_managem"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported connection properties - Performance and connection management properties

[← Retry strategy properties](<04_Retry_strategy_properties.md>) · [SQL configuration properties →](<06_SQL_configuration_properties.md>) · section 5/8 of [Supported connection properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Discover the connection properties supported by the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following performance and connection management properties are supported by the [Databricks JDBC Driver (OSS)](<../jdbc_oss.md>). Properties are case insensitive.

| Property | Default value | Description |
| --- | --- | --- |
| `CloudFetchThreadPoolSize` | `16` | The thread pool size for cloud fetch operations. |
| `DefaultStringColumnLength` | `255` | The maximum number of characters that can be contained in STRING columns for metadata reporting. |
| `HttpConnectionPoolSize` | `100` | The maximum HTTP connection pool size. |
| `IdleHttpConnectionExpiry` | `60` | The idle HTTP connection expiry time, in seconds. |
| `RowsFetchedPerBlock` | `2000000` | The maximum number of rows that a query returns at a time. This only applies to inline results. |
| `SocketTimeout` | `900` | The socket timeout for network operations, in seconds. |
