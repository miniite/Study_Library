---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets/01_How_Unity_Catalog_secrets_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog - How Unity Catalog secrets work

[← overview](<_index.md>) · [Privileges for Unity Catalog secrets →](<02_Privileges_for_Unity_Catalog_secre.md>) · section 1/8 of [Secrets in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Unity Catalog secret is a securable object under a schema, with the fully qualified name `catalog.schema.secret`. Like other Unity Catalog securable objects, secrets support privilege inheritance from the catalog and schema. For more information about securable objects and inheritance, see [Unity Catalog securable objects reference](<../../27_Unity_Catalog/securable_objects/_index.md>).

You can use a Unity Catalog secret in the following ways:

- **Retrieve the value in code.** With `READ SECRET` access, users can retrieve a secret value from notebooks and jobs using `dbutils` or the Unity Catalog REST API. They can then use it to authenticate with external systems or to encrypt and decrypt data.
- **Use the value in a session-scoped Python or Scala UDF.** See [Session-scoped UDFs](#session-scoped-udf-secrets).
- **Use the value in a Unity Catalog Python UDF.** A scalar or Batch UDF declares each secret in its `SECRETS` clause. See [Python UDFs](<../../23_Developers/unity_catalog/_index.md>).
- **Use the value in a Unity Catalog Scala UDF.** A scalar UDF declares each secret in its `SECRETS` clause. See [Scala UDFs](<../../23_Developers/scala_java_uc/_index.md>).

For requirements and permission behavior across UDF types, see [UDF requirements and permissions](#udf-secret-requirements).

UDFs can use Azure Databricks-managed secrets or secrets backed by an external secret manager. See [External secrets in Unity Catalog](<../external_secrets.md>).

### UDF requirements and permissions

Requirements and permission behavior differ between session-scoped and Unity Catalog UDFs.

#### Session-scoped UDFs

A session-scoped Python UDF retrieves a secret with `databricks.secrets.get()`, and a session-scoped Scala UDF retrieves one with `com.databricks.Secrets.get()`. Secret access uses the caller's permissions.

Compute requirements for secret access depend on the UDF language:

- On serverless compute, the notebook or job session must use environment version 6 or above for Python and Scala UDFs.
- On classic compute, session-scoped Python UDFs require Databricks Runtime 19 or above in standard or dedicated access mode.
- On classic compute, session-scoped Scala UDFs require Databricks Runtime 19 or above with standard access mode.

#### Unity Catalog UDFs

Scalar and Batch Unity Catalog Python UDFs and scalar Unity Catalog Scala UDFs declare secrets in the `SECRETS` clause and must explicitly set `environment_version` to `6` or above. They support serverless compute, serverless SQL warehouses, and classic compute running Databricks Runtime 19 or above with standard access mode.

Pro SQL warehouses support scalar and Batch Unity Catalog Python UDFs that use secrets. Unity Catalog Scala UDFs that use secrets are not supported on pro SQL warehouses.

To create or replace a UDF that declares a secret, the principal executing the statement must have `READ SECRET` on the secret and `USE CATALOG` and `USE SCHEMA` on its parent catalog and schema. At runtime, the UDF uses the current function owner's permissions. Callers need the usual function privileges, including `EXECUTE`, but do not need direct access to the declared secrets. If the function owner loses permission to read a declared secret, the UDF fails.

### Use secret-enabled UDFs in column masks on dedicated compute

You cannot invoke a Unity Catalog Python or Scala UDF that uses the `SECRETS` clause directly on dedicated access mode compute. However, you can create a Unity Catalog SQL function that calls the secret-enabled UDF and use the SQL function as an attribute-based access control (ABAC) column mask. When a query runs on dedicated compute, Azure Databricks delegates column mask enforcement to serverless compute. This exception applies only while enforcing the column mask; it does not enable direct invocation of the secret-enabled UDF on dedicated compute. See [Unsupported compute versions](<../../27_Unity_Catalog/policy_evaluation/02_Fail_closed_design.md#unsupported-compute-versions>).

Warning

Use secret values only within the UDF implementation. Do not return secret values or include them in UDF results. Secret redaction helps reduce accidental exposure in errors and logs, but it does not prevent UDF code from exposing secret material in query results.

Azure Databricks stores Unity Catalog secret values encrypted and applies secret redaction to reduce accidental exposure in outputs and logs. To rotate a secret, periodically update its value in the UI or with the Unity Catalog REST API.
