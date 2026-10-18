---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_provider/01_Do_recipients_need_to_create_provi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage OpenSharing providers for data recipients - Do recipients need to create provider objects?

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/8 of [Manage OpenSharing providers for data recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how data recipients can view data provider information and change the provider name in their Azure Databricks user interfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In OpenSharing on Databricks, the term “provider” can mean both the organization that is sharing data with you and a securable object in a recipient's Unity Catalog metastore that represents that organization. The existence of that securable object in a recipient's Unity Catalog metastore enables recipients to [manage their team's access to shared data using Unity Catalog](<../read_data_databricks/_index.md>).

As a recipient with access to a Unity Catalog metastore, you typically do not need to create provider objects. This is because data should be shared with you using [Databricks-to-Databricks sharing](<../opensharing/_index.md>), and provider objects are created automatically in your Unity Catalog metastore.

Note

If you are receiving data from a provider that is not sharing from a Unity Catalog-enabled Azure Databricks workspace, you can use Catalog Explorer to import the provider's credential file. See [Import a provider and read shared data in Azure Databricks](<../read_data_open_databricks/_index.md>).
