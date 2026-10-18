---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/09_Access_data_in_a_shared_table_or_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Access data in a shared table or volume - Read data in a shared foreign Delta table

[← Access data in a shared table or volume - Read data in a shared foreign Iceberg table](<08_Access_data_in_a_shared_table_or_v.md>) · [Access data in a shared table or volume - Read data in a shared volume →](<10_Access_data_in_a_shared_table_or_v.md>) · section 9/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can read data in a shared foreign Delta table using any of the tools available to you as an Azure Databricks user: Catalog Explorer, notebooks, SQL queries, the Databricks CLI, and Databricks REST APIs. In Catalog Explorer, a shared foreign Delta table displays with a table type of **Foreign** and a data source format of **Delta**.

In Databricks-to-Databricks sharing, foreign Delta tables are always shared with full history and without a partition filter, so you always read the source Delta files directly using [cloud tokens](<../create_share/03_Add_tables_to_a_share.md#cloud-token-eligibility>).

**Requirements**:

- You must have the `SELECT` privilege on the shared foreign Delta table.
- You must use Databricks Runtime 16.4 LTS or above.
