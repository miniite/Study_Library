---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/export_workspace_data/01_Overview_Plan_your_export"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Export workspace data - Overview + Plan your export

[← overview](<_index.md>) · [Export workspace configuration →](<02_Export_workspace_configuration.md>) · section 1/6 of [Export workspace data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to export workspace configuration, data, and AI assets from Databricks for compliance, backup, and migration needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Overview

Azure Databricks workspaces contain a variety of assets including workspace configuration, managed tables, AI and ML objects, and data stored in cloud storage. When you need to export workspace data, you can use a combination of built-in tools and APIs to extract these assets systematically.

Common reasons to export workspace data include:

- **Compliance requirements**: Meeting data portability obligations under regulations like GDPR and CCPA.
- **Backup and disaster recovery**: Creating copies of critical workspace assets for business continuity.
- **Workspace migration**: Moving assets between workspaces or cloud providers.
- **Audit and archival**: Preserving historical records of workspace configuration and data.

Before you begin exporting workspace data, create an inventory of the assets you need to export and understand the dependencies between them.

### Understand workspace assets

Your Azure Databricks workspace contains several categories of assets that you can export:

- **Workspace configuration**: Notebooks, folders, repos, secrets, users, groups, access control lists (ACLs), cluster configurations, and job definitions.
- **Data assets**: Managed tables, databases, Databricks File System files, and data stored in cloud storage.
- **Compute resources**: Cluster configurations, policies, and instance pool definitions.
- **AI and ML assets**: MLflow experiments, runs, models, Feature Store tables, AI Search indexes, and Unity Catalog models.
- **Unity Catalog objects**: Metastore configuration, catalogs, schemas, tables, volumes, and permissions.

### Scope your export

Create a checklist of assets to export based on your requirements. Consider these questions:

- Do you need to export all assets or only specific categories?
- Are there compliance or security requirements that dictate which assets you must export?
- Do you need to preserve relationships between assets (for example, jobs that reference notebooks)?
- Do you need to recreate the workspace configuration in another environment?

Planning your export scope helps you choose the right tools and avoid missing critical dependencies.
