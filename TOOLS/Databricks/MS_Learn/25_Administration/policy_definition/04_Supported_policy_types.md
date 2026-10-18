---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policy_definition/04_Supported_policy_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute policy reference - Supported policy types

[← Supported attributes](<03_Supported_attributes.md>) · [Writing policies for array attributes →](<05_Writing_policies_for_array_attribu.md>) · section 4/6 of [Compute policy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about the available attributes you can use when defining a compute policy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section includes a reference for each of the available policy types. There are two categories of policy types: fixed policies and limiting policies.

Fixed policies prevent user configuration on an attribute. The two types of fixed policies are:

- [Fixed policy](#fixed)
- [Forbidden policy](#forbidden)

Limiting policies limit a user's options for configuring an attribute. Limiting policies also allow you to set default values and make attributes optional. See [Additional limiting policy fields](#fields).

Your options for limiting policies are:

- [Allowlist policy](#allow)
- [Blocklist policy](#block)
- [Regex policy](#regex)
- [Range policy](#range)
- [Unlimited policy](#unlimited)

### Fixed policy

Fixed policies limit the attribute to the specified value. For attribute values other than numeric and boolean, the value must be represented by or convertible to a string.

With fixed policies, you can also hide the attribute from the UI by setting the `hidden` field to `true`.

```
interface FixedPolicy {
    type: "fixed";
    value: string | number | boolean;
    hidden?: boolean;
}
```

This example policy fixes the Databricks Runtime version and hides the field from the user's UI:

```json
{
  "spark_version": { "type": "fixed", "value": "auto:latest-lts", "hidden": true }
}
```

### Forbidden policy

A forbidden policy prevents users from configuring an attribute. Forbidden policies are only compatible with optional attributes.

```
interface ForbiddenPolicy {
    type: "forbidden";
}
```

This policy forbids attaching pools to the compute for worker nodes. Pools are also forbidden for the driver node, because `driver_instance_pool_id` inherits the policy.

```json
{
  "instance_pool_id": { "type": "forbidden" }
}
```

### Allowlist policy

An allowlist policy specifies a list of values the user can choose between when configuring an attribute.

```
interface AllowlistPolicy {
  type: "allowlist";
  values: (string | number | boolean)[];
  defaultValue?: string | number | boolean;
  isOptional?: boolean;
}
```

This allowlist example allows the user to select between two Databricks Runtime versions:

```json
{
  "spark_version": { "type": "allowlist", "values": ["13.3.x-scala2.12", "12.2.x-scala2.12"] }
}
```

#### Force users to select a value from the allowlist

If you don't set a default value for the allowlist policy, the UI defaults to the first value in the allowlist. To force the user to manually select a value, set the default value to something not valid. For example: `defaultValue?: "SELECT A VALUE";`.

### Blocklist policy

The blocklist policy lists disallowed values. Since the values must be exact matches, this policy might not work as expected
when the attribute is lenient in how the value is represented (for example, allowing leading and trailing spaces).

```
interface BlocklistPolicy {
  type: "blocklist";
  values: (string | number | boolean)[];
  defaultValue?: string | number | boolean;
  isOptional?: boolean;
}
```

This example blocks the user from selecting `7.3.x-scala2.12` as the Databricks Runtime.

```json
{
  "spark_version": { "type": "blocklist", "values": ["7.3.x-scala2.12"] }
}
```

### Regex policy

A regex policy limits the available values to ones that match the regex. For safety, make sure your regex is anchored to the beginning and end of the string value.

```
interface RegexPolicy {
  type: "regex";
  pattern: string;
  defaultValue?: string | number | boolean;
  isOptional?: boolean;
}
```

This example limits the Databricks Runtime versions a user can select from:

```json
{
  "spark_version": { "type": "regex", "pattern": "13\\.[3456].*" }
}
```

### Range policy

A range policy limits the value to a specified range using the `minValue` and `maxValue` fields. The value must be a decimal number.
The numeric limits must be representable as a double floating point value. To indicate lack of a specific limit, you can omit either `minValue` or `maxValue`.

```
interface RangePolicy {
  type: "range";
  minValue?: number;
  maxValue?: number;
  defaultValue?: string | number | boolean;
  isOptional?: boolean;
}
```

This example limits the maximum amount of workers to 10:

```json
{
  "num_workers": { "type": "range", "maxValue": 10 }
}
```

### Unlimited policy

The unlimited policy is used to make attributes required or to set the default value in the UI.

```
interface UnlimitedPolicy {
  type: "unlimited";
  defaultValue?: string | number | boolean;
  isOptional?: boolean;
}
```

This example adds the `COST_BUCKET` tag to the compute:

```json
{
  "custom_tags.COST_BUCKET": { "type": "unlimited" }
}
```

To set a default value for a Spark configuration variable, but also allow omitting (removing) it:

```json
{
  "spark_conf.spark.my.conf": { "type": "unlimited", "isOptional": true, "defaultValue": "my_value" }
}
```

### Additional limiting policy fields

For limiting policy types you can specify two additional fields:

- `defaultValue` - The value that automatically populates in the create compute UI.
- `isOptional` - A limiting policy on an attribute automatically makes it required. To make the attribute optional, set the `isOptional` field to `true`.

Note

Default values don't automatically get applied to compute created with the [Clusters API](https://docs.databricks.com/api/workspace/clusters). To apply default values using the API, add the parameter `apply_policy_default_values` to the compute definition and set it to `true`.

This example policy specifies the default value `id1` for the pool for worker nodes, but makes it optional. When creating the compute, you can select a different pool or choose not to use one. If `driver_instance_pool_id` isn't defined in the policy or when creating the compute, the same pool is used for worker nodes and the driver node.

```json
{
  "instance_pool_id": { "type": "unlimited", "isOptional": true, "defaultValue": "id1" }
}
```
