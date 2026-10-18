---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets/03_Create_a_secret"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog - Create a secret

[← Privileges for Unity Catalog secrets](<02_Privileges_for_Unity_Catalog_secre.md>) · [Read a secret →](<04_Read_a_secret.md>) · section 3/8 of [Secrets in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Creating a secret requires that you have `USE CATALOG` permission and own the schema or have `CREATE SECRET` and `USE SCHEMA` on the schema. See [Privileges for Unity Catalog secrets](#privileges-for-uc-secrets).

### Catalog Explorer

1. In your Azure Databricks workspace, click **Catalog** to open Catalog Explorer.
2. Go to the schema where you want to create the secret.
3. Click **Create > Secret**.
4. Enter a **name** and **value**. Optionally, add a **comment** and an **expiration date**. If a secret expires, Catalog Explorer shows a warning.
5. Click **Create**.

### REST API

Run the following cURL command using the `/api/2.1/unity-catalog/secrets` endpoint:

```bash
curl -X POST \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "catalog_name": "main",
    "schema_name": "default",
    "name": "example_secret",
    "value": "your_secret_value",
    "comment": "your secret description"
  }' \
  "$DATABRICKS_HOST/api/2.1/unity-catalog/secrets"
```
