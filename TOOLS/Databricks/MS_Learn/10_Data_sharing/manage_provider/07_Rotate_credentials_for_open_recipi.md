---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_provider/07_Rotate_credentials_for_open_recipi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage OpenSharing providers for data recipients - Rotate credentials for open recipients

[← Update a provider (rename, change owner, comment)](<06_Update_a_provider_rename_change_ow.md>) · [Delete a provider →](<08_Delete_a_provider.md>) · section 7/8 of [Manage OpenSharing providers for data recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how data recipients can view data provider information and change the provider name in their Azure Databricks user interfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section applies to provider objects with authentication type `TOKEN`, `OAUTH_CLIENT_CREDENTIALS`, or `OIDC_FEDERATION`. Databricks-to-Databricks providers (authentication type `DATABRICKS`) rotate automatically. If you access data without a provider object, for example, using the `delta-sharing` Python or Spark connector, apply the new credential file in your connector configuration. See [Read data shared with bearer tokens](<../read_data_open/_index.md>).

A provider using the Databricks-to-Open sharing protocol may rotate your bearer token and send you a new credential file. When that happens, use the Databricks REST API to update the provider object. Don't drop and recreate the provider to apply a new credential. Catalogs bind to the provider's internal ID, not its name. Recreating a provider with the same name breaks the catalog's connection to the shared data.

`ALTER PROVIDER`, the Databricks CLI, and Catalog Explorer don't support updating provider credentials.

### Update the credential

Send a `PATCH` request to the provider endpoint with the contents of the new credential file in the `recipient_profile_str` field.

**Permissions required**: Provider object owner or metastore admin.

#### Python

Run the following from a notebook on the recipient workspace. Replace `<provider-name>` with the name of the provider object in your metastore, and update `new_profile` with the values from the new credential file.

```python
import json
import requests

new_profile = {
    "shareCredentialsVersion": 1,
    "bearerToken": "<new-bearer-token>",
    "endpoint": "https://<provider-workspace>.cloud.databricks.com/api/2.0/delta-sharing/metastores/<metastore-id>",
}

token = (
    dbutils.notebook.entry_point.getDbutils()
    .notebook()
    .getContext()
    .apiToken()
    .get()
)
workspace_url = spark.conf.get("spark.databricks.workspaceUrl")

response = requests.patch(
    f"https://{workspace_url}/api/2.1/unity-catalog/providers/<provider-name>",
    headers={
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json",
    },
    json={"recipient_profile_str": json.dumps(new_profile)},
)

print(response.status_code)
print(response.json())
```

#### curl

```bash
curl --request PATCH \
  --header "Authorization: Bearer $DATABRICKS_TOKEN" \
  --header "Content-Type: application/json" \
  --url "https://<databricks-instance>/api/2.1/unity-catalog/providers/<provider-name>" \
  --data '{
    "recipient_profile_str": "<contents of the new credential file>"
  }'
```

A successful rotation returns the following response with the provider's updated metadata.

```json
{
  "name": "<provider-name>",
  "authentication_type": "TOKEN",
  "owner": "user@example.com",
  "recipient_profile": {
    "share_credentials_version": 1,
    "endpoint": "https://<provider-workspace>.cloud.databricks.com/api/2.0/delta-sharing/metastores/<metastore-id>"
  },
  "updated_at": 1775804332820,
  "updated_by": "user@example.com",
  "id": "abcd2a5b-c18e-46eb-ae11-3056cfe99bef"
}
```

For details, see the [Update a provider](https://docs.databricks.com/api/workspace/providers/update) REST API.

### Verify the rotation

Confirm that the catalog, schemas, and tables are still accessible. The catalog name should be the same as before rotation.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, find your provider.

Previous error banners should be gone and the shares should be listed again. The listed catalog should be the same as it was previously.

#### SQL

Run the following SQL in a notebook or the Databricks SQL query editor.

```sql
-- The catalog name should match what it was before rotation
SHOW CATALOGS;

-- Schemas in the shared catalog should still appear
SHOW SCHEMAS IN <catalog-name>;

-- Tables should still appear
SHOW TABLES IN <catalog-name>.<schema-name>;

-- A read from a shared table should return data
SELECT * FROM <catalog-name>.<schema-name>.<table-name> LIMIT 10;
```

If the queries succeed, the rotation is complete and all existing queries, jobs, and dashboards continue to work.

### Troubleshooting

| Error | Fix |
| --- | --- |
| Request returns `403 Forbidden` | You must be the provider owner or a metastore admin to rotate credentials. Ask a metastore admin to apply the rotation or transfer ownership. See [Update a provider (rename, change owner, comment)](#update). |
| Request returns `404 Not Found` | The provider name is incorrect. Run `SHOW PROVIDERS` to list the exact names in your metastore. |
| Request returns `400 Bad Request` with message "recipient profile can not be updated" | The API updates credentials only for `TOKEN`, `OAUTH_CLIENT_CREDENTIALS`, and `OIDC_FEDERATION` providers. For Databricks-to-Databricks sharing, credentials rotate automatically. |
| Queries return `TABLE_OR_VIEW_NOT_FOUND` | The catalog name might be incorrect or the catalog-to-provider binding might be broken. Run `SHOW CATALOGS` and `SHOW SCHEMAS IN <catalog-name>` to confirm the catalog exists. |
| Catalog Explorer shows stale data or errors after a successful `PATCH`. | You are seeing cached results from before the rotation. Refresh the page or wait a few minutes. |
