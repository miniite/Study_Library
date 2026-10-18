---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc/04_Register_your_UDF_in_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog - Register your UDF in Unity Catalog

[← Build in a notebook](<03_Build_in_a_notebook.md>) · [Access a Unity Catalog secret from a Scala UDF →](<05_Access_a_Unity_Catalog_secret_from.md>) · section 4/8 of [Scala and Java user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you build and upload your JAR, use the `CREATE FUNCTION` statement to register your UDF in Unity Catalog.

### Scala

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.add_one(x INT)
RETURNS INT
LANGUAGE SCALA
DETERMINISTIC
ENVIRONMENT (
  java_dependencies = '["/Volumes/my_catalog/my_schema/udf_jars/my-udf-assembly-0.1.0-SNAPSHOT.jar"]',
  environment_version = '4'
)
HANDLER 'com.example.MyUDF.addOne';
```

### Java

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.add_one(x INT)
RETURNS INT
LANGUAGE JAVA
DETERMINISTIC
ENVIRONMENT (
  java_dependencies = '["/Volumes/my_catalog/my_schema/udf_jars/my-udf-1.0-SNAPSHOT.jar"]',
  environment_version = '4'
)
HANDLER 'com.example.MyUDF.addOne';
```

The `CREATE FUNCTION` statement uses the following parameters:

- `LANGUAGE`: The language of the UDF.
- `HANDLER`: Fully qualified path to the method, in the format `'package.Object.method'` (Scala) or `'package.ClassName.method'` (Java).
- `DETERMINISTIC`: Declares that the function always returns the same output for the same input, enabling query optimization.

  Note

  Remove `DETERMINISTIC` if your function calls external APIs or has any other non-deterministic behavior.
- `ENVIRONMENT`: Defines the execution environment for the UDF.

  - `java_dependencies`: A JSON array of JAR file paths in your Unity Catalog volumes. This is the file path you copied in the previous step. Use single quotes around the array and double quotes around paths.
  - `environment_version`: Must be `'4'` or above for Scala and Java UDFs. Environment version 4 specifies Scala 2.13.16 and JDK 17. See [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/).
