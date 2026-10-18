---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/recommended_config"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/recommended-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment models

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/recommended-config)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure Lakewatch access control for a single user or a multi-user security team, and organize resources with Unity Catalog catalogs and schemas.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/recommended-config](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/recommended-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Lakewatch resources are Unity Catalog securables, so you organize and govern them the same way you do your data, with catalogs, schemas, and Unity Catalog grants. Choose a deployment model, then use catalogs and schemas to keep resources isolated as you scale.

## Choose a deployment model

Lakewatch supports two deployment models:

- **Single user**: One person works with Lakewatch under their own identity. This needs no setup beyond access to a catalog and schema.
- **Team-based**: A security team shares Lakewatch using role-based access control (RBAC), with groups mapped to roles and a service principal for scheduled work. This is the model Databricks recommends for production.

### Single-user deployment

Lakewatch requires no administrator onboarding. To create Lakewatch resources, a user needs `USE CATALOG` on the catalog, `USE SCHEMA` on the schema, and the create privilege for the resource (`CREATE_DATASOURCE` or `CREATE_RULE`), and they own what they create. In the workspace's default catalog, workspace users have `USE CATALOG` and `USE SCHEMA` by default, but `CREATE_DATASOURCE` and `CREATE_RULE` are not granted by default, so a user must be granted the relevant create privilege before creating Lakewatch resources.

### Team-based deployment

For a security team, map groups to roles (administrators, data engineers, detection engineers, and analysts), grant each group its privileges on the catalog, and run scheduled datasources and detection rules as a shared service principal. For the step-by-step setup, including the groups, the run-as service principal, and the grants, see [Set up access control](<set_up_access_control.md>). For the privileges each role needs, see [Roles and capabilities](<role_capability_matrix.md>).

## Organize with catalogs and schemas

As you scale to more teams and environments, use catalogs and schemas to keep resources isolated and governed. Lakewatch registers these catalogs and schemas as [environments and folders](<access_control_model.md#environments-and-folders>), so the patterns below map directly onto them:

| Pattern | What it does |
| --- | --- |
| **Environment isolation by catalog** | Keep separate dev, staging, and prod catalogs, each with its own rules, datasources, and queries. [Workspace-catalog binding](<../27_Unity_Catalog/workspace_catalog_binding.md>) controls which environment a given workspace can reach. |
| **Team isolation by schema** | Within a catalog, group resources into schemas by the team that owns them (for example, `prod.detections_threat_hunting`, `prod.detections_okta`). Granting the create privilege plus `USE SCHEMA` on a schema scopes what a team can author. |
| **Management delegation** | Grant `MANAGE` on a catalog or schema to a team lead to delegate administration of everything beneath it, without granting workspace-admin or account-admin. |
| **Group-owned production assets** | Own production rules, datasources, and queries with a group rather than an individual, so access survives people changing roles or leaving. Use your identity provider's managed groups. |
| **Service principals for execution** | Run scheduled datasources and detection rules as a service principal owned by the operating team, keeping production execution decoupled from any individual's account. |
