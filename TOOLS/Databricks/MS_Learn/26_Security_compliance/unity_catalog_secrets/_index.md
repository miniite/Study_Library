---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets)

<!-- explainer:start -->
> **From Microsoft Learn** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to create, read, govern, and manage secrets in Unity Catalog. A Unity Catalog secret is a securable object that stores sensitive material, such as a password, token, or API key. Your notebooks and jobs can reference the secret without exposing the value in code.

Unity Catalog secrets use the three-level namespace (`catalog.schema.secret`) and are available across the workspaces attached to a metastore. Unity Catalog privileges govern them. This enables you to apply the same access model and auditing that you use for other data assets to your secrets.

Note

Unity Catalog secrets are distinct from workspace-level [Azure Databricks secrets](<../secrets/_index.md>), which are organized into secret scopes. Use Unity Catalog secrets when you want to govern secrets with Unity Catalog privileges and reference them with the three-level namespace.

## Sections (read in order)

1. [How Unity Catalog secrets work](<01_How_Unity_Catalog_secrets_work.md>)
2. [Privileges for Unity Catalog secrets](<02_Privileges_for_Unity_Catalog_secre.md>)
3. [Create a secret](<03_Create_a_secret.md>)
4. [Read a secret](<04_Read_a_secret.md>)
5. [Use a secret in your code](<05_Use_a_secret_in_your_code.md>)
6. [Manage permissions on secrets](<06_Manage_permissions_on_secrets.md>)
7. [List, update, and delete secrets](<07_List_update_and_delete_secrets.md>)
8. [Limitations](<08_Limitations.md>)
