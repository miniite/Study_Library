---
id: "TOOLS/Databricks/MS_Learn/25_Administration/standard_tier"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/standard-tier"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# End of life for Standard tier workspaces on Azure Databricks

**Learn page** · `upgrade-and-migration-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/standard-tier)

<!-- explainer:start -->
> **From Microsoft Learn** - Information on the deprecation of Databricks Standard tier workspaces and instructions for upgrading to a higher tier.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/standard-tier](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/standard-tier); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks has announced the end of life for Standard tier workspaces on Azure Databricks.

Customers have until October 1, 2026, to upgrade existing workspaces to the Premium tier. Any remaining Standard tier workspaces on October 1, 2026, will be automatically upgraded to the Premium tier. There is no impact to existing workspaces until Oct 1, 2026. Refer to the [pricing page](https://www.databricks.com/product/pricing/platform-addons) to assess how this upgrade might impact your bill.

Starting April 1, 2026, all new workspaces must be created on the Premium tier.

## What features do I get when upgrading from the Standard tier?

| Feature | Standard | Premium |
| --- | --- | --- |
| Workspace with managed Spark | ✔ | ✔ |
| Unity Catalog | ✘ | ✔ |
| SQL | ✘ | ✔ |
| Mosaic/AI | ✘ | ✔ |
| Lakeflow pipelines | ✘ | ✔ |
| Serverless compute offerings | ✘ | ✔ |
| Lakebase | ✘ | ✔ |
| Genie Code | ✘ | ✔ |
| Managed services (for example: Lakehouse Monitoring, predictive optimization) | ✘ | ✔ |
| Advanced Enterprise Security | ✘ | ✔ |

## Will I lose access to any features?

No, you will not lose access to any capabilities. Higher tiers include all the features that are currently available in the Standard tier.

## How do I upgrade my workspace to a higher tier?

Refer to our documentation for details on how to upgrade your account to a higher tier. See [Manage your subscription](<account.md>).

## How do I know the tier for my workspace?

You can view a workspace's current tier in the **Workspaces** page your account console.
