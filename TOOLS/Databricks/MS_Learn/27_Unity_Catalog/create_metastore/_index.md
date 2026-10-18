---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_metastore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog metastore

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a Unity Catalog metastore for your Azure Databricks account and link it to workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows how to create a Unity Catalog metastore and link it to workspaces.

Important

For workspaces that were enabled for Unity Catalog automatically, the instructions in this page are unnecessary. Databricks began to enable new workspaces for Unity Catalog automatically on November 9, 2023, with a rollout proceeding gradually across accounts. You must follow the instructions in this page only if you have a workspace and don't already have a metastore in your workspace region. To determine whether a metastore already exists in your region, see [Get started with Unity Catalog](<../get_started.md>).

A metastore is the top-level container for data in Unity Catalog. Unity Catalog metastores register metadata about securable objects (such as tables, volumes, external locations, and shares) and the permissions that govern access to them. Each metastore exposes a three-level namespace (`catalog`.`schema`.`table`) by which data can be organized. You must have one metastore for each region in which your organization operates. To work with Unity Catalog, users must be on a workspace that is attached to a metastore in their region.

To create a metastore, you do the following:

1. In your Azure account, optionally create a storage location for metastore-level storage of managed tables and volumes.

   For information to help you decide whether you need metastore-level storage, see [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).
2. In your Azure account, create an [Azure managed identity](<../../06_Data_guides/azure_managed_identities/_index.md>) or service principal that gives access to that storage location.
3. In Azure Databricks, create the metastore, attaching the storage location, and assign workspaces to the metastore.

Note

In addition to the approaches described in this article, you can also create a metastore by using the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>), specifically the [databricks\_metastore](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/metastore) resource. To enable Unity Catalog to access the metastore, use [databricks\_metastore\_data\_access](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/metastore_data_access). To link workspaces to a metastore, use [databricks\_metastore\_assignment](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/metastore_assignment).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1 (Optional): Create a storage container for metastore-level managed storage](<02_Step_1_Optional_Create_a_storage_c.md>)
3. [Step 2 (Optional): Create a managed identity to access the managed storage location](<03_Step_2_Optional_Create_a_managed_i.md>)
4. [Step 3: Create the metastore and attach a workspace](<04_Step_3_Create_the_metastore_and_at.md>)
