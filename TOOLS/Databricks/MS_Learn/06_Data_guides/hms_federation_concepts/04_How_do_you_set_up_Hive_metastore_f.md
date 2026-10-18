---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_concepts/04_How_do_you_set_up_Hive_metastore_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore - How do you set up Hive metastore federation?

[← What does it mean to write to a foreign catalog in a federated Hive metastore?](<03_What_does_it_mean_to_write_to_a_fo.md>) · [How do you use Hive metastore federation during migration to Unity Catalog? →](<05_How_do_you_use_Hive_metastore_fede.md>) · section 4/7 of [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn about Hive metastore federation, the Azure Databricks feature that enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To set up Hive metastore federation, you do the following:

1. Create a *connection* in Unity Catalog that specifies the path and credentials for accessing the Hive metastore.

   Hive metastore federation uses this connection to crawl the Hive metastore. For most database systems, you supply a username and password. For a connection to a legacy internal Azure Databricks workspace Hive metastore, Hive metastore federation takes care of authorization.
2. Create a *storage credential* and an *external location* in Unity Catalog for the paths to the tables registered in the Hive metastore.

   External locations contain paths and the *storage credentials* required to access those paths. Storage credentials are Unity Catalog securable objects that specify credentials, such as Azure managed identities, for access to cloud storage. Depending on the workflow you choose for creating external locations, you might have to create storage credentials before you create the external location.
3. Create a foreign catalog in Unity Catalog, using the connection that you created in step 1.

   This is the catalog that workspace users and workflows use to work with Hive metastore tables using Unity Catalog. After you've created the foreign catalog, Unity Catalog populates it with the tables registered in the Hive metastore.
4. Grant privileges to the tables in the foreign catalog using Unity Catalog.

   You can also use Unity Catalog row and column filters for fine-grained access control.
5. Start querying data.

   Access to foreign tables using Unity Catalog is read-only for external Hive metastores and read-and-write for internal Hive metastores.

   For internal Hive metastores and external Hive metastores, Unity Catalog continuously updates table metadata as it changes in the Hive metastore. For internal Hive metastores, new tables and table updates committed from the foreign catalog are written back to the Hive metastore, maintaining full interoperability between the Unity Catalog and Hive metastore catalogs.

For detailed instructions, see:

- [Enable Hive metastore federation for a legacy workspace Hive metastore](<../hms_federation_internal/_index.md>)
- [Enable Hive metastore federation for an external Hive metastore](<../hms_federation_external/_index.md>)
