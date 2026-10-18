---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/guides/04_Configure_workspaces_and_infrastru"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/guides/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data guides - Configure workspaces and infrastructure

[← Configure data access](<03_Configure_data_access.md>) · [Productionize workloads →](<05_Productionize_workloads.md>) · section 4/5 of [Data guides](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to find, access, and work with data on the Databricks Data + AI Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/guides/](https://learn.microsoft.com/en-us/azure/databricks/guides/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides an overview of common tasks associated with administering workspace assets and infrastructure. Broadly defined, workspace assets include the following:

- **Compute resources**: Compute resources include all-purpose interactive clusters, SQL warehouses, job clusters, and pipeline compute. A user or workload must have permissions to connect to running compute resources in order to process specified logic.

  Note

  Users who do not have access to connect to any compute resources have very limited functionality on Azure Databricks.
- **Platform tools**: The Databricks Data + AI Platform provides a suite of tools tailored to different use cases and personas, such as notebooks, Databricks SQL, and Azure Databricks AI features. Admins can customize settings that include default behaviors, optional features, and user access for many of these tools.
- **Artifacts**: Artifacts include notebooks, queries, dashboards, files, libraries, pipelines, and jobs. Artifacts contain code and configurations that users author in order to perform desired actions on their data.

Important

The user who creates a workspace asset is assigned the **owner** role by default. For most assets, owners can grant permissions to any other user or group in the workspace.

To ensure that data and code are secure, Databricks recommends configuring the owner role for all artifacts and compute resources deployed to a production workspace.

| Feature area | Resources |
| --- | --- |
| Workspace entitlements | Workspace entitlements include basic workspace access, access to Databricks SQL, and unrestricted cluster creation. See [Manage entitlements](<../../26_Security_compliance/entitlements.md>). |
| Compute resource access & policies | - Most costs on Azure Databricks are for compute resources. Controlling which users have the ability to configure, deploy, start, and use various resources is vital to controlling costs. See [Classic compute overview](<../../18_Compute/use_compute.md>). - Compute policies work in tandem with workspace compute entitlements to ensure that entitled users only deploy compute resources following specified configuration rules. See [Create and manage compute policies](<../../25_Administration/policies/_index.md>). - Admins can configure default behaviors, data access policies, and user access to SQL warehouses. See [SQL warehouse admin settings](<../../25_Administration/sql.md>). |
| Platform tools | Use the admin console to configure behaviors ranging from customizing workspace appearance to enabling or disabling products and features. See [Manage your workspace](<../../25_Administration/workspace_settings.md>). |
| Workspace ACLs | Workspace access control lists (ACLs) govern how users and groups can interact with workspace assets including compute resources, code artifacts, and jobs. See [Access control lists](<../../26_Security_compliance/access_control/_index.md>). |
