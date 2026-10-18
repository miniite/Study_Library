---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/monte_carlo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/monte-carlo"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Databricks to Monte Carlo

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/monte-carlo)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Monte Carlo's data observability platform. Monte Carlo monitors your data across sources and alerts for issues.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/monte-carlo](https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/monte-carlo); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to connect your Azure Databricks workspace to Monte Carlo. Monte Carlo monitors your data across your data warehouses, data lakes, ETL pipelines, and business intelligence tools and alerts for issues.

## Connect to Monte Carlo using Partner Connect

### Requirements

Before you connect to Monte Carlo using Partner Connect, review the following requirements and considerations:

- You must be an Azure Databricks workspace admin.
- You must belong to the `Account Owners` authorization group for your Monte Carlo account.
- Any workspace admin can delete a Monte Carlo connection from Partner Connect, but, only users who have Monte Carlo `Account Owner` permissions can delete the associated connection object in the Monte Carlo account. If an Azure Databricks user doesn't have Monte Carlo `Account Owner` permissions, the deletion only removes the Partner Connect integration from the Azure Databricks workspace. The integration remains intact in the Monte Carlo account.
- A Monte Carlo account can only connect to one Azure Databricks workspace using Partner Connect. If you try to connect a second workspace to a Monte Carlo account using Partner Connect, an error prompts you to connect manually.

### Steps to connect using Partner Connect

To connect to Monte Carlo using Partner Connect, see [Connect to data governance partners using Partner Connect](<data_governance.md>).

## Connect to Monte Carlo manually

To connect to Azure Databricks from Monte Carlo manually, see [Databricks](https://docs.getmontecarlo.com/docs/overview-databricks) in the Monte Carlo documentation.

## Additional resources

- [Website](https://www.montecarlodata.com/)
- [Documentation](https://docs.getmontecarlo.com/)
