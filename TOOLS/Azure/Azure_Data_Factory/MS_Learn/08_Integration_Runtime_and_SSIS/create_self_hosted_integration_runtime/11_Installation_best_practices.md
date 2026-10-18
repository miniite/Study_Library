---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/11_Installation_best_practices"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and configure a self-hosted integration runtime - Installation best practices

[← Store credentials](<10_Store_credentials.md>) · [overview ↑](<_index.md>) · section 11/11 of [Create and configure a self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn how to create a self-hosted integration runtime in Azure Data Factory and Azure Synapse Analytics, which lets pipelines access data stores in a private network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can install the self-hosted integration runtime by downloading a Managed Identity setup package from [Microsoft Download Center](https://www.microsoft.com/download/details.aspx?id=39717). See the article [Move data between on-premises and cloud](<../../03_Tutorials/tutorial_hybrid_copy_powershell/_index.md>) for step-by-step instructions.

- Configure a power plan on the host machine for the self-hosted integration runtime so that the machine doesn't hibernate. If the host machine hibernates, the self-hosted integration runtime goes offline.
- Regularly back up the credentials associated with the self-hosted integration runtime.
- To automate self-hosted IR setup operations, refer to [Set up an existing self hosted IR via PowerShell](#set-up-a-self-hosted-integration-runtime).
- Install the self-hosted integration runtime on dedicated machine(s) for better resource isolation and performance.

## Important considerations

When installing a self-hosted integration runtime consider following

- Keep it close to your data source but not necessarily on the same machine
- Don't install it on the same machine as Power BI gateway
- Windows Server only(FIPS-compliant encryption servers might cause jobs to fail)
- Share across multiple data sources
- Share across multiple data factories

## Related content

For step-by-step instructions, see [Tutorial: Copy on-premises data to cloud](<../../03_Tutorials/tutorial_hybrid_copy_powershell/_index.md>).
