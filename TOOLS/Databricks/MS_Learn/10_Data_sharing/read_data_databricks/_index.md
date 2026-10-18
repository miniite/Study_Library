---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients)

**Learn page, split into 22 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks)

<!-- explainer:start -->
> **From Microsoft Learn** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a recipient, you read data and notebooks shared with you using the *Databricks-to-Databricks* OpenSharing protocol, where Databricks manages a secure connection for data sharing. Unlike the OpenSharing *open sharing* protocol, the Databricks-to-Databricks protocol does not require a credential file (token-based security).

Databricks-to-Databricks sharing requires that you, as the recipient, meet *both* of the following requirements:

- You have access to a Databricks workspace that is [enabled for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
- The provider is using the *Databricks-to-Databricks* OpenSharing protocol, not the Databricks-to-Open sharing protocol, which provides you with a credential file.

If the provider is using open sharing (which provides you with a credential file) but you have a Unity Catalog-enabled workspace, you can import the provider and read the shared data in Azure Databricks. See [Import a provider and read shared data in Azure Databricks](<../read_data_open_databricks/_index.md>). If you don't have a Unity Catalog-enabled workspace, see [Read data shared with bearer tokens](<../read_data_open/_index.md>).

## Sections (read in order)

1. [How do I make shared data available to my team?](<01_How_do_I_make_shared_data_availabl.md>)
2. [Permissions required](<02_Permissions_required.md>)
3. [Access data in a shared table or volume](<03_Access_data_in_a_shared_table_or_v.md>)
4. [Access data in a shared table or volume - Create a catalog from a share](<04_Access_data_in_a_shared_table_or_v.md>)
5. [Access data in a shared table or volume - Manage permissions for the schemas, tables, and volumes in an OpenSharing catalog](<05_Access_data_in_a_shared_table_or_v.md>)
6. [Access data in a shared table or volume - Read data in a shared table](<06_Access_data_in_a_shared_table_or_v.md>)
7. [Access data in a shared table or volume - Read data in a shared foreign table or foreign schema](<07_Access_data_in_a_shared_table_or_v.md>)
8. [Access data in a shared table or volume - Read data in a shared foreign Iceberg table](<08_Access_data_in_a_shared_table_or_v.md>)
9. [Access data in a shared table or volume - Read data in a shared foreign Delta table](<09_Access_data_in_a_shared_table_or_v.md>)
10. [Access data in a shared table or volume - Read data in a shared volume](<10_Access_data_in_a_shared_table_or_v.md>)
11. [Access data in a shared table or volume - Read ABAC-secured data and apply ABAC policies](<11_Access_data_in_a_shared_table_or_v.md>)
12. [Access data in a shared table or volume - Read row tracking columns in shared tables](<12_Access_data_in_a_shared_table_or_v.md>)
13. [Access data in a shared table or volume - Load a shared model for inference](<13_Access_data_in_a_shared_table_or_v.md>)
14. [Access data in a shared table or volume - Query a table's history data](<14_Access_data_in_a_shared_table_or_v.md>)
15. [Access data in a shared table or volume - Query a table using Apache Spark Structured Streaming](<15_Access_data_in_a_shared_table_or_v.md>)
16. [Access data in a shared table or volume - Apply row filters and column masks](<16_Access_data_in_a_shared_table_or_v.md>)
17. [Read tables with deletion vectors or column mapping enabled](<17_Read_tables_with_deletion_vectors.md>)
18. [Read shared views](<18_Read_shared_views.md>)
19. [Read shared streaming tables and materialized views](<19_Read_shared_streaming_tables_and_m.md>)
20. [Read shared metric views](<20_Read_shared_metric_views.md>)
21. [Use shared `FeatureSpecs` and models with automatic feature lookup](<21_Use_shared_FeatureSpecs_and_models.md>)
22. [Read shared notebooks](<22_Read_shared_notebooks.md>)
