---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/plan_manage_costs/02_Understand_the_full_billing_model"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan to manage costs for Azure Data Factory - Understand the full billing model for Azure Data Factory

[← Prerequisites + Estimate costs before using Azure Data Factory](<01_Prerequisites_Estimate_costs_befor.md>) · [Monitor costs →](<03_Monitor_costs.md>) · section 2/5 of [Plan to manage costs for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to plan for and manage costs for Azure Data Factory by using cost analysis in the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs](https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory runs on Azure infrastructure that accrues costs when you deploy new resources. It's important to understand that other extra infrastructure costs might accrue.

### How you're charged for Azure Data Factory

Azure Data Factory is a serverless and elastic data integration service built for cloud scale.  There isn't a fixed-size compute that you need to plan for peak load; rather you specify how much resource to allocate on demand per operation, which allows you to design the ETL processes in a much more scalable manner. In addition, ADF is billed on a consumption-based plan, which means you only pay for what you use.

When you create or use Azure Data Factory resources, you might get charged for the following meters:

- Orchestration Activity Runs - You're charged for it based on the number of activity runs orchestrate.
- Data Integration Unit (DIU) Hours - For copy activities run on Azure Integration Runtime, you're charged based on number of DIU used and execution duration.
- vCore Hours - for data flow execution and debugging, you're charged for based on compute type, number of vCores, and execution duration.

At the end of your billing cycle, the charges for each meter are summed. Your bill or invoice shows a section for all Azure Data Factory costs. There's a separate line item for each meter.

### Other costs that might accrue with Azure Data Factory

When you create resources for Azure Data Factory (ADF), resources for other Azure services are also created. They include:

- Pipeline Activity execution
- External Pipeline Activity execution
- Creation/editing/retrieving/monitoring of data factory artifacts
- SSIS Integration Runtime (IR) duration based on instance type and duration

> **Note**
> You can assign the same tag to your ADF and other Azure resources, putting them into the same category to view their consolidated billing. ADF tag will be inherited by all SSIS IRs in it. If you change your ADF tag, you need to stop and restart all SSIS IRs in it for them to inherit the new tag, see [Reconfigure SSIS IR](<../manage_azure_ssis_integration_runtime.md#to-reconfigure-an-azure-ssis-ir>) section.

### Using Azure Prepayment with Azure Data Factory

You can pay for Azure Data Factory charges with your Azure Prepayment credit. However, you can't use Azure Prepayment credit to pay for charges for third party products and services including those from the Azure Marketplace.
