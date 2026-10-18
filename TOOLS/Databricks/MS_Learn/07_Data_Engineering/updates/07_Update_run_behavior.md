---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/updates/07_Update_run_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a pipeline update - Update run behavior

[← Update result availability](<06_Update_result_availability.md>) · [overview ↑](<_index.md>) · section 7/7 of [Run a pipeline update](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - A Lakeflow pipeline update starts compute, validates source code, and refreshes tables. Trigger updates manually, on a schedule, or programmatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/updates](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The behavior of a pipeline update is determined by how you trigger it:

- **Updates for non-continuous pipelines started from the pipeline monitoring UI or the pipeline editor** use fast-start, debugging-focused behavior.
- **Updates started from Jobs or the Pipelines API, and all updates for continuous pipelines**, use automatic retry and restart behavior. This includes continuous pipeline updates started from the pipeline editor.

For triggered pipelines, you can override the default behavior for a specific run by choosing **Run now with different settings** from the drop-down in the Lakeflow Pipelines Editor or the pipeline monitoring page.

### Fast-start, debugging-focused behavior

Used for UI **Run now** and ad-hoc updates for non-continuous pipelines. These runs optimize for rapid iteration:

- Reuses a cluster to avoid the overhead of restarts. By default, clusters run for two hours. You can change this with the `pipelines.clusterShutdown.delay` setting in the [Configure classic compute for pipelines](<../configure_compute.md>).
- Disables pipeline retries so you can immediately detect and fix errors.

### Automatic retry and restart behavior

Used for Jobs, API-triggered updates, and all continuous pipeline updates, including updates started from the pipeline editor. These runs prioritize reliability and cost efficiency:

- Restarts the cluster for specific recoverable errors, including memory leaks and stale credentials.
- Retries execution in the event of specific errors, such as a failure to start a cluster.
- The cluster shuts down immediately after the run completes.

Note

Run behavior only controls cluster and pipeline execution. Storage locations and target schemas in the catalog for publishing tables must be configured as part of pipeline settings and are not affected by run behavior.
