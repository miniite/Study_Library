---
id: "TOOLS/Databricks/MS_Learn/18_Compute/flexible_node_types/02_Specify_a_custom_fallback_list"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve compute launch reliability using flexible node types - Specify a custom fallback list

[← How flexible node types works + Enable flexible node types in your workspace](<01_How_flexible_node_types_works_Enab.md>) · [View the acquired instance types →](<03_View_the_acquired_instance_types.md>) · section 2/4 of [Improve compute launch reliability using flexible node types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use flexible node types to improve classic compute launch reliability and reduce compute costs through intelligent instance type fallback.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types](https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When flexible node types are enabled in your workspace, Azure Databricks automatically generates a fallback list of compatible instance types for new compute resources.

If you don't want to use the automatically generated fallback list, you can specify your own fallback list instead. Additionally, if flexible node types are disabled in your workspace, you can still specify a custom fallback list for your compute resource. Only certain instance types are compatible. See [Fallback instance type requirements](#requirements). For a reference of compatible instance types, see the [flexible node type compatibility reference](<../flexible_node_type_instances.md>).

Custom fallback lists are only supported when configuring compute using the API. See the [Clusters API](https://docs.databricks.com/api/workspace/clusters) reference documentation.

For example, the following configuration specifies which instance type the compute resource will fall back to if needed:

```json
  "worker_node_type_flexibility": {
    "alternate_node_type_ids": [
      "Standard_L8s_v2"
    ]
  },
  "driver_node_type_flexibility": {
    "alternate_node_type_ids": [
      "Standard_L8s_v2"
    ]
  },
```

### Fallback instance type requirements

Fallback instance types must be compatible with the compute's preferred instance type. Your list of fallback instance types must meet the following requirements:

- Same vCPU count and memory as the preferred instance type (fallback instances must have between 100% and 110% of the preferred instance type's memory)
- Same number of local disks and disk size as the preferred instance type
- Same CPU architecture as the preferred instance type (all ARM or all x86)
- Same OS image and Photon support as the preferred instance type
- No GPU instance types (GPUs are not supported)
- Maximum of 5 unique fallback instance types

- All instance types must have consistent storage support: either all support PREMIUM\_LRS storage or none of them do.

## Use flexible node types with pools

You can also customize a fallback list for pools. In the [Pools API](https://docs.databricks.com/api/workspace/instancepools), set the `node_type_flexibility` field to specify the fallback instance types. For example:

```json
"node_type_flexibility": {
    "alternate_node_type_ids": ["Standard_L8s_v2"]
  }
```

Pools do not support using flexible instance types to maintain the minimum idle count. The pool can only launch VMs using the fallback instance types when a compute launch from the pool is attempted. Pre-warming the `minIdle` count only uses the preferred instance type.
