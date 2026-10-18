---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/recipient/01_OpenSharing_and_data_recipients"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data shared with you using OpenSharing (for recipients) - OpenSharing and data recipients

[← overview](<_index.md>) · [Get access to the data shared with you →](<02_Get_access_to_the_data_shared_with.md>) · section 1/3 of [Access data shared with you using OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - This page shows how to access data that has been shared with you using OpenSharing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient](https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

OpenSharing is an open standard for secure data sharing. A Databricks user, referred to as a *data provider* in this context, can use OpenSharing on Azure Databricks to share data with a person or group outside of their organization, called a *data recipient*.

### Sharing protocols

How you access the data depends on whether you yourself are a Databricks user and whether or not your data provider configured the data being shared with you for *Databricks-to-Databricks* sharing, *Databricks-to-Open* sharing, or *Open-to-Databricks* sharing.

**In the Databricks-to-Databricks model**, you must be a user on a Databricks workspace that is enabled for [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>). A member of your team provides the data provider with a unique identifier for your Unity Catalog metastore, and the data provider uses that to create a secure sharing connection. The shared data becomes available for access in your workspace. If necessary, a member of your team configures granular access control on that data.

**In the Databricks-to-Open sharing model**, you can use any tool you like (including Databricks) to access the shared data. The data provider sends you an activation URL or a portal link over a secure channel. You follow it to download a credential file or URL that lets you access the data shared with you.

The shared data is not provided by Databricks directly but by data providers running on Azure Databricks.

**In the Open-to-Databricks model**, you can use Azure Databricks to access data shared by a data provider using the [open-source OpenSharing protocol](https://opensharing.io/). Your data provider sends you a credential file over a secure channel that you upload to Azure Databricks. Using Catalog Explorer or a notebook, you can access the data shared with you.

Note

Databricks may collect information about data recipients' use of and access to the shared data (including identifying any individual or company who accesses the data using the credential file in connection with such information) and may share it with the applicable data provider.
