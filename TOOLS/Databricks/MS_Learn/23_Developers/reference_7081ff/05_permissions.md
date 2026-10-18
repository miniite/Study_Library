---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/05_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - permissions

[← include](<04_include.md>) · [presets →](<06_presets.md>) · section 5/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

Defines the permissions to apply to resources defined in the bundle, where each item in the sequence is a permission for a specific entity. See [Set permissions for resources in Declarative Automation Bundles](<../permissions.md>).

Allowed top-level permission levels are `CAN_VIEW`, `CAN_MANAGE`, and `CAN_RUN`.

If you want to apply permissions to a specific resource, see [Define permissions for a specific resource](<../permissions.md#define-specific-resource-permissions>).

| Key | Type | Description |
| --- | --- | --- |
| `group_name` | String | The name of the group granted the permission level. |
| `level` | String | Required. The permission level to apply. The allowed levels depend on whether the permissions are defined at the top level of the bundle or for a specific resource, and on the resource type. See [Set permissions for resources in Declarative Automation Bundles](<../permissions.md>). |
| `service_principal_name` | String | The name of the service principal granted the permission level. |
| `user_name` | String | The name of the user granted the permission level. |

#### Example

The following example configuration defines permission levels for a user, group, and service principal, which are applied to all resources defined in `resources` in the bundle:

```yaml
permissions:
  - level: CAN_VIEW
    group_name: test-group
  - level: CAN_MANAGE
    user_name: someone@example.com
  - level: CAN_RUN
    service_principal_name: 123456-abcdef
```
