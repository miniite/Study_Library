---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/78_secret_scope"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - secret\_scope

[← secret (Unity Catalog)](<77_secret_Unity_Catalog.md>) · [sql\_warehouse →](<79_sql_warehouse.md>) · section 78/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 78/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The secret\_scope resource allows you to define [secret scopes](https://docs.databricks.com/api/workspace/secrets/createscope) in a bundle. For information about secret scopes, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).

Secret scopes are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.secret\_scopes](https://databricks.github.io/cli/python/databricks.bundles.secret_scopes.html).

*Added in Databricks CLI version 0.252.0*

```yaml
secret_scopes:
  <secret_scope-name>:
    <secret_scope-field-name>: <secret_scope-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `backend_type` | String | The backend type the scope will be created with. If not specified, this defaults to `DATABRICKS`. *Added in Databricks CLI version 0.252.0* |
| `keyvault_metadata` | Map | The metadata for the secret scope if the `backend_type` is `AZURE_KEYVAULT`. See [keyvault\_metadata](#secret_scope-keyvault_metadata). *Added in Databricks CLI version 0.252.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `name` | String | Scope name requested by the user. Scope names are unique. *Added in Databricks CLI version 0.252.0* |
| `permissions` | Sequence | The permissions to apply to the secret scope. Permissions are managed via secret scope ACLs, so each `group_name`, `user_name`, or `service_principal_name` translates to a `principal` field in the ACL. Allowed levels are `READ`, `WRITE`, and `MANAGE`. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 0.252.0* |

### secret\_scope.keyvault\_metadata

**`Type: Map`**

The metadata for Azure Key Vault-backed secret scopes.

| Key | Type | Description |
| --- | --- | --- |
| `resource_id` | String | The Azure resource ID of the Key Vault. |
| `dns_name` | String | The DNS name of the Azure Key Vault. |

#### Examples

The following example defines a secret scope that uses a key vault backend:

```yaml
resources:
  secret_scopes:
    secret_scope_azure:
      name: test-secrets-azure-backend
      backend_type: 'AZURE_KEYVAULT'
      keyvault_metadata:
        resource_id: my_azure_keyvault_id
        dns_name: my_azure_keyvault_dns_name
```

The following example sets a custom ACL using secret scopes and permissions:

```yaml
resources:
  secret_scopes:
    my_secret_scope:
      name: my_secret_scope
      permissions:
        - user_name: admins
          level: WRITE
        - user_name: users
          level: READ
```

For an example bundle that demonstrates how to define a secret scope and a job with a task that reads from it in a bundle, see the [bundle-examples GitHub repository](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_read_secret).
