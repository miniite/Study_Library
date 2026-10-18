---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_344b6f/03_Access_a_Unity_Catalog_secret_from"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Session-scoped Scala and Java UDFs - Access a Unity Catalog secret from a session-scoped Scala UDF

[← Requirements](<02_Requirements.md>) · [Files with UDF →](<04_Files_with_UDF.md>) · section 3/6 of [Session-scoped Scala and Java UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Create session-scoped Scala and Java UDFs in Azure Databricks, including inline Scala UDFs, Java UDFs from JARs, and null-handling best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala](https://learn.microsoft.com/en-us/azure/databricks/udf/scala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A session-scoped Scala UDF can retrieve a Unity Catalog secret with `com.databricks.Secrets.get(catalog, schema, key)`. Secret access uses the caller's permissions. See [UDF requirements and permissions](<../../26_Security_compliance/unity_catalog_secrets/_index.md>) for the required privileges.

The following example checks whether a secret is configured without returning the secret value:

```scala
import org.apache.spark.sql.functions.udf

val secretIsConfigured = udf((_: Int) => {
  val apiKey = com.databricks.Secrets.get("main", "default", "api_key")
  apiKey != null && apiKey.nonEmpty
})

spark.udf.register("secret_is_configured", secretIsConfigured)
spark.sql("SELECT secret_is_configured(1)").show()
```

Do not return secret values from a UDF. See [Secrets in Unity Catalog](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).
