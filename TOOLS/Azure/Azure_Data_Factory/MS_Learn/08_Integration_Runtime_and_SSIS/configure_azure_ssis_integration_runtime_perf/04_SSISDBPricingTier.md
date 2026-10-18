---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/configure_azure_ssis_integration_runtime_perf/04_SSISDBPricingTier"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/configure-azure-ssis-integration-runtime-performance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the Azure-SSIS Integration Runtime for high performance - SSISDBPricingTier

[← AzureSSISMaxParallelExecutionsPerNode](<03_AzureSSISMaxParallelExecutionsPerN.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure the Azure-SSIS Integration Runtime for high performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to configure the properties of the Azure-SSIS Integration Runtime for high performance
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/configure-azure-ssis-integration-runtime-performance](https://learn.microsoft.com/en-us/azure/data-factory/configure-azure-ssis-integration-runtime-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**SSISDBPricingTier** is the pricing tier for the SSIS Catalog database (SSISDB) on in Azure SQL Database. This setting affects the maximum number of workers in the IR instance, the speed to queue a package execution, and the speed to load the execution log.

-   If you don't care about the speed to queue package execution and to load the execution log, you can choose the lowest database pricing tier. Azure SQL Database with Basic pricing supports 8 workers in an integration runtime instance.

-   Choose a more powerful database than Basic if the worker count is more than 8, or the core count is more than 50. Otherwise the database becomes the bottleneck of the integration runtime instance and the overall performance is negatively impacted.

-   Choose a more powerful database such as s3 if the logging level is set to verbose. According our unofficial in-house testing, s3 pricing tier can support SSIS package execution with 2 nodes, 128 parallel counts and verbose logging level.

You can also adjust the database pricing tier based on [database transaction unit (DTU)](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-dtu) usage information available on the Azure portal.

## Design for high performance

Designing an SSIS package to run on Azure is different from designing a package for on-premises execution. Instead of combining multiple independent tasks in the same package, separate them into several packages for more efficient execution in the Azure-SSIS IR. Create a package execution for each package, so that they don’t have to wait for each other to finish. This approach benefits from the scalability of the Azure-SSIS integration runtime and improves the overall throughput.

## Related content

Learn more about the Azure-SSIS Integration Runtime. See [Azure-SSIS Integration Runtime](<../concepts_integration_runtime/04_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>).
