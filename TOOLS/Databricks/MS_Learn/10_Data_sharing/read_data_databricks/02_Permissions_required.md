---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/02_Permissions_required"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Permissions required

[← How do I make shared data available to my team?](<01_How_do_I_make_shared_data_availabl.md>) · [Access data in a shared table or volume →](<03_Access_data_in_a_shared_table_or_v.md>) · section 2/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To be able to list and view details about all providers and provider shares, you must have the `USE PROVIDER` privilege. Other users have access only to the providers and shares that they own.

To create a catalog from a provider share, you must be a metastore admin, a user who has both the `CREATE CATALOG` and `USE PROVIDER` privileges for your Unity Catalog metastore, or a user who has both the `CREATE CATALOG` privilege and ownership of the provider object.

The ability to grant read-only access to the schemas (databases), tables, views, and volumes in the catalog created from the share follows the typical Unity Catalog privilege hierarchy. The ability to view notebooks in the catalog created from the share requires the `USE CATALOG` privilege on the catalog. See [Manage permissions for the schemas, tables, and volumes in an OpenSharing catalog](#schema-table-permissions).
