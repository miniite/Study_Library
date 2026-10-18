---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/apply_finops/02_Understanding_Azure_Data_Factory_p"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-finops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying FinOps to Azure Data Factory - Understanding Azure Data Factory pricing

[← What is FinOps?](<01_What_is_FinOps.md>) · [Example scenarios →](<03_Example_scenarios.md>) · section 2/6 of [Applying FinOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to apply FinOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-finops](https://learn.microsoft.com/en-us/azure/data-factory/apply-finops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The chart below explains the general flow of calculating data factory pricing. It shows how to use the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) for calculating pricing. Overall, the primary parts to understanding data factory billing involve these costs: **orchestration**, **execution**, **type of integration runtime (IR)**, **data movement (copy)**, and **data flows**.

1. Check whether your data factory source or sink integration runtime uses managed virtual network (VNET). If so, orchestration and execution are calculated using the Azure managed VNET IR. If not, proceed to the next step.
1. Confirm whether the source or sink uses the self-hosted integration runtime. If so, orchestration and execution are calculated by the self-hosted IR, and the total cost equals the sum of costs for both orchestration and execution. If not, orchestration and execution are calculated by the Azure IR.
1. For Azure IR and Azure managed VNET IR, confirm whether you use data flow. If so, the total cost equals the sum of costs for the data flow cluster, orchestration, and execution. Otherwise, the total cost is simply the sum of costs for orchestration and execution.

![Flow chart showing the process to calculate costs for Azure Data Factory.](<../../_media/pricing_flow_chart_c7cf43.png>)
