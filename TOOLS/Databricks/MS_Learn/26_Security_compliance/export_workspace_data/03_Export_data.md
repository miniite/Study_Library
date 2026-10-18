---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/export_workspace_data/03_Export_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Export workspace data - Export data

[← Export workspace configuration](<02_Export_workspace_configuration.md>) · [Export AI and ML assets →](<04_Export_AI_and_ML_assets.md>) · section 3/6 of [Export workspace data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to export workspace configuration, data, and AI assets from Databricks for compliance, backup, and migration needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Customer data typically lives in your cloud account storage, not in Azure Databricks. You don't need to export data that's already in your cloud storage. However, you do need to export data stored in Azure Databricks-managed locations.

### Export managed tables

Although managed tables live within your cloud storage, they're stored in a UUID-based hierarchy that can be difficult to parse. You can use the `DEEP CLONE` command to rewrite managed tables as external tables in a specified location, making them easier to work with.

Example `DEEP CLONE` commands:

```sql
CREATE TABLE delta.`abfss://container@storage.dfs.core.windows.net/path/to/storage/`
DEEP CLONE my_catalog.my_schema.my_table
```

For a complete script to clone all tables within a list of catalogs, see the [example script below](#templates).

### Export Databricks default storage

For serverless workspaces, Azure Databricks offers default storage, which is a fully-managed storage solution within the Azure Databricks account. Data in default storage must be exported into customer-owned storage containers prior to workspace deletion or decommissioning. For more information on serverless workspaces, see [Create a serverless workspace](<../../25_Administration/serverless_workspaces.md>).

For tables in default storage, use `DEEP CLONE` to write data into a customer-owned storage container. For volumes and arbitrary files, follow the same patterns described in the [DBFS root export section](#storage) below.

### Export Databricks File System root

Note

For new workflows, Databricks recommends storing data in [Unity Catalog volumes](<../../06_Data_guides/volumes/_index.md>) or [Workspace File System](<../../06_Data_guides/workspace.md>) instead of Databricks File System. This page documents Databricks File System export for users with existing Databricks File System data.

Databricks File System root is the legacy storage location in your workspace storage account that might contain customer-owned assets, user uploads, init scripts, libraries, and tables. Although Databricks File System root is a deprecated storage pattern, legacy workspaces may still have data stored in this location that needs to be exported. For more information about workspace storage architecture, see [Workspace storage](<../../17_Architecture/high_level_architecture.md#storage>).

**Export Databricks File System root**:

Since root buckets on Azure are private, you can't use Azure-native tools like `azcopy` to move data between storage accounts. Instead, use `dbutils fs cp` and Delta `DEEP CLONE` within Azure Databricks. This may take a long time to run, depending on the volume of data.

```python
# Copy DBFS files to a local path
dbutils.fs.cp("dbfs:/path/to/remote/folder", "/path/to/local/folder", recurse=True)
```

For tables in Databricks File System root storage, use `DEEP CLONE`:

```sql
CREATE TABLE delta.`abfss://container@storage.dfs.core.windows.net/path/to/external/storage/`
DEEP CLONE delta.`dbfs:/path/to/dbfs/location`
```

Important

Exporting large volumes of data from cloud storage can incur significant data transfer and storage costs. Review your cloud provider's pricing before initiating large exports.

### Common export challenges

**Secrets:**

Secrets cannot be exported directly for security reasons. When using the Terraform exporter with the `-export-secrets` option, the exporter generates a variable in `vars.tf` with the same name as the secret. You must manually update this file with the actual secret values or run the Terraform exporter with the `-export-secrets` option (only for Azure Databricks-managed secrets).

Azure Databricks recommends using an Azure Key Vault-backed secret store.
