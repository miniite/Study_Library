---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/create_catalog/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/catalogs/create-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create catalogs - Requirements

[← overview](<_index.md>) · [Create a catalog →](<02_Create_a_catalog.md>) · section 1/3 of [Create catalogs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to create catalogs in Unity Catalog using Catalog Explorer or SQL statements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/catalogs/create-catalog](https://learn.microsoft.com/en-us/azure/databricks/catalogs/create-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a catalog, regardless of catalog type:

- You must have the `CREATE CATALOG` privilege on the metastore.
- The compute resource that you use to run a notebook to create a catalog must be on Databricks Runtime 11.3 or above and must use a Unity Catalog-compliant access mode. See [Access modes](<../../18_Compute/configure/_index.md>). SQL warehouses always support Unity Catalog.

To create a *shared catalog*:

- The OpenSharing share must already exist in your workspace. See [How do I make shared data available to my team?](<../../10_Data_sharing/read_data_databricks/_index.md>).
- You must have the `USE PROVIDER` privilege on the metastore or own the provider object that includes the share.

To create a *standard catalog*:

- If you specify a managed storage location for the catalog, you must have the `CREATE MANAGED STORAGE` privilege on the target external location.
- If no metastore-level managed storage exists, then you *must* specify a managed storage location for the catalog.

To create a *foreign catalog*:

- You must be either the owner of the connection that you use to create the foreign catalog or have the `CREATE FOREIGN CATALOG` privilege on the connection.
- You must use compute on Databricks Runtime 13.1 or above. SQL warehouses must be Pro or Serverless.
