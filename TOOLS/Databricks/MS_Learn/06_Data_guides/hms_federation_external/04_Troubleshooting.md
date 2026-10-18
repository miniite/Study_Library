---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_external/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-external"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Hive metastore federation for an external Hive metastore - Troubleshooting

[← Step 3: Create a foreign catalog](<03_Step_3_Create_a_foreign_catalog.md>) · [overview ↑](<_index.md>) · section 4/4 of [Enable Hive metastore federation for an external Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to enable Hive metastore federation for external metastores. Hive metastore federation enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-external](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-external); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Iceberg table reads fail

If Iceberg table reads fail while other table reads in the same foreign catalog succeed, verify that the foreign catalog has a `storage_root`. Setting `storage_root` when creating catalog is optional, but it is mandatory for reading Iceberg tables. Inheriting a storage root from the metastore is not sufficient; you must set the location on the catalog itself.

Example error:

```
Failed to instantiate org.apache.hadoop.mapred.FileInputFormat
```

Resolution: Set a storage location on the catalog, then refresh it. You can set it in Catalog Explorer (**Catalog** > the catalog > **Edit**) or with SQL. For Iceberg support requirements, see [Requirements and feature support](<../hms_federation_concepts/_index.md>).

```sql
ALTER CATALOG <catalog-name> SET MANAGED LOCATION '<storage-location>';

REFRESH FOREIGN CATALOG <catalog-name>;
```
