---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc/05_Access_a_Unity_Catalog_secret_from"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog - Access a Unity Catalog secret from a Scala UDF

[← Register your UDF in Unity Catalog](<04_Register_your_UDF_in_Unity_Catalog.md>) · [Governance and sharing →](<06_Governance_and_sharing.md>) · section 5/8 of [Scala and Java user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A scalar Unity Catalog Scala UDF can access secrets declared in the `SECRETS` clause. This feature is not supported on pro SQL warehouses.

Add Databricks Connect 19.1 or above to your `build.sbt` file with `provided` scope so that the handler can compile against the secrets API without packaging Databricks Connect in the JAR:

```scala
libraryDependencies += "com.databricks" %% "databricks-connect" % "19.1" % "provided"
```

The following handler checks whether the declared secret is configured without returning its value:

```scala
package com.example

object SecretUDF {
  def isConfigured(input: Int): Boolean = {
    val apiKey = com.databricks.Secrets.get("main", "default", "api_key")
    apiKey != null && apiKey.nonEmpty
  }
}
```

Build the JAR, upload it to a Unity Catalog volume, and register the function. You must explicitly set `environment_version` to `'6'` or above:

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.secret_is_configured(input INT)
RETURNS BOOLEAN
LANGUAGE SCALA
SECRETS (main.default.api_key)
ENVIRONMENT (
  java_dependencies = '["/Volumes/my_catalog/my_schema/udf_jars/secret-udf.jar"]',
  environment_version = '6'
)
HANDLER 'com.example.SecretUDF.isConfigured';
```

Warning

Do not return secret values from a UDF. Secret redaction helps reduce accidental exposure in errors and logs, but it does not prevent UDF code from exposing secret material in query results.

For compute and permission requirements, see [UDF requirements and permissions](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).

## Call your UDF in SQL and notebooks

After registration, you can call the UDF in SQL queries, notebooks, and views:

```sql
-- Simple select
SELECT my_catalog.my_schema.add_one(5) AS result;

-- With table data
SELECT
  id,
  price,
  currency,
  my_catalog.my_schema.convert_to_usd(price, currency) AS price_usd
FROM my_catalog.my_schema.transactions;

-- Filtering
SELECT *
FROM my_catalog.my_schema.products
WHERE my_catalog.my_schema.convert_to_usd(price, currency) > 100;

-- Aggregation
SELECT
  category,
  SUM(my_catalog.my_schema.convert_to_usd(price, currency)) AS total_usd
FROM my_catalog.my_schema.sales
GROUP BY category;
```
