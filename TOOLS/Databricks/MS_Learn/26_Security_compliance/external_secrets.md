---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/external_secrets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/external-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External secrets in Unity Catalog

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/external-secrets)

<!-- explainer:start -->
> **From Microsoft Learn** - Back a Unity Catalog schema with AWS Secrets Manager or Azure Key Vault so secrets stay in your cloud secret manager while remaining governable in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/external-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/external-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

External secrets connect a Unity Catalog schema to an external secret manager. Instead of Azure Databricks storing the secret values, the secrets stay in your cloud secret manager and appear in Unity Catalog as securable objects that you can govern and reference.

- For an introduction to Unity Catalog secrets and to the secrets that Azure Databricks stores and manages for you, see [Secrets in Unity Catalog](<unity_catalog_secrets/_index.md>).
- To back a schema with an external secret manager, see [Configure external secrets in Unity Catalog](<configure_external_secrets.md>).

## How external secrets work

You configure the secret backend per schema. By default, Azure Databricks stores and manages every secret in a schema, unless an external secret manager backs it. A schema cannot mix both.

When a schema is backed by an external secret manager, Azure Databricks does the following:

- **Surfaces the secrets the connection can list**: Every secret that the connection is allowed to list appears as a Unity Catalog secret in Catalog Explorer, `dbutils`, and the Unity Catalog REST API. Naming restrictions apply. See [Naming restrictions](#naming-restrictions).
- **Reads values on demand**: Azure Databricks does not store the secret value in Unity Catalog. Each retrieval reads the current value directly from the external secret manager, which adds latency and can incur cloud provider costs. Retrieved values may be cached on the compute that requested them, as with other secrets.
- **Governs access with Unity Catalog privileges**: `READ SECRET` and `REFERENCE SECRET`, and privilege inheritance, apply the same way they do for Azure Databricks-managed secrets. Because external secrets are read-only, Unity Catalog rejects `CREATE SECRET`, `WRITE SECRET`, and delete operations. See [Limitations](#limitations). All access to the external secret manager goes through the connection's service credential, so cloud-side audit logs attribute access to that identity, while Unity Catalog audit logs still record the Azure Databricks user.

**Listing** a schema's secrets triggers importing. It is not a continuous background sync. The import runs asynchronously, so Unity Catalog reflects a secret added to or removed from the external secret manager only after a subsequent list triggers an import, which can take up to a few minutes for stores with many secrets. Reading a specific secret imports or refreshes just that secret, and each read fetches the latest value. When you permanently delete a secret in the external secret manager, Azure Databricks removes the corresponding Unity Catalog secret, including its metadata, permissions, and tags.

### Naming restrictions

External secret names must comply with Unity Catalog naming conventions to be imported:

- Unity Catalog does not import names longer than 248 characters.
- Unity Catalog secret names are case-insensitive. If two external secrets differ only by case, Unity Catalog uses only the first one imported and ignores the rest.
- Unity Catalog substitutes characters it does not support: `.` becomes `:` and `/` becomes `|`. Azure Databricks recommends avoiding these characters in external secret names.

### Manage secret quotas

Unity Catalog limits how many secrets a schema and metastore can hold. See [Limitations](#limitations). If a schema has more secrets than the quota allows, Azure Databricks imports the oldest secrets first by creation date in the external secret manager, up to the quota, and does not import the rest. Expose only the secrets you require in Azure Databricks so the schema stays within quota:

Point the connection at a dedicated Key Vault that holds only the secrets you want available in Azure Databricks.

## Limitations

In addition to the [limitations that apply to all Unity Catalog secrets](<unity_catalog_secrets/08_Limitations.md#limitations>), externally backed secrets have the following limitations:

- **Read-only in Unity Catalog**: You cannot create, update, rename, or delete secrets in an externally backed schema from Azure Databricks. Manage those secrets in the external secret manager.
- **One backend per schema**: All secrets in a schema use the same backend. A schema cannot mix Azure Databricks-managed and externally backed secrets.
- **Switching the backend removes imported secrets**: Changing a schema's backend or pointing it at a different connection removes the previously imported external secrets from the schema, including their Unity Catalog metadata, permissions, and tags.
- **Cross-cloud access is not supported**: Back schemas with the secret manager native to the workspace's cloud.
- **Read latency and cost**: Every read fetches the value from the external secret manager, which adds latency and can incur cloud provider costs.
- **Eventually consistent listing**: Secrets added to or removed from the external secret manager can take a few minutes to appear in Unity Catalog, especially for large secret stores.

- **No tag filtering**: Azure Key Vault does not support filtering imported secrets by tag.
- **Disabled and deleted secrets**: A disabled Key Vault secret appears in Unity Catalog, but reading its value fails until you re-enable it. Unity Catalog no longer surfaces a soft-deleted secret. Recover it in Key Vault to make it available again.

Note

**Data residency.** If the external secret manager that backs a schema is in a different region from the metastore or workspace that reads it, secret values and their metadata cross regions. Azure Databricks does not guarantee in-region processing of external secrets.

Note

**Personal data in secrets.** External secret names and values can contain personal data. You are responsible for keeping personal data out of them unless your use case requires it.

## Additional resources

| Feature | Description |
| --- | --- |
| [Configure external secrets in Unity Catalog](<configure_external_secrets.md>) | Back a schema with AWS Secrets Manager or Azure Key Vault, and read the imported secrets. |
| [Secrets in Unity Catalog](<unity_catalog_secrets/_index.md>) | Create, govern, and manage secrets that Azure Databricks stores in Unity Catalog. |
