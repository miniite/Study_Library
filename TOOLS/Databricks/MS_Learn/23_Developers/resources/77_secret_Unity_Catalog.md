---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/77_secret_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - secret (Unity Catalog)

[← schema (Unity Catalog)](<76_schema_Unity_Catalog.md>) · [secret\_scope →](<78_secret_scope.md>) · section 77/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 77/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The secret resource allows you to define a secret stored in Unity Catalog. Secrets are three-level namespace objects (`catalog.schema.secret`) that securely store sensitive credential data such as passwords, tokens, and keys.

Secrets are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.secrets](https://databricks.github.io/cli/python/databricks.bundles.secrets.html).

Note

Using Declarative Automation Bundles to define secrets is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.12.0*

```yaml
secrets:
  <secret-name>:
    <secret-field-name>: <secret-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `catalog_name` | String | Required. The name of the catalog where the schema and the secret reside. *Added in Databricks CLI version 1.12.0* |
| `comment` | String | User-provided free-form text description of the secret. Must be between 1 and 65536 characters. *Added in Databricks CLI version 1.12.0* |
| `expire_time` | String | User-provided expiration time of the secret. This field indicates when the secret should no longer be used and may be displayed as a warning in the UI. It is purely informational and does not trigger any automatic actions or affect the secret's lifecycle. *Added in Databricks CLI version 1.12.0* |
| `grants` | Sequence | The grants to apply on this secret. See [grant](#grants). *Added in Databricks CLI version 1.12.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.12.0* |
| `name` | String | Required. The name of the secret, relative to its parent schema. *Added in Databricks CLI version 1.12.0* |
| `owner` | String | The owner of the secret. Defaults to the creating principal on creation. Can be updated to transfer ownership of the secret to another principal. *Added in Databricks CLI version 1.12.0* |
| `schema_name` | String | Required. The name of the schema where the secret resides. *Added in Databricks CLI version 1.12.0* |
| `value` | String | Required. The secret value to store. This field is input-only and is not returned in responses—use the `effective_value` field (via `GetSecret` with `include_value` set to `true`) to read the secret value. The maximum size is 60 KiB (pre-encryption). Accepted content includes passwords, tokens, keys, and other sensitive credential data. Must be between 1 and 61440 characters. *Added in Databricks CLI version 1.12.0* |

#### Examples

The following example defines a Unity Catalog secret whose value is supplied by a bundle variable at deploy time:

```yaml
bundle:
  name: my-bundle

variables:
  my_secret_value:
    description: 'Secret value passed at deploy time'

resources:
  secrets:
    my_secret:
      catalog_name: main
      schema_name: default
      name: my_api_key
      value: ${var.my_secret_value}
      comment: 'API key for external service'
```
