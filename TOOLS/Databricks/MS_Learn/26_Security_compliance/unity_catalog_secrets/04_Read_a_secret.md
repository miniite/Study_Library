---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets/04_Read_a_secret"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog - Read a secret

[← Create a secret](<03_Create_a_secret.md>) · [Use a secret in your code →](<05_Use_a_secret_in_your_code.md>) · section 4/8 of [Secrets in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To read a secret value, you must have `READ SECRET` on the secret or on a parent catalog or schema.

### Secrets utility (dbutils.secrets)

Azure Databricks recommends `dbutils` to read secrets, because it applies secret redaction. This option requires Databricks Runtime 17.3 LTS or above, or serverless environment version 4 or above.

```python
# Read a specific secret
my_secret = dbutils.secrets.get(catalog="main", schema="default", key="example_secret")
```

For more information, see [Secrets utility (dbutils.secrets)](<../../23_Developers/databricks_utils/_index.md>).

### REST API

Warning

Secret values retrieved with the Unity Catalog REST API are not subject to secret redaction, though access is still recorded in audit logs. Azure Databricks recommends `dbutils` instead.

To return the value, set `include_value=true` and read the `effective_value` field in the response:

```bash
curl -G \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  --data-urlencode "include_value=true" \
  "$DATABRICKS_HOST/api/2.1/unity-catalog/secrets/main.default.example_secret"
```
