---
id: "TOOLS/Databricks/MS_Learn/25_Administration/workspace_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/workspace-access"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace access for Azure Databricks personnel

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/workspace-access)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how Azure Databricks can access workspaces and how to configure this ability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/workspace-access](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/workspace-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Depending on how your workspace access setting is configured, Azure Databricks personnel might temporarily log in to your workspace using the UI or API in order to investigate an outage, security event, or to support your deployment.

When Azure Databricks personnel log in to your workspace, the following security measures are enforced:

- Access is limited to relevant personnel subject to an approval process.
- Access is time limited.
- Azure Databricks personnel logins and actions are subject to [diagnostic logs](<audit_log_delivery/_index.md>).

## Control workspace access for Azure Databricks personnel

Workspace admins can configure the workspace access for Azure Databricks personnel setting.

1. As a workspace admin, go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. In the **Access Control** section, toggle **Workspace access for Azure Databricks personnel** to enable or disable access.
   1. For the **Enabled** option, enter the number of hours to allow access to your workspace. Sessions can last up to 48 hours. You can also choose to always allow access.
   2. For the **Not enabled** option, confirm that you intend to disallow workspace access for Azure Databricks personnel.

When access is enabled, you can track the expiration time of access in the **Access Control** section. You can also choose to disallow workspace access for Azure Databricks personnel before the expiration time is up.
