---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policy_definition/05_Writing_policies_for_array_attribu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute policy reference - Writing policies for array attributes

[← Supported policy types](<04_Supported_policy_types.md>) · [Policy examples →](<06_Policy_examples.md>) · section 5/6 of [Compute policy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about the available attributes you can use when defining a compute policy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can specify policies for array attributes in two ways:

- Generic limitations for all array elements. These limitations use the `*` wildcard symbol in the policy path.
- Specific limitations for an array element at a specific index. These limitation use a number in the path.

Note

The flexible node types attributes (`worker_node_type_flexibility.alternate_node_type_ids` and `driver_node_type_flexibility.alternate_node_type_ids`) are array-type fields in the Clusters API, but they do not follow the wildcard/indexed path pattern documented here. These attributes require a single policy rule that specifies the full list as a comma-separated string. See [Flexible node types](#flexible-node-types) for details.

For example, for the array attribute `init_scripts`, the generic paths start with `init_scripts.*` and
the specific paths with `init_scripts.<n>`, where `<n>` is an integer index in the array (starting with 0).
You can combine generic and specific limitations, in which case the generic limitation applies to
each array element that does not have a specific limitation. In each case only one policy limitation will apply.

The following sections show examples of common examples that use array attributes.

### Require inclusion-specific entries

You cannot require specific values without specifying the order. For example:

```json
{
  "init_scripts.0.volumes.destination": {
    "type": "fixed",
    "value": "<required-script-1>"
  },
  "init_scripts.1.volumes.destination": {
    "type": "fixed",
    "value": "<required-script-2>"
  }
}
```

### Require a fixed value of the entire list

```json
{
  "init_scripts.0.volumes.destination": {
    "type": "fixed",
    "value": "<required-script-1>"
  },
  "init_scripts.*.volumes.destination": {
    "type": "forbidden"
  }
}
```

### Disallow the use altogether

```json
{
  "init_scripts.*.volumes.destination": {
    "type": "forbidden"
  }
}
```

### Allow entries that follow specific restriction

```json
{
  "init_scripts.*.volumes.destination": {
    "type": "regex",
    "pattern": ".*<required-content>.*"
  }
}
```

### Fix a specific set of init scripts

In case of `init_scripts` paths, the array can contain one of multiple structures for which all possible variants may need to be handled depending on the use case. For example, to require a specific set of init scripts, and disallow any variant of the other version, you can use the following pattern:

```json
{
  "init_scripts.0.volumes.destination": {
    "type": "fixed",
    "value": "<volume-paths>"
  },
  "init_scripts.1.volumes.destination": {
    "type": "fixed",
    "value": "<volume-paths>"
  },
  "init_scripts.*.workspace.destination": {
    "type": "forbidden"
  },
  "init_scripts.*.abfss.destination": {
    "type": "forbidden"
  },
  "init_scripts.*.file.destination": {
    "type": "forbidden"
  }
}
```
