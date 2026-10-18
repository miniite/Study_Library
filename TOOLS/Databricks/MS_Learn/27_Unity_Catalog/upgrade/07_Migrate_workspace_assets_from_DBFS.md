---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/07_Migrate_workspace_assets_from_DBFS"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Migrate workspace assets from DBFS

[← Migrate files stored in DBFS](<06_Migrate_files_stored_in_DBFS.md>) · [Locate and migrate compute to supported Databricks Runtime versions and access modes →](<08_Locate_and_migrate_compute_to_supp.md>) · section 7/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some workspaces have notebooks, code files, or reference scripts stored on DBFS. These might include:

- Notebooks saved as HTML or DBC files in `/FileStore` for sharing
- Python scripts or JAR files used in Azure Databricks jobs
- Compute-scoped init scripts (for example, `dbfs:/databricks/init/...`)

Notebooks and code should be stored as [workspace files](<../../06_Data_guides/files_recommendations.md>) or in [Git folders](<../../23_Developers/git_folders_concepts.md>), not on DBFS. DBFS does not provide access control per file and should not be used for source code or notebooks.

- **Notebooks**: If you have notebooks as files on DBFS, import them into the Azure Databricks workspace. You can do this manually using the UI's import function or using the CLI. Ensure that [notebook permissions](<../../20_Notebooks/notebooks_collaborate.md#notebook-permissions>) in the workspace are set appropriately for team access. Going forward, store notebooks as workspace objects or in Git folders, and use Git for version control.
- **Job scripts**: If jobs are configured to run a Python script from DBFS (for example, a job with a task type "Python script" referencing `dbfs:/mnt/scripts/my_etl.py`), move those scripts to [workspace files](<../../06_Data_guides/files_recommendations.md>). Manage them in a Git folder for version control and change tracking.
- **Build artifacts and libraries**: Assets like JAR files and Python wheels should be stored in Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>).
- **Compute-scoped init scripts**: Compute-scoped init scripts should be stored in Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>). See [What are init scripts?](<../../18_Compute/init_scripts.md>).
