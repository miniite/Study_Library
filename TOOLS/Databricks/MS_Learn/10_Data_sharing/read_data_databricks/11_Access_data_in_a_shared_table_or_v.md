---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/11_Access_data_in_a_shared_table_or_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Access data in a shared table or volume - Read ABAC-secured data and apply ABAC policies

[← Access data in a shared table or volume - Read data in a shared volume](<10_Access_data_in_a_shared_table_or_v.md>) · [Access data in a shared table or volume - Read row tracking columns in shared tables →](<12_Access_data_in_a_shared_table_or_v.md>) · section 11/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Attribute-based access control (ABAC)](<../../27_Unity_Catalog/abac.md>) is a data governance model that provides flexible, scalable, and centralized access control across Azure Databricks.

Create ABAC policies for shared tables, schemas, and catalogs created from a share. Materialized views are supported with [limitations](<../../27_Unity_Catalog/requirements_2c7fc2/_index.md>). You *can't* create ABAC policies for shared streaming tables or materialized views. To configure ABAC policies, see [Create and manage row filter and column mask policies](<../../27_Unity_Catalog/policies/_index.md>).
