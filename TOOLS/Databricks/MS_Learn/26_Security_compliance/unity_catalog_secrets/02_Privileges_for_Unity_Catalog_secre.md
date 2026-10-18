---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets/02_Privileges_for_Unity_Catalog_secre"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog - Privileges for Unity Catalog secrets

[← How Unity Catalog secrets work](<01_How_Unity_Catalog_secrets_work.md>) · [Create a secret →](<03_Create_a_secret.md>) · section 2/8 of [Secrets in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following privileges govern secrets. You can grant them at the catalog, schema, or individual secret level, and they follow Unity Catalog privilege inheritance.

| Privilege | Description |
| --- | --- |
| `CREATE SECRET` | Allows a user to create a secret in a schema. Granted at the catalog or schema level. |
| `READ SECRET` | Allows a user to retrieve a secret value. |
| `WRITE SECRET` | Allows a user to update a secret value. |
| `REFERENCE SECRET` | Allows a user to reference a secret without access to the value. |

To create a secret in a schema, a user must have `USE CATALOG` permission and either own the schema or have `CREATE SECRET` and `USE SCHEMA` on the schema. To learn how to grant privileges, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

## Requirements

To use Unity Catalog secrets, you must meet the following requirements:

- The workspace must be enabled for Unity Catalog. For an introduction, see [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>).
- You must access secrets from Unity Catalog-enabled compute. Azure Databricks recommends one of the following:
  - Serverless jobs and notebooks [using environment version 4 or above](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/).
  - Classic compute in [standard access mode](<../../18_Compute/standard_overview.md>) running Databricks Runtime 17.3 LTS or above.
- To retrieve secrets with `dbutils`, the compute must run Databricks Runtime 17.3 LTS or above, or serverless environment version 4 or above.
