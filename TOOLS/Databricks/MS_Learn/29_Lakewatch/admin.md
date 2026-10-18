---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/admin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Admin

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up Lakewatch, configure workspace settings, and manage access control.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Set up and administer Lakewatch in your workspace. These pages cover the installation prerequisites, workspace configuration, and access control.

## Set up and configure

Meet the prerequisites, then configure Lakewatch for your workspace.

| Topic | Description |
| --- | --- |
| [Prerequisites](<prerequisites.md>) | Enable the Unity Catalog and serverless compute features that Lakewatch requires before you install it. |
| [Set up Lakewatch for your workspace](<set_up_workspace.md>) | Complete the first-run setup to create your Lakewatch environment and folders, then grant your workspace access. |
| [Configure settings](<workspace_config.md>) | Manage detection rule, datasource, alert, and system error defaults for a catalog from the Settings UI. |
| [Set up a detection warehouse](<detection_warehouse.md>) | Size and configure the SQL warehouse that runs your scheduled detections. |

## Access control

Manage who can access Lakewatch resources.

| Topic | Description |
| --- | --- |
| [Access control](<access_control.md>) | Govern access to Lakewatch resources through the Unity Catalog hierarchy. |
