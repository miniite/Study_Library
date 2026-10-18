---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/yaml_config/04_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workload YAML reference - permissions

[← code\_source](<03_code_source.md>) · [overview ↑](<_index.md>) · section 4/4 of [Workload YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Reference for AI Runtime workload YAML configurations used with the Databricks CLI, including compute, environment, code, and run fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Type:** List of maps

The `permissions` key contains grants applied after submission. If a grant fails, the run remains created and the CLI prints a warning.

Each grant supports the following keys:

| Key | Type | Description |
| --- | --- | --- |
| `level` | string | Required. A permission level, such as `CAN_VIEW` or `CAN_MANAGE`. The workspace validates the value. |
| `user_name` | string | The user email. Specify exactly one of `user_name`, `group_name`, or `service_principal_name` for each grant. |
| `group_name` | string | The group name. Specify exactly one of `user_name`, `group_name`, or `service_principal_name` for each grant. |
| `service_principal_name` | string | The service principal name. Specify exactly one of `user_name`, `group_name`, or `service_principal_name` for each grant. |

##### Example

```yaml
permissions:
  - user_name: trainer@example.com
    level: CAN_MANAGE
  - group_name: training-team
    level: CAN_VIEW
```

## secrets

**Type:** Map of strings

The `secrets` key contains environment variable names mapped to secret references in the exact `scope/key` format. The scope and key must be nonempty. A name cannot also appear in `env_variables`.

##### Example

```yaml
secrets:
  HF_TOKEN: my-scope/hf-token
```

For information about creating and managing secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).

## timeout\_minutes

**Type:** Integer

The `timeout_minutes` key sets the wall-clock limit for the complete run, including retries. The value must be positive. If omitted, the workload uses the AI Runtime default.

## usage\_policy\_id

**Type:** String

The `usage_policy_id` key contains the canonical UUID of an existing serverless usage policy. Mutually exclusive with `usage_policy_name`.

## usage\_policy\_name

**Type:** String

The `usage_policy_name` key contains the name of an existing serverless usage policy. Mutually exclusive with `usage_policy_id`.

For information about creating usage policies, see [Attribute usage with serverless usage policies](<../../25_Administration/budget_policies.md>).

## Additional resources

- [Databricks CLI quickstart for AI Runtime](<../quickstart.md>)
- [`air` command group](<../air_commands.md>)
- [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/)
