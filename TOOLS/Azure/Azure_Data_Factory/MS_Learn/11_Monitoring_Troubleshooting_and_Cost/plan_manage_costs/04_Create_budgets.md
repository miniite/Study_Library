---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/plan_manage_costs/04_Create_budgets"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan to manage costs for Azure Data Factory - Create budgets

[← Monitor costs](<03_Monitor_costs.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [Plan to manage costs for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to plan for and manage costs for Azure Data Factory by using cost analysis in the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs](https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create [budgets](https://learn.microsoft.com/en-us/azure/data-factory/../cost-management-billing/costs/tutorial-acm-create-budgets) to manage costs and create [alerts](https://learn.microsoft.com/en-us/azure/data-factory/../cost-management-billing/costs/cost-mgt-alerts-monitor-usage-spending) that automatically notify stakeholders of spending anomalies and overspending risks. Alerts are based on spending compared to budget and cost thresholds. Budgets and alerts are created for Azure subscriptions and resource groups, so they're useful as part of an overall cost monitoring strategy. 

Budgets can be created with filters for specific resources or services in Azure if you want more granularity present in your monitoring. Filters help ensure that you don't accidentally create new resources that cost you extra money. For more information about the filter options available when you create a budget, see [Group and filter options](https://learn.microsoft.com/en-us/azure/data-factory/../cost-management-billing/costs/group-filter).

## Export cost data

You can also [export your cost data](https://learn.microsoft.com/en-us/azure/data-factory/../cost-management-billing/costs/tutorial-improved-exports) to a storage account. This is helpful when you need or others to do other data analysis for costs. For example, finance teams can analyze the data using Excel or Power BI. You can export your costs on a daily, weekly, or monthly schedule and set a custom date range. Exporting cost data is the recommended way to retrieve cost datasets.
