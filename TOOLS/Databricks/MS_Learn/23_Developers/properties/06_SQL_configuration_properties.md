---
id: "TOOLS/Databricks/MS_Learn/23_Developers/properties/06_SQL_configuration_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported connection properties - SQL configuration properties

[← Performance and connection management properties](<05_Performance_and_connection_managem.md>) · [Logging properties →](<07_Logging_properties.md>) · section 6/8 of [Supported connection properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Discover the connection properties supported by the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following SQL configuration properties are supported by the [Databricks JDBC Driver](<../jdbc_oss.md>). These are also described in [Configuration parameters](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-parameters). Properties are case insensitive.

| Property | Default value | Description |
| --- | --- | --- |
| `ansi_mode` | `TRUE` | Whether to enable strict ANSI SQL behavior for certain functions and casting rules. |
| `enable_photon` | `TRUE` | Whether to enable the Photon vectorized query engine. |
| `legacy_time_parser_policy` | `EXCEPTION` | The methods used to parse and format dates and timestamps. Valid values are `EXCEPTION`, `LEGACY`, and `CORRECTED`. |
| `max_file_partition_bytes` | `128m` | The maximum number of bytes to pack into a single partition when reading from file based sources. The setting can be any positive integer and optionally include a measure such as `b` (bytes), `k` or `kb` (1024 bytes). |
| `query_tags` | `""` (empty string) | A comma-separated list of key-value tags to attach to SQL queries for tracking and analytics in `system.query.history`. |
| `read_only_external_metastore` | `false` | Controls whether an external metastore is treated as read-only. |
| `statement_timeout` | `172800` | Sets a SQL statement timeout between 0 and 172800 seconds. |
| `timezone` | `UTC` | Set the local timezone. Region IDs in the form `area/city`, such as America/Los\_Angeles or zone offsets in the format (+|-)HH, (+|-)HH:mm or (+|-)HH:mm:ss, e.g -08, +01:00 or -13:33:33. Also, `UTC` is supported as an alias for +00:00 |
| `use_cached_result` | `true` | Whether Databricks SQL caches and reuses results whenever possible. |
