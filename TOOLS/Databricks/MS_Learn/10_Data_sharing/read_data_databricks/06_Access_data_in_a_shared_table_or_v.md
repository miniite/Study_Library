---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/06_Access_data_in_a_shared_table_or_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Access data in a shared table or volume - Read data in a shared table

[← Access data in a shared table or volume - Manage permissions for the schemas, tables, and volumes in an OpenSharing catalog](<05_Access_data_in_a_shared_table_or_v.md>) · [Access data in a shared table or volume - Read data in a shared foreign table or foreign schema →](<07_Access_data_in_a_shared_table_or_v.md>) · section 6/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can read data in a shared table using any of the tools available to you as an Azure Databricks user: Catalog Explorer, notebooks, SQL queries, the Databricks CLI, and Databricks REST APIs. You must have the `SELECT` privilege on the table.

If your provider has shared the table `WITH HISTORY`, you can run transactions on the table. For more information about transaction requirements and limitations, see [Transactions](<../../21_Tables/transactions/_index.md>).
