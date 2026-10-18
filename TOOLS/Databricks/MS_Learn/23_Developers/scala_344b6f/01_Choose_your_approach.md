---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_344b6f/01_Choose_your_approach"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Session-scoped Scala and Java UDFs - Choose your approach

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/6 of [Session-scoped Scala and Java UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Create session-scoped Scala and Java UDFs in Azure Databricks, including inline Scala UDFs, Java UDFs from JARs, and null-handling best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala](https://learn.microsoft.com/en-us/azure/databricks/udf/scala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can define a Scala or Java UDF in the following ways. To compare all UDF types across languages, governance, and compute, see [Unity Catalog governed vs. session scoped UDFs](<../udf/_index.md>).

| Approach | Description |
| --- | --- |
| [Inline Scala UDF](#register-a-function-as-a-udf) | Define a session-scoped UDF using a Scala function or lambda. Supported in Scala notebooks on classic compute and in [serverless JAR jobs](<../../07_Data_Engineering/use_jars_in_workflows/_index.md>) using environment version 4 or above. |
| [Java UDF from a JAR](#register-a-java-udf-from-a-jar) | Register a precompiled, session-scoped UDF class from a JAR using `spark.udf.registerJavaFunction`. Supported in [serverless JAR jobs](<../../07_Data_Engineering/use_jars_in_workflows/_index.md>). |
| [Unity Catalog-governed Scala or Java UDF](<../scala_java_uc/_index.md>) | Register a UDF in Unity Catalog for governance, reuse, and discoverability. Supported on serverless compute. |
