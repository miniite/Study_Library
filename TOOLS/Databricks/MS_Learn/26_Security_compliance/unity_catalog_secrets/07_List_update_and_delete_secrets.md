---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets/07_List_update_and_delete_secrets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog - List, update, and delete secrets

[← Manage permissions on secrets](<06_Manage_permissions_on_secrets.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Secrets in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### List secrets

#### Catalog Explorer

1. In Catalog Explorer, go to the schema.
2. In the **Overview** pane, click **Secrets** to see all secrets in the schema.

#### Secrets utility (dbutils.secrets)

```python
# List all secrets in a schema
all_secrets = dbutils.secrets.list(catalog="main", schema="default")
```

#### REST API

Use `page_size` to control the number of results per page. If more results are available, the response includes a `next_page_token`:

```bash
curl -G \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  --data-urlencode "catalog_name=main" \
  --data-urlencode "schema_name=default" \
  --data-urlencode "page_size=100" \
  "$DATABRICKS_HOST/api/2.1/unity-catalog/secrets"
```

To retrieve the next page, pass the `next_page_token` value from the previous response as the `page_token` parameter:

```bash
curl -G \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  --data-urlencode "catalog_name=main" \
  --data-urlencode "schema_name=default" \
  --data-urlencode "page_token=<next_page_token>" \
  "$DATABRICKS_HOST/api/2.1/unity-catalog/secrets"
```

### Update a secret

To update a secret value, you must have `WRITE SECRET` on the secret.

#### Catalog Explorer

1. In Catalog Explorer, go to the schema and click **Secrets** in the **Overview** pane.
2. Click the secret to update.
3. In the top-right corner, click the kebab menu (vertical dots) and select **Edit**.
4. Enter a new value or expiration date, then click **Confirm**.

#### REST API

Update requests require the `update_mask` parameter. Only fields included in both `update_mask` and the request body are updated:

```bash
curl -X PATCH \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"value": "new_secret_value"}' \
  "$DATABRICKS_HOST/api/2.1/unity-catalog/secrets/main.default.example_secret?update_mask=*"
```

### Delete a secret

#### Catalog Explorer

1. In Catalog Explorer, go to the schema and click **Secrets** in the **Overview** pane.
2. Click the secret to delete.
3. In the top-right corner, click the kebab menu (vertical dots) and select **Delete**.
4. Enter the full name of the secret, then click **Delete**.

#### REST API

```bash
curl -X DELETE \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  "$DATABRICKS_HOST/api/2.1/unity-catalog/secrets/main.default.example_secret"
```

## Audit events for Unity Catalog secrets

The `system.access.audit` system table records events related to Unity Catalog secrets. For example, to see all secret events for a user on a specific date, run the following query:

```sql
SELECT * FROM system.access.audit
WHERE
  user_identity.email = "user@example.com"
  AND event_date = "2026-02-20"
  AND service_name = "unityCatalog"
  AND action_name LIKE "%Secret%";
```

For more information about audit logs, see [Audit log system table reference](<../../25_Administration/audit_logs.md>).

## Encrypt secret values with customer-managed keys

By default, Azure Databricks encrypts secret values with Databricks-managed keys. You can instead use customer-managed keys (CMK). If you enable the CMK-encrypted managed catalog feature and attach a CMK configuration to your account, Azure Databricks uses the CMK to encrypt secret values. For more information, see [Customer-managed keys for Unity Catalog](<../cmek_unity_catalog.md>).

## Back secrets with an external secret manager

Instead of Azure Databricks storing secret values, you can back a schema with an external secret manager so the values stay in your cloud secret manager while remaining governable in Unity Catalog. AWS Secrets Manager on AWS and Azure Key Vault on Azure are supported. For how external secrets work, see [External secrets in Unity Catalog](<../external_secrets.md>). To back a schema with an external secret manager, see [Configure external secrets in Unity Catalog](<../configure_external_secrets.md>).
