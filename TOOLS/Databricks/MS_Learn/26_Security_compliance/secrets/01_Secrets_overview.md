---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secrets/01_Secrets_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secret management - Secrets overview

[← overview](<_index.md>) · [Manage secret scopes →](<02_Manage_secret_scopes.md>) · section 1/5 of [Secret management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use Databricks secrets to securely store and manage sensitive information like credentials, API keys, and tokens.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To configure and use secrets you:

1. Create a secret scope. A secret scope is collection of secrets identified by a name.
2. Add secrets to the scope
3. Assign permissions on the secret scope.
4. Reference secrets in your code.

For an end-to-end example of how to use secrets in your workflows, see [Tutorial: Create and use a Databricks secret](<../example_secret_workflow.md>). To use a secret in a Spark configuration property or environment variable, see [Use a secret in a Spark configuration property or environment variable](<../secrets_spark_conf_env_var.md>).

Warning

Workspace admins, secret creators, and users who have been granted permission can access and read Databricks secrets. Although Databricks attempts to redact secret values in notebook outputs, it is not possible to fully prevent these users from viewing secret contents. Always assign secret access permissions carefully to protect sensitive information.
