---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/setup_uc/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog setup guide - Prerequisites

[← overview](<_index.md>) · [Step 1: Confirm that your workspace is enabled for Unity Catalog →](<02_Step_1_Confirm_that_your_workspace.md>) · section 1/8 of [Unity Catalog setup guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to set up Unity Catalog in a new Azure Databricks workspace. Configure admin roles, users, compute, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before starting, familiarize yourself with the following Unity Catalog concepts:

- **Metastore**: The top-level Unity Catalog container, scoped to a single cloud region. It holds all [securable objects](<../permissions_concepts/01_Securable_objects.md#securable-objects>): catalogs, storage credentials, external locations, and more. See [Metastore](<../securable_objects/02_Metastore.md#metastore>).
- **Catalog**: The highest-level data container object within a metastore. Catalogs hold schemas, which in turn contain tables, views, volumes, and functions. See [Catalog](<../securable_objects/03_Catalog.md#catalog>).
- **Admin roles**: Unity Catalog has three main admin roles, account admin, workspace admin, and metastore admin, each with a different scope and responsibilities. See [Admin privileges in Unity Catalog](<../admin_privileges/_index.md>).

You also need the following:

- An Azure Databricks workspace on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- [Workspace admin](<../admin_privileges/03_Workspace_admins.md#workspace-admins>) privileges. You might need [account admin](<../admin_privileges/02_Account_admins.md#account-admins>) privileges in the following cases:
  - If your workspace doesn't have compute resources yet, you need account admin privileges to verify that Unity Catalog is enabled via the account console in [Step 1: Confirm that your workspace is enabled for Unity Catalog](#confirm-uc).
  - If your workspace isn't attached to a Unity Catalog metastore, you need account admin privileges to attach it.
  - If a metastore doesn't exist, you need account admin privileges to create it.
