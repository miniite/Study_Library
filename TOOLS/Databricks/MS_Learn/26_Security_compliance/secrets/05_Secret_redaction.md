---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secrets/05_Secret_redaction"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secret management - Secret redaction

[← Manage secret scope permissions](<04_Manage_secret_scope_permissions.md>) · [overview ↑](<_index.md>) · section 5/5 of [Secret management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use Databricks secrets to securely store and manage sensitive information like credentials, API keys, and tokens.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Storing credentials as Azure Databricks secrets makes it easy to protect your credentials when you run notebooks and jobs. However, it is easy to accidentally print a secret to standard output buffers or display the value during variable assignment.

To prevent this, Azure Databricks redacts all secret values that are read using `dbutils.secrets.get()` and referenced in a Spark configuration property. When displayed, the secret values are replaced with `[REDACTED]`.

For example, if you set a variable to a secret value using `dbutils.secrets.get()` and then print that variable, that variable is replaced with `[REDACTED]`.

Warning

Redaction applies only to literal secret values. The secret redaction functionality does not prevent deliberate and arbitrary transformations of a secret literal. To ensure the proper control of secrets, you should use [access control lists](<../access_control/_index.md>) to limit permissions to run commands. This prevents unauthorized access to shared notebook contexts.

### Secret redaction in SQL

Azure Databricks attempts to redact all SQL DQL (Data Query Language) commands that invoke the secret function, including referenced views and user-defined functions. When the `secret` function is used, the output is replaced with `[REDACTED]` where possible. Like notebook redaction, this only applies to literal values, not to transformed or indirectly referenced secrets.

For SQL DML (Data Manipulation Language) commands, Azure Databricks allows secret lookups if the secret is considered safe—for example, when wrapped in a cryptographic function such as `sha()` or `aes_encrypt()`, which prevent raw values from being stored unencrypted.

### Secret validation in SQL

Azure Databricks also applies validation to block SQL DML commands that could result in unencrypted secrets being saved to tables. The query analyzer attempts to identify and prevent these scenarios, which helps avoid accidental storage of sensitive information in plaintext.
