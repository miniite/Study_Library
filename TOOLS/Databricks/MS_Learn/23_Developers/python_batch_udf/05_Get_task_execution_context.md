---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_batch_udf/05_Get_task_execution_context"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch Python user-defined functions (UDFs) in Unity Catalog - Get task execution context

[← Service credentials in Batch Unity Catalog Python UDFs](<04_Service_credentials_in_Batch_Unity.md>) · [overview ↑](<_index.md>) · section 5/5 of [Batch Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Create Batch Python UDFs in Unity Catalog to process data in pandas batches.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the TaskContext PySpark API to get context information such as user's identity, cluster tags, spark job ID and more. See [Get task context in a UDF](<../udf_task_context.md>).

### Set `DETERMINISTIC` if your function produces consistent results

Add `DETERMINISTIC` to your function definition if it produces the same outputs for the same inputs. This allows query optimizations to improve performance.

By default, Batch Unity Catalog Python UDTFs are assumed to be non-deterministic unless explicitly declared. Examples of non-deterministic functions include: generating random values, accessing current times or dates, or making external API calls.

See [CREATE FUNCTION (SQL, Python, Scala, and Java)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function)

## Limitations

- Python functions must handle `NULL` values independently, and all type mappings must follow Azure Databricks SQL language mappings.
- Batch Unity Catalog Python UDFs run in a secure, isolated environment and do not have access to a shared file system or internal services.
- Multiple UDF invocations within a stage are serialized and intermediate results are materialized and may spill to disk.

- To make Batch Unity Catalog Python UDF calls on a serverless notebook or job compute, you must configure [serverless egress control](<../../26_Security_compliance/manage_network_policies/_index.md>)
