---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/02_Grant_permissions_on_an_external_l"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Grant permissions on an external location

[← Describe an external location + Show grants on an external location](<01_Describe_an_external_location_Show.md>) · [Assign an external location to specific workspaces →](<03_Assign_an_external_location_to_spe.md>) · section 2/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to grant and revoke permissions on an external location using Catalog Explorer and SQL commands in a notebook or SQL query. For information about using the Databricks CLI or Terraform instead, see the [Databricks Terraform documentation](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/external_location) and [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

**Permissions required**: The `CREATE EXTERNAL LOCATION` privilege on both the metastore and the storage credential referenced in the external location or the `MANAGE` privilege on the external location. Metastore admins have `CREATE EXTERNAL LOCATION` on the metastore by default.

Note

`WRITE FILES` requires `READ FILES` to also be granted on the same external location. Write operations involve metadata checks and path validation that require read access. A user with only `WRITE FILES` receives a `PERMISSION_DENIED` error when attempting to write files. To grant both privileges together, use the following:

```sql
GRANT READ FILES, WRITE FILES ON EXTERNAL LOCATION <location-name> TO <principal>;
```

To grant permission to use an external location:

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Click the name of an external location to open its properties.
4. Click **Permissions**.
5. To grant permission to users or groups, select each identity, then click **Grant**.
6. To revoke permissions from users or groups, select each identity, then click **Revoke**.

### SQL

Run the following SQL command in a notebook or SQL query editor. This example grants the ability to create an external table that references the external location:

```sql
GRANT CREATE EXTERNAL TABLE ON EXTERNAL LOCATION <location-name> TO <principal>;
```

Replace the placeholder values:

- `<location-name>`: The name of the external location that authorizes reading from and writing to the storage container or bucket in your cloud tenant.
- `<principal>`: The email address of an account-level user or the name of an account-level group. If a group or username contains a space or `@` symbol, use back-ticks around it (not apostrophes). For example finance team.
