---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_concepts/03_What_does_it_mean_to_write_to_a_fo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore - What does it mean to write to a foreign catalog in a federated Hive metastore?

[← How does Hive metastore federation compare to using Unity Catalog external tables?](<02_How_does_Hive_metastore_federation.md>) · [How do you set up Hive metastore federation? →](<04_How_do_you_set_up_Hive_metastore_f.md>) · section 3/7 of [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about Hive metastore federation, the Azure Databricks feature that enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Writes are supported only for federated internal Hive metastores, not external Hive metastores.

Writes to federated metastores are of two types:

- DDL operations such as `CREATE TABLE`, `ALTER TABLE`, and `DROP TABLE`.

  DDL operations are synchronously reflected in the underlying Hive metastore. For example, running a `CREATE TABLE` statement creates the table in both the Hive metastore and the foreign catalog.

  Warning

  This also means that `DROP` commands are reflected in the Hive metastore. For example, `DROP SCHEMA mySchema CASCADE` drops all tables in the underlying Hive metastore schema, without the option to `UNDROP`, because Hive metastore does not support `UNDROP`.
- DML operations such as `INSERT`, `UPDATE`, and `DELETE`.

  DML operations are also synchronously reflected in the underlying Hive metastore table. For example, running `INSERT INTO` adds records to the table in the Hive metastore.

  Write support is a key to enabling a seamless transition during migration from Hive metastore to Unity Catalog. See [How do you use Hive metastore federation during migration to Unity Catalog?](#migration).
