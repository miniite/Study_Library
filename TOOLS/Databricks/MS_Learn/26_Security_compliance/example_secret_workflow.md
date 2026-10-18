---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/example_secret_workflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/example-secret-workflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and use a Databricks secret

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/example-secret-workflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use secrets to set up JDBC credentials by creating a secret scope, creating secrets, and using them in a notebook.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/example-secret-workflow](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/example-secret-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you use Databricks secrets to set up JDBC credentials for connecting to an external database.

## Prerequisites

Before you begin, you must install and configure the Databricks CLI with authentication to your workspace. You can authenticate using a configuration profile or environment variables. See [Authentication for the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication) for setup instructions.

## Step 1: Create a secret scope

Create a secret scope called `jdbc`.

```bash
databricks secrets create-scope jdbc
```

To create an Azure Key Vault-backed secret scope, follow the instructions in [Manage secret scopes](<secrets/_index.md>).

## Step 2: Add secrets to the secret scope

Add the secrets `username` and `password`. Run the following commands and enter the secret values in the opened editor.

```bash
databricks secrets put-secret jdbc username
databricks secrets put-secret jdbc password
```

## Step 3: Use the secrets in a notebook

Use the `dbutils.secrets` utility to access secrets in notebooks.

The following example reads the secrets that are stored in the secret scope `jdbc` to configure a JDBC read operation:

### Python

```python
username = dbutils.secrets.get(scope = "jdbc", key = "username")
password = dbutils.secrets.get(scope = "jdbc", key = "password")

df = (spark.read
  .format("jdbc")
  .option("url", "<jdbc-url>")
  .option("dbtable", "<table-name>")
  .option("user", username)
  .option("password", password)
  .load()
)
```

### Scala

```scala
val username = dbutils.secrets.get(scope = "jdbc", key = "username")
val password = dbutils.secrets.get(scope = "jdbc", key = "password")

val df = spark.read
  .format("jdbc")
  .option("url", "<jdbc-url>")
  .option("dbtable", "<table-name>")
  .option("user", username)
  .option("password", password)
  .load()
```

The values fetched from the scope are redacted from the notebook output. See [Secret redaction](<secrets/_index.md>).

## Step 4: Grant a group permissions on the secret scope

Note

This step requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

After verifying that the credentials were configured correctly, you can grant permissions on the secret scope to other users and groups in your workspace.

Grant the `datascience` group the READ permission to the secret scope:

```bash
databricks secrets put-acl jdbc datascience READ
```

For more information about secret access control, see [Secret ACLs](<access_control/_index.md>).
