---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secrets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secret management

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Databricks secrets to securely store and manage sensitive information like credentials, API keys, and tokens.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Many workflows require sensitive information such as credentials, API keys, and tokens. Rather than entering these values directly into notebooks or storing them in plain text, you can securely store them using Databricks secrets and reference them in your notebooks and jobs. This approach enhances security and simplifies credential management. This page provides an overview of Databricks secrets.

Note

Databricks recommends using Unity Catalog to configure access to data in cloud storage. See [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>).

To store and govern secrets as Unity Catalog securable objects using the three-level namespace, see [Secrets in Unity Catalog](<../unity_catalog_secrets/_index.md>).

## Sections (read in order)

1. [Secrets overview](<01_Secrets_overview.md>)
2. [Manage secret scopes](<02_Manage_secret_scopes.md>)
3. [Manage secrets](<03_Manage_secrets.md>)
4. [Manage secret scope permissions](<04_Manage_secret_scope_permissions.md>)
5. [Secret redaction](<05_Secret_redaction.md>)
