---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf/03_Performance_considerations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are user-defined functions (UDFs)? - Performance considerations

[← Unity Catalog governed vs. session scoped UDFs](<02_Unity_Catalog_governed_vs_session.md>) · [overview ↑](<_index.md>) · section 3/3 of [What are user-defined functions (UDFs)?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about user-defined functions supported by Azure Databricks and their strengths and limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/](https://learn.microsoft.com/en-us/azure/databricks/udf/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Built-in functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin)  and [SQL UDFs](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function) are the most efficient options.
- [Scala UDFs](<../scala_344b6f/_index.md>) are generally faster than Python UDFs.

  - Unisolated Scala UDFs run in the Java Virtual Machine (JVM), so they avoid the overhead of moving data in and out of the JVM.
  - Isolated Scala UDFs must move data in and out of the JVM, but they can still be faster than Python UDFs because they handle memory more efficiently.
- [Python UDFs](<../python_e51cb7/_index.md>) and [pandas UDFs](<../pandas/_index.md>) tend to be slower than Scala UDFs because they must serialize data and move it out of the JVM to the Python interpreter.

  - Pandas UDFs are up to 100x faster than Python UDFs because they use Apache Arrow to reduce serialization costs.
