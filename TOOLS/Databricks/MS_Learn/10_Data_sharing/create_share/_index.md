---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing

**Learn page, split into 22 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share)

<!-- explainer:start -->
> **From Microsoft Learn** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A share is a securable object in Unity Catalog that represents a collection of data and AI assets you want to share with one or more recipients. Create a share, add assets to it, and grant recipients access.

A share can contain the following data assets:

- [Tables and table partitions](#add-tables)
- [Streaming tables](#streaming-tables)
- [Managed Iceberg tables](#managed-iceberg)
- [Foreign Iceberg tables](#foreign-iceberg)
- [Foreign Delta tables](#foreign-delta)
- [Foreign schemas and tables](#foreign-asset)
- [Views](#views), including [dynamic views](#dynamic-views) that restrict access at the row and column level
- [Materialized views](#materialized-views)
- [Metric views](#metric-views)
- [Volumes](#volumes)
- [Python UDFs](#python-udfs)
- [Notebooks](#add-remove-notebook-files)
- [AI models](#models)
- [Genie Agents](<../share_genie_agent.md>)

- [`FeatureSpecs`](#featurespec)

If you share an entire schema (database), the recipient can access all of the tables, streaming tables, views, materialized views, models, and volumes in the schema at the moment you share it, along with any data and AI assets added to the schema in the future.

A share can contain data and AI assets from only one Unity Catalog metastore. You can add or remove data and AI assets from a share at any time.

Before creating a share, verify that you have [Set up OpenSharing for your account (for providers)](<../set_up.md>).

To learn more about the sharing model, see [Shares, providers, and recipients](<../opensharing/_index.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a share object](<02_Create_a_share_object.md>)
3. [Add tables to a share](<03_Add_tables_to_a_share.md>)
4. [Specify table partitions to share](<04_Specify_table_partitions_to_share.md>)
5. [Add tables with deletion vectors or column mapping to a share](<05_Add_tables_with_deletion_vectors_o.md>)
6. [Add schemas to a share](<06_Add_schemas_to_a_share.md>)
7. [Add tables and schemas secured by ABAC policies to a share](<07_Add_tables_and_schemas_secured_by.md>)
8. [Add streaming tables to a share](<08_Add_streaming_tables_to_a_share.md>)
9. [Add managed Iceberg tables to a share](<09_Add_managed_Iceberg_tables_to_a_sh.md>)
10. [Add foreign schemas or tables to a share](<10_Add_foreign_schemas_or_tables_to_a.md>)
11. [Add foreign Iceberg tables to a share](<11_Add_foreign_Iceberg_tables_to_a_sh.md>)
12. [Add foreign Delta tables to a share](<12_Add_foreign_Delta_tables_to_a_shar.md>)
13. [Add views to a share](<13_Add_views_to_a_share.md>)
14. [Add dynamic views to a share to filter rows and columns](<14_Add_dynamic_views_to_a_share_to_fi.md>)
15. [Add materialized views to a share](<15_Add_materialized_views_to_a_share.md>)
16. [Add metric views to a share](<16_Add_metric_views_to_a_share.md>)
17. [Add volumes to a share](<17_Add_volumes_to_a_share.md>)
18. [Add Python UDFs to a share](<18_Add_Python_UDFs_to_a_share.md>)
19. [Add `FeatureSpecs` to a share](<19_Add_FeatureSpecs_to_a_share.md>)
20. [Add models to a share](<20_Add_models_to_a_share.md>)
21. [Add notebook files to a share](<21_Add_notebook_files_to_a_share.md>)
22. [Enable sharing to external Iceberg clients](<22_Enable_sharing_to_external_Iceberg.md>)
