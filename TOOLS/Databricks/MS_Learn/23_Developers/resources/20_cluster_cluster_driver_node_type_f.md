---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/20_cluster_cluster_driver_node_type_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster - cluster.driver\_node\_type\_flexibility

[← cluster - cluster.init\_scripts](<19_cluster_cluster_init_scripts.md>) · [cluster - cluster.worker\_node\_type\_flexibility →](<21_cluster_cluster_worker_node_type_f.md>) · section 20/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Flexible node type configuration for the driver node.

*Added in Databricks CLI version 0.285.0*

| Key | Type | Description |
| --- | --- | --- |
| `alternate_node_type_ids` | Sequence | A list of node type IDs to use as fallbacks when the primary node type is unavailable. *Added in Databricks CLI version 0.285.0* |
| `aws_context_id` | String | The AWS Context ID for EC2 Fleet. When set (non-empty), the value is passed to AWS CreateFleet API to create the EC2 Fleet. *Added in Databricks CLI version 1.16.0* |
