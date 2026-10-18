---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_metastore/03_Step_2_Optional_Create_a_managed_i"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog metastore - Step 2 (Optional): Create a managed identity to access the managed storage location

[← Step 1 (Optional): Create a storage container for metastore-level managed storage](<02_Step_1_Optional_Create_a_storage_c.md>) · [Step 3: Create the metastore and attach a workspace →](<04_Step_3_Create_the_metastore_and_at.md>) · section 3/4 of [Create a Unity Catalog metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create a Unity Catalog metastore for your Azure Databricks account and link it to workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, which is required only if you completed step 1, you create an Azure Databricks access connector that holds a managed identity and give it access to the storage container.

Follow the instructions in [Use Azure managed identities in Unity Catalog to access storage](<../../06_Data_guides/azure_managed_identities/_index.md>).

Note

You can use either an [Azure managed identity](<../../06_Data_guides/azure_managed_identities/_index.md>) or a service principal as the identity that gives access to the metastore's storage container. Databricks strongly recommends managed identities, because they do not require you to maintain credentials or rotate secrets, and they let you connect to an Azure Data Lake Storage account that is protected by a storage firewall. If you want to use a service principal, see [Create Unity Catalog managed storage using a service principal (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/unity-catalog/service-principals).
