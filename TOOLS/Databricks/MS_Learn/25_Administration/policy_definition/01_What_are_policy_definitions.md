---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policy_definition/01_What_are_policy_definitions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute policy reference - What are policy definitions?

[← overview](<_index.md>) · [Configure policy definitions using UI elements →](<02_Configure_policy_definitions_using.md>) · section 1/6 of [Compute policy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about the available attributes you can use when defining a compute policy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Policy definitions are individual policy rules expressed in JSON.

A definition can add a rule to any of the attributes controlled with the [Clusters API](https://docs.databricks.com/api/workspace/clusters). For example, these definitions set a default autotermination time, forbid users from using pools, and enforce the use of Photon:

```json
{
  "autotermination_minutes": {
    "type": "unlimited",
    "defaultValue": 4320,
    "isOptional": true
  },
  "instance_pool_id": {
    "type": "forbidden",
    "hidden": true
  },
  "runtime_engine": {
    "type": "fixed",
    "value": "PHOTON",
    "hidden": true
  }
}
```

There can only be one limitation per attribute. An attribute's path reflects the API attribute name. For nested attributes, the path concatenates the nested attribute names using dots. Attributes that aren't defined in a policy definition won't be limited.
