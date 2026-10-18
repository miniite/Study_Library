---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/05_Add_tables_with_deletion_vectors_o"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add tables with deletion vectors or column mapping to a share

[← Specify table partitions to share](<04_Specify_table_partitions_to_share.md>) · [Add schemas to a share →](<06_Add_schemas_to_a_share.md>) · section 5/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deletion vectors are a storage optimization feature that you can enable on Delta tables. See [Deletion vectors in Databricks](<../../21_Tables/deletion_vectors.md>).

Azure Databricks also supports column mapping for Delta tables. See [Rename and drop columns with Delta Lake column mapping](<../../21_Tables/column_mapping.md>).

To share a table with deletion vectors or column mapping, you must share it with history. See [Add tables to a share](#add-tables).

When you share a table with deletion vectors or column mapping, recipients can query the table using a SQL warehouse, a compute running Databricks Runtime 14.1 or above, or a compute that is running open source `delta-sharing-spark` 3.1 or above. See [Read tables with deletion vectors or column mapping enabled](<../read_data_databricks/_index.md>) and [Read tables with deletion vectors or column mapping enabled](<../read_data_databricks/_index.md>).
