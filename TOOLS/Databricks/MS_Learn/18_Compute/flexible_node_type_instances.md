---
id: "TOOLS/Databricks/MS_Learn/18_Compute/flexible_node_type_instances"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-type-instances"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Flexible node type compatibility reference

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-type-instances)

<!-- explainer:start -->
> **From Microsoft Learn** - A reference page of instance type compatibility groups for flexible node types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-type-instances](https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-type-instances); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This reference lists the instance type compatibility groups for flexible node types. When you configure a compute resource with flexible node types, Azure Databricks can automatically fall back to compatible instance types if your preferred type is unavailable.

Compatible instance types within a group share the same vCPU count, memory (within 100-110%), local disk configuration, CPU architecture, and OS image support. For more information about flexible node types, see [Improve compute launch reliability using flexible node types](<flexible_node_types/_index.md>).

## Azure instance type compatibility groups

### D family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_D2ads_v6` | `Standard_D2ds_v6` |
| `Standard_D2ds_v6` | `Standard_D2ads_v6` |
| `Standard_D3_v2` | None |
| `Standard_D4_v2` | None |
| `Standard_D4a_v4` | `Standard_D4d_v4` |
| `Standard_D4ads_v5` | `Standard_D4ds_v5`, `Standard_D4ds_v4` |
| `Standard_D4ads_v6` | `Standard_D4ds_v6` |
| `Standard_D4ads_v7` | `Standard_F4ads_v7`, `Standard_D4ds_v7` |
| `Standard_D4as_v5` | `Standard_D4ads_v5`, `Standard_D4ds_v5`, `Standard_D4s_v5`, `Standard_D4ds_v6`, `Standard_D4ds_v4`, `Standard_D4s_v3`, `Standard_D4s_v4`, `Standard_D4ads_v6` |
| `Standard_D4as_v7` | `Standard_D4ads_v7`, `Standard_F4ads_v7`, `Standard_F4as_v7`, `Standard_D4ds_v7` |
| `Standard_D4d_v4` | None |
| `Standard_D4ds_v4` | `Standard_D4ads_v5`, `Standard_D4ds_v5` |
| `Standard_D4ds_v5` | `Standard_D4ads_v5`, `Standard_D4ds_v4` |
| `Standard_D4ds_v6` | `Standard_D4ads_v6` |
| `Standard_D4ds_v7` | `Standard_D4ads_v7`, `Standard_F4ads_v7` |
| `Standard_D4pds_v6` | None |
| `Standard_D4plds_v6` | None |
| `Standard_D4pls_v6` | `Standard_D4plds_v6` |
| `Standard_D4ps_v6` | `Standard_D4pds_v6` |
| `Standard_D4s_v3` | `Standard_D4ds_v4`, `Standard_D4ads_v5`, `Standard_D4ds_v5` |
| `Standard_D4s_v4` | `Standard_D4ds_v4`, `Standard_D4s_v3`, `Standard_D4ads_v5`, `Standard_D4as_v5`, `Standard_D4ds_v5`, `Standard_D4s_v5`, `Standard_D4ds_v6`, `Standard_D4ads_v6` |
| `Standard_D4s_v5` | `Standard_D4ads_v5`, `Standard_D4as_v5`, `Standard_D4ds_v5`, `Standard_D4ds_v6`, `Standard_D4ds_v4`, `Standard_D4s_v3`, `Standard_D4s_v4`, `Standard_D4ads_v6` |
| `Standard_D5_v2` | None |
| `Standard_D8_v3` | `Standard_D8a_v4`, `Standard_D8d_v4` |
| `Standard_D8a_v4` | `Standard_D8_v3`, `Standard_D8d_v4` |
| `Standard_D8ads_v5` | `Standard_D8ds_v5`, `Standard_D8ds_v4` |
| `Standard_D8ads_v6` | `Standard_D8ds_v6` |
| `Standard_D8ads_v7` | `Standard_F8ads_v7`, `Standard_D8ds_v7` |
| `Standard_D8as_v4` | `Standard_D8ds_v4`, `Standard_D8s_v3`, `Standard_D8ads_v5`, `Standard_D8ds_v5` |
| `Standard_D8as_v5` | `Standard_D8ads_v5`, `Standard_D8ds_v5`, `Standard_D8s_v5`, `Standard_D8ds_v6`, `Standard_D8as_v4`, `Standard_D8ds_v4`, `Standard_D8s_v3`, `Standard_D8s_v4`, `Standard_D8ads_v6` |
| `Standard_D8as_v7` | `Standard_D8ads_v7`, `Standard_F8ads_v7`, `Standard_F8as_v7`, `Standard_D8ds_v7` |
| `Standard_D8d_v4` | None |
| `Standard_D8ds_v4` | `Standard_D8ads_v5`, `Standard_D8ds_v5` |
| `Standard_D8ds_v5` | `Standard_D8ads_v5`, `Standard_D8ds_v4` |
| `Standard_D8ds_v6` | `Standard_D8ads_v6` |
| `Standard_D8ds_v7` | `Standard_D8ads_v7`, `Standard_F8ads_v7` |
| `Standard_D8pds_v6` | None |
| `Standard_D8plds_v6` | None |
| `Standard_D8pls_v6` | `Standard_D8plds_v6` |
| `Standard_D8ps_v6` | `Standard_D8pds_v6` |
| `Standard_D8s_v3` | `Standard_D8as_v4`, `Standard_D8ds_v4`, `Standard_D8ads_v5`, `Standard_D8ds_v5` |
| `Standard_D8s_v4` | `Standard_D8as_v4`, `Standard_D8ds_v4`, `Standard_D8s_v3`, `Standard_D8ads_v5`, `Standard_D8as_v5`, `Standard_D8ds_v5`, `Standard_D8s_v5`, `Standard_D8ds_v6`, `Standard_D8ads_v6` |
| `Standard_D8s_v5` | `Standard_D8ads_v5`, `Standard_D8as_v5`, `Standard_D8ds_v5`, `Standard_D8ds_v6`, `Standard_D8as_v4`, `Standard_D8ds_v4`, `Standard_D8s_v3`, `Standard_D8s_v4`, `Standard_D8ads_v6` |
| `Standard_D12_v2` | None |
| `Standard_D13_v2` | `Standard_H8` |
| `Standard_D14_v2` | `Standard_H16` |
| `Standard_D15_v2` | None |
| `Standard_D16_v3` | `Standard_D16a_v4`, `Standard_D16d_v4` |
| `Standard_D16a_v4` | `Standard_D16_v3`, `Standard_D16d_v4` |
| `Standard_D16ads_v5` | `Standard_D16ds_v5`, `Standard_D16ds_v4` |
| `Standard_D16ads_v6` | `Standard_D16ds_v6` |
| `Standard_D16ads_v7` | `Standard_F16ads_v7`, `Standard_D16ds_v7` |
| `Standard_D16as_v4` | `Standard_D16ds_v4`, `Standard_D16s_v3`, `Standard_D16ads_v5`, `Standard_D16ds_v5` |
| `Standard_D16as_v5` | `Standard_D16ads_v5`, `Standard_D16ds_v5`, `Standard_D16s_v5`, `Standard_D16ds_v6`, `Standard_D16as_v4`, `Standard_D16ds_v4`, `Standard_D16s_v3`, `Standard_D16s_v4`, `Standard_D16ads_v6` |
| `Standard_D16as_v7` | `Standard_D16ads_v7`, `Standard_F16ads_v7`, `Standard_F16as_v7`, `Standard_D16ds_v7` |
| `Standard_D16d_v4` | None |
| `Standard_D16ds_v4` | `Standard_D16ads_v5`, `Standard_D16ds_v5` |
| `Standard_D16ds_v5` | `Standard_D16ads_v5`, `Standard_D16ds_v4` |
| `Standard_D16ds_v6` | `Standard_D16ads_v6` |
| `Standard_D16ds_v7` | `Standard_D16ads_v7`, `Standard_F16ads_v7` |
| `Standard_D16pds_v6` | None |
| `Standard_D16plds_v6` | None |
| `Standard_D16pls_v6` | `Standard_D16plds_v6` |
| `Standard_D16ps_v6` | `Standard_D16pds_v6` |
| `Standard_D16s_v3` | `Standard_D16as_v4`, `Standard_D16ds_v4`, `Standard_D16ads_v5`, `Standard_D16ds_v5` |
| `Standard_D16s_v4` | `Standard_D16as_v4`, `Standard_D16ds_v4`, `Standard_D16s_v3`, `Standard_D16ads_v5`, `Standard_D16as_v5`, `Standard_D16ds_v5`, `Standard_D16s_v5`, `Standard_D16ds_v6`, `Standard_D16ads_v6` |
| `Standard_D16s_v5` | `Standard_D16ads_v5`, `Standard_D16as_v5`, `Standard_D16ds_v5`, `Standard_D16ds_v6`, `Standard_D16as_v4`, `Standard_D16ds_v4`, `Standard_D16s_v3`, `Standard_D16s_v4`, `Standard_D16ads_v6` |
| `Standard_D32_v3` | `Standard_D32a_v4`, `Standard_D32d_v4` |
| `Standard_D32a_v4` | `Standard_D32_v3`, `Standard_D32d_v4` |
| `Standard_D32ads_v5` | `Standard_D32ds_v5`, `Standard_D32ds_v4` |
| `Standard_D32ads_v6` | `Standard_D32ds_v6` |
| `Standard_D32ads_v7` | `Standard_F32ads_v7`, `Standard_D32ds_v7` |
| `Standard_D32as_v4` | `Standard_D32ds_v4`, `Standard_D32s_v3`, `Standard_D32ads_v5`, `Standard_D32ds_v5` |
| `Standard_D32as_v5` | `Standard_D32ads_v5`, `Standard_D32ds_v5`, `Standard_D32s_v5`, `Standard_D32ds_v6`, `Standard_D32as_v4`, `Standard_D32ds_v4`, `Standard_D32s_v3`, `Standard_D32s_v4`, `Standard_D32ads_v6` |
| `Standard_D32as_v7` | `Standard_D32ads_v7`, `Standard_F32ads_v7`, `Standard_F32as_v7`, `Standard_D32ds_v7` |
| `Standard_D32d_v4` | None |
| `Standard_D32ds_v4` | `Standard_D32ads_v5`, `Standard_D32ds_v5` |
| `Standard_D32ds_v5` | `Standard_D32ads_v5`, `Standard_D32ds_v4` |
| `Standard_D32ds_v6` | `Standard_D32ads_v6` |
| `Standard_D32ds_v7` | `Standard_D32ads_v7`, `Standard_F32ads_v7` |
| `Standard_D32pds_v6` | None |
| `Standard_D32plds_v6` | None |
| `Standard_D32pls_v6` | `Standard_D32plds_v6` |
| `Standard_D32ps_v6` | `Standard_D32pds_v6` |
| `Standard_D32s_v3` | `Standard_D32as_v4`, `Standard_D32ds_v4`, `Standard_D32ads_v5`, `Standard_D32ds_v5` |
| `Standard_D32s_v4` | `Standard_D32as_v4`, `Standard_D32ds_v4`, `Standard_D32s_v3`, `Standard_D32ads_v5`, `Standard_D32as_v5`, `Standard_D32ds_v5`, `Standard_D32s_v5`, `Standard_D32ds_v6`, `Standard_D32ads_v6` |
| `Standard_D32s_v5` | `Standard_D32ads_v5`, `Standard_D32as_v5`, `Standard_D32ds_v5`, `Standard_D32ds_v6`, `Standard_D32as_v4`, `Standard_D32ds_v4`, `Standard_D32s_v3`, `Standard_D32s_v4`, `Standard_D32ads_v6` |
| `Standard_D48a_v4` | `Standard_D48d_v4` |
| `Standard_D48ads_v5` | `Standard_D48ds_v5`, `Standard_D48ds_v4` |
| `Standard_D48ads_v6` | `Standard_D48ds_v6` |
| `Standard_D48as_v4` | `Standard_D48ds_v4`, `Standard_D48ads_v5`, `Standard_D48ds_v5` |
| `Standard_D48as_v5` | `Standard_D48ads_v5`, `Standard_D48ds_v5`, `Standard_D48s_v5`, `Standard_D48ds_v6`, `Standard_D48as_v4`, `Standard_D48ds_v4`, `Standard_D48s_v4`, `Standard_D48ads_v6` |
| `Standard_D48d_v4` | None |
| `Standard_D48ds_v4` | `Standard_D48ads_v5`, `Standard_D48ds_v5` |
| `Standard_D48ds_v5` | `Standard_D48ads_v5`, `Standard_D48ds_v4` |
| `Standard_D48ds_v6` | `Standard_D48ads_v6` |
| `Standard_D48pds_v6` | None |
| `Standard_D48plds_v6` | None |
| `Standard_D48pls_v6` | `Standard_D48plds_v6` |
| `Standard_D48ps_v6` | `Standard_D48pds_v6` |
| `Standard_D48s_v4` | `Standard_D48as_v4`, `Standard_D48ds_v4`, `Standard_D48ads_v5`, `Standard_D48as_v5`, `Standard_D48ds_v5`, `Standard_D48s_v5`, `Standard_D48ds_v6`, `Standard_D48ads_v6` |
| `Standard_D48s_v5` | `Standard_D48ads_v5`, `Standard_D48as_v5`, `Standard_D48ds_v5`, `Standard_D48ds_v6`, `Standard_D48as_v4`, `Standard_D48ds_v4`, `Standard_D48s_v4`, `Standard_D48ads_v6` |
| `Standard_D64_v3` | `Standard_D64a_v4`, `Standard_D64d_v4` |
| `Standard_D64a_v4` | `Standard_D64_v3`, `Standard_D64d_v4` |
| `Standard_D64ads_v5` | `Standard_D64ds_v5`, `Standard_D64ds_v4` |
| `Standard_D64ads_v6` | `Standard_D64ds_v6` |
| `Standard_D64as_v4` | `Standard_D64ds_v4`, `Standard_D64s_v3`, `Standard_D64ads_v5`, `Standard_D64ds_v5` |
| `Standard_D64as_v5` | `Standard_D64ads_v5`, `Standard_D64ds_v5`, `Standard_D64s_v5`, `Standard_D64ds_v6`, `Standard_D64as_v4`, `Standard_D64ds_v4`, `Standard_D64s_v3`, `Standard_D64s_v4`, `Standard_D64ads_v6` |
| `Standard_D64d_v4` | None |
| `Standard_D64ds_v4` | `Standard_D64ads_v5`, `Standard_D64ds_v5` |
| `Standard_D64ds_v5` | `Standard_D64ads_v5`, `Standard_D64ds_v4` |
| `Standard_D64ds_v6` | `Standard_D64ads_v6` |
| `Standard_D64pds_v6` | None |
| `Standard_D64plds_v6` | None |
| `Standard_D64pls_v6` | `Standard_D64plds_v6` |
| `Standard_D64ps_v6` | `Standard_D64pds_v6` |
| `Standard_D64s_v3` | `Standard_D64as_v4`, `Standard_D64ds_v4`, `Standard_D64ads_v5`, `Standard_D64ds_v5` |
| `Standard_D64s_v4` | `Standard_D64as_v4`, `Standard_D64ds_v4`, `Standard_D64s_v3`, `Standard_D64ads_v5`, `Standard_D64as_v5`, `Standard_D64ds_v5`, `Standard_D64s_v5`, `Standard_D64ds_v6`, `Standard_D64ads_v6` |
| `Standard_D64s_v5` | `Standard_D64ads_v5`, `Standard_D64as_v5`, `Standard_D64ds_v5`, `Standard_D64ds_v6`, `Standard_D64as_v4`, `Standard_D64ds_v4`, `Standard_D64s_v3`, `Standard_D64s_v4`, `Standard_D64ads_v6` |
| `Standard_D96a_v4` | None |
| `Standard_D96ads_v5` | `Standard_D96ds_v5` |
| `Standard_D96ads_v6` | `Standard_D96ds_v6` |
| `Standard_D96as_v4` | `Standard_D96ads_v5`, `Standard_D96ds_v5` |
| `Standard_D96as_v5` | `Standard_D96ads_v5`, `Standard_D96ds_v5`, `Standard_D96s_v5`, `Standard_D96ds_v6`, `Standard_D96as_v4`, `Standard_D96ads_v6` |
| `Standard_D96ds_v5` | None |
| `Standard_D96ds_v6` | `Standard_D96ads_v6` |
| `Standard_D96pds_v6` | None |
| `Standard_D96plds_v6` | None |
| `Standard_D96pls_v6` | `Standard_D96plds_v6` |
| `Standard_D96ps_v6` | `Standard_D96pds_v6` |
| `Standard_D96s_v5` | `Standard_D96ads_v5`, `Standard_D96as_v5`, `Standard_D96ds_v5`, `Standard_D96ds_v6`, `Standard_D96as_v4`, `Standard_D96ads_v6` |
| `Standard_D128ds_v6` | None |

### DC family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_DC4ads_v6` | None |
| `Standard_DC4as_v5` | None |
| `Standard_DC8ads_v6` | None |
| `Standard_DC8as_v5` | None |
| `Standard_DC16ads_v6` | None |
| `Standard_DC16as_v5` | None |
| `Standard_DC32ads_v6` | None |
| `Standard_DC32as_v5` | None |
| `Standard_DC48ads_v6` | None |
| `Standard_DC64ads_v6` | None |
| `Standard_DC96ads_v6` | None |

### DS family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_DS3_v2` | None |
| `Standard_DS4_v2` | None |
| `Standard_DS5_v2` | None |
| `Standard_DS12_v2` | None |
| `Standard_DS13_v2` | None |
| `Standard_DS14_v2` | None |
| `Standard_DS15_v2` | None |

### E family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_E2ads_v6` | `Standard_E2ds_v6` |
| `Standard_E2ds_v6` | `Standard_E2ads_v6` |
| `Standard_E2pds_v6` | None |
| `Standard_E2ps_v6` | `Standard_E2pds_v6` |
| `Standard_E4a_v4` | `Standard_E4d_v4` |
| `Standard_E4ads_v5` | `Standard_E4ds_v5`, `Standard_E4ds_v4`, `Standard_L4s` |
| `Standard_E4ads_v6` | `Standard_L4aos_v4`, `Standard_E4ds_v6` |
| `Standard_E4ads_v7` | `Standard_L4as_v4`, `Standard_L4s_v4`, `Standard_E4ds_v7`, `Standard_F4amds_v7` |
| `Standard_E4as_v4` | `Standard_E4ds_v4`, `Standard_L4s`, `Standard_E4ads_v5`, `Standard_E4ds_v5` |
| `Standard_E4as_v5` | `Standard_E4ads_v5`, `Standard_E4ds_v5`, `Standard_E4s_v5`, `Standard_E4ds_v6`, `Standard_L4aos_v4`, `Standard_E4ads_v6`, `Standard_E4as_v4`, `Standard_E4ds_v4`, `Standard_E4s_v4`, `Standard_L4s` |
| `Standard_E4as_v7` | `Standard_E4ads_v7`, `Standard_L4as_v4`, `Standard_L4s_v4`, `Standard_E4ds_v7`, `Standard_F4amds_v7` |
| `Standard_E4d_v4` | None |
| `Standard_E4ds_v4` | `Standard_L4s`, `Standard_E4ads_v5`, `Standard_E4ds_v5` |
| `Standard_E4ds_v5` | `Standard_E4ads_v5`, `Standard_E4ds_v4`, `Standard_L4s` |
| `Standard_E4ds_v6` | `Standard_L4aos_v4`, `Standard_E4ads_v6` |
| `Standard_E4ds_v7` | `Standard_F4amds_v7`, `Standard_L4s_v4`, `Standard_L4as_v4`, `Standard_E4ads_v7` |
| `Standard_E4pds_v6` | None |
| `Standard_E4ps_v6` | `Standard_E4pds_v6` |
| `Standard_E4s_v4` | `Standard_E4as_v4`, `Standard_E4ds_v4`, `Standard_L4s`, `Standard_E4ads_v5`, `Standard_E4as_v5`, `Standard_E4ds_v5`, `Standard_E4s_v5`, `Standard_E4ds_v6`, `Standard_L4aos_v4`, `Standard_E4ads_v6` |
| `Standard_E4s_v5` | `Standard_E4ads_v5`, `Standard_E4as_v5`, `Standard_E4ds_v5`, `Standard_E4ds_v6`, `Standard_L4aos_v4`, `Standard_E4ads_v6`, `Standard_E4as_v4`, `Standard_E4ds_v4`, `Standard_E4s_v4`, `Standard_L4s` |
| `Standard_E8_v3` | `Standard_E8a_v4`, `Standard_E8d_v4` |
| `Standard_E8a_v4` | `Standard_E8_v3`, `Standard_E8d_v4` |
| `Standard_E8ads_v5` | `Standard_E8ds_v5`, `Standard_E8ds_v4`, `Standard_L8s` |
| `Standard_E8ads_v6` | `Standard_L8aos_v4`, `Standard_E8ds_v6`, `Standard_L8as_v3`, `Standard_L8s_v3`, `Standard_L8s_v2` |
| `Standard_E8ads_v7` | `Standard_L8as_v4`, `Standard_L8s_v4`, `Standard_E8ds_v7`, `Standard_F8amds_v7` |
| `Standard_E8as_v4` | `Standard_E8ds_v4`, `Standard_E8s_v3`, `Standard_L8s`, `Standard_E8ads_v5`, `Standard_E8ds_v5` |
| `Standard_E8as_v5` | `Standard_E8ads_v5`, `Standard_E8ds_v5`, `Standard_E8s_v5`, `Standard_L8as_v3`, `Standard_L8s_v3`, `Standard_E8ds_v6`, `Standard_L8aos_v4`, `Standard_E8as_v4`, `Standard_E8ds_v4`, `Standard_E8s_v3`, `Standard_E8s_v4`, `Standard_L8s`, `Standard_L8s_v2`, `Standard_E8ads_v6` |
| `Standard_E8as_v7` | `Standard_E8ads_v7`, `Standard_L8as_v4`, `Standard_L8s_v4`, `Standard_E8ds_v7`, `Standard_F8amds_v7` |
| `Standard_E8d_v4` | None |
| `Standard_E8ds_v4` | `Standard_L8s`, `Standard_E8ads_v5`, `Standard_E8ds_v5` |
| `Standard_E8ds_v5` | `Standard_E8ads_v5`, `Standard_E8ds_v4`, `Standard_L8s` |
| `Standard_E8ds_v6` | `Standard_L8aos_v4`, `Standard_L8as_v3`, `Standard_L8s_v3`, `Standard_E8ads_v6`, `Standard_L8s_v2` |
| `Standard_E8ds_v7` | `Standard_F8amds_v7`, `Standard_L8s_v4`, `Standard_L8as_v4`, `Standard_E8ads_v7` |
| `Standard_E8pds_v6` | None |
| `Standard_E8ps_v6` | `Standard_E8pds_v6` |
| `Standard_E8s_v3` | `Standard_E8as_v4`, `Standard_E8ds_v4`, `Standard_L8s`, `Standard_E8ads_v5`, `Standard_E8ds_v5` |
| `Standard_E8s_v4` | `Standard_E8as_v4`, `Standard_E8ds_v4`, `Standard_E8s_v3`, `Standard_L8s`, `Standard_L8s_v2`, `Standard_E8ads_v5`, `Standard_E8as_v5`, `Standard_E8ds_v5`, `Standard_E8s_v5`, `Standard_L8as_v3`, `Standard_L8s_v3`, `Standard_E8ds_v6`, `Standard_L8aos_v4`, `Standard_E8ads_v6` |
| `Standard_E8s_v5` | `Standard_E8ads_v5`, `Standard_E8as_v5`, `Standard_E8ds_v5`, `Standard_L8as_v3`, `Standard_L8s_v3`, `Standard_E8ds_v6`, `Standard_L8aos_v4`, `Standard_E8as_v4`, `Standard_E8ds_v4`, `Standard_E8s_v3`, `Standard_E8s_v4`, `Standard_L8s`, `Standard_L8s_v2`, `Standard_E8ads_v6` |
| `Standard_E16_v3` | `Standard_E16a_v4`, `Standard_E16d_v4` |
| `Standard_E16a_v4` | `Standard_E16_v3`, `Standard_E16d_v4` |
| `Standard_E16ads_v5` | `Standard_E16ds_v5`, `Standard_E16ds_v4`, `Standard_L16s` |
| `Standard_E16ads_v6` | `Standard_L16aos_v4`, `Standard_E16ds_v6`, `Standard_L16as_v3`, `Standard_L16s_v3`, `Standard_L16s_v2` |
| `Standard_E16ads_v7` | `Standard_L16as_v4`, `Standard_L16s_v4`, `Standard_E16ds_v7`, `Standard_F16amds_v7` |
| `Standard_E16as_v4` | `Standard_E16ds_v4`, `Standard_E16s_v3`, `Standard_L16s`, `Standard_E16ads_v5`, `Standard_E16ds_v5` |
| `Standard_E16as_v5` | `Standard_E16ads_v5`, `Standard_E16ds_v5`, `Standard_E16s_v5`, `Standard_L16as_v3`, `Standard_L16s_v3`, `Standard_E16ds_v6`, `Standard_L16aos_v4`, `Standard_E16as_v4`, `Standard_E16ds_v4`, `Standard_E16s_v3`, `Standard_E16s_v4`, `Standard_L16s`, `Standard_L16s_v2`, `Standard_E16ads_v6` |
| `Standard_E16as_v7` | `Standard_E16ads_v7`, `Standard_L16as_v4`, `Standard_L16s_v4`, `Standard_E16ds_v7`, `Standard_F16amds_v7` |
| `Standard_E16d_v4` | None |
| `Standard_E16ds_v4` | `Standard_L16s`, `Standard_E16ads_v5`, `Standard_E16ds_v5` |
| `Standard_E16ds_v5` | `Standard_E16ads_v5`, `Standard_E16ds_v4`, `Standard_L16s` |
| `Standard_E16ds_v6` | `Standard_L16aos_v4`, `Standard_L16as_v3`, `Standard_L16s_v3`, `Standard_E16ads_v6`, `Standard_L16s_v2` |
| `Standard_E16ds_v7` | `Standard_F16amds_v7`, `Standard_L16s_v4`, `Standard_L16as_v4`, `Standard_E16ads_v7` |
| `Standard_E16pds_v6` | None |
| `Standard_E16ps_v6` | `Standard_E16pds_v6` |
| `Standard_E16s_v3` | `Standard_E16as_v4`, `Standard_E16ds_v4`, `Standard_L16s`, `Standard_E16ads_v5`, `Standard_E16ds_v5` |
| `Standard_E16s_v4` | `Standard_E16as_v4`, `Standard_E16ds_v4`, `Standard_E16s_v3`, `Standard_L16s`, `Standard_L16s_v2`, `Standard_E16ads_v5`, `Standard_E16as_v5`, `Standard_E16ds_v5`, `Standard_E16s_v5`, `Standard_L16as_v3`, `Standard_L16s_v3`, `Standard_E16ds_v6`, `Standard_L16aos_v4`, `Standard_E16ads_v6` |
| `Standard_E16s_v5` | `Standard_E16ads_v5`, `Standard_E16as_v5`, `Standard_E16ds_v5`, `Standard_L16as_v3`, `Standard_L16s_v3`, `Standard_E16ds_v6`, `Standard_L16aos_v4`, `Standard_E16as_v4`, `Standard_E16ds_v4`, `Standard_E16s_v3`, `Standard_E16s_v4`, `Standard_L16s`, `Standard_L16s_v2`, `Standard_E16ads_v6` |
| `Standard_E20a_v4` | `Standard_E20d_v4` |
| `Standard_E20ads_v5` | `Standard_E20ds_v5`, `Standard_E20ds_v4` |
| `Standard_E20ads_v6` | `Standard_E20ds_v6` |
| `Standard_E20as_v4` | `Standard_E20ds_v4`, `Standard_E20ads_v5`, `Standard_E20ds_v5` |
| `Standard_E20as_v5` | `Standard_E20ads_v5`, `Standard_E20ds_v5`, `Standard_E20s_v5`, `Standard_E20ds_v6`, `Standard_E20ads_v6`, `Standard_E20as_v4`, `Standard_E20ds_v4`, `Standard_E20s_v4` |
| `Standard_E20d_v4` | None |
| `Standard_E20ds_v4` | `Standard_E20ads_v5`, `Standard_E20ds_v5` |
| `Standard_E20ds_v5` | `Standard_E20ads_v5`, `Standard_E20ds_v4` |
| `Standard_E20ds_v6` | `Standard_E20ads_v6` |
| `Standard_E20ds_v7` | None |
| `Standard_E20s_v4` | `Standard_E20as_v4`, `Standard_E20ds_v4`, `Standard_E20ads_v5`, `Standard_E20as_v5`, `Standard_E20ds_v5`, `Standard_E20s_v5`, `Standard_E20ds_v6`, `Standard_E20ads_v6` |
| `Standard_E20s_v5` | `Standard_E20ads_v5`, `Standard_E20as_v5`, `Standard_E20ds_v5`, `Standard_E20ds_v6`, `Standard_E20ads_v6`, `Standard_E20as_v4`, `Standard_E20ds_v4`, `Standard_E20s_v4` |
| `Standard_E32_v3` | `Standard_E32a_v4`, `Standard_E32d_v4` |
| `Standard_E32a_v4` | `Standard_E32_v3`, `Standard_E32d_v4` |
| `Standard_E32ads_v5` | `Standard_E32ds_v5`, `Standard_E32ds_v4`, `Standard_L32s` |
| `Standard_E32ads_v6` | `Standard_L32aos_v4`, `Standard_E32ds_v6`, `Standard_L32as_v3`, `Standard_L32s_v3`, `Standard_L32s_v2` |
| `Standard_E32ads_v7` | `Standard_L32as_v4`, `Standard_L32s_v4`, `Standard_E32ds_v7`, `Standard_F32amds_v7` |
| `Standard_E32as_v4` | `Standard_E32ds_v4`, `Standard_E32s_v3`, `Standard_L32s`, `Standard_E32ads_v5`, `Standard_E32ds_v5` |
| `Standard_E32as_v5` | `Standard_E32ads_v5`, `Standard_E32ds_v5`, `Standard_E32s_v5`, `Standard_L32as_v3`, `Standard_L32s_v3`, `Standard_E32ds_v6`, `Standard_L32aos_v4`, `Standard_E32as_v4`, `Standard_E32ds_v4`, `Standard_E32s_v3`, `Standard_E32s_v4`, `Standard_L32s`, `Standard_L32s_v2`, `Standard_E32ads_v6` |
| `Standard_E32as_v7` | `Standard_E32ads_v7`, `Standard_L32as_v4`, `Standard_L32s_v4`, `Standard_E32ds_v7`, `Standard_F32amds_v7` |
| `Standard_E32d_v4` | None |
| `Standard_E32ds_v4` | `Standard_L32s`, `Standard_E32ads_v5`, `Standard_E32ds_v5` |
| `Standard_E32ds_v5` | `Standard_E32ads_v5`, `Standard_E32ds_v4`, `Standard_L32s` |
| `Standard_E32ds_v6` | `Standard_L32aos_v4`, `Standard_L32as_v3`, `Standard_L32s_v3`, `Standard_E32ads_v6`, `Standard_L32s_v2` |
| `Standard_E32ds_v7` | `Standard_F32amds_v7`, `Standard_L32s_v4`, `Standard_L32as_v4`, `Standard_E32ads_v7` |
| `Standard_E32pds_v6` | None |
| `Standard_E32ps_v6` | `Standard_E32pds_v6` |
| `Standard_E32s_v3` | `Standard_E32as_v4`, `Standard_E32ds_v4`, `Standard_L32s`, `Standard_E32ads_v5`, `Standard_E32ds_v5` |
| `Standard_E32s_v4` | `Standard_E32as_v4`, `Standard_E32ds_v4`, `Standard_E32s_v3`, `Standard_L32s`, `Standard_L32s_v2`, `Standard_E32ads_v5`, `Standard_E32as_v5`, `Standard_E32ds_v5`, `Standard_E32s_v5`, `Standard_L32as_v3`, `Standard_L32s_v3`, `Standard_E32ds_v6`, `Standard_L32aos_v4`, `Standard_E32ads_v6` |
| `Standard_E32s_v5` | `Standard_E32ads_v5`, `Standard_E32as_v5`, `Standard_E32ds_v5`, `Standard_L32as_v3`, `Standard_L32s_v3`, `Standard_E32ds_v6`, `Standard_L32aos_v4`, `Standard_E32as_v4`, `Standard_E32ds_v4`, `Standard_E32s_v3`, `Standard_E32s_v4`, `Standard_L32s`, `Standard_L32s_v2`, `Standard_E32ads_v6` |
| `Standard_E48a_v4` | `Standard_E48d_v4` |
| `Standard_E48ads_v5` | `Standard_E48ds_v5`, `Standard_E48ds_v4` |
| `Standard_E48ads_v6` | `Standard_E48ds_v6`, `Standard_L48as_v3`, `Standard_L48s_v3` |
| `Standard_E48as_v4` | `Standard_E48ds_v4`, `Standard_E48ads_v5`, `Standard_E48ds_v5` |
| `Standard_E48as_v5` | `Standard_E48ads_v5`, `Standard_E48ds_v5`, `Standard_E48s_v5`, `Standard_L48as_v3`, `Standard_L48s_v3`, `Standard_E48ds_v6`, `Standard_E48as_v4`, `Standard_E48ds_v4`, `Standard_E48s_v4`, `Standard_E48ads_v6` |
| `Standard_E48d_v4` | None |
| `Standard_E48ds_v4` | `Standard_E48ads_v5`, `Standard_E48ds_v5` |
| `Standard_E48ds_v5` | `Standard_E48ads_v5`, `Standard_E48ds_v4` |
| `Standard_E48ds_v6` | `Standard_L48as_v3`, `Standard_L48s_v3`, `Standard_E48ads_v6` |
| `Standard_E48pds_v6` | None |
| `Standard_E48ps_v6` | `Standard_E48pds_v6` |
| `Standard_E48s_v4` | `Standard_E48as_v4`, `Standard_E48ds_v4`, `Standard_E48ads_v5`, `Standard_E48as_v5`, `Standard_E48ds_v5`, `Standard_E48s_v5`, `Standard_L48as_v3`, `Standard_L48s_v3`, `Standard_E48ds_v6`, `Standard_E48ads_v6` |
| `Standard_E48s_v5` | `Standard_E48ads_v5`, `Standard_E48as_v5`, `Standard_E48ds_v5`, `Standard_L48as_v3`, `Standard_L48s_v3`, `Standard_E48ds_v6`, `Standard_E48as_v4`, `Standard_E48ds_v4`, `Standard_E48s_v4`, `Standard_E48ads_v6` |
| `Standard_E64_v3` | None |
| `Standard_E64a_v4` | None |
| `Standard_E64ads_v5` | `Standard_E64ds_v5` |
| `Standard_E64ads_v6` | `Standard_E64ds_v6`, `Standard_L64as_v3`, `Standard_L64s_v3`, `Standard_L64s_v2` |
| `Standard_E64as_v4` | `Standard_E64ads_v5`, `Standard_E64ds_v5` |
| `Standard_E64as_v5` | `Standard_E64ads_v5`, `Standard_E64ds_v5`, `Standard_E64s_v5`, `Standard_L64as_v3`, `Standard_L64s_v3`, `Standard_E64ds_v6`, `Standard_E64as_v4`, `Standard_L64s_v2`, `Standard_E64ads_v6` |
| `Standard_E64d_v4` | None |
| `Standard_E64ds_v4` | `Standard_E64ads_v5`, `Standard_E64ds_v5` |
| `Standard_E64ds_v5` | `Standard_E64ads_v5` |
| `Standard_E64ds_v6` | `Standard_L64as_v3`, `Standard_L64s_v3`, `Standard_E64ads_v6`, `Standard_L64s_v2` |
| `Standard_E64pds_v6` | None |
| `Standard_E64ps_v6` | `Standard_E64pds_v6` |
| `Standard_E64s_v3` | None |
| `Standard_E64s_v4` | `Standard_E64as_v4`, `Standard_E64ds_v4`, `Standard_L64s_v2`, `Standard_E64ads_v5`, `Standard_E64as_v5`, `Standard_E64ds_v5`, `Standard_E64s_v5`, `Standard_L64as_v3`, `Standard_L64s_v3`, `Standard_E64ds_v6`, `Standard_E64ads_v6` |
| `Standard_E64s_v5` | `Standard_E64ads_v5`, `Standard_E64as_v5`, `Standard_E64ds_v5`, `Standard_L64as_v3`, `Standard_L64s_v3`, `Standard_E64ds_v6`, `Standard_E64as_v4`, `Standard_L64s_v2`, `Standard_E64ads_v6` |
| `Standard_E80ids_v4` | None |
| `Standard_E80is_v4` | `Standard_E80ids_v4` |
| `Standard_E96a_v4` | None |
| `Standard_E96ads_v5` | `Standard_E96ds_v5` |
| `Standard_E96ads_v6` | None |
| `Standard_E96as_v4` | `Standard_E96ads_v5`, `Standard_E96ds_v5` |
| `Standard_E96as_v5` | `Standard_E96ads_v5`, `Standard_E96ds_v5`, `Standard_E96s_v5`, `Standard_E96as_v4`, `Standard_E96ads_v6` |
| `Standard_E96ds_v5` | `Standard_E96ads_v5` |
| `Standard_E96ds_v6` | None |
| `Standard_E96pds_v6` | None |
| `Standard_E96ps_v6` | `Standard_E96pds_v6` |
| `Standard_E96s_v5` | `Standard_E96ads_v5`, `Standard_E96as_v5`, `Standard_E96ds_v5`, `Standard_E96as_v4`, `Standard_E96ads_v6` |
| `Standard_E128ds_v6` | None |

### EC family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_EC4ads_v6` | None |
| `Standard_EC4as_v6` | None |
| `Standard_EC8ads_v5` | None |
| `Standard_EC8ads_v6` | None |
| `Standard_EC8as_v5` | None |
| `Standard_EC8as_v6` | None |
| `Standard_EC16ads_v5` | None |
| `Standard_EC16ads_v6` | None |
| `Standard_EC16as_v5` | None |
| `Standard_EC16as_v6` | None |
| `Standard_EC32ads_v5` | None |
| `Standard_EC32ads_v6` | None |
| `Standard_EC32as_v5` | None |
| `Standard_EC32as_v6` | None |
| `Standard_EC48ads_v6` | None |
| `Standard_EC48as_v6` | None |
| `Standard_EC64ads_v6` | None |
| `Standard_EC64as_v6` | None |
| `Standard_EC96ads_v6` | None |
| `Standard_EC96as_v6` | None |

### F family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_F4` | None |
| `Standard_F4ads_v7` | None |
| `Standard_F4amds_v7` | `Standard_L4s_v4`, `Standard_L4as_v4` |
| `Standard_F4as_v7` | `Standard_F4ads_v7`, `Standard_D4ads_v7`, `Standard_D4as_v7`, `Standard_D4ds_v7` |
| `Standard_F4s` | `Standard_F4s_v2` |
| `Standard_F4s_v2` | None |
| `Standard_F8` | None |
| `Standard_F8ads_v7` | None |
| `Standard_F8amds_v7` | `Standard_L8s_v4`, `Standard_L8as_v4` |
| `Standard_F8as_v7` | `Standard_F8ads_v7`, `Standard_D8ads_v7`, `Standard_D8as_v7`, `Standard_D8ds_v7` |
| `Standard_F8s` | `Standard_F8s_v2` |
| `Standard_F8s_v2` | None |
| `Standard_F16` | None |
| `Standard_F16ads_v7` | None |
| `Standard_F16amds_v7` | `Standard_L16s_v4`, `Standard_L16as_v4` |
| `Standard_F16as_v7` | `Standard_F16ads_v7`, `Standard_D16ads_v7`, `Standard_D16as_v7`, `Standard_D16ds_v7` |
| `Standard_F16s` | `Standard_F16s_v2` |
| `Standard_F16s_v2` | None |
| `Standard_F32ads_v7` | None |
| `Standard_F32amds_v7` | `Standard_L32s_v4`, `Standard_L32as_v4` |
| `Standard_F32as_v7` | `Standard_F32ads_v7`, `Standard_D32ads_v7`, `Standard_D32as_v7`, `Standard_D32ds_v7` |
| `Standard_F32s_v2` | None |
| `Standard_F64s_v2` | None |
| `Standard_F72s_v2` | None |

### H family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_H8` | None |
| `Standard_H16` | None |

### HX family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_HX176rs` | `Standard_HX176s` |
| `Standard_HX176s` | `Standard_HX176rs` |

### L family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_L4aos_v4` | None |
| `Standard_L4as_v4` | `Standard_L4s_v4` |
| `Standard_L4s` | None |
| `Standard_L4s_v4` | `Standard_L4as_v4` |
| `Standard_L8aos_v4` | None |
| `Standard_L8as_v3` | `Standard_L8s_v3`, `Standard_L8s_v2` |
| `Standard_L8as_v4` | `Standard_L8s_v4` |
| `Standard_L8s` | None |
| `Standard_L8s_v2` | `Standard_L8as_v3`, `Standard_L8s_v3` |
| `Standard_L8s_v3` | `Standard_L8as_v3`, `Standard_L8s_v2` |
| `Standard_L8s_v4` | `Standard_L8as_v4` |
| `Standard_L12aos_v4` | None |
| `Standard_L16aos_v4` | None |
| `Standard_L16as_v3` | `Standard_L16s_v3`, `Standard_L16s_v2` |
| `Standard_L16as_v4` | `Standard_L16s_v4` |
| `Standard_L16s` | None |
| `Standard_L16s_v2` | `Standard_L16as_v3`, `Standard_L16s_v3` |
| `Standard_L16s_v3` | `Standard_L16as_v3`, `Standard_L16s_v2` |
| `Standard_L16s_v4` | `Standard_L16as_v4` |
| `Standard_L24aos_v4` | None |
| `Standard_L32aos_v4` | None |
| `Standard_L32as_v3` | `Standard_L32s_v3`, `Standard_L32s_v2` |
| `Standard_L32as_v4` | `Standard_L32s_v4` |
| `Standard_L32s` | None |
| `Standard_L32s_v2` | `Standard_L32as_v3`, `Standard_L32s_v3` |
| `Standard_L32s_v3` | `Standard_L32as_v3`, `Standard_L32s_v2` |
| `Standard_L32s_v4` | `Standard_L32as_v4` |
| `Standard_L48as_v3` | `Standard_L48s_v3` |
| `Standard_L48s_v3` | `Standard_L48as_v3` |
| `Standard_L64as_v3` | `Standard_L64s_v3`, `Standard_L64s_v2` |
| `Standard_L64s_v2` | `Standard_L64as_v3`, `Standard_L64s_v3` |
| `Standard_L64s_v3` | `Standard_L64as_v3`, `Standard_L64s_v2` |
| `Standard_L80as_v3` | `Standard_L80s_v3`, `Standard_L80s_v2` |
| `Standard_L80s_v2` | `Standard_L80as_v3`, `Standard_L80s_v3` |
| `Standard_L80s_v3` | `Standard_L80as_v3`, `Standard_L80s_v2` |

### NC family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_NC4as_T4_v3` | None |
| `Standard_NC6s_v3` | None |
| `Standard_NC8as_T4_v3` | None |
| `Standard_NC12` | None |
| `Standard_NC12s_v3` | None |
| `Standard_NC16as_T4_v3` | None |
| `Standard_NC24` | None |
| `Standard_NC24ads_A100_v4` | None |
| `Standard_NC24s_v3` | None |
| `Standard_NC40ads_H100_v5` | None |
| `Standard_NC48ads_A100_v4` | None |
| `Standard_NC64as_T4_v3` | None |
| `Standard_NC80adis_H100_v5` | None |
| `Standard_NC96ads_A100_v4` | None |

### ND family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_ND96asr_v4` | None |
| `Standard_ND96isr_H100_v5` | None |

### NV family

| Primary instance type | Compatible instance types |
| --- | --- |
| `Standard_NV36adms_A10_v5` | None |
| `Standard_NV36ads_A10_v5` | None |
| `Standard_NV72ads_A10_v5` | None |
