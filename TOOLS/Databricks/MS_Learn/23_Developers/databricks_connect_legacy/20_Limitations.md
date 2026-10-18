---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/20_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Limitations

[← Authentication using Microsoft Entra ID tokens](<19_Authentication_using_Microsoft_Ent.md>) · [overview ↑](<_index.md>) · section 20/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>).

- Structured Streaming.
- Running arbitrary code that is not a part of a Spark job on the remote cluster.
- Native Scala, Python, and R APIs for Delta table operations (for example, `DeltaTable.forPath`) are not supported. However, the SQL API (`spark.sql(...)`) with Delta Lake operations and the Spark API (for example, `spark.read.load`) on Delta tables are both supported.
- Copy into.
- Using SQL functions, Python or Scala UDFs which are part of the server's catalog. However, locally introduced Scala and Python UDFs work.
- [Apache Zeppelin](https://zeppelin.apache.org/) 0.7.x and below.
- Connecting to clusters with [table access control](<../../27_Unity_Catalog/table_acl.md>).
- Connecting to clusters with process isolation enabled (in other words, where `spark.databricks.pyspark.enableProcessIsolation` is set to `true`).
- Delta `CLONE` SQL command.
- Global temporary views.
- [Koalas](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/koalas) and `pyspark.pandas`.
- `CREATE TABLE table AS SELECT ...` SQL commands do not always work. Instead, use `spark.sql("SELECT ...").write.saveAsTable("table")`.

- Microsoft Entra ID credential passthrough is supported only on standard clusters running Databricks Runtime 7.3 LTS and above, and is not compatible with service principal authentication.
- The following [Databricks Utilities (`dbutils`) reference](<../databricks_utils/_index.md>):
  - [library](https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/dbutils-library)
  - [notebook workflow](<../databricks_utils/_index.md>)
  - [widgets](<../databricks_utils/_index.md>)
