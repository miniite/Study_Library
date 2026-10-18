---
id: "TOOLS/Databricks/MS_Learn/18_Compute/flexible_node_types/03_View_the_acquired_instance_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve compute launch reliability using flexible node types - View the acquired instance types

[← Specify a custom fallback list](<02_Specify_a_custom_fallback_list.md>) · [Frequently asked questions →](<04_Frequently_asked_questions.md>) · section 3/4 of [Improve compute launch reliability using flexible node types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use flexible node types to improve classic compute launch reliability and reduce compute costs through intelligent instance type fallback.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types](https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When using flexible node types, your compute resource may consist of a mix of different instance types. All fallback instance types are compatible with your preferred type, maintaining the same vCPU count, memory, disk layout, CPU architecture, and OS image to ensure your workload runs correctly.

You can view which instance types were acquired for your compute resource:

1. In the compute details page, click the three dots next to the **Terminate** button and select **View JSON**.
2. Review the `node_type_id` field for each executor to see which instance types are running.

You can also use the [Get clusters info API](https://docs.databricks.com/api/workspace/clusters/get) to retrieve this information programmatically. Additionally, users with permission to access system tables can query the `node_timelines` table. See [Node timeline table schema](<../../25_Administration/compute/_index.md>).

## Disable flexible node types on a compute resource

Note

Databricks recommends keeping flexible node types enabled unless you have strict requirements for a specific instance type.

If you would prefer the compute launch to fail rather than fallback to an alternative instance type, you can disable the flexible node behavior at the individual compute-resource level. This is only supported when using the Clusters API. To disable flexible node types, set the flexible node type fields as empty in the compute configuration. For example:

```json
"worker_node_type_flexibility": {
  "alternate_node_type_ids": []
},
"driver_node_type_flexibility": {
  "alternate_node_type_ids": []
}
```
