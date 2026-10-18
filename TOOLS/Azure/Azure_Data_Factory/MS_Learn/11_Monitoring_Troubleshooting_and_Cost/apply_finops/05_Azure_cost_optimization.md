---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/apply_finops/05_Azure_cost_optimization"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-finops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying FinOps to Azure Data Factory - Azure cost optimization

[← Budgeting](<04_Budgeting.md>) · [Tracking your data factory spending →](<06_Tracking_your_data_factory_spendin.md>) · section 5/6 of [Applying FinOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to apply FinOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-finops](https://learn.microsoft.com/en-us/azure/data-factory/apply-finops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section discusses cost optimization with Microsoft cost management, the Azure Advisor, and for reserved instances in data factory.

### Microsoft cost management

Microsoft Azure provides tools that help you to track, optimize, and control your Azure spending. If your data factory spending is a top priority, the recommendation is to create a separate resource group in Azure for each data factory. This way, it's easy to build budgets, track your spending, and apply cost controls using [Microsoft Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/cost-mgt-best-practices).

![Screenshot showing the Microsoft cost management page in Azure.](<../../_media/microsoft_cost_management_fc38c9.png>)

Today organizations are working harder than ever to control spending and do more with less. You can use the Azure budgets feature to set spending limits on your Azure Data Factory v2 usage and the overall Azure resource group that you're using for data factory.

![Screenshot of the Azure budgets page showing how to set budgets for a service.](<../../_media/azure_budgets_f2e1aa.png>)

From the [create budget window](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets), use filters to choose either the Azure Data Factory service or a resource group.

### Azure Advisor

Another valuable tool for optimizing your Azure budget is Azure Advisor. With Azure Advisor, you can receive recommendations for reducing your overall Azure spending. This includes utilization of [Azure Data Factory's reserved instance pricing for reducing costs of mapping data flows](https://learn.microsoft.com/en-us/azure/advisor/advisor-reference-cost-recommendations#consider-data-factory-reserved-instance-to-save-over-your-on-demand-costs). You can also pay for Azure Data Factory charges with your [Azure pre-payment credit](<../plan_manage_costs/02_Understand_the_full_billing_model.md#using-azure-prepayment-with-azure-data-factory>).

![Screenshot showing the Azure Advisor window that can provide recommendations including cost reduction optimizations.](<../../_media/azure_advisor_e579b6.png>)

### Reserved instances in Azure Data Factory

[Reserved instances](<../data_flow_reserved_capacity_overview.md>) are available in Azure Data Factory for mapping data flows, which you can use to provide savings over the normal list price of data flows. With reserved instances, you pre-purchase 1-year or 3-year reservations at discount levels based on the length of the reservation. To see a customized view of your cost savings using reserved instances, navigate to the Azure portal and choose **Reservations**, then select data factory. From there, you'll pick the type of data flows that you typically use, and the Azure portal will then estimate your future savings based on your previous data factory utilization.

![Screenshot showing the Azure reservations page with data factory highlighted.](<../../_media/azure_reservations_a1255c.png>)

Reserving mapping data flow capacity using reserved instances can provide an immediate discount on your overall data factory spending related directly to your data flow usage.
