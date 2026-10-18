---
id: "TOOLS/Databricks/MS_Learn/18_Compute/flexible_node_types/04_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve compute launch reliability using flexible node types - Frequently asked questions

[← View the acquired instance types](<03_View_the_acquired_instance_types.md>) · [overview ↑](<_index.md>) · section 4/4 of [Improve compute launch reliability using flexible node types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use flexible node types to improve classic compute launch reliability and reduce compute costs through intelligent instance type fallback.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types](https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### How are existing workloads affected?

Existing all-purpose compute resources are unchanged. To use automatic fallback, create a new all-purpose compute resource after enabling the setting, or update the compute resource API spec with a custom fallback list.

For jobs using job compute, each run creates a new compute resource, so subsequent runs of existing jobs automatically use flexible fallback.

### Does this work with instance pools?

Yes. Flexible node types apply to your instance pool configurations. Some points to note:

- **Min idle stays consistent**: The pool's minimum idle instances (`minIdle`) are maintained using your primary node type. Any new VMs launched through a cluster launch request can be fulfilled using compatible fallback node types when the primary type is constrained.
- **Pool edits**: You cannot edit an instance pool after it's created. If you want to change any custom fallback settings, you must create a new instance pool.
- **API visibility**: The `/api/2.0/instance-pools/get` response does not show node type flexibility unless you have explicitly configured a custom fallback list on the pool. To see the fallback configuration of your instance pool, you can create a sample cluster and view the `/api/2.1/clusters/get` response.

### How does billing work?

You are billed based on the standard DBU rates for the instance types actually acquired. Any instance-level discounts you have with your cloud provider automatically apply to the matching instance types used by the compute resource.

### How does this interact with node type quotas in my workspace?

If a compute launch fails because your primary node type hits a "quota exceeded" limit, flexible node types can still improve launch reliability by automatically falling back to a compatible alternative. That said, for quota-driven failures, Databricks recommends treating fallback as a safety net rather than the primary fix. You can request a quota increase from your cloud provider so Azure Databricks can consistently acquire your preferred instance types before resorting to alternatives, or use serverless compute.

### Can I enable flexible node types for only a subset of my workloads?

Auto-generated node type fallback is only configurable at the workspace level. However, you have two options to control the fallback behavior of a specific workload:

- **(Recommended)** Enable flexible node types for the workspace, then opt out a specific cluster by setting `alternate_node_type_ids` to an empty list `[]` in that cluster's spec.
- Disable flexible node types for the whole workspace, then opt in a specific cluster spec by providing a custom fallback list in `alternate_node_type_ids` that satisfies the [compatibility requirements](#requirements).
