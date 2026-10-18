---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_provider/05_View_shares_that_a_provider_has_sh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage OpenSharing providers for data recipients - View shares that a provider has shared with you

[← View provider details](<04_View_provider_details.md>) · [Update a provider (rename, change owner, comment) →](<06_Update_a_provider_rename_change_ow.md>) · section 5/8 of [Manage OpenSharing providers for data recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how data recipients can view data provider information and change the provider name in their Azure Databricks user interfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view the shares that a provider has shared with you, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `SHOW SHARES IN PROVIDER` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: Metastore admin, user with the `USE PROVIDER` privilege, or the provider object owner.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, find and select the provider.

### SQL

Run the following command in a notebook or the Databricks SQL query editor. Optionally, replace `<pattern>` with a [`LIKE` predicate](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/like).

```sql
SHOW SHARES IN PROVIDER [LIKE <pattern>];
```

For more details about `SHOW SHARES IN PROVIDER`, see [SHOW SHARES IN PROVIDER](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-shares-in-provider).

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
 databricks providers list-shares <provider-name>
```
