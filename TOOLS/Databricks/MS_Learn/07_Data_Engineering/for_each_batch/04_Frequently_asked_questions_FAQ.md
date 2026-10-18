---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/for_each_batch/04_Frequently_asked_questions_FAQ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ForEachBatch to write to arbitrary data sinks in pipelines - Frequently asked questions (FAQ)

[← Examples](<03_Examples.md>) · [overview ↑](<_index.md>) · section 4/4 of [Use ForEachBatch to write to arbitrary data sinks in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use the ForEachBatch sink in Lakeflow pipelines to process streaming data in micro-batches with custom Python logic, and write to one or more arbitrary sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch](https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Can I use `dbutils` in my ForEachBatch sink?

If you plan to run your pipeline in a non-Databricks Connect environment, `dbutils` may work. However, if you use Databricks Connect, `dbutils` is not accessible within your `foreachBatch` function. The pipeline may raise warnings if it detects `dbutils` usage to help you avoid breakages.

### Can I use multiple flows with a single ForEachBatch sink?

Yes. You can define multiple flows (with `@dp.append_flow`) that all target the same sink name, but they each maintain their own checkpoints.

### Does the pipeline handle data retention or cleanup for my target?

No. Because the ForEachBatch sink can write to any arbitrary location or system, the pipeline cannot automatically manage or delete data in that target. You must handle these operations as part of your custom code or external processes.

### How do I troubleshoot serialization errors or failures in my ForEachBatch function?

Look at your cluster driver logs or pipeline event logs. For Spark Connect–related serialization issues, check that your function depends only on serializable Python objects and does not reference disallowed objects (like open file handles or `dbutils`).
