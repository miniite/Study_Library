---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/07_Secrets_utility_dbutils_secrets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - Secrets utility (dbutils.secrets)

[← Notebook utility (dbutils.notebook)](<06_Notebook_utility_dbutils_notebook.md>) · [Widgets utility (dbutils.widgets) →](<08_Widgets_utility_dbutils_widgets.md>) · section 7/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The secrets utility module contains commands to store and access sensitive credential information without making them visible in notebooks. See [Secret management](<../../26_Security_compliance/secrets/_index.md>) and [Step 3: Use the secrets in a notebook](<../../26_Security_compliance/example_secret_workflow.md#secret-example-notebook>).

The following table lists the available commands for this utility, which you can retrieve using `dbutils.secrets.help()`.

| Command | Description |
| --- | --- |
| [get](#dbutils-secrets-get) | Gets the string representation of a secret value with scope and key |
| [getBytes](#dbutils-secrets-getbytes) | Gets the bytes representation of a secret value with scope and key |
| [list](#dbutils-secrets-list) | Lists secret metadata for secrets within a scope |
| [listScopes](#dbutils-secrets-listscopes) | Lists secret scopes |

### get command (dbutils.secrets.get)

`get(scope: String, key: String): String`

Gets the string representation of a secret value for the specified secrets scope and key.

Warning

Administrators, secret creators, and users granted [permission](<../../26_Security_compliance/secrets/_index.md>) can read Azure Databricks secrets. While
Azure Databricks makes an effort to redact secret values that might be displayed in notebooks, it is not possible to prevent such users from reading secrets. For more information, see [Secret redaction](<../../26_Security_compliance/secrets/_index.md>).

To display complete help for this command, run:

```
dbutils.secrets.help("get")
```

#### Example

This example gets the string representation of the secret value for the scope named `my-scope` and the key named `my-key`.

##### Python

```python
dbutils.secrets.get(scope="my-scope", key="my-key")

# Out[14]: '[REDACTED]'
```

##### R

```r
dbutils.secrets.get(scope="my-scope", key="my-key")

# [1] "[REDACTED]"
```

##### Scala

```scala
dbutils.secrets.get(scope="my-scope", key="my-key")

// res0: String = [REDACTED]
```

### getBytes command (dbutils.secrets.getBytes)

`getBytes(scope: String, key: String): byte[]`

Gets the bytes representation of a secret value for the specified scope and key.

To display complete help for this command, run:

```
dbutils.secrets.help("getBytes")
```

#### Example

This example gets the byte representation of the secret value (in this example, `a1!b2@c3#`) for the scope named `my-scope` and the key named `my-key`.

##### Python

```python
dbutils.secrets.getBytes(scope="my-scope", key="my-key")

# Out[1]: b'a1!b2@c3#'
```

##### R

```r
dbutils.secrets.getBytes(scope="my-scope", key="my-key")

# [1] 61 31 21 62 32 40 63 33 23
```

##### Scala

```scala
dbutils.secrets.getBytes(scope="my-scope", key="my-key")

// res1: Array[Byte] = Array(97, 49, 33, 98, 50, 64, 99, 51, 35)
```

### list command (dbutils.secrets.list)

`list(scope: String): Seq`

Lists the metadata for secrets within the specified scope.

To display complete help for this command, run:

```
dbutils.secrets.help("list")
```

#### Example

This example lists the metadata for secrets within the scope named `my-scope`.

##### Python

```python
dbutils.secrets.list("my-scope")

# Out[10]: [SecretMetadata(key='my-key')]
```

##### R

```r
dbutils.secrets.list("my-scope")

# [[1]]
# [[1]]$key
# [1] "my-key"
```

##### Scala

```scala
dbutils.secrets.list("my-scope")

// res2: Seq[com.databricks.dbutils_v1.SecretMetadata] = ArrayBuffer(SecretMetadata(my-key))
```

### listScopes command (dbutils.secrets.listScopes)

`listScopes: Seq`

Lists the available scopes.

To display complete help for this command, run:

```
dbutils.secrets.help("listScopes")
```

#### Example

This example lists the available scopes.

##### Python

```python
dbutils.secrets.listScopes()

# Out[14]: [SecretScope(name='my-scope')]
```

##### R

```r
dbutils.secrets.listScopes()

# [[1]]
# [[1]]$name
# [1] "my-scope"
```

##### Scala

```scala
dbutils.secrets.listScopes()

// res3: Seq[com.databricks.dbutils_v1.SecretScope] = ArrayBuffer(SecretScope(my-scope))
```
