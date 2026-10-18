---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/access_control"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakewatch access control is governed by Unity Catalog: resources are securables, and access is granted and inherited through the Unity Catalog hierarchy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Lakewatch access control is governed by Unity Catalog. Lakewatch resources are Unity Catalog securables, and you grant and inherit access through the Unity Catalog hierarchy.

## In this section

| Topic | Description |
| --- | --- |
| [Access control model](<access_control_model.md>) | How Lakewatch access control works: resources as Unity Catalog securables, privileges, inheritance, and ownership. |
| [Deployment models](<recommended_config.md>) | Choose a single-user or team-based (role-based access control) deployment, and organize resources with catalogs and schemas. |
| [Roles and capabilities](<role_capability_matrix.md>) | Reference of the privileges for each resource type and what each one grants. |
| [Set up access control](<set_up_access_control.md>) | Step-by-step setup: groups, a run-as service principal, and the Unity Catalog grants that tie them together. |
