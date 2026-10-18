---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secrets_spark_conf_env_var"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/secrets-spark-conf-env-var"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a secret in a Spark configuration property or environment variable

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/secrets-spark-conf-env-var)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use a secret in a Spark configuration property or environment variable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/secrets-spark-conf-env-var](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/secrets-spark-conf-env-var); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This article provides details about how to reference a secret in a Spark configuration property or environment variable. Retrieved secrets are redacted from notebook output and Spark driver and executor logs.

## Security considerations

Databricks does not recommend storing secrets in cluster environment variables if they must not be available to all users on the cluster. Keep the following security implications in mind when referencing secrets in a Spark configuration property or environment variable:

- Any user with CAN ATTACH TO permissions on a cluster or Run permissions on a notebook can read cluster environment variables from within the notebook.
- If table access control is not enabled on a cluster, any user with CAN ATTACH TO permissions on a cluster or Run permissions on a notebook can read Spark configuration properties from within the notebook. This includes users who do not have direct permission to read a secret.
- Secrets are not redacted from the Spark driver log `stdout` and `stderr` streams. To protect sensitive data, by default, Spark driver logs are viewable only by users with CAN MANAGE permission on job, dedicated access mode, and standard access mode clusters.

  On No Isolation Shared access mode clusters, the Spark driver logs can be viewed by users with CAN ATTACH TO or CAN MANAGE permission. To limit who can read the logs to only users with the CAN MANAGE permission, set `spark.databricks.acl.needAdminPermissionToViewLogs` to `true`.

Warning

Do not put sensitive values, such as credentials, tokens, or keys, directly into Spark configuration properties or environment variables as plaintext. Store the sensitive value in a secret scope and reference it as described above. Anyone with access to the cluster, a notebook attached to it, or the cluster's driver logs can read plaintext values in Spark configuration properties and environment variables.

## Requirements

The following requirements apply to referencing secrets in Spark configuration properties and environment variables:

- Cluster owners must have CAN READ permission on the secret scope.
- You must be a cluster owner to add or edit a secret in a Spark configuration property or environment variable.
- If a secret is updated, you must restart your cluster to fetch the secret again.
- You must have the CAN MANAGE permission on the cluster to delete a secret Spark configuration property or environment variable.

## Reference a secret with a Spark configuration property

You specify a reference to a secret in a [Spark configuration property](<../18_Compute/configure/10_Advanced_settings.md#spark-configuration>) in the following format:

```ini
spark.<property-name> {{secrets/<scope-name>/<secret-name>}}
```

Replace:

- `<scope-name>` with the name of the secret scope.
- `<secret-name>` with the unique name of the secret in the scope.
- `<property-name>` with the Spark configuration property

Each Spark configuration property can only reference one secret, but you can configure multiple Spark properties to reference secrets.

For example:

```ini
spark.password {{secrets/scope1/key1}}
```

To fetch the secret in the notebook and use it:

### Python

```python
spark.conf.get("spark.password")
```

### SQL

```sql
SELECT ${spark.password};
```

## Reference a secret in an environment variable

You specify a secret path in an [environment variable](<../18_Compute/configure/10_Advanced_settings.md#environment-variables>) in the following format:

```ini
<variable-name>={{secrets/<scope-name>/<secret-name>}}
```

You can use any valid variable name when you reference a secret. Access to secrets referenced in environment variables is determined by the permissions of the user who configured the cluster. Although secrets stored in environment variables are accessible to all cluster users, they are redacted from plaintext display, similar to other secret references.

Environment variables that reference secrets are accessible from a cluster-scoped init script. See [Set and use environment variables with init scripts](<../18_Compute/environment_variables.md>).

For example:

You set an environment variable to reference a secret:

```ini
SPARKPASSWORD={{secrets/scope1/key1}}
```

To fetch the secret in an init script, access `$SPARKPASSWORD` using the following pattern:

```bash
if [ -n "$SPARKPASSWORD" ]; then
  # code to use ${SPARKPASSWORD}
fi
```
