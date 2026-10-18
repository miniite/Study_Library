---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/apply_finops/06_Tracking_your_data_factory_spendin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-finops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying FinOps to Azure Data Factory - Tracking your data factory spending

[← Azure cost optimization](<05_Azure_cost_optimization.md>) · [overview ↑](<_index.md>) · section 6/6 of [Applying FinOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to apply FinOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-finops](https://learn.microsoft.com/en-us/azure/data-factory/apply-finops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As you build out your data integration infrastructure in Azure, it's important to track your spending over time. There are several ways to track your data factory budget. By default, data factory provides an all-up summarized cost for your factory based on the different billing meters that the service utilizes.

### How to use pipeline billing granular view

You can ask data factory to provide a pipeline-level roll-up of your costs by setting the factory to use **[by pipeline](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/granular-billing-for-azure-data-factory/ba-p/3654600)** billing as an option under factory settings.

![Screenshot showing the Azure Data Factory Studio manage tab's settings page with the billing by pipeline setting selected.](<../../_media/billing_by_pipeline_b1825b.png>)

This view gives you a breakdown of your data factory spend by each pipeline.  This can be useful to attribute costs at a line-item level rather than a factory roll-up (which is the default).

![Screenshot showing the billing report for pipeline granular billing with a breakdown of costs per pipeline.](<../../_media/pipeline_granular_billing_report_461673.png>)

The pipeline-level view of your data factory bill is useful to attribute overall data factory costs to each pipeline resource.  It's also useful to provide an easy-to-use mechanism to implement charge-back to users of your factory, both for internal organization consumption and external customer or partner usage.

### How to use tags for pipeline cost attribution

Another mechanism for tracking attributing costs for your data factory resource is to use [tagging in your factory](<../plan_manage_costs/_index.md>). You can assign the same tag to your data factory and other Azure resources, putting them into the same category to view their consolidated billing. All SSIS (SQL Server Integration Services) IRs within the factory inherit this tag. Keep in mind that if you change your data factory tag, you need to stop and restart all SSIS IRs within the factory for them to inherit the new tag. For more details, refer to the [reconfigure SSIS IR section](<../manage_azure_ssis_integration_runtime.md#to-reconfigure-an-azure-ssis-ir>).

## Related content

- [Plan to manage costs for Azure Data Factory](<../plan_manage_costs/_index.md>)
- [Understanding Azure Data Factory pricing through examples](https://learn.microsoft.com/en-us/azure/data-factory/pricing-concepts)
- [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)
