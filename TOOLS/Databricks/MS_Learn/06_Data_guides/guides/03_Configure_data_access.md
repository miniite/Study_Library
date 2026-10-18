---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/guides/03_Configure_data_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/guides/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data guides - Configure data access

[← Work with data](<02_Work_with_data.md>) · [Configure workspaces and infrastructure →](<04_Configure_workspaces_and_infrastru.md>) · section 3/5 of [Data guides](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to find, access, and work with data on the Databricks Data + AI Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/guides/](https://learn.microsoft.com/en-us/azure/databricks/guides/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Most Azure Databricks workspaces rely on a workspace admin or other power users to configure connections to external data sources and enforce privileges to data assets based on team membership, region, or roles. This section provides an overview of common tasks for configuring and controlling data acess that require elevated permissions.

Note

Before requesting elevated permissions to configure a new connection to a data source, confirm whether you are just missing privileges on an existing connection, catalog, or table. If a data source is not available, consult with your organization for the policy for adding new data to your workspace.

| Feature area | Resources |
| --- | --- |
| Unity Catalog | - Unity Catalog powers the data governance features built into the Databricks Data + AI Platform. See [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>). - Databricks account admins, workspace admins, and metastore admins have default privileges to manage Unity Catalog data privileges for users. See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>). |
| Connections and access | - Configuring secure connections to cloud object storage is a keystone activity, and a pre-requisite for nearly all admin and end user related tasks. See [Connect to cloud object storage using Unity Catalog](<../cloud_storage/_index.md>). - Configure connections to external systems using Lakehouse Federation. See [Overview of query federation setup](<../database_federation/_index.md>). - Unity Catalog extends data governance to provide access from external systems using open source APIs. See [Access Databricks data using external systems](<../external_access.md>). - Service credentials allow admins to link permissions defined in cloud providers to Unity Catalog, allowing users to leverage these credentials when developing workloads with integrated systems. See [Create service credentials](<../service_credentials.md>). |
| Sharing catalogs and dashboards | - Admins can create new catalogs. Catalogs provide a high-level abstraction for data isolation and can either be tied to individual workspaces or shared across all workspaces in an account. See [Create catalogs](<../create_catalog/_index.md>). - AI/BI dashboards encourage owners to embed their credentials when publishing, ensuring that viewers can gain insights from shared results. For details, see [Share a dashboard](<../../16_Business_intelligence/share/_index.md>). |
