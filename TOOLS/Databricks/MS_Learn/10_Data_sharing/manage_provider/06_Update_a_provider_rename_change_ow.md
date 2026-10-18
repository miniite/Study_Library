---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_provider/06_Update_a_provider_rename_change_ow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage OpenSharing providers for data recipients - Update a provider (rename, change owner, comment)

[← View shares that a provider has shared with you](<05_View_shares_that_a_provider_has_sh.md>) · [Rotate credentials for open recipients →](<07_Rotate_credentials_for_open_recipi.md>) · section 6/8 of [Manage OpenSharing providers for data recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how data recipients can view data provider information and change the provider name in their Azure Databricks user interfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `ALTER PROVIDER` SQL command in an Azure Databricks notebook or the Databricks SQL query editor to modify the provider object in your Unity Catalog metastore:

- Rename the provider to modify the way users see the provider object in their Databricks interfaces.
- Change the owner of the provider object.
- Add or modify comments.

**Permissions required**: You must be the owner of the provider object to update the owner. You must be a metastore admin (or user with the `CREATE PROVIDER` privilege) *and* provider owner to update the provider name. You must be the owner to update the comment. The initial owner is the metastore admin.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, find and select the provider.
4. On the details page, update the owner, comment, or provider name.

   To rename a provider, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Rename**.

### SQL

Run one or more of the following commands in a notebook or the Databricks SQL query editor:

```sql
ALTER PROVIDER <provider-name> OWNER TO <new-owner>;

COMMENT ON PROVIDER <provider-name> IS "<comment>";

ALTER PROVIDER <provider-name> RENAME TO <new-provider-name>;
```

For more details about `ALTER PROVIDER`, see [ALTER PROVIDER](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-provider).

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). Replace `<provider-name>` with the current provider name and `<new-provider-name>` with the new name.

```bash
databricks providers update <provider-name> /
--new-name <new-provider-name> /
--comment "<new comment>" /
--owner <new-owner-name>
```
