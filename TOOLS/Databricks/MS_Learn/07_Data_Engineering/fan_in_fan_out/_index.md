---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/fan_in_fan_out"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fan-in and fan-out architecture in Lakeflow pipelines

**Learn page, split into 3 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out)

<!-- explainer:start -->
> **From Microsoft Learn** - Implement fan-in and fan-out patterns in Lakeflow pipelines with append flows, for loops, independent flows, and foreach\_batch\_sink for custom routing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fan-in and fan-out are common patterns for building scalable, reliable data pipelines. Fan-in ingests data from multiple sources into a single pipeline, and fan-out routes one processed stream to multiple destinations. You can implement both in Lakeflow pipelines.

## Sections (read in order)

1. [What are fan-in and fan-out?](<01_What_are_fan_in_and_fan_out.md>)
2. [Implement fan-in with append flows](<02_Implement_fan_in_with_append_flows.md>)
3. [Implement fan-out](<03_Implement_fan_out.md>)
