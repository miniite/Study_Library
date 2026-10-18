---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/07_Add_tables_and_schemas_secured_by"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add tables and schemas secured by ABAC policies to a share

[← Add schemas to a share](<06_Add_schemas_to_a_share.md>) · [Add streaming tables to a share →](<08_Add_streaming_tables_to_a_share.md>) · section 7/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Attribute-based access control (ABAC)](<../../27_Unity_Catalog/abac.md>) is a data governance model that provides flexible, scalable, and centralized access control across Azure Databricks.

You can share a table or schema secured by ABAC policies like standard tables. To learn how to apply ABAC policies to your data assets, see [Create and manage row filter and column mask policies](<../../27_Unity_Catalog/policies/_index.md>).

However, you must be a *privileged user*. A privileged user is the share owner *and* a user who is excluded from the ABAC policies applied to the data asset. The policy does not govern the recipient's access. Recipients have full access to the shared asset. [ABAC limitations](<../../27_Unity_Catalog/requirements_2c7fc2/_index.md>) apply.
