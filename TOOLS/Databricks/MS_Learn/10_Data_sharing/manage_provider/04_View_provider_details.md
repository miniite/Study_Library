---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_provider/04_View_provider_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage OpenSharing providers for data recipients - View provider details

[← View providers](<03_View_providers.md>) · [View shares that a provider has shared with you →](<05_View_shares_that_a_provider_has_sh.md>) · section 4/8 of [Manage OpenSharing providers for data recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how data recipients can view data provider information and change the provider name in their Azure Databricks user interfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view details about a provider, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `DESCRIBE PROVIDER` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: Metastore admin, user with the `USE PROVIDER` privilege, or the provider object owner.

Details include:

- Shares shared by the provider (see [View shares that a provider has shared with you](#view-shares)).
- The provider's creator, creation timestamp, comments, and authentication type (`TOKEN` or `DATABRICKS`). `TOKEN` represents providers who have shared data with you using the Databricks-to-Open sharing protocol. `DATABRICKS` represents providers who have shared data with you using the Databricks-to-Databricks sharing protocol.
- If the provider uses Databricks-to-Databricks sharing: the cloud, region, and metastore ID of the provider's Unity Catalog metastore.
- If the provider uses Databricks-to-Open sharing: your recipient profile endpoint, which is the where the OpenSharing sharing server is hosted.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, find and select the provider.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
DESC PROVIDER <provider-name>;
```

For more details about `DESC PROVIDER`, see [DESCRIBE PROVIDER](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-provider).

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks providers get <provider-name>
```
