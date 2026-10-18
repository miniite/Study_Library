---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets/06_Manage_permissions_on_secrets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog - Manage permissions on secrets

[← Use a secret in your code](<05_Use_a_secret_in_your_code.md>) · [List, update, and delete secrets →](<07_List_update_and_delete_secrets.md>) · section 6/8 of [Secrets in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Grant `CREATE SECRET` at the catalog or schema level to control who can create secrets. Grant `READ SECRET`, `WRITE SECRET`, or `REFERENCE SECRET` at the catalog, schema, or individual secret level to control access. Privilege inheritance applies. To learn more about granting and revoking privileges, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

### Grant the ability to create secrets

#### Catalog Explorer

1. In Catalog Explorer, go to the schema.
2. Click the **Permissions** tab.
3. Click **Grant**.
4. Select the principals to grant access to, then select **CREATE SECRET**.

   If a principal does not have `USE SCHEMA`, a warning prompts you to grant it. `USE SCHEMA` is also required to create secrets in the schema.
5. Click **Confirm**.

#### SQL

```sql
GRANT CREATE SECRET, USE SCHEMA ON SCHEMA main.default TO `user@example.com`;
```

#### REST API

Run the following cURL command using the `/api/2.1/unity-catalog/permissions/schema/{schema_name}` endpoint:

```bash
curl -X PATCH \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "changes": [{
      "principal": "user@example.com",
      "add": ["CREATE_SECRET", "READ_SECRET", "REFERENCE_SECRET", "WRITE_SECRET"]
    }]
  }' \
  "$DATABRICKS_HOST/api/2.1/unity-catalog/permissions/schema/{schema_name}"
```

### Grant access to a secret

#### Catalog Explorer

1. In Catalog Explorer, go to the secret and click it.
2. Click the **Permissions** tab.
3. Click **Grant**.
4. Select the principals and the privileges to grant, then click **Confirm**.

#### SQL

```sql
GRANT READ SECRET ON SECRET main.default.example_secret TO `user@example.com`;
```

#### REST API

Run the following cURL command using the `/api/2.1/unity-catalog/permissions/secret/{catalog.schema.secret}` endpoint:

```bash
curl -X PATCH \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "changes": [{
      "principal": "user@example.com",
      "add": ["READ_SECRET", "REFERENCE_SECRET", "WRITE_SECRET"]
    }]
  }' \
  "$DATABRICKS_HOST/api/2.1/unity-catalog/permissions/secret/{catalog.schema.secret}"
```
