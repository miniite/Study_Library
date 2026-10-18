---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/09_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Limitations

[← Advanced topics](<08_Advanced_topics.md>) · [overview ↑](<_index.md>) · section 9/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Converting external or foreign tables to managed tables has the following limitations:

- Table history for commits made after conversion but before rollback allows for time travel by version but not by timestamp.
- OpenSharing is not fully compatible with the `SET MANAGED` command. Open OpenSharing is supported, but Databricks-to-Databricks sharing doesn't automatically update the recipient table's managed location. The recipient continues to read from the old location until you reshare the table. To reshare the table, run the following commands:

  ```sql
  ALTER SHARE <share_name> REMOVE TABLE <table_name>;
  ALTER SHARE <share_name> ADD TABLE <table_name> AS <table_share_name> WITH HISTORY;
  ```
- If the default managed location of your Unity Catalog metastore, catalog, or schema is in a different cloud region from the source table's storage location, you might incur additional cross-region data transfer costs from your cloud provider.

  To verify the location of your schema and catalog, run the following commands:

  ```sql
  DESC SCHEMA EXTENDED <catalog_name>.<schema_name>;

  DESC CATALOG EXTENDED <catalog_name>;
  ```

  To verify the location of your metastore, run either of the following commands:

  ```sql
  DESC METASTORE; -- Option 1
  SELECT * FROM system.information_schema.metastores; -- Option 2
  ```

Path-based redirect limitations:

- You must restart any streaming jobs after conversion. See [Streaming behavior](#redirect-streams).
- Path-based redirect only has backward compatibility for the migration process and doesn't enable new path-based access to Unity Catalog managed tables.

Foreign table limitations:

- Only foreign tables federated using [Hive metastore and Glue Federation](<../../06_Data_guides/hms_federation_concepts/_index.md>) are supported for conversion.
