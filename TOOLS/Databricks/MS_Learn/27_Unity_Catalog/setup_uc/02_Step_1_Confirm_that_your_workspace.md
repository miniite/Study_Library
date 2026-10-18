---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/setup_uc/02_Step_1_Confirm_that_your_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog setup guide - Step 1: Confirm that your workspace is enabled for Unity Catalog

[← Prerequisites](<01_Prerequisites.md>) · [Step 2: Manage workspace access and identities →](<03_Step_2_Manage_workspace_access_and.md>) · section 2/8 of [Unity Catalog setup guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to set up Unity Catalog in a new Azure Databricks workspace. Configure admin roles, users, compute, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use one of the following methods to confirm that your workspace is attached to a Unity Catalog metastore.

### Use the account console

This method requires account admin privileges.

1. As an Azure Databricks account admin, log into the account console.
2. Click ![Workspaces icon.](<../../_media/workspacesicon_8bef17_e1e34b.svg>) **Workspaces**.
3. Find your workspace and check the **Metastore** column. If a metastore name is present, your workspace is enabled for Unity Catalog.

### Run a SQL query

This method doesn't require admin privileges, but does require a Unity Catalog-compliant compute resource. [Step 3: Create Unity Catalog-compliant compute](#create-compute) guides you through creating UC-compliant compute resources.

Run the following command in the SQL query editor or a notebook attached to a compute resource:

```sql
SELECT CURRENT_METASTORE();
```

If the query returns a metastore ID, your workspace is enabled for Unity Catalog.

![Current metastore output](<../../_media/current_metastore_output_azure_8a4dc8_e4353a.png>)

If your workspace is not enabled for Unity Catalog, see [Upgrade an Azure Databricks workspace to Unity Catalog](<../upgrade/_index.md>).
