---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secrets/03_Manage_secrets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secret management - Manage secrets

[← Manage secret scopes](<02_Manage_secret_scopes.md>) · [Manage secret scope permissions →](<04_Manage_secret_scope_permissions.md>) · section 3/5 of [Secret management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use Databricks secrets to securely store and manage sensitive information like credentials, API keys, and tokens.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A secret is a key-value pair that stores sensitive material using a key name that is unique within a secret scope.

This section describes how to create a secret scope using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) (version 0.205 and above). You can also use the [Secrets API](https://docs.databricks.com/api/workspace/secrets). Secret names are case insensitive.

### Create a secret

The method for creating a secret depends on whether you are using an Azure Key Vault-backed scope or a Databricks-backed scope.

#### Create a secret in an Azure Key Vault-backed scope

To create a secret in Azure Key Vault you use the Azure portal or Azure [Set Secret](https://learn.microsoft.com/en-us/rest/api/keyvault/secrets/set-secret/set-secret?tabs=HTTP) REST API.

### Create a secret in a Databricks-backed scope

This section describes how to create a secret using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) (version 0.205 and above) or in a notebook using the [Databricks SDK for Python](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/workspace/secrets.html). You can also use the [Secrets API](https://docs.databricks.com/api/workspace/secrets). Secret names are case insensitive.

#### Databricks CLI

When you create a secret in a Databricks-backed scope, you can specify the secret value in one of three ways:

- Specify the value as a string using the --string-value flag.
- Input the secret when prompted interactively (single-line secrets).
- Pass the secret using standard input (multi-line secrets).

For example:

```bash
databricks secrets put-secret --json '{
  "scope": "<scope-name>",
  "key": "<key-name>",
  "string_value": "<secret>"
}'
```

If you are creating a multi-line secret, you can pass the secret using standard input. For example:

```bash
(cat << EOF
this
is
a
multi
line
secret
EOF
) | databricks secrets put-secret <scope-name> <key-name>
```

#### Databricks SDK for Python

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

w.secrets.put_secret("<secret_scope>","<key-name>",string_value ="<secret>")
```

### Read a secret

This section describes how to read a secret using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) (version 0.205 and above) or in a notebook using [Secrets utility (dbutils.secrets)](<../../23_Developers/databricks_utils/_index.md>).

#### Databricks CLI

In order to read the value of a secret using the Databricks CLI, you must decode the base64 encoded value. You can use `jq` to extract the value and `base --decode` to decode it:

```bash
databricks secrets get-secret <scope-name> <key-name> | jq -r .value | base64 --decode
```

#### Secrets utility (dbutils.secrets)

```python
password = dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>")
```

### List secrets

To list secrets in a given scope:

```bash
databricks secrets list-secrets <scope-name>
```

The response displays metadata information about the secrets, such as the secrets' key names. You use the [Secrets utility (dbutils.secrets)](<../../23_Developers/databricks_utils/_index.md>) in a notebook or job to list this metadata. For example:

```
dbutils.secrets.list('my-scope')
```

### Delete a secret

To delete a secret from a scope with the Databricks CLI:

```bash
databricks secrets delete-secret <scope-name> <key-name>
```

You can also use the [Secrets API](https://docs.databricks.com/api/workspace/secrets).

To delete a secret from a scope backed by Azure Key Vault, use the Azure [SetSecret](https://learn.microsoft.com/en-us/rest/api/keyvault/secrets/set-secret/set-secret) REST API or Azure portal UI.
