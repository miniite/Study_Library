---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/detection_warehouse"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/detection-warehouse"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a detection warehouse

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/detection-warehouse)

<!-- explainer:start -->
> **From Microsoft Learn** - In beta, scheduled detections run on a SQL warehouse that you provide. This page recommends how to size and configure that warehouse for detection workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/detection-warehouse](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/detection-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

[Scheduled detections](<write_detection_rules.md#how-detection-rules-run>) run on a SQL warehouse that you provide. Lakewatch doesn't create or manage this warehouse. Instead, you create it in your workspace and select it when you author a scheduled detection. Creating and sizing a warehouse usually requires workspace admin permissions, so this is typically an admin setup task.

This page recommends a starting configuration for a detection warehouse. You can share a single warehouse across all of the scheduled detections in a workspace.

## Recommended configuration

For most workspaces, start with one serverless SQL warehouse shared by all of your scheduled detections:

| Setting | Recommended value |
| --- | --- |
| Type | Serverless |
| Size | 2X-Small |
| Clusters (min) | 1 |
| Clusters (max) | `ceil(peak concurrent rules / 10)`, up to the 40-cluster maximum |
| Auto stop | 10 minutes |

A 2X-Small warehouse can run 100 or more simple detections. Because a SQL warehouse is billed by cluster uptime rather than per query, the more rules that share a warehouse, the lower the cost per rule.

Note

A warehouse that runs only one or two rules can cost the same as, or more than, serverless compute. The cost advantage comes from sharing one warehouse across many detections.

## When to adjust

Change the defaults based on your workload:

- **Many, high, or bursty rules**: Raise the maximum cluster count so queries don't queue. Adding clusters (scaling out) is the main lever for concurrency. Each cluster provides roughly 10 query slots.
- **Latency-critical detections**: Set a warm floor (minimum of 2 or more clusters) or a longer auto stop to avoid cold starts, at higher cost.
- **Few, infrequent, or cost-sensitive rules**: Lower auto stop to 5 minutes (the minimum) to reduce idle time. A cold warehouse restarts in about 5 seconds.
- **Heavy or complex queries** (large scans or joins): Increase the warehouse size (Small, Medium, or larger). Use a bigger size (scaling up) only when an individual query needs more memory or compute.

## Cost attribution

To track detection cost on its own, use a dedicated warehouse for detection workloads rather than sharing one with other query activity. Because billing is per cluster uptime, a dedicated warehouse makes it straightforward to attribute cost to detection.

## Next steps

- [Create and manage detection rules](<manage_detection_rules.md>): Select this warehouse when you author a scheduled detection.
