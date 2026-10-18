---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/processing_guarantees"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Processing guarantees in Lakeflow pipelines

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand idempotency and where Lakeflow pipelines give you exactly-once processing by default, versus the edges where you must add idempotent writes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Retries and reruns are inevitable in any real pipeline. Lakeflow pipelines give you exactly-once processing by default within the tables they manage, and at the edges you add idempotent writes to keep re-runs safe.

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [How it works](<02_How_it_works.md>)
3. [Limitations](<03_Limitations.md>)
