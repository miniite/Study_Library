---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog - Requirements

[← overview](<_index.md>) · [Build locally →](<02_Build_locally.md>) · section 1/8 of [Scala and Java user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your workspace must be enabled for Unity Catalog. The following additional requirements apply.

**Compute**: Supported compute includes serverless notebooks and jobs, pro and serverless [SQL warehouses](<../../18_Compute/sql_warehouse.md>), and [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>). Classic compute requires Databricks Runtime 18.2 or above. On serverless compute and on pro and serverless SQL warehouses, the UDF definition must specify environment version 4 or above in the `environment_version` field. This requirement applies to the UDF definition, not to the calling notebook or job. See [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/).

Scala UDFs that access Unity Catalog secrets must explicitly set `environment_version` to `'6'` or above. They are not supported on pro SQL warehouses. See [UDF requirements and permissions](<../../26_Security_compliance/unity_catalog_secrets/_index.md>) for compute support and limitations.

**Development**:

- **Scala**: 2.13.16. Scala 2.12 is not supported.
- **JDK**: 17.
- **Packaging**: A fat JAR containing all third-party dependencies used by the UDF.

**Permissions**:

- Create a UDF: `USAGE` and `CREATE FUNCTION` on the schema, and `USAGE` on the catalog.
- Run a UDF: `EXECUTE` on the function, and `USAGE` on the schema and catalog.
- Access the JAR file: The function creator needs `READ VOLUME` on the volume where the JAR is stored. Caller requirements depend on the environment version. See [Permissions for dependencies in Unity Catalog volumes](<../unity_catalog/_index.md>).
- Declare a secret: See [UDF requirements and permissions](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).

See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>) for more information on Unity Catalog permissions.

## Build your UDF JAR

Package your compiled code as a JAR and upload it to a Unity Catalog volume before registering the UDF. Choose a build method:

- [Build locally](#build-locally)
- [Build in a notebook](#build-in-a-notebook)
