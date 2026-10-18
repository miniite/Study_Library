---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_federation/07_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is query federation? - Limitations

[← Refresh metadata](<06_Refresh_metadata.md>) · [overview ↑](<_index.md>) · section 7/7 of [What is query federation?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about catalog federation in Databricks Lakehouse Federation and how to use it to query an external Hive metastore, AWS Glue, a legacy internal Databricks Hive metastore, or Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Queries are read-only. The only exception is when Lakehouse Federation is used to federate a workspace's legacy Hive metastore (catalog federation). Foreign tables in that scenario are writeable. See [What does it mean to write to a foreign catalog in a federated Hive metastore?](<../hms_federation_concepts/_index.md>).
- Throttling of connections is determined using the Databricks SQL concurrent query limit. There is no limit across warehouses per connection. See [Queuing and autoscaling logic](<../../18_Compute/warehouse_behavior.md#scaling>).
- Databricks query caching (Result Cache and Disk Cache) is not supported for federated queries. This means that the `use_cached_result` parameter does not apply to queries against federated sources.
- Tables and schemas with names that are invalid in Unity Catalog are not supported and are ignored by Unity Catalog upon creation of a foreign catalog. See the list of naming rules and limitations in [Identifiers](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-identifiers).
- Table names and schema names are converted to lowercase in Unity Catalog. If this causes name collisions, Databricks cannot guarantee which object is imported into the foreign catalog.
- For each foreign table referenced, Databricks schedules a subquery in the remote system to return a subset of data from that table and then returns the result to one Databricks executor task over a single stream. If the result set is too large, the executor might run out of memory.
- Dedicated access mode (formerly single user access mode) is only available for users that own the connection.
- Lakehouse Federation cannot federate foreign tables with case-sensitive identifiers for Azure Synapse connections or Redshift connections.

## Resource quotas

Azure Databricks enforces resource quotas on all Unity Catalog securable objects. These quotas are listed in [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits). Foreign catalogs and all objects that they contain are included in your total quota usage.

If you expect to exceed these resource limits, contact your Azure Databricks account team.

You can monitor your quota usage using the Unity Catalog resource quotas APIs. See [Monitor your usage of Unity Catalog resource quotas](https://learn.microsoft.com/en-us/azure/databricks/resources/manage-resource-quotas).

## Additional resources

- [Federated queries (Lakehouse Federation)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-federated-queries) in the SQL language reference
- [What is catalog federation?](<../catalog_federation.md>)
- [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<../hms_federation_concepts/_index.md>)
- [Query-based connectors](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/query-based-overview)
