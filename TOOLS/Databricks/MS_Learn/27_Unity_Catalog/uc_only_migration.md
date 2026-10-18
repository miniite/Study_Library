---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/uc_only_migration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/uc-only-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate your account to UC-only workspaces

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/uc-only-migration)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to prepare for the transition to Unity Catalog-only workspaces and migrate existing workloads away from DBFS and the Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/uc-only-migration](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/uc-only-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page only applies to accounts created before December 18, 2025 that use legacy features. Accounts created after December 18, 2025 do not have access to legacy features.

Starting on September 30, 2026, all new workspaces will be provisioned with Unity Catalog and without access to certain legacy features. Existing workspaces and their workflows are not impacted. This page provides guidance for accounts with legacy workspaces on how to prepare for this change.

## What's changing

Starting September 30, 2026, new workspaces in all accounts will be provisioned without access to:

- [DBFS root and DBFS mounts](<../06_Data_guides/dbfs.md>).
- [Hive metastore](https://learn.microsoft.com/en-us/azure/databricks/archive/external-metastores/external-hive-metastore).
- [No-isolation shared clusters](<../25_Administration/no_isolation_shared.md>).
- Databricks Runtime versions prior to 13.3 LTS.

## What you need to do to prepare

To prepare for this change, admins must update their account-level workspace provisioning process to remove dependency on legacy features. Additionally, Databricks recommends upgrading existing workspaces to Unity Catalog to take advantage of the new features and capabilities.

- **Remove dependency on DBFS and the Hive metastore in workspace provisioning**

  If your organization uses automation for workspace provisioning, make sure the automation does not rely on legacy features. Adjust any CI/CD scripts and internal operational procedures for workspace creation processes that use DBFS root, DBFS mounts, or the Hive metastore.

  If you want to test the new default behavior before September 30, 2026, you can do so by enabling the **Disable legacy features** setting in your account console. See [Disable access to legacy features in new workspaces](<../25_Administration/legacy_features.md>).
- **Set metastores to auto-assign**

  Set a metastore to auto-assign for every region in which you deploy workspaces. Failure to do so requires a metastore to be assigned manually when a workspace is provisioned. See [Enable a metastore to be automatically assigned to new workspaces](<manage_metastore/_index.md>).
- **Migrate workflows to non-legacy access modes**

  New workspaces will be provisioned without support for no-isolation shared clusters. If you plan to migrate any existing workflows to new workspaces created after September 30, 2026, make sure they do not rely on this legacy access mode. See [Enable admin protection for no isolation shared clusters in your account](<../25_Administration/no_isolation_shared.md>).

## Migrate to Unity Catalog in existing workspaces

Though not required by the September 30, 2026 deadline, Databricks recommends migrating existing workspaces to Unity Catalog to take advantage of unified governance, enterprise-grade security, and advanced platform features.

See [Upgrade an Azure Databricks workspace to Unity Catalog](<upgrade/_index.md>) for detailed guidance, including:

- [Upgrading Hive tables and views to Unity Catalog](<upgrade/_index.md>)
- [Migrating files stored in DBFS to volumes and external locations](<upgrade/_index.md>)
- [Migrating notebooks and scripts](<upgrade/_index.md>)
- [Updating jobs to work with Unity Catalog](<upgrade/_index.md>)
- [Migrating to supported Databricks Runtime versions](<upgrade/_index.md>)
- [Migrate compute to Unity Catalog access modes](<upgrade/_index.md>)
- [Disabling access to legacy features in your workspaces](<upgrade/_index.md>)
