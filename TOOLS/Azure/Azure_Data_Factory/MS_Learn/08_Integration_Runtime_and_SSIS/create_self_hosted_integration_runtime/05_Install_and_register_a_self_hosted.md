---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/05_Install_and_register_a_self_hosted"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and configure a self-hosted integration runtime - Install and register a self-hosted IR from Microsoft Download Center

[← Set up a self-hosted integration runtime](<04_Set_up_a_self_hosted_integration_r.md>) · [Service account for self-hosted integration runtime →](<06_Service_account_for_self_hosted_in.md>) · section 5/11 of [Create and configure a self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Learn how to create a self-hosted integration runtime in Azure Data Factory and Azure Synapse Analytics, which lets pipelines access data stores in a private network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Go to the [Microsoft integration runtime download page](https://www.microsoft.com/download/details.aspx?id=39717).
2. Select **Download**, select the 64-bit version, and select **Next**. The 32-bit version isn't supported.
3. Run the MSI file directly, or save it to your hard drive and run it.
4. On the **Welcome** window, select a language and select **Next**.
5. Accept the Microsoft Software License Terms and select **Next**.
6. Select **folder** to install the self-hosted integration runtime, and select **Next**.
7. On the **Ready to install** page, select **Install**.
8. Select **Finish** to complete installation.
9. Get the authentication key by using PowerShell. Here's a PowerShell example for retrieving the authentication key:

    ```powershell
    Get-AzDataFactoryV2IntegrationRuntimeKey -ResourceGroupName $resourceGroupName -DataFactoryName $dataFactoryName -Name $selfHostedIntegrationRuntimeName
    ```

10. On the **Register Integration Runtime (Self-hosted)** window of Microsoft Integration Runtime Configuration Manager running on your machine, take the following steps:

    1. Paste the authentication key in the text area.

    2. Optionally, select **Show authentication key** to see the key text.

    3. Select **Register**.

> **Note**
> Release Notes are available on the same [Microsoft integration runtime download page](https://www.microsoft.com/download/details.aspx?id=39717).
