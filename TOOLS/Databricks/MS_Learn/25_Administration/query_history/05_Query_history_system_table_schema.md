---
id: "TOOLS/Databricks/MS_Learn/25_Administration/query_history/05_Query_history_system_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query history system table reference - Query history system table schema - Reading encrypted fields

[← Query history system table schema - Troubleshoot overlapping column masks](<04_Query_history_system_table_schema.md>) · [Query history system table schema - View the query profile for a record →](<06_Query_history_system_table_schema.md>) · section 5/8 of [Query history system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - A reference guide for using the query history system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When workspaces use [customer-managed keys for managed services](<../../26_Security_compliance/customer_managed_keys.md>), the `statement_text` and `error_message` fields in the system table are encrypted by default. This is because system tables store data from and can be accessed by all workspaces in the region. To decrypt and display encrypted system table fields, account admins must add a key configuration to the `system` catalog itself. You must have `MANAGE` permission on the `system` catalog to perform this operation.

When the query history table uses customer-managed keys, the typical record availability in [Record availability](#record-availability) does not apply.

Warning

Adding a key configuration to the `system` catalog removes any Unity Catalog grants you previously applied to the `system.query` schema and the `system.query.history` table, resetting them to the default grants. Because grants are metastore-level, this affects all workspaces attached to the metastore, including workspaces where you did not run the command. After you enable customer-managed keys, reapply any custom grants on `system.query` and `system.query.history`.

You can either [create a new key](<../../26_Security_compliance/customer_managed_key_managed_services_azure/_index.md>) or reuse an existing one. Using the full key ID, run the following command:

```bash
curl -v -X PATCH https://my-workspace-url/api/2.1/unity-catalog/catalogs/system -H 'Authorization: Bearer <pat token>' --data '{
"managed_encryption_settings": {
        "azure_key_vault_key_id": "https://my-key-vault.vault.azure.net/keys/my-key-name/my-key-version",
        "azure_encryption_settings": {
          "azure_tenant_id": "my-tenant-id"
        }
      }
}'
```

Allow up to 24 hours for enablement to complete. After enablement is complete, `system.query.history` starts displaying the encrypted fields for all new records. Records created before enablement cannot be decrypted.

Note

The `system` catalog is different for each metastore, so the customer-managed key must be configured separately for each metastore. However, metastores in the same region can be configured to use the same key.
