---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/06_Add_schemas_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add schemas to a share

[← Add tables with deletion vectors or column mapping to a share](<05_Add_tables_with_deletion_vectors_o.md>) · [Add tables and schemas secured by ABAC policies to a share →](<07_Add_tables_and_schemas_secured_by.md>) · section 6/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding schemas to a share.

Adding an entire schema to a share provides your recipients with access to all of the data assets in the schema at the time that you create the share, as well as any assets that are added to the schema over time. This includes all tables, views, and volumes in the schema. Tables shared this way always include full history.

### Share schemas with a recipient

To add a schema to a share, follow the instructions in [Add tables to a share](#add-tables), paying attention to the content that specifies how to add a schema.

Adding, updating, or removing a schema using SQL requires a SQL warehouse or compute running Databricks Runtime 13.3 LTS or above. Doing the same using Catalog Explorer has no compute requirements.

### Limitations

- You can share schemas even if they include unsupported data assets. These assets are filtered out and not shared with recipients. Unsupported data assets include the following:

  - Tables that use liquid clustering with partition filtering
  - R2 tables with V2 checkpoint
  - Tables with collations enabled
  - Tables with row filters or columns masks
  - `SHALLOW CLONE` tables
  - [Foreign key constraints](<../../21_Tables/constraints.md>) in shared tables
- Table aliases, partitions, and volume aliases are not available if you share an entire schema. If you have created aliases or partitions for any assets in the schema, these are removed when you add the entire schema to the share.
- If you want to specify advanced options for a table or volume in the schema, you must share the table or volume using SQL and give the table or volume an alias with a different schema name.
- Schema-level aliasing is not supported. Schemas with the same name from different catalogs can't be added to the same share. Instead, share individual tables with aliased schema names.
