---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_depends_on"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Order pipeline flow execution with depends_on

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on)

<!-- explainer:start -->
> **From Microsoft Learn** - Use depends\_on to order flows in Lakeflow pipelines, so a flow starts only after other flows finish, such as draining a backfill before a live stream starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

To use `depends_on`, configure your pipeline to use the PREVIEW channel. See `channel` in [Pipeline configurations](<../properties/_index.md>).

By default, a pipeline schedules flows by their data dependencies: if one flow reads the table that another flow writes, the reader runs after the writer. Flow ordering lets a flow wait on another flow that it does *not* read from, by declaring the dependency explicitly with `depends_on`.

`depends_on="other_flow"` means that this flow starts only after `other_flow` completes successfully. It is a scheduling edge: it controls *when* a flow starts, not *how* it runs. Declaring `depends_on` does not change a flow's trigger, mode, or whether it is a one-time flow. You still declare those on the flow itself, for example with `once=True`.

## Sections (read in order)

1. [When to use flow ordering + Order flows with depends\_on](<01_When_to_use_flow_ordering_Order_fl.md>)
2. [Order foreachBatch flows](<02_Order_foreachBatch_flows.md>)
3. [Requirements and behavior](<03_Requirements_and_behavior.md>)
