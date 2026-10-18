---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/18_Read_shared_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Read shared views

[← Read tables with deletion vectors or column mapping enabled](<17_Read_tables_with_deletion_vectors.md>) · [Read shared streaming tables and materialized views →](<19_Read_shared_streaming_tables_and_m.md>) · section 18/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reading shared views is the same as [reading shared tables](#access-data), with these exceptions:

**Shared views restrictions:**

- Shared views only support a subset of built-in functions and operators in Databricks. See [Functions supported in Databricks-to-Databricks view sharing](https://learn.microsoft.com/en-us/azure/databricks/opensharing/shared-view-functions-data-databricks).
- Recipients can't query more than 20 shared views in a query in Databricks-to-Databricks sharing. The shared views can't be from more than five different provider-shares.
- When the provider is from the same account, or when you use serverless compute in a different account, you can't query multiple dependent views from the same provider in a single query.
  For example, if `view1` depends on `view2` on the provider side and both views are shared with you, you can't reference both `view1` and `view2` in the same query.
- You can run transactions on shared views. See [transaction requirements and limitations](<../../21_Tables/transactions/09_Limitations.md#limitations>).

**Naming requirements:**

The catalog name that you use for the shared catalog that contains the view cannot be the same as any provider catalog that contains a table referenced by the view. For example, if the shared view is contained in your `test` catalog, and one of the provider's tables referenced in that view is contained in the provider's `test` catalog, the query will result in a namespace conflict error. See [Create a catalog from a share](#create-catalog).

**Query result timeout:**

If you don't have [direct access](<../opensharing/_index.md>) to the underlying data, Azure Databricks performs on-the-fly materialization when querying the view. When this materialization takes longer than 5 minutes, the query times out. Switch to serverless compute to avoid this limitation.

**History and streaming:**

You cannot query history or use a view as a streaming source.

**View support in Databricks-to-Open sharing:**

The instructions in this article focus on reading shared data using Azure Databricks user interfaces, specifically Unity Catalog syntax and interfaces. You can also query shared views using Apache Spark, Python, and BI tools like Tableau and Power BI.

**Costs:**

For information on how sharing costs are computed, see [How do I incur and check OpenSharing costs?](<../opensharing/_index.md>).
