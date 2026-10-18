---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_depends_on/03_Requirements_and_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Order pipeline flow execution with depends_on - Requirements and behavior

[← Order foreachBatch flows](<02_Order_foreachBatch_flows.md>) · [overview ↑](<_index.md>) · section 3/3 of [Order pipeline flow execution with depends_on](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use depends\_on to order flows in Lakeflow pipelines, so a flow starts only after other flows finish, such as draining a backfill before a live stream starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following rules apply to flow ordering:

- **Flow ordering works only inside a pipeline.** Without the pipeline scheduler, the ordering cannot be honored.
- **A predecessor must write to a table or sink, not a view.** A flow that writes to a view never reaches a terminal state, so a flow ordered after it would never start. Streaming table targets are valid predecessors. A `foreachBatch` sink flow can be a predecessor in a triggered pipeline, but not in a continuous pipeline.
- **Cross-destination ordering is allowed.** A flow can depend on a flow that writes to a different table.
- **Unknown flow names and cycles are caught at validation**, before the pipeline runs.

### What can be a predecessor in triggered and continuous pipelines

The kinds of flow that can act as a predecessor depend on the pipeline's execution mode:

- **Triggered pipelines:** any flow can be a predecessor. Every flow in a triggered run reaches a terminal state, so the ordering applies within each run.
- **Continuous pipelines:** a predecessor must be a one-time (`once`) flow that reaches a terminal state. A flow that runs continuously never terminates, so a flow ordered after it would never start, and the pipeline rejects it at validation.

Because a `foreachBatch` flow is always a streaming sink and cannot be a one-time flow, it can act as a predecessor only in a triggered pipeline. In a continuous pipeline, a `foreachBatch` flow can wait on a `once` predecessor, but it cannot itself be a predecessor.

## Operational behavior

Completion state for a `once` predecessor is durable, so it survives restarts and pipeline updates:

- **Restart:** already-drained flows stay drained and are skipped. The pipeline resumes at the first flow that has not yet completed. After execution reaches the live flow, later restarts resume only the live flow.
- **Full refresh:** clears the completion state for the chain and re-runs it from the beginning, in order.
- **Checkpoint reset for a single flow:** resetting the live flow replays only the live flow. Upstream `once` backfills stay drained and are not re-run. This is the usual way to recover a live query without re-draining history.

## Additional resources

- [Load and process data incrementally with Lakeflow pipeline flows](<../flows.md>)
- [Backfilling historical data with pipelines](<../flows_backfill/_index.md>)
- [Use ForEachBatch to write to arbitrary data sinks in pipelines](<../for_each_batch/_index.md>)
- [append\_flow](<../ldp_python_ref_append_flow.md>)
- [update\_flow](<../ldp_python_ref_update_flow.md>)
