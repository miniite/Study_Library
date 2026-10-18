---
id: "TOOLS/Databricks/MS_Learn/23_Developers/properties/04_Retry_strategy_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported connection properties - Retry strategy properties

[← SSL trust store configuration properties](<03_SSL_trust_store_configuration_prop.md>) · [Performance and connection management properties →](<05_Performance_and_connection_managem.md>) · section 4/8 of [Supported connection properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Discover the connection properties supported by the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following retry strategy properties are supported by the [Databricks JDBC Driver (OSS)](<../jdbc_oss.md>). Properties are case insensitive.

| Property | Default value | Description |
| --- | --- | --- |
| `RateLimitRetry` | `1` | If set to `1`, enables retry on rate limit errors. |
| `RateLimitRetryTimeout` | `120` | Rate limit retry timeout in seconds. |
| `TemporarilyUnavailableRetry` | `1` | If set to `1`, enables retry on temporarily unavailable errors. |
| `TemporarilyUnavailableRetryTimeout` | `900` | The retry timeout for temporarily unavailable errors, in seconds. |
| `VolumeOperationRetryableHttpCode` | `408,429,500,502,503,504` | The comma separated list of retryable HTTP codes for Unity Catalog volume ingestion. |
| `VolumeOperationRetryTimeout` | `15` | The retry timeout for Unity Catalog volume ingestion HTTP requests, in minutes. |
